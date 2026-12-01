# VIA VX855 (Chrome9 HCM) Graphics: Hardware Notes

Hardware notes for the graphics core of the VIA VX855 / VX875 chipset
(Chrome9 HCM, PCI ID `1106:5122`), for people writing their own drivers.

This document **supplements** the public VIA documentation. Where the public
manuals describe a register correctly, this document refers to them instead of
repeating them. It records what those manuals leave out and where the hardware
behaves differently from what they say. Every statement here was confirmed on
real hardware (see [Chapter 0](00-introduction.md)).

## Contents

| Chapter | Title | Status |
|---|---|---|
| 0 | [Introduction](00-introduction.md) | draft |
| 1 | [Device overview](01-device.md) | draft |
| 2 | [Initialization](02-initialization.md) | draft |
| 3 | [Display and cursors](03-display.md) | draft |
| 4 | [Video overlay and composition](04-video-overlay.md) | draft |
| 5 | [2D engine](05-2d-engine.md) | draft |
| 6 | [Command submission](06-command-submission.md) | draft |
| 7 | [Memory and GART](07-memory.md) | draft |
| 8 | [Interrupts and DMA](08-interrupts-dma.md) | draft |
| 9 | [3D pipeline](09-3d-pipeline.md) | draft |
| 10 | [Pixel shader instruction set](10-pixel-shader.md) | draft |
| 11 | [Video decoding](11-video-decoding.md) | draft |
| 12 | [Errata](12-errata.md) | draft (chapters 1–11) |
| A | [Register index](A-register-index.md) | draft |
| B | [Example software configuration](B-example-configuration.md) | draft (informative) |

## License

This document is licensed under the
[Creative Commons Attribution 4.0 International License](LICENSE) (CC-BY-4.0).

VIA, Chrome9 and VX855 are trademarks of their respective owners. This
document is not affiliated with or endorsed by VIA Technologies, Inc.
