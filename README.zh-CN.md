# video

[English](README.md) | 简体中文

纯 Lin、零依赖的视频编解码核心库（`lin-community/video`）。可跨 Native、`x86_64-linux`、`x86_64-windows` 与 `wasm32-wasi` 编译运行，零 FFI。

## 环境要求

- Lin `>= 0.22.0-rc.1`

## 安装

```toml
[dependencies]
"lin-community/video" = "0.1.2"
```

## 已实现功能

- **容器与帧切分**：
  - **IVF（`DKIF`）** 读写（支持 `VP80`/`VP90`/`AV01`/`MJPG` FourCC 与严格分辨率/帧数/字节上限校验）。
  - **Y4M（`YUV4MPEG2`）** 无损 8-bit 4:2:0 读写（支持 `C420`/`C420jpeg`/`C420mpeg2`/`C420paldv`/`C420p8`）。
  - **MJPEG** 帧序列切分（`SplitMjpegFrames`）与 SOF0/SOF1/SOF2 头解析（正确处理 `0xFF 0x00` 字节填充）。
- **色彩转换（`@NoGC`）**：
  - 支持 **BT.601** 与 **BT.709** 限制范围 YUV420p ↔ RGBA8 零分配 `*Into` 转换。
- **VP8 帧内（I 帧）与帧间（P 帧）编解码器**：
  - RFC 6386 §7 精确布尔算术编解码器（`Vp8BoolEncoder` / `Vp8BoolDecoder`，含显式进位传播与截断检测）。
  - §14.1 反量化表、§14.3/14.4 整数 4×4 **IDCT/FDCT** 与 **WHT/IWHT**、§12 16×16/8×8（`DC`/`V`/`H`/`TM`）与全部 10 种 4×4（`B_DC..B_HU`）帧内预测器、§15 **Normal/Simple** 去块环路滤波。
  - **关键帧（I 帧）**：`ParseVp8FrameTag`、`EncodeVp8Keyframe`、`DecodeVp8Keyframe`。
  - **帧间压缩（P 帧，`src/vp8_inter.lin`，100% 纯安全 Lin）**：`Vp8Encoder`、`Vp8Decoder`、`ParseVp8InterHeader`，内置 `lastFrame`/`goldenFrame` 参考帧缓冲、有界 `16×16` 宏块运动估计与补偿（ME/MC）、宏块级跳过、每 4×4 块 EOB 门控残差编码与死区量化，严格防护截断与越界。
    - 实测（`128×96`，`quality=85`）：静止场景 P 帧 **`83–164 B`** vs I 帧 **`6,101 B`**（体积下降 **`97.3%–98.6%`**，`PSNR = 44.86–44.93 dB`）；平移场景（每帧 `+4,+2 px`，5 帧）GOP **`7,852 B`** vs 全 I 帧 **`31,176 B`**（总体积下降 **`74.8%`**，平均 P 帧 **`437 B`**，最低 **`PSNR = 44.20 dB`**）。
- **H.264 / AVC Annex-B 码流解析与封包器（`src/h264_nal.lin`，100% 纯安全 Lin）**：
  - 3 字节（`00 00 01`）与 4 字节（`00 00 00 01`）起始码切分（`SplitAnnexBNalus`）与封装（`PackAnnexBNalus`、`BuildH264NaluFromRbsp`）。
  - 防竞争字节（`0x03`）转义/去转义（`AddEmulationPrevention`、`RemoveEmulationPrevention`）。
  - 位流读写器（`H264BitReader` / `H264BitWriter`），支持有界无符号/有符号指数哥伦布 `ue(v)`/`se(v)`（前导零硬上限 `31`）。
  - Baseline/High Profile **SPS**（`ParseH264Sps`：profile/level/bit-depth/scaling-list/crop 裁剪显示宽高）、**PPS**（`ParseH264Pps`）及 IDR / 非 IDR **Slice 头**（`ParseH264SliceHeader`）解析，严格防炸弹与溢出。

## VP8 互通范围与码流解码边界说明

为避免生产使用产生歧义，明确列出 `v0.1.x` 的协议互通与解码边界：

| 模块 | 协议互通性 | 明确边界与 Fail-Closed 行为 |
| --- | --- | --- |
| **IVF（`DKIF`）/ Y4M（`YUV4MPEG2`）/ MJPEG** | 与 `ffmpeg` / `libvpx` 及标准工具完全互通 | 全路径强制校验 `VideoLimits`（`maxWidth`、`maxHeight`、`maxPixels`、`maxFrames`、`maxFrameBytes`、`maxTotalBytes`），截断或超限立即返回结构化错误。 |
| **VP8 帧标签、头结构、DSP 与布尔算术编解码** | 精确遵循 RFC 6386 §7 / §9.1 / §12 / §14 / §15 数学与帧头格式（`ParseVp8FrameTag`、`ParseVp8InterHeader`） | 严格校验 `0x9D 0x01 0x2A` 起始码、14-bit 分辨率、分区 0 边界及令牌流截断（`Vp8BoolDecoder.IsTruncated()`）。 |
| **VP8 令牌与模式分区编码** | **库内自洽互通**（`EncodeVp8Keyframe`/`Vp8Encoder` ↔ `DecodeVp8Keyframe`/`Vp8Decoder`）——**暂不与外部 `libvpx`/`ffmpeg` §13.5 码流互通** | 使用简化有符号幅度系数编码与单令牌分区（`log2_nbr_of_dct_partitions == 0`）。遇到外部码流的 `segmentation_enabled = 1` 或多令牌分区（`log2_nbr_of_dct_partitions > 0`）时，明确以 `VideoErrorKind.Unsupported` 拒绝。 |
| **H.264 / AVC Annex-B** | 完整互通的 Annex-B NAL / RBSP / SPS / PPS / Slice 头解析与封包 | 仅做码流结构解析与封包，不包含宏块级 CABAC/CAVLC 像素解码。 |

### 基准测试

实测环境：Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench --opt speed --samples 5 --time 300ms .`）：

| 基准项 | `0.1.1` | `0.1.2` | 加速比 | 吞吐量 | 内存分配（`0.1.2`） |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchVp8Idct4x4Batch` | 14.7 us | **9.1 us** | **1.62×** | - | 0 B / 0a |
| `BenchIvfRoundTrip10Frames` | 5.0 us | **3.7 us** | **1.35×** | **659.7 MB/s** | 5.9 KB / 24a |
| `BenchYuv420pToRgba1080p` | 14.9 ms | **11.2 ms** | **1.33×** | **705.9 MB/s** | 0 B / 0a |
| `BenchRgbaToYuv420p1080p` | 12.4 ms | **10.2 ms** | **1.22×** | **779.1 MB/s** | 0 B / 0a |
| `BenchVp8EncodeDecode128x96` | 1.7 ms | **1.5 ms** | **1.13×** | 7.6 MB/s | **52.1 KB / 17a** |

### 路线图
- 与外部 `libvpx`/`ffmpeg` VP8 比特流完全互通（RFC 6386 §13.5 1,056 项默认系数概率树、segmentation、多分区令牌解码）及完整 H.264/HEVC/AV1 像素级解码留待后续版本。

## 许可证

Apache-2.0
