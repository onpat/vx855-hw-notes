# 5. 2D engine

The 2D engine registers (`0x000`–`0x05C`, pattern RAM `0x100`–`0x1FF`) are
described in OGPM Part I, "2D Engine Register Space". This chapter covers
programming the engine directly through MMIO and the behaviour confirmed on
hardware. Feeding the same register writes through the command regulator is
described in [Chapter 6](06-command-submission.md).

All results in this chapter were checked by reading the destination back
from VRAM and comparing every pixel with a software model, at 32, 16 and
8 bits per pixel unless stated otherwise.

## 5.1 Programming model

An operation is set up by writing the 2D registers and is started by
writing the command register `0x000` (GECMD), which must be written last.

### Busy status

While an operation runs, `0x400[1]` and `0x400[16]` read 1; both return to 0
when it completes. Wait for `0x400[1]` to be clear before writing the
registers of the next operation.

### Preparation

The setup used before the first operation:

- `SR3F[3:2] = 10b` (2D clock always on, [Chapter 1](01-device.md)).
- `0x004`–`0x05C` written with zero.
- The command regulator initialised as described in [Chapter 6](06-command-submission.md).

### Common registers

| Register | Value |
|---|---|
| `0x004` (GEMODE) | `[9:8]` destination depth: `0x000` 8, `0x100` 16, `0x300` 32 bits per pixel |
| `0x008` (pitch) | `(destination pitch / 8) << 16 \| (source pitch / 8)`; all pitches used were multiples of 16 bytes |
| `0x014` | destination base: VRAM address / 8 (addresses used were 16-byte aligned) |
| `0x01C` | source base: VRAM address / 8 |
| `0x010` | destination position `y << 16 \| x` (12-bit fields, OGPM Part I) |
| `0x018` | source position `y << 16 \| x` |
| `0x00C` | size `(height − 1) << 16 \| (width − 1)` |
| `0x048` | key control and byte mask, 0 unless stated |

### Command register bits used

| Bits | Meaning |
|---|---|
| `[31:24]` | ternary raster operation (ROP) |
| `0x00000001` | rectangle operation (BitBLT) |
| `0x00000005` | line |
| `0x00000040` | source from the host data window |
| `0x00000100` | mono (1 bit per pixel) source |
| `0x00000200` | mono pattern |
| `0x00000400` | mono source transparent |
| `0x00000800` | pattern from the pattern registers |
| `0x00001000` | clipping enable |
| `0x00002000` | fixed-colour pattern (solid fill) |
| `0x00004000` | Y decreasing |
| `0x00008000` | X decreasing |
| `0x00010000` | mono pattern transparent |
| `0x000A0000` | mono host data rows start on 32-bit boundaries (5.6) |
| `0x00100000` | line: do not draw the last pixel |
| `0x00200000` | line: Y major |

## 5.2 Raster operations

`GECMD[31:24]` is a ternary ROP over P (the pattern or fill colour), S (the
source) and D (the destination), with the usual encoding (`0xCC` = S,
`0xF0` = P, `0xAA` = D, `0x5A` = P xor D, `0x66` = S xor D). Twelve ROPs for
copies and twelve for fills matched the model exactly.

A ROP does not use S when `((rop >> 2) & 0x33) == (rop & 0x33)`, and does not
use P when `(rop >> 4) == (rop & 0x0F)`. Several features only work when the
ROP uses the corresponding input (5.4 to 5.6).

## 5.3 Fill and copy

**Solid fill.** `GECMD = rop << 24 | 0x2001`, colour in `0x058`. Use a ROP
that does not use S.

**Copy.** `GECMD = rop << 24 | 0x0001`. For copies within one surface where
the rectangles overlap, copy backwards in the direction of the overlap: if the
destination is below the source, set `0x4000` and give the bottom row as the
Y position of both rectangles; if it is to the right, set `0x8000` and give
the rightmost column as the X position. Copies in all overlap directions
matched a `memmove` model.

