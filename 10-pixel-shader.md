# 10. Pixel shader instruction set

The pixel shader runs a small program for every pixel of a primitive. OGPM
Part II does not describe its instruction set; everything in this chapter
was determined by running hand-assembled programs on the hardware and
comparing every pixel of a 64 × 64 render target with a software model (to
within 2/255 in an 8-bit RGBA target).

## 10.1 Overview

A program has two kinds of instructions, executed in alternating phases:

- **ALU instructions**, 128 bits (4 words): arithmetic on 4-component
  vectors of 32-bit floats.
- **Texture instructions**, 32 bits: texture sampling and pixel discard.

Programs and constants are loaded with H3 blocks
([Chapter 6](06-command-submission.md)):

| Parameter type | Contents |
|---|---|
| `0x21030000` | texture instructions, one word each |
| `0x20030000` | ALU instructions, four words each |
| `0x22030000 \| 4 × n` | constants from constant *n* on, four floats (x, y, z, w) per constant |

The shape of the program is set by HParaType `01h`, sub-addresses `90h`–`9Ah`
(10.6), and the pixel shader must be enabled (`01h[10]`, [9.5](09-3d-pipeline.md#95-enables)).

A program that writes a constant colour:

```
01h: 90040000 91000000 92000001 93000000 94000000 95000000
     96000000 97000000 98000000 99000000 9A000000
ALU: 01C00000 301C0000 00F08005 000D0820      output 0 = constant 0
```

## 10.2 Registers

### Sources

| Type | Register file | Numbers confirmed |
|---|---|---|
| 0 | temporaries | 0–15; 32–35 are four more registers ("scratch", written with destination type 3) |
| 1 | interpolated vertex colours | 0 = diffuse |
| 2 | constants | 0–15 and 32 on (constant 32 is loaded at offset `0x80`) |
| 3 | texture coordinate registers | 0 (interpolated, 10.8); 1 (written by an ALU instruction for a dependent read) |
| 5 | literal: the value is given by the swizzle (4 = 1.0, 5 = 0.0) | — |
| 7 | unused source | — |

- Temporaries keep values outside [0, 1].
- Constants 16–31 were not loaded by the test programs. Constants 16–22
  held non-zero values already at power-on, without any initialisation
  ([2.3](02-initialization.md#23-what-the-hardware-does-not-reset)), and
  24–31 held zero. A program should load every constant it uses.

### Destinations

| Type | Destination |
|---|---|
| 0 | temporary 0–15 |
| 1 | texture coordinate register (coordinates for a dependent texture read, 10.5) |
| 2 | output; number 0 is colour 0 |
| 3 | scratch register (temporary 32 + number) |

## 10.3 ALU instruction format

Bit positions within each of the four 32-bit words:

| Word | Bits | Field |
|---|---|---|
| 0 | `[3:0]` | source 2 modifier |
| 0 | `[15:13]`, `[12:10]`, `[9:7]`, `[6:4]` | source 2 swizzle for result x, y, z, w |
| 0 | `[21:16]` | source 2 register number |
| 0 | `[24:22]` | source 2 register type |
| 0 | `[25]` | source 2 release (10.7) |
| 0 | `[31:28]` | source 1 modifier |
| 1 | `[11:9]`, `[8:6]`, `[5:3]`, `[2:0]` | source 1 swizzle for x, y, z, w |
| 1 | `[17:12]` | source 1 register number |
| 1 | `[20:18]` | source 1 register type |
| 1 | `[21]` | source 1 release |
| 1 | `[27:24]` | source 0 modifier |
| 2 | `[7:5]`, `[4:2]` | source 0 swizzle for x, y |
| 1 / 2 | word 1 `[31]` = bit 0, word 2 `[1:0]` = bits 2:1 | source 0 swizzle for z |
| 1 | `[30:28]` | source 0 swizzle for w |
| 2 | `[13:8]` | source 0 register number |
| 2 | `[16:14]` | source 0 register type |
| 2 | `[17]` | source 0 release |
| 2 | `[23:20]` | write mask (bit 20 = x … bit 23 = w) |
| 3 | `[5:4]`, `[3:0]` | second destination type and number: set to output 0 (`0x20`) in every program |
| 3 | `[11:10]`, `[9:6]` | destination type and number |
| 3 | `[12]` | saturate the result to [0, 1] |
| 3 | `[20:16]` | operation (10.4) |
| 3 | `[29]` | destination release (10.7) |

All other bits were 0.

- **Swizzle** values: 0–3 select x, y, z, w of the source; 4 gives 1.0; 5
  gives 0.0.
- **Modifier**: bit 3 negates the source. Bits 2:0 had no visible effect.
- **Write mask**: unmasked channels of a temporary keep their old value.

## 10.4 ALU operations

With sources s0, s1, s2 (after swizzle and modifier):

| Code | Result |
|---|---|
| `00` | s0 × s1 + s2 |
| `01` | s0 × s1 |
| `02` | s0.x·s1.x + s0.y·s1.y + s0.z·s1.z, in every channel |
| `03` | four-component dot product, in every channel |
| `04` | 2^(s0.x), in every channel |
| `05` | log₂(s0.x), in every channel |
| `06` | 1 / s0.x, in every channel |
| `07` | 1 / √(s0.x), in every channel |
| `09` | per channel: s0 ≥ 0 ? s1 : s2 (tested with positive and negative s0) |
| `0A` | per channel: s0 > s1 ? s1 : s2 (equality not tested) |
| `0B` | per channel maximum of s0, s1 |
| `0C` | per channel minimum of s0, s1 |
| `0D` | s0 |
| `0E` | s0 − floor(s0) (also for negative s0) |
| `0F` | x = cos(π · s0.x), y = sin(π · s0.x); z and w not determined |
| `10` | same as `00` |

The single-input operations `04`–`07` and `0F` use the x channel of source 0;
the test programs gave source 0 a replicated swizzle (`.xxxx`). In an 8-bit
target, `04`–`07` and `0F` matched the exact functions over the tested ranges.

Codes `08` and `11` produced results that could not be characterised; other
codes were not tried.

## 10.5 Texture instruction format

| Bits | Field |
|---|---|
| `[3:0]` | sampler (sample stage, [9.8](09-3d-pipeline.md#98-textures)) |
| `[11:10]`, `[9:8]`, `[7:6]`, `[5:4]` | coordinate swizzle for x, y, z, w (0–3) |
| `[15:12]` | texture coordinate register holding the coordinates |
| `[19:16]` | temporary receiving the result |
| `[20]` | 1 = the instruction writes a result |
| `[23:21]` | operation: 0 sample, 2 discard, 3 sample with projection |
| `[27:24]` | texture stage |
| `[28]` | coordinate register release (10.7) |
| `[29]` | 1 in every program |

- **Sample (0)** returns the texel at (x, y) of the coordinates in all four
  channels of the result temporary.
- **Sample with projection (3)** divides x and y by w first.
- **Discard (2)**, with `[20] = 0`: the pixel is not written when a
  coordinate component is negative (tested with negative x and with
  negative y).
- **Dependent reads**: an ALU instruction with destination type 1 writes a
  texture coordinate register, and a later texture instruction reads it.
  Sampling with coordinates computed this way matched the model exactly.

Example (sample texture 0 at texture coordinate register 0 into temporary 0,
then write it to the output):

```
01h: 90000000 91000001 92010001 93000001 94000000 95000000
     96000000 97000000 98000000 99000000 9A000000
TEX: 301001B0
ALU: 01C00000 301C0000 00F20005 000D0820
```

## 10.6 Program configuration (`01h`, `90h`–`9Ah`)

| Sub | Bits | Meaning |
|---|---|---|
| `90h` | `[18]` | 1 = the program starts with an ALU phase, 0 = with a texture phase |
| `90h` | `[15:0]` | texture coordinate registers read by ALU instructions (bit *n* = register *n*) |
| `91h` | `[15:0]` | texture coordinate registers read by texture instructions |
| `92h` | `[21:16]` | number of texture instructions |
| `92h` | `[6:0]` | number of ALU instructions |
| `93h`, `94h` | `[23:0]` each | bit *i* (`93h` holds 0–23, `94h` 24–31) set: switch to the ALU phase after texture instruction *i* |
| `95h`–`9Ah` | `[23:0]` each | bit *i* (`95h` holds 0–23, `96h` 24–47, …) set: switch to the texture phase after ALU instruction *i* |

- Programs with phases TEX → ALU and ALU → TEX → ALU worked.
- A program of 96 ALU instructions worked.
- Every test program ended with an ALU instruction writing all four
  channels of output 0.

## 10.7 Release bits

Each source, the destination and the texture coordinate read of a texture
instruction have a release bit. Behaviour found:

| Case | Result |
|---|---|
| The last read of a texture coordinate register without its release bit | **the 3D engine hung** (`0x400` stayed `0x1701`) |
| A temporary read again after a read with the release bit set | **the 3D engine hung** (`0x400 = 0x701`) |
| The last read of a temporary without its release bit | correct result |
| Release bit on the last read of every temporary and texture coordinate register | correct result (all tests) |

Set the release bit on the last access of each temporary, scratch register
and texture coordinate register, and on no earlier access. A hang needs a
reboot.

## 10.8 Inputs

- Texture coordinate register 0 received texture coordinate set 0 as set up
  in [9.8](09-3d-pipeline.md#98-textures), interpolated at the pixel centre
  (x + 0.5, y + 0.5); the values matched linear interpolation of the vertex
  values. Rendering through Mesa with several coordinate sets (register *n*
  from set *n*) also matched its tests.
- The diffuse colour input receives the vertex diffuse colour (one word,
  bytes B, G, R, A) as (R, G, B, A) in [0, 1].

## 10.9 Not covered

- Reading the pixel position: source type 3, register 15, with `90h[19]`
  and `91h[23]` set (with and without the latter) hung the engine.
- Sample with bias (operation 1), the specular colour input, depth output.
- ALU operation codes `08`, `11` and codes above `11`.
- Modifier bits 2:0, the second destination field, and word 3 bits 26–28.
- More than 96 ALU instructions, the maximum number of texture instructions
  and the maximum number of dependent read levels.
