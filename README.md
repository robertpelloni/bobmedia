# bobmedia

**bobmedia — the media processing category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/ffmpeg | FFmpeg/FFmpeg | c4abeda7de0ad38469805635d200cafd914b82ac |
| libs/gstreamer | GStreamer/gstreamer | d305ea6365eeed4dba266a5000571f1080090b92 |
| libs/libvips | libvips/libvips | 9e5a1d3bd3ca0e834f900066b204c2597a0d70a0 |
| libs/imagemagick | ImageMagick/ImageMagick | 721a30228d2f07b4df752b8fcc6c242fc5ad9feb |
| libs/opencv | opencv/opencv | 7c255ac05dcf30a2ede420326bf67a0710614802 |

GStreamer is pinned from its GitHub mirror (GStreamer/gstreamer) of the canonical freedesktop GitLab home.
