# PCM 与 VAD

`engine/pcm` 提供实时语音处理的基础工具。所有函数处理小端（Little-Endian）16-bit PCM 单声道数据；除 WebRTC VAD 依赖 `github.com/maxhawkins/go-webrtcvad` 外，其余只用标准库。

## 采样率转换（resample.go）

```go
func Resample8to16(in []byte) []byte
func Resample8to16Into(dst, in []byte) []byte
func Resample16to8(in []byte) []byte
```

| 函数 | 算法 | 边界行为 |
| --- | --- | --- |
| `Resample8to16` | 线性插值：每个输入采样输出原值和与下一采样的中点；最后一个采样复制自身 | 输入不足 2 字节返回 nil；输出长度为输入的 2 倍 |
| `Resample8to16Into` | 与 `Resample8to16` 完全一致，但复用 `dst` 缓冲区；容量不足时重新分配，返回写入后的切片 | 输入不足 2 字节返回 nil |
| `Resample16to8` | 抽取：保留每隔一个采样 | 输入不足 4 字节返回 nil；输出长度为输入的一半（奇数采样数向下取整） |

使用注意：

- 这两个方向都没有抗混叠滤波，适合语音带宽的电话音频，不适合高保真场景。
- `Resample8to16Into` 是热路径专用：Session 的 `feedASR` 用它复用 `resampleBuf`，避免每帧分配。返回值可能与传入的 `dst` 不是同一底层数组，务必使用返回值。
- Session 只在 `InputSampleRate == 8000 && ASRSampleRate == 16000` 时调用重采样，其他采样率组合需要产品层自行处理。

```go
var buf []byte
for frame := range audioIn {
    buf = pcm.Resample8to16Into(buf, frame) // 320 字节 → 640 字节
    _ = asrStream.FeedAudio(ctx, buf)
}
```

## 能量计算（energy.go）

```go
func EnergyDBFS(pcm []byte) float64
func FrameDuration(pcm []byte, sampleRate int) int
```

- `EnergyDBFS` 计算 RMS 后按 `20 * log10(rms / 32768)` 转成 dBFS。输入不足 2 字节或 RMS 小于 1.0（静音）时返回 `-96.0`。满量程正弦约为 -3 dBFS，满量程方波为 0 dBFS。
- `FrameDuration` 返回帧时长（毫秒），`sampleRate <= 0` 或输入不足 2 字节时返回 0。计算方式为 `采样数 * 1000 / sampleRate`，整数除法会向下取整。

Session 在 `SpeechDetector` 为 nil 或返回错误时退回 `EnergyDBFS(frame) > Config.EnergyThresholdDBFS`（默认 -35.0 dBFS）判断人声。该阈值在安静环境下够用，嘈杂环境请改用 VAD。

## WebRTC VAD（vad.go）

```go
type VADMode int

const (
    VADQuality        VADMode = 0 // 最低激进度，最大限度保留人声
    VADLowBitrate     VADMode = 1 // 低比特率模式
    VADAggressive     VADMode = 2 // 适合有一定噪音的环境
    VADVeryAggressive VADMode = 3 // 最高激进度，适合电话等嘈杂场景
)

type VAD struct { /* 未导出字段 */ }

func NewVAD(sampleRate int, mode VADMode) (*VAD, error)
func (v *VAD) IsSpeech(frame []byte) (bool, error)
func (v *VAD) ValidFrame(frame []byte) bool
```

- `NewVAD` 创建底层 `webrtcvad.VAD` 并设置 mode；`sampleRate` 支持 8000、16000、32000 Hz，mode 超出 0–3 时返回错误（测试用例覆盖了 `-1` 和 `4`）。
- `IsSpeech` 要求帧为 16-bit PCM 单声道、时长对应 10/20/30 ms。8000 Hz 下分别是 160、320、480 字节；16000 Hz 下为 320、640、960 字节。空帧返回错误 `VAD process: 帧数据为空`，长度不合法时底层库返回错误并被 `VAD process: %w` 包装。
- `ValidFrame` 用采样数（字节数 / 2）调用底层 `ValidRateAndFrameLength`，可在送入前校验帧长。

