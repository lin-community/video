# video

[English](README.md) | 简体中文

纯 Lin、零依赖的视频编解码核心库（`lin-community/video`）。可跨 Native、`x86_64-linux` 与 `wasm32-wasi` 编译运行，零 FFI。

## 环境要求

- Lin `>= 0.22.0`

## 安装

```toml
[dependencies]
"lin-community/video" = "0.1.0"
```

## 已实现功能

- **容器与帧切分**：
  - **IVF（`DKIF`）** 读写（支持 `VP80`/`VP90`/`AV01`/`MJPG` FourCC 与严格分辨率/帧数/字节上限校验）。
  - **Y4M（`YUV4MPEG2`）** 无损 8-bit 4:2:0 读写（支持 `C420`/`C420jpeg`/`C420mpeg2`/`C420paldv`/`C420p8`）。
  - **MJPEG** 帧序列切分（`SplitMjpegFrames`）与 SOF0/SOF1/SOF2 头解析（正确处理 `0xFF 0x00` 字节填充）。
- **色彩转换（`@NoGC`）**：
  - 支持 **BT.601** 与 **BT.709** 限制范围 YUV420p ↔ RGBA8 零分配 `*Into` 转换。
- **RFC 6386 VP8 帧内（I 帧）与帧间（P 帧）编解码器**：
  - §7 精确布尔算术编解码器（`Vp8BoolEncoder` / `Vp8BoolDecoder`，含显式进位传播与截断检测）。
  - §14.1 反量化表、§14.3/14.4 整数 4×4 **IDCT/FDCT** 与 **WHT/IWHT**、§12 16×16/8×8（`DC`/`V`/`H`/`TM`）与全部 10 种 4×4（`B_DC..B_HU`）帧内预测器、§15 **Normal/Simple** 去块环路滤波。
  - **关键帧（I 帧）**：`ParseVp8FrameTag`、`EncodeVp8Keyframe`、`DecodeVp8Keyframe`。
  - **帧间压缩（P 帧，`src/vp8_inter.lin`，100% 纯安全 Lin）**：`Vp8Encoder`、`Vp8Decoder`、`ParseVp8InterHeader`，内置 `lastFrame`/`goldenFrame` 参考帧缓冲、有界 `16×16` 宏块运动估计与补偿（ME/MC）、宏块级跳过、每 4×4 块 EOB 门控残差编码与死区量化，严格防护截断与越界。
    - 实测（`128×96`，`quality=85`）：静止场景 P 帧 **`83–164 B`** vs I 帧 **`6,101 B`**（体积下降 **`97.3%–98.6%`**，`PSNR = 44.86–44.93 dB`）；平移场景（每帧 `+4,+2 px`，5 帧）GOP **`7,852 B`** vs 全 I 帧 **`31,176 B`**（总体积下降 **`74.8%`**，平均 P 帧 **`437 B`**，最低 **`PSNR = 44.20 dB`**）。
- **H.264 / AVC Annex-B 码流解析与封包器（`src/h264_nal.lin`，100% 纯安全 Lin）**：
  - 3 字节（`00 00 01`）与 4 字节（`00 00 00 01`）起始码切分（`SplitAnnexBNalus`）与封装（`PackAnnexBNalus`、`BuildH264NaluFromRbsp`）。
  - 防竞争字节（`0x03`）转义/去转义（`AddEmulationPrevention`、`RemoveEmulationPrevention`）。
  - 位流读写器（`H264BitReader` / `H264BitWriter`），支持有界无符号/有符号指数哥伦布 `ue(v)`/`se(v)`（前导零硬上限 `31`）。
  - Baseline/High Profile **SPS**（`ParseH264Sps`：profile/level/bit-depth/scaling-list/crop 裁剪显示宽高）、**PPS**（`ParseH264Pps`）及 IDR / 非 IDR **Slice 头**（`ParseH264SliceHeader`）解析，严格防炸弹与溢出。

## 范围说明与路线图

- 与外部 `libvpx`/`ffmpeg` VP8 比特流完全互通（§13.5 1,056 项默认系数概率树、segmentation、多分区令牌解码）及完整 H.264/HEVC/AV1 像素级解码留待后续版本。

## 许可证

Apache-2.0