**Byte mask.** In a 32 bits per pixel solid fill, `0x048[31:28]` masks bytes:
when bit *n* is set, byte *n* of each pixel is not written. The mask works
only with ROP `0xF0`; with other ROPs (for example `0x5A`) and with copies it
is ignored.

## 5.4 Colour keys

| `0x048` bit | Key register | Pixels written |
|---|---|---|
| `[14]` source key | `0x050` | only where the source colour differs from the key |
| `[15]` destination key | `0x04C` | only where the destination colour equals the key |

- Keys compare the colour bits only. At 32 bits per pixel the top byte is not
  compared, and keyed copies leave the destination's top byte unchanged.
- Keys work only when the ROP uses S. With a ROP that does not use S (for
  example `0x00`), the key is ignored and every pixel is written, top byte
  included.

## 5.5 Mono pattern fill

`GECMD = rop << 24 | 0x0A01` (`| 0x10000` for transparent). Registers:
`0x020 = 0`, pattern in `0x024` (rows 0–3) and `0x028` (rows 4–7), foreground
colour `0x058`, background colour `0x05C`.

- Row *r* of the pattern is byte *r* `mod 4` (least significant byte first) of
  `0x024` for rows 0–3 and of `0x028` for rows 4–7. In each byte the most
  significant bit is the leftmost pixel.
- **Phase.** Horizontally the pattern follows the surface: pixel column *x*
  uses bit `x mod 8`. Vertically the first row of the rectangle uses pattern
  row 0. To align the pattern with the surface origin, rotate the rows by
  `y mod 8`, where *y* is the top of the rectangle.
- **Transparency** (`0x10000`) leaves the destination unchanged where the
  pattern bit is 0, only if the ROP uses P. With a ROP that does not use P
  (`0x55`, `0x00`, `0xFF`, ...) it is ignored and every pixel is written.
- **Transparency fails when the background colour equals the foreground
  colour**: the 0 bits are then painted in the foreground colour too (seen at
  8, 16 and 32 bits per pixel). When drawing transparently, set the
  background colour register to a value different from the foreground, for
  example its bitwise inverse.

## 5.6 Mono expansion from host data

Draws a 1 bit per pixel bitmap supplied by the CPU (for example text):
`GECMD = rop << 24 | 0x000A0141` (`| 0x400` for transparent), foreground in
`0x04C`, background in `0x050`, `0x018 = 0`.

- **Data.** The bitmap is written as 32-bit words to the host data window
  (BAR 1 + `0x200000`), one write per word, after GECMD. Each row starts on a
  word boundary. Bytes are taken in address order (the least significant byte
  of a word first); in each byte the most significant bit is the leftmost
  pixel. A bit set to 1 selects the foreground colour.
- **Amount.** The engine takes exactly `ceil(width / 32) × height` words,
  for any width, with GECMD bits `0x000A0000` set or not. Supply exactly that
  many. With fewer words, the engine waited for the rest; in one test the
  following MMIO accesses then froze the whole machine.
- **The source is always host data.** Clearing `0x40` (source from host) did
  not make the engine read a bitmap from VRAM: it still waited for host data.
- **ROP.** Use a ROP that uses S (`0xCC`, `0x66`, `0x88`, ...). With a ROP
  that does not use S (for example `0xAA`) the pixels were wrong.
- **Transparency** (`0x400`) follows the same rules as in 5.5: it needs a
  ROP that uses S, and the background colour must differ from the foreground.
- To skip pixels on the left of the bitmap, use clipping (5.8).

## 5.7 Lines

`GECMD = rop << 24 | 0x5` with the direction bits below. Registers:

| Register | Value |
|---|---|
| `0x010` | start point `y << 16 \| x` |
| `0x00C` | `dmax` |
| `0x018` | `(2·dmin & 0x3FFF) << 16 \| (2·(dmin − dmax) & 0x3FFF)` |
| `0x02C` | `(2·dmin − dmax − bias) & 0x3FFF`, bias = 0 if X decreases (`0x8000` set), else 1 |
| `0x04C` | line colour |
| `0x024`, `0x028` | `0xFFFFFFFF` (see below) |

