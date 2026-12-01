# 3. Display and cursors

The display controllers are described in OGPM Part I (sequencer, CRT
controller and secondary display registers). This chapter records values and
behaviour confirmed on IGA1. IGA2 was not tested with a display attached.

## 3.1 Primary surface

### Start address

The IGA1 scan-out start address, in bytes from the start of VRAM, is

```
start = (CR48[4:0] << 24 | CR34 << 16 | CR0C << 8 | CR0D) × 2
```

Drawing with the 2D engine at the address computed this way appeared at the
top left of the screen.

### When a new start address takes effect

`CR32[0]` (OGPM Part I, "Real-Time Flipping") selects when the display uses a
newly written start address:

| `CR32[0]` | Behaviour |
|---|---|
| 0 | Once per frame. An address that is written and then replaced within the same frame never appears on screen. |
| 1 | From the next scan line. An address written in the middle of the frame shows the old picture above that line and the new one below it (tearing). The test system's firmware left this setting. |

With `CR32[0] = 0`, the address is taken near the end of vertical blanking,
not at its start. At 1024 × 768, 60 Hz, an address written at scan line 790 (as
read from `0x208`, 3.3) was used for the following frame, but one written at
line 803 was not. Write all four address bytes well before that point, so the
display never takes a half-written address.

`CR11[5]` does not affect when the address takes effect: the
per-frame and per-line behaviour was the same with `CR11[5]` set and clear.

### Pitch

The IGA1 line pitch is the 11-bit field `CR35[7:5]:CR13` in units of 8 bytes.
With a 1024 × 768, 32 bits per pixel mode the field read 512 (4096 bytes).

### Fetch count

`SR1D[1:0]:SR1C` is the number of bytes the display reads per line, in units
of 16 bytes (OGPM Part I, "Horizontal Display Fetch Count"). It must match the
visible line: width × bytes per pixel / 16. With an 8 bits per pixel picture
and the fetch count still set for 32 bits per pixel (256 instead of 64), the
right quarter of the screen showed the wrong data.

### Pixel formats

`SR15[3:2]` selects the depth of the IGA1 primary:

| `SR15[3:2]` | Format | Confirmed |
|---|---|---|
| `00b` | 8 bits per pixel, indexed through the palette (below) | yes |
| `01b` | 16 bits per pixel; `SR15[4]` = 1 selects RGB565 | RGB565 |
| `10b` | 30 bits per pixel in 32-bit words: red `[29:20]`, green `[19:10]`, blue `[9:0]` | yes |
| `11b` | 32 bits per pixel, XRGB8888 | yes |

The same pixel data looked different in the two 32-bit formats: `0x00000300`
was a bright blue with `10b` and black with `11b`, `0x00300000` black with
`10b` and dark red with `11b`. There is no packed 24 bits per pixel format.

### Palette (8 bits per pixel)

The palette has 256 entries of red, green and blue. It was loaded through
the VGA DAC ports, which are also reachable through MMIO at `0x83C6`–`0x83C9`:

1. `SR1A[0] = 0` (DAC ports address the IGA1 palette), `SR1B[0] = 0` (palette
   on), `CR33[7] = 0` (gamma correction off).
2. Write `0xFF` to `0x3C6` (pixel mask) and the first index to `0x3C8`.
3. Write red, green and blue for each entry to `0x3C9`; the index advances by
   itself after each blue value.

Entries read back through `0x3C7` (read index) and `0x3C9`.

`SR15[7]` selects the width of an entry. With `SR15[7] = 1` all 8 bits are
used. With `SR15[7] = 0` the palette still stores and reads back 8 bits, but
the display uses only the low 6 bits: an entry of 63 is full intensity, and a
ramp of entries 0 to 255 repeated four times on screen.

## 3.2 IGA1 display FIFO

OGPM Part I describes the FIFO depth, thresholds and the display queue expire
number (`SR16`, `SR17`, `SR18`, `SR22`, and the extension bits in `SR57`). On
the VX855 bit 5 of the expire number is in `SR57[6]`, not in `SR22`.

The following values were read back at 1024 × 768, 32 bits per pixel, after
programming a FIFO depth of 400, thresholds of 320 and an expire number of
160. No display corruption was seen with them, including while the video
overlay showed 1080p video decoded by the hardware (the heaviest memory load
tested). Other values were not evaluated.

| Register | Value |
|---|---|
| `SR16` | `0xD0` |
| `SR17` | `0xC7` |
| `SR18` | `0x90` |
| `SR22` | `0x08` |
| `SR57` | `0x40` |

## 3.3 Scan line counter

Reading `0x208` returns the current IGA1 scan line in bits `[15:0]`, as OGPM
Part II states. In 1024 × 768 at 60 Hz the value counted up by about 48 lines
per millisecond and wrapped after 804, once per frame. The value written to
`0x208` (the alpha window start, [Chapter 4](04-video-overlay.md)) cannot be
read back.

