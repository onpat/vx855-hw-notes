# 11. Video decoding

The VX855 contains a video decoder that parses the bitstream itself (VLD)
and writes decoded pictures to VRAM in NV12. Its registers are at MMIO
`0xC00`–`0xDFF`. The public manuals do not describe it; everything in this
chapter was found and checked on hardware.

What was checked:

- **H.264**: progressive frame pictures, 4:2:0, 8 bits; CAVLC and CABAC;
  I, P and B slices; several slices per picture; up to 5 references;
  temporal and spatial direct prediction; explicit and implicit weighted
  prediction; 8 × 8 transform and custom scaling matrices; deblocking on,
  off and with offsets; 320 × 240 to 1920 × 1080, and 350 × 200 (cropped).
  Eighteen test streams decoded **bit-exactly**, every frame equal to a
  software decoder.
- **MPEG-2**: Main profile, 4:2:0; I, P and B pictures; progressive and
  interlaced frame pictures; intra VLC format, non-linear quantizer scale,
  alternate scan, 10-bit DC precision; up to 1280 × 720 (11.9).

How the fields were identified: each register field was changed alone in
the command stream of every test stream, and the decoded pictures were
compared with the unchanged decode. A field is described as "used for X"
when changing it changed the output exactly in the streams that use X.
"No effect" means that changing it did not change the output of any test
stream.

## 11.1 Feeding the decoder

