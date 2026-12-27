# ExrLumaBerth

[配布ZIPをダウンロード](./ExrLumaBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Reversible OpenEXR grayscale Y-to-RGB HALF plane replication.**

The OpenEXR author documentation specifies that a grayscale color image (equal R, G and B values) can be stored exactly as a single luminance Y channel. Some color conversion paths differ when a Y-only image is passed through versus ordinary RGB. This tool replaces that known grayscale Y plane by three identical HALF planes B,G,R in standard channel order. Every finite binary16 word is copied unchanged; no scale, luminance computation, gamma conversion, quantization, clipping, numerical rounding or window change.

## Use
Python 3.9+ standard library only. Offline static parser; no input execution.

~~~sh
python3 exr_luma_berth.py audit gray.exr --known-grayscale
python3 exr_luma_berth.py normalize gray.exr new-output --known-grayscale
python3 exr_luma_berth.py restore new-output/candidate.exr new-output/receipt.json restored.exr
~~~

The flag is an explicit assertion from known producer provenance that Y means grayscale color. It is not an inference from the channel name. HOLD (exit 2) if authority or exact subset conditions are missing. New paths only; original is never overwritten. Receipt includes original/candidate SHA-256, attribute and plane evidence and declaration. It does not contain a pixel-data copy. It is an integrity record, not a signature.

## Strict subset
- OpenEXR single-part non-tiled version 2, uncompressed scanline storage, increasing Y, canonical contiguous chunk layout and offset table. No tiled/deep/multipart, compression, forward/backward chunk ordering, padding or arbitrary unknown attribute.
- Source one channel named Y, HALF, x/y sampling both 1, canonical reserved bytes, pLinear flag 0 or 1. Output canonical identical B,G,R HALF channels (same pLinear). No A, color-difference, subsampled, other/layered or measurement channels. Infinity/NaN HOLD; all other bit patterns including subnormal, negative and signed zero supported as raw finite bits; negative cases covered statically, not native proof.
- Required eight standard attributes only. Equal data/display windows, origin (0,0), max 4096 each, aggregate ≤1,048,576 pixels and ≤16 MiB. Pixel aspect and screen width finite positive, screen center finite. Other attribute bytes/order unchanged; dimensions and windows unchanged. Header channels, scanline payload lengths and offsets are recalculated.
- Matching RGB plane bytes verified in inverse, source header reconstructed, whole original hash and regenerated receipt compared. Nonidentical channels/special formats/unknown metadata/physical or calibrated luminance/undeclared color role HOLD.

Exact binary16 code preservation assumes the same grayscale color interpretation and color-management context; it does not promise the same display, renderer, assignment of physical luminance, or every program's color transform. Only ordinary passive synthetic color image examples included; no external resources, animation, audio or measurement data.

## Existing alternatives and difference
The OpenEXR RgbaInputFile convenience API already reconstructs grayscale into RGB and general image tools can convert color channels. This limited utility provides exact raw HALF bit preservation, fixed geometry/other attributes and whole-file byte-perfect inverse with no dependency on image decoding libraries. It addresses a witnessed FFmpeg RGB-output path difference, rather than claiming all Y readers fail. Existing ExrWindow-type tools concern window geometry; PfmScaleBerth changes scale interpretation. This does not change window or sample numerical value.

## Verification
- Independent fixture construction: 1,226 cases, 245,950 pixels / 10,251 scanlines, all 63,488 finite HALF bit patterns exercised in each pLinear configuration, 8,121 subnormals and 122,438 negative/sign-bit-set samples including negative zero, 995,518 original bytes exactly restored, 27 normalization/21 restore HOLD.
- Ordinary 3×2 synthetic preflight: FFmpeg 7.1.6-0+deb13u1 output gbrpf32le from single-channel Y gave 0.07278553396463394 for Y=0.125, 0.5094529390335083 for 0.5, 1 for 2.5; independent ordinary RGB reference passed all original float values exactly, including 2.5. Observation specific to this requested output conversion path/version, not a claim that FFmpeg's native source decoder itself has a defect. Original Y path was not re-fed.
- 24 ordinary RGB candidate/reference pairs. FFmpeg requested gbrpf32le: 48 reads/2,488 pixels exact independent FLOAT32 bits, including HDR 65504 and positive subnormals. Blender 4.3.2: 48 image reads/2,488 pixels, bottom-up RGBA32float bits equal independent reference, alpha 1. Total 96 native reads / 4,976 pixels. Negative and negative-zero data were covered by static oracle only. Native suite uses normal RGB candidates/references, not Y source or HOLD files; default screen/ratio attributes.
- Seven CLI smoke calls: explicit grayscale confirmation, audit, normalize, restore and no overwrite.

Replay with FFmpeg and Blender installed:
~~~sh
sh tests/verify_release.sh replay
~~~
Independent Python oracle only:
~~~sh
python3 tests/oracle.py oracle-fresh
~~~
Native evidence includes version strings. Other environments can differ. See docs/verification.md and docs/sources.md.

MIT License.