`0x20C` (the alpha window end) reads back the value written to it.

## 3.4 Hardware Icon (HI)

The HI is the ARGB cursor of IGA1, controlled by `0x2E4`–`0x2FC` and
`0x120C` (OGPM Part II, "Hardware Icon").

### Working configuration

A 64 × 64, 32 bits per pixel cursor with per-pixel alpha was shown with:

| Register | Value | Notes |
|---|---|---|
| `0x2F0` | `0x36000005` | enable `[0]`, blending `[2]`, RGB32 `[25:24] = 10b`, 64 × 64 `[27:26] = 01b`, alpha from pixel bits `[31:24]` `[28]`, `HI + (1 − α) × graphics` `[29]` |
| `0x2F4` | VRAM address of the image | 64 × 64 × 4 bytes, rows of 256 bytes |
| `0x2F8` | position | `x << 16 \| y` |
| `0x2FC` | centre offset | `x << 16 \| y` |
| `0x2E8` | `0x0D000D0F` | FIFO setting used; fields not isolated |
| `0x2EC` | `0x00000000` | transparent colour used |
| `0x2E4`, `0x120C` | `0x00FFFFFF` | inverse colours used |

A cursor image with a black shadow of alpha 0x80 showed the shadow at half
intensity over the primary and over the video overlay.

### Enable state survives a driver reload

The HI stays enabled until `0x2F0[0]` is cleared. A cursor left enabled by an
earlier program was still shown after the display was set up again, and it
kept scanning its old VRAM address, so the cursor showed whatever was later
stored there. Clear `0x2F0[0]` when taking over the display.

### Interactions

- The HI is drawn above the primary and the video overlay.
- The HI and the alpha stream ([Chapter 4](04-video-overlay.md)) cannot be
  used at the same time on IGA1: with `0x2F0[0]` set, the alpha stream had
  no effect; clearing it made the alpha stream work again.
- The HI and the graphics cursor (3.5) can be shown at the same time.

## 3.5 Graphics cursor

The graphics cursor is a 64 × 64 cursor with 2 bits per pixel, controlled by
`0x2D0`–`0x2E0` (OGPM Part II, "Graphic Hardware Cursor"). There is one
graphics cursor; it is shown on IGA1 or IGA2.

### Registers

| Register | Use | Confirmed behaviour |
|---|---|---|
| `0x2D0` | mode | `[0]` enable. `[25:10]` VRAM address of the image (1 KiB aligned). `[1] = 0` selects 64 × 64 (32 × 32 not tested). `[31]` selects the display: 0 = IGA1, 1 = IGA2 (with `[31] = 1` the cursor disappeared from IGA1) |
| `0x2D4` | position | `x << 16 \| y` |
| `0x2D8` | origin (hot spot) | `x << 16 \| y`; see "Position" |
| `0x2DC` | background colour | RGB10, see "Colours" |
| `0x2E0` | foreground colour | RGB10, see "Colours" |

### Image format

The image is 1 KiB: 64 rows of 16 bytes. Each row holds 8 bytes of the XOR
plane followed by 8 bytes of the AND plane. In each plane the most
significant bit of a byte is the leftmost pixel. The pair (AND, XOR) of a
pixel selects:

| AND | XOR | Pixel |
|---|---|---|
| 0 | 0 | background colour |
| 0 | 1 | foreground colour |
| 1 | 0 | transparent |
| 1 | 1 | inverse of the picture below |

### Colours

`0x2DC` and `0x2E0` take **RGB10** (red `[29:20]`, green `[19:10]`, blue
`[9:0]`) whatever the depth of the primary. With both 16 and 32 bits per pixel
primaries, `0x3FF00000` was red, `0x000FFC00` green and `0x000003FF` blue.
OGPM Part II says the colour uses the format of the primary (for example
`[15:0]` in RGB565); values written that way appeared almost black.

### Position

The visible top left corner of the cursor is position (`0x2D4`) minus origin
(`0x2D8`). To show a cursor that sticks out of the left or top edge, set the
position to 0 and the origin to the number of hidden pixels: the cursor is
cut at the edge. A cursor that sticks out of the right or bottom edge is cut
there as well; it does not wrap.

### Stacking

The graphics cursor is drawn above everything else, including the HI. The
inverse pixels invert the final picture after the primary, the video overlay
and the HI have been combined: over video they show the inverse of the video,
over the HI they invert the HI.

## 3.6 Not covered

- IGA2 output, and the graphics cursor and HI on IGA2.
- The 32 × 32 graphics cursor size and the HI sizes other than 64 × 64.
- The individual fields of the HI FIFO register (`0x2E8`).