with `dx`, `dy` the end point minus the start point, `dmax = max(|dx|, |dy|)`,
`dmin = min(|dx|, |dy|)`. Set `0x8000` when `dx < 0`, `0x4000` when `dy < 0`,
`0x200000` when `|dy| > |dx|`, and `0x100000` to leave out the last pixel.
Forty lines (horizontal, vertical, 45°, single points and random) matched a
Bresenham model with and without the last pixel, and with clipping.

- The mono pattern registers are applied to lines: set them to all ones for a
  solid line. Only bit 0 of the pattern had an effect: it turned the whole
  line on or off, in every direction and whatever was written to
  `0x02C[31:16]`. Dashed lines could not be produced.
- **Lines with ROP `0x5A` (XOR) do not stop at the end point**: the engine
  kept drawing across the screen and stayed busy. Only ROP `0xF0` lines were
  confirmed to work.

## 5.8 Clipping

`GECMD[12]` enables clipping to the rectangle `0x040` (`top << 16 | left`) to
`0x044` (`bottom << 16 | right`). Both edges are inclusive. Confirmed with
fills, mono expansion and lines.

## 5.9 8 bits per pixel

At 8 bits per pixel every operation above works with the same rules, with
colours and keys in `[7:0]`. No alignment of x, width or pitch beyond the
16-byte pitch was needed: odd x positions, a width of 3 pixels and a pitch of
176 bytes all matched the model. The byte mask (5.3) is a 32 bits per pixel
feature.

## 5.10 Hangs

When the 2D engine stopped finishing an operation (`0x400[1]` stuck at 1),
no way to recover it was found; a reboot was needed. Causes seen: XOR lines
(5.7), a wrong amount of host data (5.6), and starting the engine through
MMIO while the command regulator was feeding it from a command stream.

## 5.11 Performance

Direct MMIO programming, one operation at a time (wait for idle, write the
registers, start), 1024 × 768 screen, DDR2-667 memory, 1 GHz CPU:

| Operation | 32 bpp ops/s | 32 bpp Mpixel/s | 16 bpp ops/s | 16 bpp Mpixel/s |
|---|---|---|---|---|
| Fill 1024 × 768 | 1,509 | 1,187 | 2,885 | 2,269 |
| Fill 64 × 64 | 177,134 | 726 | 250,758 | 1,027 |
| Fill 8 × 8 | 596,278 | 38 | 596,566 | 38 |
| Copy 1024 × 384 | 1,459 | 574 | 2,904 | 1,142 |
| Copy 64 × 64 | 91,178 | 374 | 133,857 | 548 |
| XOR fill 1024 × 768 | 687 | 540 | 1,370 | 1,077 |
| Pattern 1024 × 768 | 1,511 | 1,188 | 2,947 | 2,318 |
| Mono 1024 × 768 | 567 | 446 | 568 | 446 |
| Mono 32 × 16 | 337,362 | 173 | 337,352 | 173 |
| Line, 1024 pixels | 79,106 | 81 | 78,276 | 80 |
| Line, 16 pixels | 486,169 | 8.3 | 506,228 | 8.6 |

- Large fills write about 4.7 GB/s whatever the depth, close to the memory
  bandwidth. Copies and ROPs that read the destination run at about half that.
- Mono expansion is limited by the CPU writing host data (about 56 MB/s of
  bitmap data).
- Small operations are limited to about 1.7 µs each by the register writes
  and the status read.
- For comparison, the CPU wrote VRAM at 232 MB/s (write-combined) and copied
  VRAM to VRAM at 31 MB/s.

## 5.12 Not covered

- Pattern fills from VRAM and colour patterns (pattern RAM `0x100`–`0x1FF`).
- Colour format conversion (`0x030`) and rotation (`0x004[1:0]`).
- Line styles (dashed lines did not work, 5.7) and lines with ROPs other than
  `0xF0`.
- Clock gating of the 2D engine by its idle status.
