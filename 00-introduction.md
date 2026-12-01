# 0. Introduction

## 0.1 Scope

This document covers the graphics core of the VIA VX855 and VX875 chipsets,
called Chrome9 HCM in the public VIA manuals: display, cursors, video overlay,
the 2D engine and, in later chapters, command submission, the 3D engine and the
video decoder.

It is a **supplement** to the public manuals listed in 0.2. It does not repeat
register descriptions that are correct there. It adds:

- behaviour the manuals do not describe (data formats, ordering rules,
  limits, interactions between units);
- places where the hardware does not behave as the manuals say;
- register values that are known to work together.

Driver interfaces (ioctls, Mesa, X server) are out of scope.
[Appendix B](B-example-configuration.md) describes, for information only, the
software configuration that ran on the test system.

## 0.2 Public references

The chapters refer to these documents by short name.

| Short name | Document |
|---|---|
| OGPM Part I | *VX855 and VX875 Chrome9 HCM Open Graphics Programming Manual*, Part I (Core 2D), Preliminary Revision 1.0, July 29, 2009 |
| OGPM Part II | *VX855 and VX875 Chrome9 HCM Open Graphics Programming Manual*, Part II (3D / Video), Preliminary Revision 1.0, July 29, 2009 |
| SPM | *VX855 / VX875 Series System Programming Manual*, Preliminary Revision 1.21, October 4, 2011 |
| VIA Chrome9 DRM source | `via_chrome9_drm.c`, kernel module source in the VIA Linux graphics driver package 5.75.32.87a (directory `VIA_Chrome9_2.6.33`), released by VIA under an MIT-style license |

## 0.3 How the information was obtained

Every statement in this document was confirmed on real hardware: by writing
registers and reading back the result (VRAM contents, register read-back,
status bits), and by observing the display output. Where this document gives
a value without explaining every field, the value is one that was used in a
working configuration; fields whose individual effect was not isolated are
marked as such.

Statements that could not be confirmed on hardware are left out. Unknown or
untested areas are listed at the end of each chapter.

### Test system

| Item | Value |
|---|---|
| Machine | Wyse C10LE thin client |
| Chipset | VX855, graphics `1106:5122`, host bridge `1106:0409` (rev 03) |
| CPU | VIA Eden, 1.0 GHz |
| Memory | 1 GiB DDR2-667, of which 128 MiB is reserved for graphics by the BIOS |
| Display | one monitor on the DVI output of IGA1, 1024 × 768 at 60 Hz |
| Software | Debian 12 (i386), Linux 6.1 |

Only IGA1 (the primary display path) was tested. Statements about IGA2 are
limited to what could be observed with nothing connected to it.

## 0.4 Conventions

- **MMIO offsets** are written as `0x2D0` and are relative to the start of
  PCI BAR 1 (the MMIO window, see [Chapter 1](01-device.md)). All MMIO
  registers are 32 bits wide.
- **VGA-style registers** are written `SRxx` (sequencer, index/data ports
  `0x3C4`/`0x3C5`) and `CRxx` (CRT controller, `0x3D4`/`0x3D5`), with the
  index in hexadecimal. They are also reachable through MMIO at `0x83C4`/`0x83C5`
  and `0x83D4`/`0x83D5`.
- **Bit fields** are written `[31:24]` (inclusive, bit 0 is the least
  significant). `0x220[30]` is bit 30 of the register at `0x220`.
- **Pixel coordinates** are written (x, y), with (0, 0) at the top left.
- "Fire" means writing the bit that tells a display unit to load its new
  register values (for example `0x298[31]` for Video Window 1).

### Terms

| Term | Meaning |
|---|---|
| IGA1, IGA2 | The two display controllers (primary and secondary display paths) |
| Primary | The graphics (framebuffer) layer scanned out by an IGA |
| HQV | The video processor that converts and scales a video source into an intermediate buffer |
| V1, V3 | Video Window 1 and Video Window 3, the video overlay windows composited over the primary |
| HI | Hardware Icon, the ARGB cursor of IGA1 |
| Graphics cursor | The 64 × 64, 2 bits per pixel cursor at `0x2D0`–`0x2E0` |
| VRAM | The part of system memory reserved for graphics (UMA), reachable through PCI BAR 0 |