The decoder is fed through the command regulator, with the same headers as
the other engines ([6.4](06-command-submission.md#64-command-stream-format)):

| Header | Words | Followed by |
|---|---|---|
| H5 | `0xFE050000`, *n*, `0x00F60000`, `0` | *n* pairs (register offset, value) |
| H4 | `0xFE040000 \| register`, *n*, `0x00F50000`, `0` | *n* data words, all written to that register |

- Each block starts on a 16-byte boundary. An H5 block with an odd number of
  pairs is padded with one extra pair `(0xCA4, 0)` that is not counted in
  *n*; an H4 block is padded with zero words. Writing `0xCA4 = 0` had no
  effect on decoding.
- The only H4 target needed is the bitstream port `0xDA0` (11.7). The
  terminator blocks described in 11.7 and 11.9 are not needed.
- Registers keep their values between pictures and between programs.
  A decoder must write every register a picture depends on.
- When the same command stream also contains 3D or 2D work, wait for those
  engines first (`0x326C = 0xC0000000` in an H5 block,
  [6.4](06-command-submission.md#waiting-inside-a-stream)).

### Status

While the decoder works, `0x400` bits 3 and 4 are set (11.10). A decoder that has stopped
leaves `0x400 = 0x18` and stops the command regulator; only a reboot
recovered it (11.11).

## 11.2 Surfaces and buffers

### Picture surfaces

Decoded pictures are NV12: the luma plane, then the interleaved CbCr plane
with the same pitch. The two planes have separate address registers, so the
chroma plane can be anywhere.

| Item | Requirement used |
|---|---|
| Pitch | multiple of 16 bytes, at most 4080 (`0xC6C`, 11.4) |
| Luma plane | pitch × (16 × height in macroblocks) bytes |
| Chroma plane | pitch × (8 × height in macroblocks) bytes |
| Alignment of each plane | 16 bytes |

### Address registers

An address register holds a VRAM offset in bits `[28:4]` (16-byte aligned).
Bits `[3:0]` hold a slot number in some registers (11.5). The address is an
offset into VRAM, the same address space as the 3D engine's surfaces
([Chapter 9](09-3d-pipeline.md)).

### Work buffers (H.264)

| Register | Buffer | Size used |
|---|---|---|
| `0xC54` | motion vectors of the picture being decoded | ⌈((W + 4) & ~3) × H × 2 / 256⌉ × 256 × 0x44 bytes, W and H in macroblocks |
| `0xC4C` | motion vectors of a reference picture (11.5) | the buffer that was in `0xC54` when that picture was decoded |
| `0xCD0` | auxiliary buffer | 0x780 × 2 × 12 bytes |
| `0xC5C` | row buffer | ⌈pitch × 2 / 256⌉ × 256 × 8 bytes |

The sizes are those the test driver guaranteed (its buffers were at least
this large).

Each surface that can become a reference needs its own motion-vector buffer.
These sizes worked for every stream up to 1920 × 1080; smaller sizes were
not tried.

## 11.3 H.264: commands for one picture

For each picture:

1. **Engine setup** (H5): `0xD90 = 0x800`, `0xC0C = 0x43`,
   `0xD98 = 0x400000`, `0xC0C = 0x43`, `0xC10`–`0xC3C = 0`.
   Removing or zeroing these writes did not change the output of any test
   stream, because the slice state (11.4) writes `0xC0C` and `0xD90` again.
   `0xC0C = 0x43` itself is required: with `0xC0C = 0` in every write, every
   picture was wrong (11.8).
2. For **each slice**:
   1. picture and slice state (H5, 11.4), with the reference table (11.5)
      and the scaling matrices;
   2. for P and B slices, an H5 block with the direct-prediction and
      weight tables (11.6), possibly empty;
   3. the slice data (11.7).

The slice header is parsed by the driver, not by the decoder: everything the
header (and the SPS and PPS) contains reaches the decoder through registers.
The decoder parses `slice_data()` only.

## 11.4 H.264: picture and slice state

| Register | Bits | Content |
|---|---|---|
| `0xC0C` | | `0x43`: H.264, bitstream (VLD) mode |
| `0xC00` | `[5:4]` | slice type: `1` I, `2` P, `3` B |
| | `[26:25]` | write `11b` |
| | `[29:28]` | picture structure: `3` frame |
| | others | no effect; write 0 |
| `0xC6C` | `[8:1]` | luma pitch / 16 |
| | others | no effect. Writing the same value to `[24:17]` (chroma pitch) is harmless |
| `0xCA0` | `[10:0]` | width in pixels − 1, in whole macroblocks (16 × MBs − 1). Bits `[3:0]` have no effect |
| | `[22:12]` | height − 1, in whole macroblocks (16 × MBs − 1) |
| `0xD18` | `[5:0]` | slice QP (SliceQPY = 26 + pic_init_qp_minus26 + slice_qp_delta) |
| `0xD90` | `[0]` | 1 (chroma_format_idc = 1, 4:2:0) |
| | `[9]` | direct_8x8_inference_flag |
| | `[23:17]` | first macroblock of the slice: row |
| | `[30:24]` | first macroblock of the slice: column |
| | `[31]` | **must be 0** (resets the engine, 11.8) |
| | others | no effect; the values written were bit 10 = 1, bits `[7:2]` from pic_order_cnt_type and log2_max_pic_order_cnt_lsb_minus4, bit 16 = entropy_coding_mode_flag |
| `0xD94` | `[4:0]` | second_chroma_qp_index_offset (5-bit two's complement) |
| | `[9:5]` | chroma_qp_index_offset |
| | `[10]` | transform_8x8_mode_flag |
| | `[11]` | constrained_intra_pred_flag |
| | `[14:13]` | weighted_bipred_idc (B slices; 0 in P slices) |
| | `[15]` | P slices: weighted_pred_flag; B slices: 1 if weighted_bipred_idc ≠ 0 |
| | `[16]` | entropy_coding_mode_flag (CABAC) |
| | `[12]` | no effect (deblocking_filter_control_present_flag was written here) |
| `0xD98` | `[0]` | direct_spatial_mv_pred_flag |
| | `[2:1]` | cabac_init_idc |
| | `[10:9]` | disable_deblocking_filter_idc |
| | `[14:11]` | slice_alpha_c0_offset_div2 (4-bit two's complement) |
| | `[18:15]` | slice_beta_offset_div2 |
| | `[24:19]` | num_ref_idx_l0_active_minus1 + 1 (P and B slices) |
| | `[30:25]` | num_ref_idx_l1_active_minus1 + 1 (B slices) |
| `0xDB0` | `[31:0]` | picture order count of the current picture (min of top and bottom); used by B slices |
| `0xD9C` | | no effect (the first macroblock number was written here) |
| `0xDF0` | | no effect (1 was written twice) |
| `0xCD4`, `0xCD8` | address | output luma and chroma planes |
| `0xC54` | address | motion-vector buffer of the output picture. Bits `[3:0]` and `29`: no effect |
| `0xCD0`, `0xC5C` | address | work buffers (11.2) |

Checks of single fields:

- `0xD98[10:9]`: changing bit 10 changed the output only of the stream with
  deblocking disabled and of the stream with four slices per picture, as
  expected for `disable_deblocking_filter_idc` (value 2 differs from 0 only at
  slice edges).
- `0xD98[14:11]` and `[18:15]`: changing them changed every stream except the
  one with deblocking disabled.
- `0xD98[24:19]`: in the tests, only three cases were distinguished: 1, 2,
  and 3 or more. With 3 or 5 active references, every value from 3 to 12 gave
  the same (correct) result and 1 or 2 did not; with one reference, 0 and 1
  were correct and 2 or more were not. This matches the coding of `ref_idx`
  (absent, one bit, or Exp-Golomb). Write the real count.
- `0xD94[14:13]`: changing it changed only streams with B slices and
  weighted_bipred_idc ≠ 0.

### Scaling matrices

Write the matrices for each slice:

| Write | Meaning |
|---|---|
| `0xD1C = i` | select matrix *i*: 0–5 the six 4 × 4 lists (Intra Y, Cb, Cr, Inter Y, Cb, Cr), 6–7 the two 8 × 8 lists (Intra Y, Inter Y) |
| `0xD20` × 4 (4 × 4) or × 16 (8 × 8) | the 16 or 64 entries, one byte each, four per word (first entry in bits `[7:0]`), in zig-zag (bitstream) order |

The stream with the JVT example matrices, which differ between raster and
zig-zag order, decoded bit-exactly. Flat matrices (all 16) were written like
any other. Changing `0xD1C[7:0]` changed the streams with custom or 8 × 8
matrices; bits `[31:8]` had no effect.

## 11.5 H.264: references

The decoder addresses references through 16 **slots**. For each slot that the
current slice uses, write three registers. Bits `[3:0]` of each value hold
the slot number:

| Register | Content |
|---|---|
| `0xC44` | luma plane address of the reference \| slot |
| `0xC48` | chroma plane address \| slot |
| `0xC4C` | motion-vector buffer of the reference \| slot |

- Changing the slot bits of `0xC44` or `0xC48` changed P and B pictures;
  of `0xC4C`, only B pictures (the motion vectors of a reference are read for
  direct prediction).
- Bit 29 of these registers had no effect on frame pictures.

The **reference lists** are written to `0xC50`, four entries per word:

| Bits | Content |
|---|---|
| `[3:0]`, `[7:4]`, `[11:8]`, `[15:12]` | slots of entries 4*k* to 4*k* + 3 |
| `[23:16]` | two bits per entry: `3` for a frame reference |
| `[27:24]` | one bit per entry: 1 = long-term reference |
| `[30:28]` | *k*, the word number (0–7) |
| `[31]` | 0 = list 0, 1 = list 1 |

Write ⌈num_ref_idx_active / 4⌉ words per list. In the tests, unused
entries of the last word were filled with the first entries of the list.

- Changing `[3:0]` changed every P and B stream; the other slot fields changed
  the streams with more references.
- `[17:16]` changed B pictures only (the list 1 entry 0 is the co-located
  picture of direct prediction); `[23:18]` had no effect on frame pictures.

## 11.6 H.264: direct prediction and weights

These go in a separate H5 block after the slice state, for P and B slices.

### Temporal direct (B slices)

Only needed when direct_spatial_mv_pred_flag = 0 or weighted_bipred_idc = 2:

- `0xDA4`, one word per entry *j* of the co-located picture's lists
  (list 0 then list 1) that refers to a frame:
  `[4:0]` = index in the current list 0 of the same reference picture,
  `[12:8]` = *j*, `[13]` = the list (0 or 1) of the co-located entry,
  `[14]` = 1. The test driver also wrote, in bit 16, whether the co-located
  picture's top field is closer to the current picture than its bottom field;
  it had no effect on frame pictures. Bits `[7:5]` and `[31:17]` had no
  effect.
- `0xDA8`, one word per entry *i* of list 0:
  `[7:0]` = tb, `[23:8]` = tx = (16384 + |td / 2|) / td, `[29]` = 1 if
  td = 0 (then tx and tb are 0), `[28:24]` = *i*. td and tb are the POC
  differences of H.264 8.4.1.2.3, clipped to −128…127. Bits `[31:30]` and
  bit 8 had no effect.

Changing these fields changed only the stream with temporal direct prediction.

### Weighted prediction

- Explicit weights (P slices with weighted_pred_flag, B slices with
  weighted_bipred_idc = 1), for each entry *j* of list 0 (list 1: the
  registers + 8):
  - `0xCB0` = luma weight `[8:0]`, Cb weight `[17:9]`, Cr weight `[26:18]`
    (9-bit two's complement), *j* in `[31:27]`;
  - `0xCAC` = luma offset `[7:0]`, Cb offset `[15:8]`, Cr offset `[23:16]`,
    luma_log2_weight_denom `[26:24]`, chroma_log2_weight_denom `[29:27]`.
- Implicit weights (B slices with weighted_bipred_idc = 2), for each entry *j*
  of list 0 then list 1: `0xCB0` (+ 8 for list 1) = *j* << 27, and
  `0xCAC` (+ 8) = the POC of the referenced picture (all 32 bits are used).

## 11.7 H.264: slice data

The slice data goes to the bitstream port `0xDA0` in an H4 block, starting at
the byte that contains the first bit of `slice_data()`:

1. H5: `0xDFC` = the valid bits of the **first** word:
   `[7:0]` = 32 − *b* (or fewer if the slice data is shorter than 4 bytes),
   `[10:8]` = 7 − *b*, where *b* is the bit offset of `slice_data()` within
   its first byte.
2. H4 to `0xDA0`: the slice data bytes, four per word, the first byte in
   bits `[7:0]`. Emulation prevention bytes are sent as they are.
3. H5: `0xDFC` = the valid bits of the **last** word: `[7:0]` = number of
   bytes used in the last word × 8, minus the trailing bits after the last
   coded bit for CAVLC (the `rbsp_stop_one_bit` and the zero bits after it).
   For CABAC nothing is subtracted.

- Trailing zero bytes of the NAL unit are removed first.
- Setting either `0xDFC` write to 0 broke every stream; leaving out the last
  data word too.
- The test driver also wrote `0xCA4 = 0xFFFF0000` before each slice and an
  H4 block of 100 × `0xBBBB0002` to `0xCA4` after it. These had no effect:
  decoding was unchanged with them removed, shortened to one word or filled
  with other values.

## 11.8 Codec mode and engine reset

`0xC0C` selects the codec: `0x43` for H.264 and `0x10000143` for MPEG-2 (both
in bitstream mode).

`0xD90 = 0x80000000` resets the decoder. It is required when switching
from H.264 to MPEG-2: with the H.264 setup value `0xD90 = 0x800` in the MPEG-2
picture setup instead, the first MPEG-2 picture decoded after any H.264
picture stopped the engine (`0x400 = 0x18`), while MPEG-2 after a reboot or
after MPEG-2 worked. With `0x80000000`, alternating H.264 and MPEG-2 eight
times decoded correctly. Setting bit 31 in the H.264 slice state broke every
picture.

## 11.9 MPEG-2

MPEG-2 uses the same engine, surfaces and command blocks. Unlike H.264, the
decoder parses the slices itself, from the slice start code on; the picture
header and its extensions are given in registers.

### Commands for one picture (a frame, or one field)

1. **Engine setup** (H5): `0xD90 = 0x80000000` (reset, required, 11.8),
   `0xC0C = 0x40`, `0xD98 = 0x400000`, 20 × `0xCA4 = 0`,
   `0xC0C = 0x10000143`, `0xC10 = 0xC14 = 0xC20 = 0xC24 = 0`.
   Apart from the reset, removing these writes changed nothing.
2. **Picture state** (H5): the registers below, then the quantizer matrices.
3. For each slice: H5 `0xD9C` = byte count, then the slice in an H4 block to
   `0xDA0` (see *Slices*).
4. Trailer: the test driver wrote `0xC9C = 0` before the slices and, after
   them, an H4 block of 20 zeros to `0xCA4` and twice `0xCA4 = 0xBBBB0002`.
   Removing any of these changed nothing.

### Picture state

| Register | Bits | Content |
|---|---|---|
| `0xC0C` | | `0x10000143`: MPEG-2, bitstream mode |
| `0xC00` | `[5:4]` | picture_coding_type: `1` I, `2` P, `3` B. A wrong value stopped the engine |
| | `[11]` | alternate_scan |
| | `[29:28]` | picture_structure: `1` top field, `2` bottom field, `3` frame (not changed in the tests) |
| | `[6]`, `[10:8]`, `[12]`, `[26:25]` | write 0: changing them changed the output |
| | others | no effect |
| `0xC6C`, `0xCA0` | | pitch and size as for H.264 (11.4). For a field picture, `0xCA0` holds the field size |
| `0xD90` | `[13:0]` | number of macroblocks in the picture (in a field picture: of the whole frame) |
| | `[14]` | frame_pred_frame_dct |
| | `[15]` | top_field_first (not changed in the tests) |
| | `[16]` | 1 (not changed in the tests) |
| | `[25:18]` | width in macroblocks |
| `0xD94` | `[0]` | concealment_motion_vectors |
| | `[1]` | q_scale_type |
| | `[3:2]` | intra_dc_precision |
| | `[23:4]` | (0x100000 / width in macroblocks + 1) & 0xFFFFF |
| | `[24]` | intra_vlc_format |
| | `[31:25]` | no effect |
| `0xD98` | `[3:0]`, `[7:4]`, `[11:8]`, `[15:12]` | f_code[0][0] − 1, f_code[0][1] − 1, f_code[1][0] − 1, f_code[1][1] − 1 (forward horizontal, forward vertical, backward horizontal, backward vertical) |
| | `[17]` | 1 if the picture uses backward prediction (B pictures) |
| | `[18]` | 1 if it uses forward prediction (P pictures, and B pictures) |
| | `[23:20]` | `0xA` for a frame picture or a first field; the test driver wrote `0x3` for a second field |
| | `[16]`, `[19]`, `[25:24]` | write 0: changing them changed P and B pictures |
| | `[31:27]` | no effect |
| `0xCD4`, `0xCD8` | address | output luma and chroma planes |
| `0xC44`, `0xC48` | address | the test driver wrote the output planes here too |
| `0xC4C`, `0xC50` | address | forward reference luma and chroma (0 if none) |
| `0xC54`, `0xC58` | address | backward reference luma and chroma (0 if none) |

- In MPEG-2 the reference registers have no slot bits, and `0xC50`, `0xC58`
  are addresses (in H.264, `0xC50` holds the lists).
- `0xD90[13:0]`: values smaller than the real count gave wrong pictures or
  stopped the engine; a value one or two larger changed nothing.
- The fields marked "stopped the engine" in 11.11 must be exact.

### Quantizer matrices

`0xD80 = 0` selects the intra matrix and `0xD80 = 1` the non-intra matrix;
each is followed by 16 writes to `0xD84` with the 64 entries, one byte each,
four per word (first in bits `[7:0]`), in **raster order** (row by row, not
in the zig-zag order of the bitstream). Only the two luma matrices are used
The test driver wrote only these two (4:2:0). A matrix stays in effect until
it is rewritten. Changing `0xD84` changed every stream, and the streams with
the default intra matrix, whose raster and zig-zag orders differ, decoded
correctly.

### Slices

- Each slice is sent with its start code (`00 00 01 xx`), padded with zero
  bytes to a whole word, then followed by **two zero words**.
- `0xD9C` = the byte count of what follows in the H4 block, including the
  two zero words: (⌈slice bytes / 4⌉ + 2) × 4.
- A wrong `0xD9C`, or leaving out one or both zero words, stopped the engine.

### Results

| Stream | Content | Y PSNR to a software decoder (mean, worst frame) | Two software IDCTs, for comparison |
|---|---|---|---|
| 352 × 288 | I only | 60.2 dB, 60.0 dB | 64.5 dB |
| 352 × 288 | I, P, B | 56.1 dB, 54.4 dB | 61.3 dB |
| 352 × 288 | intra VLC, non-linear scale, alternate scan | 56.1 dB, 54.4 dB | 60.8 dB |
| 352 × 288 | 10-bit DC precision | 56.2 dB, 54.5 dB | 61.2 dB |
| 720 × 576 | interlaced frame pictures | 56.6 dB, 55.0 dB | 61.6 dB |
| 1280 × 720 | I, P, B | 57.0 dB, 55.5 dB | 61.9 dB |

MPEG-2 does not define the IDCT exactly, so the output is not bit-exact with
any software decoder. The error stayed at this level through each GOP.

## 11.10 Status bits

While decoding (H.264 or MPEG-2), `0x400` bits 3 and 4 were set, always
together. They clear when the decoder is idle. A stopped decoder leaves them
set (`0x400 = 0x18`).

## 11.11 Hangs

- **MPEG-2.** Changing any of these by one bit stopped the decoder with
  `0x400 = 0x18`, and the command regulator stopped behind it:
  `0xC00` bit 4, `0xD90` bits 6, 14, 19 and 21–25, `0xD94` bits 0 and
  20–24, `0xD98[15:0]`, `0xD98` bits 21 and 26, `0xD9C` (one byte count
  changed by 4), and the zero words after a slice. A warm reboot recovered the engine each time
  (33 cases). A driver must check the picture parameters before submitting.
- **H.264.** No single-bit change in the registers of 11.4–11.6 stopped the
  decoder (428 changes on 10 streams); wrong values only gave wrong pictures.

## 11.12 Not covered

- H.264 field pictures, MBAFF, 4:2:2 and 4:4:4, more than 8 bits,
  arbitrary slice order, slice groups, SP/SI slices.
- MPEG-2 field pictures: none of the test streams used them (the encoder
  used produces frame pictures only). An earlier test with a field-picture
  stream decoded it with this method, with errors in second P fields when the
  stream had no B pictures (probably dual-prime prediction) and in one
  macroblock row of some second B fields.
- The MPEG-2 4:2:2 profile; MPEG-1; VC-1 and MPEG-4 Part 2.
- Minimum sizes of the work buffers.
- For MPEG-2, the test driver wrote `0xC44`–`0xC68` once when it started
  decoding (three times each, with the values 0, `0x40000000` and
  `0x80000000`, then `0xC44 = 0xC48 = 0xC0000000`). Whether this is needed
  was not isolated.
