# 9. 3D pipeline

The VX855 3D engine has no vertex processing: software transforms vertices
to screen space and sends them inline. The engine sets up and rasterises
primitives, runs a pixel shader ([Chapter 10](10-pixel-shader.md)) and
applies the fragment operations. Its registers are described in OGPM Part
II, chapter "3D Registers", as parameter types (HParaType) `01h`
(attributes), `02h` (texture stages), `04h` (vertex and primitive setup) and
`FEh` (general texture attributes). This chapter describes the state that was
needed to draw correctly and the behaviour found on hardware.

All results were obtained after the engine initialisation of
[Chapter 2](02-initialization.md), with state sent either through `0x43C`/`0x440` or in H2/H3 blocks
([Chapter 6](06-command-submission.md)), and checked by reading the render
target back and comparing every pixel with a software model.

## 9.1 Render target

HParaType `01h`:

| Sub | Value | Notes |
|---|---|---|
| `50h` | VRAM address `>> 8` | 256-byte aligned |
| `51h` | `0` | S.L., linear |
| `52h` | `format << 16 \| pitch / 32` | pitch a multiple of 32 bytes |
| `53h` | `0x010C0F` | raster operation copy, all four channels written (fields in 9.7) |

### Formats

The format code has the class in bits `[7:3]` and the component order in
bits `[2:0]` (OGPM Part II, "Texture Control 5"). Codes confirmed as render
targets:

| Code | Memory layout |
|---|---|
| `0x99` | 32 bits, bytes B, G, R, A in address order |
| `0xB9` | 32 bits, bytes R, G, B, A in address order |
| `0x88`–`0x8B`, `0x8D` | 16 bits, ARGB class: orders 555, 565, 1555, 4444, 565 |
| `0xA8`–`0xAB`, `0xAD` | 16 bits, ABGR class, same orders |
| `0xC8`–`0xCB`, `0xCD` | 16 bits, RGBA class, same orders |
| `0xE0`–`0xE3`, `0xE5` | 16 bits, BGRA class, same orders |

- All 20 16-bit codes could be written. A colour value *v* in [0, 1] is
  stored in an *n*-bit field as `floor(v × 2ⁿ)`, limited to `2ⁿ − 1` (0.75
  stored in 5 bits is 24). There is no dithering.
- `0x89` and `0xC9` behaved the same.
- The 32-bit codes `0x98` and `0xB8` (no alpha) were not used as render
  targets.

## 9.2 Windows, scissor and guard band

HParaType `01h`:

