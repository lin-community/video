# video

Pure-Lin, zero-dependency video codec core (`lin-community/video`). Portable across native, `wasm32-wasi`, and `js-none` with zero FFI.

## Implemented Features (v0.1.0)

- **Containers**:
  - **IVF (`DKIF`)** reader/writer (`ParseIvfHeader`, `DecodeIvf`, `EncodeIvf`) with `VP80`/`VP90`/`AV01`/`MJPG` FourCC support and strict dimension/frame/byte limits.
  - **Y4M (`YUV4MPEG2`)** lossless 8-bit 4:2:0 reader/writer (`ParseY4mHeader`, `DecodeY4m`, `EncodeY4m`) supporting `C420`/`C420jpeg`/`C420mpeg2`/`C420paldv`/`C420p8`.
  - **MJPEG** sequence frame splitter (`SplitMjpegFrames`) and baseline SOF0/SOF1/SOF2 metadata parser (`ParseMjpegFrameInfo`) handling byte-stuffed `0xFF 0x00` entropy scans.
- **Color Conversion (`@NoGC`, `fixed` pointers)**:
  - `Yuv420pToRgbaInto` / `Yuv420pToRgba` and `RgbaToYuv420pInto` / `RgbaToYuv420p` for limited-range **BT.601** and **BT.709**.
- **RFC 6386 VP8 Keyframe Core**:
  - Exact §7 Boolean arithmetic encoder/decoder (`Vp8BoolEncoder`, `Vp8BoolDecoder`) with explicit carry propagation and truncation detection.
  - Exact §14.1 dequantization tables (`dc_qlookup`, `ac_qlookup`), §14.3/14.4 integer 4x4 **IDCT/FDCT** & **WHT/IWHT**, §12 16x16/8x8 (`DC`/`V`/`H`/`TM`) and all 10 4x4 (`B_DC..B_HU`) intra predictors, and §15 **Normal / Simple** deblocking loop filters.
  - Full RFC 6386 frame tag & keyframe header parser (`ParseVp8FrameTag`), plus self-consistent VP8 keyframe encoder/decoder (`EncodeVp8Keyframe`, `DecodeVp8Keyframe`) using simplified signed-coefficient token coding.

## Honest Scope & Roadmap

- External `libvpx`/`ffmpeg` VP8 bitstream interoperability (full §13.5 1,056-entry default coefficient probability tree, segmentation, and multi-partition token decoding) is planned for **v0.2.0**.
- Inter-frame (P-frame) motion compensation and H.264/HEVC/AV1 decoders are out of scope for v0.1.0.

## License

Apache-2.0
