# FrameExtract v0.1.0

Select **exact zero-based decoded video frame indexes** and extract a numbered RGB PNG sequence, with a JSON and CSV manifest. The output is lossless for the converted RGB raster, not a promise of source compressed-file bit identity.

## Run

Python 3.10 or newer, and local FFmpeg/ffprobe on PATH. No Python runtime dependencies. From the checkout:

```bash
python -m frameextract extract original.mov --start 120 --end 144 --output-dir frames_120_143
python -m frameextract extract original.mov --frames 0,12,85 --output-dir selected
python -m frameextract extract original.mov --frames 24 --depth 16 --output-dir frame_24_rgb16
```

Ranges are **start inclusive/end exclusive**. Explicit comma-separated indexes are sorted, with duplicates and negative indexes rejected. Each PNG is named by its true original decoded presentation frame index, for example `frame_000000120.png`. Nonconsecutive selections retain gaps in numbering; use the manifest to identify them. The original clip is decoded from its beginning until the requested last frame, rather than using approximate seek time. There is no assumed FPS-to-timestamp conversion or duplicate-frame filling.

The first non-cover-art video stream is selected by default; choose another absolute FFprobe stream index with `--stream-index N`. Local regular common MOV/MP4/MKV/WebM/AVI/MPEG/MXF/FLV/OGG/ASF media only, not network/playlist/concat inputs.

## Verification

FFmpeg emits exact source decoded indexes and PTS ticks using the explicitly selected stream time base. The selected output filter's timestamps, frame order, geometry and RGB pixel format must agree with the requested source frame metadata. The converted RGB frame stream is split to PNG and SHA-256 raw-video framehash; the staged PNG sequence is independently decoded to the same RGB pixel format and verified pixel-for-pixel by matching SHA-256 hashes and exact byte counts. Each final published PNG file is also reread and SHA-256 verified. The manifest stores the PNG file hash, RGB pixel hash, exact rational source PTS and exact relative time, source index, filename and dimensions.

Both CFR and VFR inputs are supported when every examined frame has non-duplicated, increasing exact PTS. No frame timestamp is derived by rounding nominal FPS. PTS is the timestamp exposed by FFmpeg's demuxer/decoder, which may be its best-effort presentation timestamp; not a certification of raw packet timestamps or camera timecode. Missing requested frames, missing/duplicate/non-monotonic PTS, changing input geometry/pixel format, filter reinitialization or decode/readback errors safely fail without publishing a completed output.

## Safety and limits

- The source is read-only and checked for file-stat changes. Output requires a completely new directory, and never overwrites existing files. Stage is verified before publication. If interrupted during publication, the newly created destination may retain an `.frameextract-incomplete` marker: do not treat it as verified; choose a new destination after inspecting it. Staging temporarily requires disk space.
- PNG compression is lossless **after** decoded-frame conversion to selected RGB8 (default) or RGB16 (`--depth 16`). This is not the original compressed frame bytes, raw YUV samples, alpha channel, HDR transfer/ACES color managed grading, or a guaranteed reproduction of another editor's color pipeline. FFmpeg performs ordinary RGB conversion; no auto-rotation, effects, resizing or creative grades. Audio, subtitles, original timecode tags, and editing-project data are not extracted.
- Pixel SHA-256 applies to packed RGB byte output (RGB24 or big-endian RGB48), and PNG SHA-256 applies to the exact final file. No implication of bit-for-bit original video equivalence.
- Range cap: 100,000 selected frames per job; explicit list cap: 1,000; index cap: 2,147,483,647. Large extraction is CPU/storage intensive. Use stable idle local media; mounted cloud folders may cause their provider to download input bytes. No direct cloud APIs.
- CSV fields may contain file paths: import spreadsheet columns as plain text, not executable formulas. This release supplies a CLI and manifests only, not a GUI, installer or live NLE integration.

Exit code 0 is a verified completed output; 1 indicates validation/processing failure; 130 indicates interruption.

Optional install from local checkout when build-time setuptools is installed: `python -m pip install .`. Entry point then `frameextract extract ...`.

## Tests

```bash
python -m unittest discover -s tests -v
```

Synthetic FFmpeg CFR/VFR video tests; no protected music or private footage. Windows/Linux CI workflow included. Actual camera reels and hosted Windows execution are not certified by local testing.