| Sub | Use | Value used for a *w* × *h* target |
|---|---|---|
| `80h` / `81h` | colour window top/bottom, left/right (OGPM) | `0 << 12 \| h`, `0 << 12 \| w` |
| `82h` / `83h` | scissor top/bottom, left/right | `top << 12 \| bottom`, `left << 12 \| right`; the bottom and right values are exclusive |
| `1Eh`, `1Fh`, `20h` | Z clip far/near | `0`, `0`, `0x007FFF` (no Z clipping in practice) |
| `88h` / `89h` | guard band left / right (13-bit two's complement, OGPM) | `0x1ED0` (−304), `0x800` (2048) |

Guard band behaviour (64 × 64 target, scissor to the target):

- With left = right = 0, a triangle inside the target was drawn with the
  wrong shape (stretched to x = 0).
- With −16 … 80 and with −304 … 2048, triangles inside the target were drawn
  exactly, and triangles with a vertex far outside the target or outside the
  guard band (x = 3000, x = −400) were drawn within 8 pixels of exact
  coverage of the visible part (most were exact).

## 9.3 Vertices and primitives

HParaType `04h` (OGPM Part II, "Flexible Vertex Format" and "Vertex Buffer &
Primitive Setting"):

| Sub | Value used | Notes |
|---|---|---|
| `00h` | vertex length in 32-bit words | |
| `01h`–`10h` | element codes, three per word (below) | |
| `25h` / `26h` | elements present in the vertex | |
| `28h` / `29h` | elements passed to the rasteriser | |
| `20h` | `0` | vertices sent inline in the command stream |
| `23h` | `0x404E82` | triangle list, Gouraud shading (fields in OGPM). Clearing bit 22 or the edge flags (`[11:9]`) did not change a filled triangle |
| `24h` | number of vertices | |
| `27h` | `0` | |

Vertices follow as raw words in HParaType `00h` (H3 block with parameter type
`0x00000000`, or writes to `0x440` after `0x43C = 0`). The engine draws a
triangle each time three vertices have arrived; no further command is
needed.

### Vertex layout

The layout used, in this order:

| Element | Words | Element codes | `25h` bits |
|---|---|---|---|
| position X, Y, Z, W | 4 floats | 0, 1, 2, 3 | `0xF00000` |
| diffuse colour | 1 word, bytes B, G, R, A | 5 | `0x040000` |
| specular colour | 1 word, B, G, R, A | 6 | `0x020000` |
| texture coordinates *i* | 4 floats (S, T, R, Q) | `8 + 4i + c` for component *c* | `0xF000 >> 4i` |

Example: position only is `00h = 4`, `01h = 0x020100` (X, Y, Z), `02h = 3`
(W), `03h`–`10h = 0`, `25h = 0xF00000`, `26h = 0`, `28h = 0xF00000`,
`29h = 0`. `28h`/`29h` hold only the elements the pixel shader reads.

## 9.4 Screen coordinates

Position X and Y are screen coordinates in pixels. The engine still applies
the clip-to-screen transform of HParaType `04h`, sub-addresses `40h`–`48h`
(scale and offset per axis, 32-bit floats split over three sub-addresses), and
then the clamp of `50h`–`52h`. Both must be set:

| Sub | Value | Meaning |
|---|---|---|
| `40h`, `41h`, `42h` | `0x800000`, `0x3FFFF8`, `0x00493F` | X scale 1.0, X offset `0x493FFFF8` = 786431.5 |
| `43h`, `44h`, `45h` | same | Y |
| `46h`, `47h`, `48h` | `0x800000`, `0`, `0x00003F` | Z scale 1.0, offset 0 |
| `50h`, `51h`, `52h` | `0`, `0`, `0x147FFF` | clamp to ±`0x7F000000` (about ±1.7 × 10³⁸), i.e. no clamping |

- **The offset of 786432 − 0.5 is required.** With X and Y offsets of 0,
  nothing was drawn. (Around 786432 = 1.5 × 2¹⁹ a 32-bit float has a
  resolution of 1/16, the same as the snapping below.)
- **The clamp is applied after the offset.** With `50h`–`52h` all zero,
  every vertex collapsed to one point and nothing was drawn; a clamp of
  ±2048 without the bias did not work either.
- With the offset 786431.5, pixel (x, y) is sampled at (x + 0.5, y + 0.5).
  With 786432.0 the samples move to (x, y).
- Vertex positions are snapped to **1/16 pixel**: moving all vertices by
  1/16 changed the result, moving them by 1/32 did not.
- **Fill rule:** a sample on a left or top edge is drawn, a sample on a
  right or bottom edge is not (a 48-pixel right triangle at (8, 8) covers
  exactly the 1128 samples strictly inside; moved by half a pixel it
  covers 1176, including the samples on its left and top edges).
- Triangles are drawn in either winding unless culling is enabled (sub-address
  `23h`).

## 9.5 Enables

HParaType `01h`, sub-address `00h` ("Enable Setting 1") and `01h` ("Enable
Setting 2"). Base values used: `00h = 0`, `01h = 0x0E1540`.

| Bit | Effect found |
|---|---|
| `01h[6]` | colour write. Without it nothing was written |
| `01h[10]` | pixel shader. Without it the pixels were written with 0 |
| `01h[8]`, `[12]`, `[19:17]` | set in all tests with textures; clearing them did not change an untextured triangle |
| `01h[2]`, `[3]`, `[4]` | depth write, depth test, stencil test (9.6) |
| `00h[4]` | blending for the render target (9.7) |
| `00h[16]` | alpha test (9.7) |

## 9.6 Depth and stencil

HParaType `01h`:

| Sub | Use |
|---|---|
| `10h` | depth/stencil buffer VRAM address `>> 8` |
| `11h` | pitch / 32 in `[22:13]`; `0x1800` enables and clears the depth read cache |
| `12h` | format in `[18:16]`: `0` 16-bit depth, `6` 24-bit depth in `[31:8]` with 8-bit stencil in `[7:0]`; `0x38` Z clamp setting used |
| `13h` | depth function in `[18:16]` |
| `23h` / `25h` | stencil reference `[23:16]`, compare mask `[15:8]`, write mask `[7:0]`, for clockwise / counter-clockwise faces |
| `24h` / `26h` | stencil function `[18:16]`, fail operation `[8:6]`, depth-fail operation `[5:3]`, pass operation `[2:0]` |

- Both formats are stored linearly, row by row, with the given pitch
  (checked with pitches of 128, 256 and 320 bytes).
- Comparison function codes (depth, stencil and alpha test): 0 never, 1 less,
  2 equal, 3 less or equal, 4 greater, 5 not equal, 6 greater or equal,
  7 always. All eight were checked for the depth test against values below,
  equal to and above the stored depth.
- Stencil operation codes: 0 keep, 1 zero, 2 replace, 3 increment with
  saturation, 4 decrement with saturation, 5 invert, 6 increment with wrap,
  7 decrement with wrap. All eight were checked in each of the three fields
  (fail, depth fail, pass), from stored values 0x00, 0x80 and 0xFF.
- Two-sided stencil: the counter-clockwise state applies to triangles that
  are counter-clockwise in window coordinates (y down).
- Depth tests (16 and 24 bits, several functions, with and without depth
  writes), stencil operations and two-sided stencil all matched the model.

## 9.7 Fragment operations

HParaType `01h`:

| Sub | Use |
|---|---|
| `33h` | alpha test: function `[14:12]` (codes of 9.6), reference `[10:0]` (8-bit reference *r* as `r << 2 \| r >> 6`) |
| `34h` / `36h` | colour / alpha equation, part a: `[16] = 1`, operand `[15:10]`, factor `[9:4]` |
| `35h` / `37h` | colour / alpha equation, part b: operator `[15:14]`, operand `[13:8]`, factor `[7:2]` |
| `38h`–`3Dh` | constant colours for factors and operands (11 bits each, 1.0 = `0x400`) |
| `3Eh` / `3Fh` | constant alphas |
| `53h` | `0x010000` (dither mode), raster operation `[11:8]`, channel write mask `[3:0]` (B = 0, G = 1, R = 2, A = 3) |

The blend computes `out = (factor_a × operand_a) op (factor_b × operand_b)`.
Encodings that matched the model:

| Field | Codes |
|---|---|
| Operator | 0 add, 1 subtract (a − b), 2 maximum, 3 minimum |
| Colour operand / factor | 0 source colour, 1 destination colour, 2 source alpha, 3 destination alpha, 5 constant, 8 `min(As, 1 − Ad)`; bit 4 selects `1 − x` |
| Alpha operand / factor | 1 source alpha, 2 destination alpha, 9 constant; bit 4 selects `1 − x` |

- Zero and one are expressed as constant 0 and `1 −` constant 0.
- Reverse subtraction is done by swapping operands and factors; minimum and
  maximum use factors of one.
- Thirteen blend modes (alpha, premultiplied alpha, additive with
  saturation, modulate, subtract, reverse subtract, minimum, maximum,
  constant colour, `SRC_ALPHA_SATURATE`, separate colour and alpha
  equations) matched the model within 1 of 255.
- The raster operation in `53h[11:8]` is a truth table over each bit of the
  source *s* and the destination *d*: code bit 3 is the result for
  (s, d) = (1, 1), bit 2 for (1, 0), bit 1 for (0, 1), bit 0 for (0, 0).
  So 0 is clear, 1 `~(s | d)`, 2 `~s & d`, 3 `~s`, 4 `s & ~d`, 5 `~d`,
  6 `s ^ d`, 7 `~(s & d)`, 8 `s & d`, 9 `~(s ^ d)`, 10 `d`, 11 `~s | d`,
  12 `s` (copy), 13 `s | ~d`, 14 `s | d`, 15 set. All sixteen were checked on
  all 32 bits of an RGBA pixel.
- The colour read cache (sub-address `02h`) did not change the blending
  speed and was left off.

## 9.8 Textures

Texture *n* is described by two groups of HParaType `02h` registers (OGPM
Part II): the texture stage (sub-type *n*, "Attribute of Texture Stage n")
and the sample stage (sub-type `20h` + *n*, "Attribute of Texture Sample
Stage n"). The texture instruction of the pixel shader names both
([Chapter 10](10-pixel-shader.md)). Values used for a 2D texture with one
level in VRAM:

Texture stage (sub-type *n*):

| Sub | Value |
|---|---|
| `00h` | VRAM address `>> 8` (256-byte aligned) |
| `18h` | `0x001100` |
| `20h` | `height << 12 \| width` |
| `21h` | `1` |
| `22h` | `log2(height) << 4 \| log2(width)` (rounded down) |
| `30h` | `format << 16` |

Sample stage (sub-type `20h` + *n*):

| Sub | Value |
|---|---|
| `30h` | `0` for a single level |
| `31h` | filters (1 = linear): magnification S `[15:13]`, T `[9:7]`; minification S `[12:10]`, T `[6:4]` |
| `32h` | wrap modes, three bits each for S `[2:0]`, T `[5:3]`, R `[8:6]`: 2 repeat, 1 clamp, 0 border, 3 mirror |
| `35h`, `36h` | border colour |

- **There is no texture pitch register.** The engine reads rows
  `align(width × bytes per pixel, 32)` bytes apart. An NV12 video surface can
  be sampled in place when its width is a multiple of 32.
- Formats confirmed: the 32-bit codes `0x98`, `0x99`, `0xB8`, `0xB9`; all
  20 16-bit codes of 9.1 (every one of the 65,536 values read back exactly,
  expanded to 8 bits by repeating the top bits; codes without alpha return
  A = 1); `0x13` (8-bit luminance: R = G = B = L, A = 1) and `0x15` (16-bit
  luminance-alpha: L in the low byte).
- A texture written by the render target in one format and sampled with the
  same code returned all values unchanged.
- **Linear filtering weights are rounded to 1/32 of a texel.**
- Texture coordinate setup, HParaType `02h` sub-type `FEh` (OGPM Part II,
  "General Texture Attribute Control", "Attribute of Texture 0/1/2", "Texture
  A-H Control"):

  | Sub | Value used |
  |---|---|
  | `00h` | `number of textures << 4 \| 1`; bit 0 clears the texture cache, set every time state is sent |
  | `01h`, `02h`, `03h` | `0x2B2723`, `0x37332F`, `0x003F3B`: texture *i* takes 4 coordinates from vertex texture coordinates *i*, with perspective correction |
  | `08h`–`0Ah` | number of texture coordinate sets in the vertex, and 4 dimensions (`3`) for each |
  | `0Bh`, `0Ch`, `0Eh`, `04h`, `05h` | `0` |
  | `0Dh` | `0x810000` (no modulus applied) |
- After drawing into a texture (for example generating one mipmap level from
  another in the same resource), the result could be sampled once state,
  including the texture cache clear, had been sent again.

## 9.9 Performance

Full-screen 1920 × 1080 quads, average of 30 frames:

| Drawing | ms per frame | Mpixel/s |
|---|---|---|
| Constant colour | 7.9 | 262 |
| RGBA texture, linear | 8.2 | 252 |
| RGBA texture with premultiplied blending | 16.2 | 128 |
| Same, plus stencil and depth tests (24/8 format, no depth writes) | 22.7 | 92 |

Blending adds a read of the render target and nearly halves the speed.

## 9.10 Not covered

- Render target formats `0x98` and `0xB8`; multiple render targets.
- Texture types other than 2D, tiled textures, mipmap sampling with level
  offsets, anisotropic and 4 × 4 filtering.
- Point sprites, lines and wide points as drawn by the engine itself (all
  tests used triangles).
- Coarse Z, fast Z clear, Z clipping with finite planes, occlusion counting.
- The meaning of the HParaType `04h` sub-address `12h`, which had no
  observable effect.
