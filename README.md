# video

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency video codec core (`lin-community/video`). Portable across native, `x86_64-linux`, and `wasm32-wasi` with zero FFI.

## Requirements

- Lin `>= 0.22.0`

## Installation

```toml
[dependencies]
"lin-community/video" = "0.1.0"
```

## Implemented Features

- **Containers**:
  - **IVF (`DKIF`)** reader/writer (`ParseIvfHeader`, `DecodeIvf`, `EncodeIvf`) with `VP80`/`VP90`/`AV01`/`MJPG` FourCC support and strict dimension/frame/byte limits.
  - **Y4M (`YUV4MPEG2`)** lossless 8-bit 4:2:0 reader/writer (`ParseY4mHeader`, `DecodeY4m`, `EncodeY4m`) supporting `C420`/`C420jpeg`/`C420mpeg2`/`C420paldv`/`C420p8`.
  - **MJPEG** sequence frame splitter (`SplitMjpegFrames`) and baseline SOF0/SOF1/SOF2 metadata parser (`ParseMjpegFrameInfo`) handling byte-stuffed `0xFF 0x00` entropy scans.
- **Color Conversion (`@NoGC`)**:
  - `Yuv420pToRgbaInto` / `Yuv420pToRgba` and `RgbaToYuv420pInto` / `RgbaToYuv420p` for limited-range **BT.601** and **BT.709**.
- **RFC 6386 VP8 Intra (I-Frame) & Inter (P-Frame) Codec**:
  - Exact §7 Boolean arithmetic encoder/decoder (`Vp8BoolEncoder`, `Vp8BoolDecoder`) with explicit carry propagation and truncation detection.
  - Exact §14.1 dequantization tables (`dc_qlookup`, `ac_qlookup`), §14.3/14.4 integer 4×4 **IDCT/FDCT** & **WHT/IWHT**, §12 16×16/8×8 (`DC`/`V`/`H`/`TM`) and all 10 4×4 (`B_DC..B_HU`) intra predictors, and §15 **Normal / Simple** deblocking loop filters.
  - **Keyframe codec**: `ParseVp8FrameTag`, `EncodeVp8Keyframe`, `DecodeVp8Keyframe`.
  - **Inter-frame (P-Frame) GOP codec (`src/vp8_inter.lin`, 100% safe pure Lin)**: `Vp8Encoder`, `Vp8Decoder`, `ParseVp8InterHeader` with `lastFrame`/`goldenFrame` reference buffers, bounded `16×16` macroblock motion estimation & compensation (ME/MC), per-MB skip flags, per-block EOB-gated residual coding, deadzone quantization, and strict truncation/OOB defenses.
    - Measured (`128×96`, `quality=85`): static P-frame **`83–164 B`** vs **`6,101 B`** I-frame (**`-97.3%` to `-98.6%`**, `PSNR = 44.86–44.93 dB`); panning (`+4,+2 px/frame`, 5 frames) GOP **`7,852 B`** vs **`31,176 B`** all-I-frame (**`-74.8%`** overall, avg P-frame **`437 B`**, min **`PSNR = 44.20 dB`**).
- **H.264 / AVC Annex-B Bitstream Parser & Packetizer (`src/h264_nal.lin`, 100% safe pure Lin)**:
  - 3-byte (`00 00 01`) & 4-byte (`00 00 00 01`) start-code splitting (`SplitAnnexBNalus`) and packetization (`PackAnnexBNalus`, `BuildH264NaluFromRbsp`).
  - Emulation-prevention byte (`0x03`) escaping/unescaping (`AddEmulationPrevention`, `RemoveEmulationPrevention`).
  - Bit-level reader/writer (`H264BitReader`, `H264BitWriter`) with overflow-capped Exp-Golomb `ue(v)` / `se(v)` (`leadingZeros <= 31`).
  - Full Baseline & High Profile **SPS** (`ParseH264Sps`: profile/level/bit-depth/scaling-list/frame-cropping display dimensions), **PPS** (`ParseH264Pps`), and IDR / non-IDR **Slice Header** (`ParseH264SliceHeader`) parsers with anti-bomb limits.

## Honest Scope & Roadmap

- External `libvpx`/`ffmpeg` VP8 bitstream interoperability (full §13.5 1,056-entry default coefficient probability tree, segmentation, and multi-partition token decoding) and full H.264/HEVC/AV1 macroblock pixel decoding remain future milestones.

## License

Apache-2.0
