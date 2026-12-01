# VIA VX855 (Chrome9 HCM) Graphics: Hardware Notes

Hardware notes for the graphics core of the VIA VX855 / VX875 chipset
(Chrome9 HCM, PCI ID `1106:5122`), for people writing their own drivers.

This document **supplements** the public VIA documentation. Where the public
manuals describe a register correctly, this document refers to them instead of
repeating them. It records what those manuals leave out and where the hardware
behaves differently from what they say. Every statement here was confirmed on
real hardware (see [Chapter 0](00-introduction.md)).

## Version

Version 1.0 (December 2026). Each chapter lists what was not tested in its
"Not covered" section.

## Contents

| Chapter | Title |
|---|---|
| 0 | [Introduction](00-introduction.md) |
| 1 | [Device overview](01-device.md) |
| 2 | [Initialization](02-initialization.md) |
| 3 | [Display and cursors](03-display.md) |
| 4 | [Video overlay and composition](04-video-overlay.md) |
| 5 | [2D engine](05-2d-engine.md) |
| 6 | [Command submission](06-command-submission.md) |
| 7 | [Memory and GART](07-memory.md) |
| 8 | [Interrupts and DMA](08-interrupts-dma.md) |
| 9 | [3D pipeline](09-3d-pipeline.md) |
| 10 | [Pixel shader instruction set](10-pixel-shader.md) |
| 11 | [Video decoding](11-video-decoding.md) |
| 12 | [Errata](12-errata.md) |
| A | [Register index](A-register-index.md) |
| B | [Example software configuration](B-example-configuration.md) (informative) |

## License

This document is licensed under the
[Creative Commons Attribution 4.0 International License](LICENSE) (CC-BY-4.0).

VIA, Chrome9 and VX855 are trademarks of their respective owners. This
document is not affiliated with or endorsed by VIA Technologies, Inc.