`*pcm.VAD` 的 `IsSpeech(frame []byte) (bool, error)` 与 `engine.SpeechDetector` 接口签名一致，可直接注入 `Config.SpeechDetector`：

```go
vad, err := pcm.NewVAD(8000, pcm.VADVeryAggressive)
if err != nil {
    return err
}
cfg := engine.Config{
    InputSampleRate: 8000,
    SpeechDetector:  vad,
    // ...
}
```

使用注意：

- VAD 的采样率必须与 `Config.InputSampleRate` 一致；Session 把 Transport 送来的原始帧（重采样之前）交给 `SpeechDetector`。
- Transport 应保证每帧长度固定且合法，否则 `IsSpeech` 会持续返回错误，Session 会退回能量检测并每帧打一条 Debug 日志。
- `VAD` 没有内部锁，一个实例只在一个 goroutine 中使用；Session 内部只在事件循环中调用它。
- `IsSpeech` 返回的是单帧判定，Session 通过连续 `bargeInThreshold = 10` 帧的计数来抑制噪音误触发；`WaitingUser` 状态下则单帧命中即视为语音开始。

## WAV 头（wav.go）

```go
func BuildWAVHeader(dataSize, sampleRate, channels, bitsPerSample int) []byte
```

返回 44 字节的标准 PCM WAV 文件头（`RIFF` / `WAVE` / `fmt ` / `data` 块，`fmt` 块大小 16、格式码 1）。`dataSize` 为纯音频数据字节数，不含头部；RIFF 块大小写入 `36 + dataSize`。把头部与 PCM 数据拼接即可得到完整 WAV 文件，适合需要以文件形式播放的 Transport：

```go
header := pcm.BuildWAVHeader(len(audio), 8000, 1, 16)
wav := append(header, audio...)
```

包内只有写头函数，没有 WAV 解析或读取函数。

## PCM16 与 float32 互转（convert.go）

```go
func PCM16ToFloat32(pcm []byte) []float32
func Float32ToPCM16(samples []float32) []byte
```

- `PCM16ToFloat32`：每个 int16 除以 `32768.0`，输出范围 `[-1.0, 1.0]`；输入不足 2 字节返回 nil，奇数尾字节被忽略。
- `Float32ToPCM16`：先钳位到 `[-1.0, 1.0]`，再乘以 `32767.0` 转成 int16；输入为空返回 nil。

两个函数使用的比例因子不同（32768 与 32767），往返转换不完全无损，用于端侧模型输入输出足够。

## 帧长速查

| 采样率 | 10 ms | 20 ms | 30 ms |
| --- | --- | --- | --- |
| 8000 Hz | 160 字节 | 320 字节 | 480 字节 |
| 16000 Hz | 320 字节 | 640 字节 | 960 字节 |
| 32000 Hz | 640 字节 | 1280 字节 | 1920 字节 |

Session 的 barge-in 阈值按 8 kHz 20 ms 帧（320 字节）标定为约 200 ms；使用其他帧长时，实际触发时间会随之变化。

## 基准测试

`pcm` 包带有覆盖各函数的基准：`BenchmarkResample8to16`、`BenchmarkResample8to16Into`、`BenchmarkResample16to8`、`BenchmarkEnergyDBFS`、`BenchmarkFrameDuration`、`BenchmarkVAD_IsSpeech`、`BenchmarkVAD_ValidFrame`、`BenchmarkBuildWAVHeader`、`BenchmarkPCM16ToFloat32`、`BenchmarkFloat32ToPCM16`，以及 `pipeline_bench_test.go` 中模拟整条音频管线的 `BenchmarkAudioPipeline`、`BenchmarkResampleAlloc` 等。运行方式见 [[开发与发布]]。
