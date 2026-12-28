# video

纯 Lin、零依赖的视频编解码核心库（`lin-community/video`）。可跨 Native、`wasm32-wasi`、`js-none` 编译运行，零 FFI。

## 已实现功能（v0.1.0）

- **容器与帧切分**：
  - **IVF（`DKIF`）** 读写（支持 `VP80`/`VP90`/`AV01`/`MJPG` FourCC 与严格分辨率/帧数/字节上限校验）。
  - **Y4M（`YUV4MPEG2`）** 无损 8-bit 4:2:0 读写（支持 `C420`/`C420jpeg`/`C420mpeg2`/`C420paldv`/`C420p8`）。
  - **MJPEG** 帧序列切分（`SplitMjpegFrames`）与 SOF0/SOF1/SOF2 头解析（正确处理 `0xFF 0x00` 字节填充）。
- **色彩转换（`@NoGC` + `fixed` 指针）**：
  - 支持 **BT.601** 与 **BT.709** 限制范围 YUV420p ↔ RGBA8 零分配 `*Into` 转换。
- **RFC 6386 VP8 关键帧核心**：
  - §7 精确布尔算术编解码器（`Vp8BoolEncoder` / `Vp8BoolDecoder`，含显式进位传播与截断检测）。
  - §14.1 反量化表、§14.3/14.4 整数 4×4 **IDCT/FDCT** 与 **WHT/IWHT**、§12 16×16/8×8（`DC`/`V`/`H`/`TM`）与全部 10 种 4×4（`B_DC..B_HU`）帧内预测器、§15 **Normal/Simple** 去块环路滤波。
  - 完整帧头解析（`ParseVp8FrameTag`）及自洽的 VP8 关键帧编解码（`EncodeVp8Keyframe` / `DecodeVp8Keyframe`，采用简化有符号系数熵编码）。

## 范围说明与路线图

- 与外部 `libvpx`/`ffmpeg` VP8 比特流完全互通（§13.5 1,056 项系数概率树、segmentation、多分区令牌流解码）计划在 **v0.2.0** 完成。
- 帧间预测（P 帧）与 H.264/HEVC/AV1 解码不在 v0.1.0 范围内。

## 许可证

Apache-2.0
