# video

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency video codec core (`lin-community/video`). Portable across native, `x86_64-linux`, `x86_64-windows`, and `wasm32-wasi` with zero FFI.

## Requirements

- Lin `>= 0.22.0-rc.1`

## Installation

```toml
[dependencies]
"lin-community/video" = "0.1.2"
```

## Implemented Features

- **Containers**:
  - **IVF (`DKIF`)** reader/writer (`ParseIvfHeader`, `DecodeIvf`, `EncodeIvf`) with `VP80`/`VP90`/`AV01`/`MJPG` FourCC support and strict dimension/frame/byte limits.
  - **Y4M (`YUV4MPEG2`)** lossless 8-bit 4:2:0 reader/writer (`ParseY4mHeader`, `DecodeY4m`, `EncodeY4m`) supporting `C420`/`C420jpeg`/`C420mpeg2`/`C420paldv`/`C420p8`.
  - **MJPEG** sequence frame splitter (`SplitMjpegFrames`) and baseline SOF0/SOF1/SOF2 metadata parser (`ParseMjpegFrameInfo`) handling byte-stuffed `0xFF 0x00` entropy scans.
- **Color Conversion (`@NoGC`)**:
  - `Yuv420pToRgbaInto` / `Yuv420pToRgba` and `RgbaToYuv420pInto` / `RgbaToYuv420p` for limited-range **BT.601** and **BT.709**.
- **VP8 Intra (I-Frame) & Inter (P-Frame) Codec**:
  - Exact RFC 6386 §7 Boolean arithmetic encoder/decoder (`Vp8BoolEncoder`, `Vp8BoolDecoder`) with explicit carry propagation and truncation detection.
  - Exact §14.1 dequantization tables (`dc_qlookup`, `ac_qlookup`), §14.3/14.4 integer 4×4 **IDCT/FDCT** & **WHT/IWHT**, §12 16×16/8×8 (`DC`/`V`/`H`/`TM`) and all 10 4×4 (`B_DC..B_HU`) intra predictors, and §15 **Normal / Simple** deblocking loop filters.
  - **Keyframe codec**: `ParseVp8FrameTag`, `EncodeVp8Keyframe`, `DecodeVp8Keyframe`.
  - **Inter-frame (P-Frame) GOP codec (`src/vp8_inter.lin`, 100% safe pure Lin)**: `Vp8Encoder`, `Vp8Decoder`, `ParseVp8InterHeader` with `lastFrame`/`goldenFrame` reference buffers, bounded `16×16` macroblock motion estimation & compensation (ME/MC), per-MB skip flags, per-block EOB-gated residual coding, deadzone quantization, and strict truncation/OOB defenses.
    - Measured (`128×96`, `quality=85`): static P-frame **`83–164 B`** vs **`6,101 B`** I-frame (**`-97.3%` to `-98.6%`**, `PSNR = 44.86–44.93 dB`); panning (`+4,+2 px/frame`, 5 frames) GOP **`7,852 B`** vs **`31,176 B`** all-I-frame (**`-74.8%`** overall, avg P-frame **`437 B`**, min **`PSNR = 44.20 dB`**).
- **H.264 / AVC Annex-B Bitstream Parser & Packetizer (`src/h264_nal.lin`, 100% safe pure Lin)**:
  - 3-byte (`00 00 01`) & 4-byte (`00 00 00 01`) start-code splitting (`SplitAnnexBNalus`) and packetization (`PackAnnexBNalus`, `BuildH264NaluFromRbsp`).
  - Emulation-prevention byte (`0x03`) escaping/unescaping (`AddEmulationPrevention`, `RemoveEmulationPrevention`).
  - Bit-level reader/writer (`H264BitReader`, `H264BitWriter`) with overflow-capped Exp-Golomb `ue(v)` / `se(v)` (`leadingZeros <= 31`).
  - Full Baseline & High Profile **SPS** (`ParseH264Sps`: profile/level/bit-depth/scaling-list/frame-cropping display dimensions), **PPS** (`ParseH264Pps`), and IDR / non-IDR **Slice Header** (`ParseH264SliceHeader`) parsers with anti-bomb limits.

## Real VP8 Interop Scope vs Bitstream Decode Boundaries

To avoid ambiguity for production users, the exact wire compatibility boundaries of `v0.1.x` are:

| Area | Wire Compatibility | Explicit Boundary / Fail-Closed Behavior |
| --- | --- | --- |
| **IVF (`DKIF`) & Y4M (`YUV4MPEG2`) & MJPEG** | Fully interoperable with `ffmpeg` / `libvpx` / standard tools | Enforces `VideoLimits` (`maxWidth`, `maxHeight`, `maxPixels`, `maxFrames`, `maxFrameBytes`, `maxTotalBytes`); rejects truncated/oversized inputs cleanly. |
| **VP8 Frame Tag, Header, DSP & Bool Coder** | Exact RFC 6386 §7 / §9.1 / §12 / §14 / §15 math and header framing (`ParseVp8FrameTag`, `ParseVp8InterHeader`) | Validates start code `0x9D 0x01 0x2A`, 14-bit dimensions, partition-0 bounds, and token truncation (`Vp8BoolDecoder.IsTruncated()`). |
| **VP8 Token / Mode Partition Coding** | **Self-consistent** (`EncodeVp8Keyframe`/`Vp8Encoder` ↔ `DecodeVp8Keyframe`/`Vp8Decoder`) — **NOT `libvpx`/`ffmpeg` §13.5 bitstream-interoperable** | Uses simplified signed-magnitude coefficient coding and single token partition (`log2_nbr_of_dct_partitions == 0`). External bitstreams using `segmentation_enabled = 1` or multi-partition token streams (`log2_nbr_of_dct_partitions > 0`) fail closed with `VideoErrorKind.Unsupported`. |
| **H.264 / AVC Annex-B** | Interoperable Annex-B NAL / RBSP / SPS / PPS / Slice header parser & packetizer | Header/container parsing & packetization only; macroblock CABAC/CAVLC pixel decoding is out of scope for `v0.1.x`. |

### Benchmarks

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`, `lin bench --opt speed --samples 5 --time 300ms .`):

| Benchmark | `0.1.1` | `0.1.2` | Speedup | Throughput | Alloc (`0.1.2`) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchVp8Idct4x4Batch` | 14.7 us | **9.1 us** | **1.62×** | - | 0 B / 0a |
| `BenchIvfRoundTrip10Frames` | 5.0 us | **3.7 us** | **1.35×** | **659.7 MB/s** | 5.9 KB / 24a |
| `BenchYuv420pToRgba1080p` | 14.9 ms | **11.2 ms** | **1.33×** | **705.9 MB/s** | 0 B / 0a |
| `BenchRgbaToYuv420p1080p` | 12.4 ms | **10.2 ms** | **1.22×** | **779.1 MB/s** | 0 B / 0a |
| `BenchVp8EncodeDecode128x96` | 1.7 ms | **1.5 ms** | **1.13×** | 7.6 MB/s | **52.1 KB / 17a** |

### Roadmap
- Full external `libvpx`/`ffmpeg` VP8 bitstream interoperability (RFC 6386 §13.5 1,056-entry default coefficient probability tree, segmentation, and multi-partition token decoding) and full H.264/HEVC/AV1 pixel decoding remain future milestones.

## License

Apache-2.0
