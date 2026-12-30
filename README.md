# bobmedia

**BDK category library — media processing.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Media processing pipelines — transcoding and manipulation frameworks. This is a combination-level shelf: its members compose the codec, image, and audio shelves rather than duplicating them.

## Reference submodules (5)

| Path | Source | Pin |
|---|---|---|
| libs/ffmpeg | https://github.com/FFmpeg/FFmpeg.git | c4abeda7de0ad38469805635d200cafd914b82ac |
| libs/gstreamer | https://github.com/GStreamer/gstreamer.git | d305ea6365eeed4dba266a5000571f1080090b92 |
| libs/imagemagick | https://github.com/ImageMagick/ImageMagick.git | 721a30228d2f07b4df752b8fcc6c242fc5ad9feb |
| libs/libvips | https://github.com/libvips/libvips.git | 9e5a1d3bd3ca0e834f900066b204c2597a0d70a0 |
| libs/opencv | https://github.com/opencv/opencv.git | 7c255ac05dcf30a2ede420326bf67a0710614802 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
