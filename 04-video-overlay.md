# 4. Video overlay and composition

The video overlay registers are described in OGPM Part II ("Video Display
Engine Registers" and "HQV Registers"). This chapter gives a configuration
confirmed to work on IGA1, the behaviour of colour keys and alpha blending,
and the places where the hardware differs from the manual.

## 4.1 Data path

```
source (VRAM, NV12 or YUYV)
  -> HQV: format conversion and down-scaling
  -> one of three HQV destination buffers (packed YUV 4:2:2, VRAM)
  -> Video Window 1 (V1): up-scaling, colour space conversion
  -> composition with the primary (colour key, alpha)
```

HQV processes one source picture each time software starts it ("software
flip"). V1 then shows the destination buffer HQV wrote last, switching at
vertical blank. Video Window 3 (V3, 4.8) reads RGB data directly, without
HQV.

## 4.2 HQV

### Registers used

| Register | Value used | Notes |
|---|---|---|
| `0x3D0` | control, see below | |
| `0x3D4` | VRAM address of the luma plane (NV12) or of the picture (YUYV) | |
| `0x3D8` | VRAM address of the chroma plane (NV12) | |
| `0x3F8` | source pitch in bytes, multiple of 16 | For NV12 the chroma plane uses the same pitch. Only the low field mattered: with an NV12 source, setting bits `[31:16]` to half the pitch or to zero, and bit 16 to 0 or 1, gave the same output |
| `0x370` | source start, `x << 16 \| y` | Crops the source |
| `0x378` | source end, inclusive, `x << 16 \| y` | |
| `0x380` | destination start, `0` | |
| `0x388` | destination end, inclusive: `(w − 1) << 16 \| (h − 1)` of the source rectangle | |
| `0x3CC` | same value as `0x388` | **Required**, see 4.2.3 |
| `0x3B0` | horizontal down-scaling, see 4.2.2 | `0` when not scaling down |
| `0x3B4` | vertical down-scaling, see 4.2.2 | `0` when not scaling down |
| `0x3B8` | `0x0643212C` | Background colour (OGPM Part II). Changing it changed the destination contents when scaling down |
| `0x3EC`, `0x3F0`, `0x3FC` | VRAM addresses of destination buffers 0, 1, 2 | |
| `0x3F4` | destination pitch in bytes (2 bytes per pixel × source width), multiple of 16 | |

The following registers did not change the HQV output in the tested
configuration (an NV12 1280 × 720 source scaled down in both directions);
they can be left at zero: `0x374`, `0x37C`, `0x384`, `0x38C` (sub-picture
start and end), `0x394`, `0x3E0`, `0x3E4`, `0x3E8`, and `0x1CC` (outside the
HQV range; it had no effect on the NV12 source either).

### 4.2.1 Control and flips (`0x3D0`)

| Bits | Value used |
|---|---|
| `[31:28]` | source format: `1100b` NV12, `1000b` YUYV (both confirmed) |
| `[27]` | HQV enable |
| `[26]` | 1: three destination buffers |
| `[0]` | set together with `[4]` when starting a flip |
| `[3]` | read: 1 when HQV is idle |
| `[4]` | software flip: write 1 to process the source once; reads 1 until the picture is done |
| `[5]` | kept 0 |
| `[15]` | read: after the first flip following set-up, wait for this bit to clear before enabling V1 |

Sequence to start the overlay:

1. Program the HQV and V1 registers (4.2, 4.3) with HQV disabled.
2. Wait for `0x3D0[3]` (idle).
3. Write `0x3D0` with the format, enable, triple buffer and `[0]`, then
   write it again with `[4]` added (first flip).
4. Wait for `0x3D0[15]` to clear.
5. Enable V1 (`0x230[0]`) and fire V1 (4.3.2).
6. Flip twice more so that all three destination buffers hold the picture.

For each new picture: wait for `0x3D0[4]` to clear, write the new source
addresses (`0x3D4`, `0x3D8`), then set `[4]` and `[0]` (keeping `[5]` clear).
V1 picks up the new buffer by itself.

To stop: wait until `0x298[31:30]` are clear, clear `0x3D0[27]` and
`0x230[0]`, fire V1, wait for `0x298[31]` to clear (the window is off from
the next frame) and for `0x3D0[3]`. Only then may the source and destination
buffers be reused.

### 4.2.2 Down-scaling

HQV scales down; V1 scales up (4.3.1). Values used, with source size
`sw × sh` and output size `dw × dh`:

| Register | Value |
|---|---|
| `0x3B0` (`dw < sw`) | `0x90000000 \| ((sw × 0x2000 / (2 × dw + 1)) & 0x7FFF)` |
| `0x3B4` (`dh < sh`) | `0x90000000 \| ((sh × 0x2000 / (2 × dh + 1)) & 0x1FFFF)` |

The destination region (`0x380`–`0x388`) keeps the source size; V1 fetches
only the scaled part (4.3). Down-scaling was confirmed from 1920 × 1080 to
1024 × 576 and from 320 × 240 to 200 × 150. Ratios below one half were not
tested.

### 4.2.3 HQV hang

If `0x3CC` is zero, a software flip never completes: `0x3D0[4]` stays set and
`0x3D0[3]` (idle) stays clear. Clearing `0x3D0[27]` makes HQV idle again;
after reprogramming and enabling it, flips complete normally.

## 4.3 Video Window 1

### Registers used

| Register | Value used | Notes |
|---|---|---|
| `0x230` | `0x02050081` (IGA1) | enable `[0]`, chroma sign conversion `[7]` (set with the coefficients of 4.4), request expire `[20:16] = 5`, flip triggered by HQV `[26:25] = 01b` |
| `0x254`, `0x238`, `0x248` | the addresses of HQV destination buffers 0, 1, 2 (`0x3EC`, `0x3F0`, `0x3FC`) | |
| `0x23C` | destination pitch (same as `0x3F4`) | |
| `0x240` | window start on screen, `x << 16 \| y` | |
| `0x244` | window end on screen, inclusive, `x << 16 \| y` | |
| `0x234` | `(((min(sw, dw) × 2 + 15) / 16) + 1) << 20` | fetch count |
| `0x26C` | `sh << 16 \| (sw − 1)` | |
| `0x24C` | zoom, see 4.3.1 | |
| `0x250` | interpolation, see 4.3.1 | |
| `0x258` | `0x1D00101F` | FIFO setting used; fields not isolated |

### 4.3.1 Up-scaling

| Register | Value |
|---|---|
| `0x24C` (`dw > sw`) | `0x80000000 \| ((sw × 0x800 / dw) & 0x7FF) << 16` |
| `0x24C` (`dh > sh`) | `0x8000 \| ((sh × 0x400 / dh − 1) & 0x3FF)` |
| `0x250` | `[1]` when zooming horizontally; `[0]` and `[2]` when zooming vertically (interpolation instead of pixel replication) |

Up-scaling was confirmed at 2 × (320 × 240 to 640 × 480) and from 720 × 480
to 1024 × 768. Larger factors were not tested.

### 4.3.2 Firing

`0x298[31]` loads the V1 registers. With `0x298[28]` set, the new values take
effect at the next vertical blank and the bit clears then. Wait for
`0x298[31:30]` to be clear before changing V1 or V3 registers.

Picture controls and alpha (4.4, 4.5) can be changed on a running window by
writing `0x284`, `0x288` and `0x210` and firing; HQV does not need to be set
up again.

## 4.4 Colour space conversion

V1 converts YCbCr to RGB as

```
R = A·Y + B1·Cb + C1·Cr + D
G = A·Y + B2·Cb + C2·Cr + D
B = A·Y + B3·Cb + C3·Cr + D
```

with the coefficients in `0x284` and `0x288` (field layout in OGPM Part II).
Encoding that matched the output:

- A: unsigned, value × 16, 5 bits.
- B1, C1, B3, C3: sign and magnitude, magnitude = value × 8, 6 bits.
- B2, C2: sign and magnitude, magnitude = value × 8, 5 bits.
- D: two's complement offset added to R, G and B.
- `0x284[31:30]` (fixed BT.601/BT.709 coefficients) were left at 0.

`0x284 = 0x13000DED`, `0x288 = 0x13171000` give BT.601 limited range. Other
values checked on screen:

| Effect | `0x284` | `0x288` |
|---|---|---|
| BT.601 limited range (default) | `0x13000DED` | `0x13171000` |
| Saturation 0, brightness +40 (grey picture) | `0x13000015` | `0x00000000` |
| Hue rotated by +120° (red objects turn green) | `0x130B26ED` | `0x1406282E` |

Graphics (the primary) is not affected.

## 4.5 Colour keys

| Register | Behaviour |
|---|---|
| `0x220` | Primary colour key. `[30]` enables keying. The key is compared with the primary pixel in the primary's format (`[23:0]` RGB888 at 32 bits per pixel, `[15:0]` RGB565 at 16 bits per pixel). Where the primary pixel equals the key, the video is shown; elsewhere the primary is shown |
| `0x264` | Second display colour key; same value written. Not tested with IGA2 |

- Keying follows `0x220[30]` whatever the colour key selection bits in
  `0x298` are set to.
- With keying disabled (`0x220[30] = 0`), the video window is shown above the
  primary everywhere inside the window. To disable keying, write 0 to the
  register: a stale key with `[30]` set keeps the window keyed.
- The registers keep their values when the program that set them exits. A
  later program that does not write them inherits the old key (and may see
  no video at all).

## 4.6 Alpha blending

`0x210` selects how V1 is blended with the primary. The blend is
`α × video + (1 − α) × graphics`: **α is the weight of the video**.

| `0x210[1:0]` | Source of α | Confirmed behaviour |
|---|---|---|
| `00b` | constant `0x210[15:8]` | `0xFF` shows only video, `0x80` half and half, `0x20` faint video. No enable bit is needed: writing `0x210` and firing V1 is enough. Default `0x001FFF00` |
| `01b` | alpha stream (4.7) | per pixel, from a separate 8-bit buffer |
| `10b` | the primary's own alpha | per pixel. With a 32 bits per pixel primary, the top 8 bits give graded α. With RGB565, only the top bit counts (`0xF800` and `0xFFFF` gave full video, `0x0000` full graphics). Only inside the V1 window |

Where the blend applies:

- With the colour key enabled, only key-coloured primary pixels are blended;
  other primary pixels stay opaque.
- With the colour key disabled, the whole V1 window is blended.
- The alpha window registers `0x208`/`0x20C` limit only the alpha stream
  (mode `01b`). In modes `00b` and `10b` the blend covered the whole V1
  window whatever `0x208`/`0x20C`, `0x290` and `0x2F8` contained.

`0x210` keeps its value; a program that changes it must restore
`0x001FFF00`, or later users of the overlay see translucent video.

## 4.7 Alpha stream

The alpha stream is a separate buffer with 1 byte per pixel; each byte is the
video weight α of one screen pixel inside the alpha window (`0x00` graphics
only, `0x80` half and half, `0xFF` video only).

| Register | Value | Notes |
|---|---|---|
| `0x210` | `[1:0] = 01b`, `[20:16]` request expire (4 and `0x1F` both worked) | `[15:8]` is ignored in this mode |
| `0x224` | VRAM address of the alpha buffer, 16-byte aligned, `[30:29] = 0` | |
| `0x21C` | buffer pitch in bytes (16-byte units in `[12:4]`) | |
| `0x208` | window start on screen, `x << 16 \| y` | screen coordinates |
| `0x20C` | window end on screen, inclusive | |
| `0x2B8[9:0]` | fetch count per line in **16-byte units** (window width / 16) | OGPM Part II gives the unit as lines. With half the value, the right half of the window showed garbage |
| `0x278[30:16]` | `0x0E0F` (threshold `0x0E`, depth − 1 `0x0F`) | **Required**, see below |
| `0x268[22:16]` | `0x0E` (pre-threshold) | |

Changes take effect when V1 is fired. Byte (0, 0) of the buffer is the top
left pixel of the window.

- **FIFO setting.** With the power-on value of `0x278` (threshold `0x13`,
  larger than the depth) the alpha was shifted 320 pixels to the right; with
  threshold `0x13` and depth `0x0F`, 256 pixels. `0x0E0F` / `0x0E` gave the
  correct position.
- **With the colour key disabled**, every primary pixel inside the alpha
  window is blended with its alpha; outside the window the video is shown
  (inside the V1 window) and outside V1 the primary is shown. This makes it
  possible to show translucent and opaque user interface elements over video
  without a colour key: fill the alpha buffer with `0xFF` and write lower
  values under the interface elements. There is one window, so all elements
  must lie inside one rectangle.
- **With the colour key enabled**, only key-coloured primary pixels inside
  the window are blended; other primary pixels stay opaque.
- The alpha stream cannot be used while the HI is enabled ([Chapter 3](03-display.md)).

### Cost

Measured with 1080p30 H.264 decoding into the overlay at 1024 × 768:

| Alpha window | Decode-limited display rate | Change |
|---|---|---|
| none | 30.4–30.5 fps | — |
| 304 × 150 | 30.2–30.3 fps | −1 % |
| 64 × 64 (colour key on) | 29.9 fps | −1.3 % |
| 1024 × 200 | 29.6–29.8 fps | −2 to −3 % |
| 1024 × 768 | 27.4–27.9 fps | −9 % |

The cost grows with the window area, but even a 64 × 64 window costs about
1 %. A wide strip costs more than a square of the same area. A full-screen
alpha stream (about 47 MB/s of reads) cost more than switching the primary
from 16 to 32 bits per pixel (about 94 MB/s more scan-out, −2 %). Changing the
FIFO depth, threshold or expire number did not change the cost.

## 4.8 Video Window 3

V3 shows an RGB picture from VRAM without HQV. Confirmed configuration:

| Register | Value |
|---|---|
| `0x2A0` | `0x00040005`: enable `[0]`, RGB32 `[4:2] = 001b` (RGB16: `011b`), request expire `[20:16] = 4` |
| `0x2A4` | VRAM address of the picture |
| `0x2AC` | pitch in bytes |
| `0x2B0` | window start on screen, `x << 16 \| y` |
| `0x2B4` | window end on screen, inclusive |
| `0x2B8[29:20]` | bytes per line / 16 + 1 |
| `0x27C` | width − 1 |
| `0x278[15:0]` | `0x181F` (FIFO) |
| `0x268[7:0]` | `0x18` |
| `0x298[30]` | fire |

- Any size and position tested (64 × 64 to 1024 × 768) worked, in RGB32 and
  RGB16.
- `0x298[20]` selects which window is on top where V1 and V3 overlap:
  1 = V3.
- **V3 cannot be blended over V1.** The "video" in the blend of 4.6 is the
  topmost video window at that pixel. With constant α = `0x80` and V3 on top,
  V3 was mixed with the primary; V1 below did not show through. No register
  for blending two video windows was found.
- **`0x280` is the colour key for V3**, not a second key for V1 (OGPM Part II
  calls it "Primary Display Second Color Key"). With V1 alone it has no
  effect. With it enabled (`[30]`), inside the V3 window the video is shown
  where the primary matches either `0x220` or `0x280`; which video appears is
  decided by `0x298[20]`. Showing V1 for one key and V3 for the other is not
  possible.
- Cost at 1080p30 decoding: RGB16 64 × 64 −0.8 %, 512 × 384 −1.8 %, RGB32
  512 × 384 −2.3 %, RGB16 1024 × 768 −3.7 %. For the same area, V3 costs less
  than the alpha stream although it reads twice as much data.
- With `0x280` disabled, V3 covers the primary everywhere inside its window.

## 4.9 Chroma key

`0x228` (lower bound) and `0x22C` (upper bound) hold a Y/U/V range in
`[23:16]`/`[15:8]`/`[7:0]`. With `0x228[30]` set and `0x22C[30] = 0` (V1),
the primary is shown where the **video** pixel lies inside the range (for
example Y `0xA0`–`0xFF`, U and V `0x70`–`0x90` let a bright sky through).
Together with the colour key, the video is shown only where the primary has
the key colour and the video pixel lies outside the range.

## 4.10 Not covered

- V1 and V3 on IGA2 (`0x230[31]`, `0x264`).
- The V1 gamma table (`0x230[29]`, `0x1200`–`0x1208`): it can be enabled, but
  the meaning of the table entries could not be established.
- Up-scaling above 2 × and down-scaling below 1/2.
- The individual fields of the V1 FIFO register (`0x258`) and of `0x234`
  beyond the value given.
- Interlaced sources and the HQV de-interlacing and sub-picture functions.
- The HQV registers listed as having no effect, in configurations other than
  the one tested.
