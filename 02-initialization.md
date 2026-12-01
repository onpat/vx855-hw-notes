# 2. Initialization

This chapter describes what a driver must write before the 3D engine produces
correct results, and what it can rely on from the firmware. It assumes that
the video BIOS has run (POST) and that the command regulator (CR) has been set
up as in [6.2](06-command-submission.md#62-command-regulator-setup).

## 2.1 Summary

On the test system, **one write** was enough to initialize the 3D engine:

| Write | Meaning |
|---|---|
| `0x43C = 0x00FE0000` | select HParaType `FEh`, sub-address 0 |
| `0x440 = 0x00000004` | HParaType `FEh`, sub-address `00h`: bit 2 set, all other bits 0 |

Apart from this write and the state that each draw sets up itself
([Chapter 9](09-3d-pipeline.md), [Chapter 10](10-pixel-shader.md)), no 3D
state had to be written. Neither did the `SR3F` clock gates (2.4) or the CR
setting written through the 3D port that [6.2](06-command-submission.md#62-command-regulator-setup)
mentions (2.5).

The rest of this chapter gives the evidence, the effect of the bit, and what
the hardware does *not* reset for you.

## 2.2 HParaType FEh

OGPM Part II lists HParaType `FEh` among the parameter types sent before the
vertices ("Step 1: … ParaType 01h, 02h, 03h, 04h, 10h, 11h and FEh"), but
it does not describe it, and its HParaType table marks the code as reserved.
It is written like the other parameter types: `0x43C = 0x00FE0000`, then
`(sub-address << 24) | value` words to `0x440`. Only this MMIO path was
tested for HParaType `FEh`; sending it in an H2 block
([6.4](06-command-submission.md#64-command-stream-format)) was not tried.

VIA's own Linux kernel driver for Chrome9 (the VIA Chrome9 DRM source of
[0.2](00-introduction.md#02-public-references), released under an MIT-style
license) calls it "Configure and Misc Setting" and
writes several sub-addresses during its own 3D setup; see 2.7.

### Sub-address 00h, bit 2

| Bit 2 | Result |
|---|---|
| 0 (power-on value) | Depth tests on a **16-bit** depth buffer fail now and then: a block of 32 pixels keeps the colour that the depth test should have replaced |
| 1 | No failures |

- The failure was seen in a test that draws a near surface, then draws a far
  surface with the `LESS` function and checks that it is hidden, then draws
  it nearer and checks that it is shown. With bit 2 at 0, the test failed in
  3 to 8 of 8 to 12 runs. In the failing runs that were examined, one block of
  32 pixels near the bottom right of the 64 × 64 target was wrong. With bit 2 at 1, it
  passed in every run (more than 60 runs over five boots).
- 24-bit depth with 8-bit stencil, and all the other depth, stencil, blend,
  texture and pixel shader tests, passed with bit 2 at 0 too.
- The bit is state, not a one-time action. Writing 0 again brought the
  failures back. Writing 4 again removed them.
- Bit 12 alone (`0x1000`) did not help. The values `0x1004` and `0x000E1004`
  (used by the VIA driver, 2.7) behaved like `0x4`.
- The bit was 0 after power-on and **again 0 after a warm reboot**, even
  when it had been set before the reboot. A driver must set it on every start.

Verification: run a 16-bit depth `LESS` test ten times without this write,
then write `0x00000004` and run it ten more times. Expected: some failures in
the first set, none in the second.

### Other sub-addresses

Other sub-addresses of HParaType `FEh` were not mapped, except for one hazard:

- Writing sub-address `0Bh` hangs the engine. After `0Bh = 0`, the next 3D
  work stopped the CR (`0x400` stuck at `0x17B1` or `0x21B1`), and only a
  reboot recovered it. Writing `0Bh` alone (without writing sub-address
  `00h` first in the same block) hung the engine with non-zero values too
  (`0xDB`, `0x2FB`).
- A full block that starts with sub-address `00h` did not hang, for example
  the VIA driver's block (2.7).

The power-on values of the other sub-addresses worked for every test in this
document. A driver does not need to write them, and should not write them
one at a time.

## 2.3 What the hardware does not reset

- **3D state is not reset by a warm reboot.** A pixel shader constant that
  a program had loaded could still be read back after a reboot. The firmware
  does not clear 3D state, so a driver must not assume zero or power-on
  values. Every draw should set all the state it depends on. The examples in
  [Chapter 9](09-3d-pipeline.md) do this.
- HParaType `FEh` sub-address `00h` is an exception: it returned to its
  power-on value after a warm reboot (2.2).
- After power-on, pixel shader constants 16–22 already hold non-zero values
  and do not need any initialization write. A program should still load every
  constant it uses ([10](10-pixel-shader.md)).

## 2.4 Clock gates (`SR3F`)

After POST, the firmware had set `SR3F = 0xFF`: every engine's clock gated
by its idle status (`11b`, OGPM Part I, "Power Management Control 6"). All
the 3D tests passed with the 3D and CR fields left at `11b` (the 2D field was
`10b`, set by the 2D setup).
Forcing them on (`10b`), as in the configuration of
[1.4](01-device.md#14-engines-and-clocks), is not required. The other
`SR3F` settings were not tested.

## 2.5 CR setting through the 3D port

[6.2](06-command-submission.md#62-command-regulator-setup) mentions
`0x43C = 0x00100000`, `0x440 = 0x02000000` (HParaType `10h`, sub-address `02h`
through the 3D port) before the first 3D use. With the `SR3F` value from the
firmware, leaving this write out changed nothing. It may matter when the 3D
clock is gated off, but that configuration was not tested.

## 2.6 Order

1. POST (firmware).
2. Enable PCI bus mastering
   ([6.7](06-command-submission.md#67-fences)).
3. Set up the CR ([6.2](06-command-submission.md#62-command-regulator-setup)).
4. Write HParaType `FEh` sub-address `00h` with bit 2 set (2.1).

   Write it while the CR is not fetching a command buffer: stop the ring
   at a pause and wait for idle ([6.5](06-command-submission.md#a-ring-with-pause-and-kick)),
   or write it before the ring starts. While a driver's ring was running,
   writes to HParaType `FEh` through `0x43C`/`0x440` hung the CR. The same
   writes made after stopping the ring did not.
5. Draw. Each draw sets its own state (Chapters 9 and 10).

## 2.7 Full reset (optional)

A driver that wants a defined state for everything, for example after
another driver has used the engine, can follow the 3D initialization in
`via_chrome9_drm.c` (VIA Chrome9 DRM source, 0.2), in the 3D initialization
branch for the chips that include PCI ID `0x5122`. It writes:

- every sub-address of HParaTypes `01h`, `04h` and `11h` with value 0;
- every texture stage of HParaType `02h` and its `FEh` sub-type with value 0;
- HParaType `03h` sub-types `00h`, `11h` and `14h` with zeros, and `15h` and
  `17h` with a degamma and a gamma table "for sRGB texture sampling";
- HParaType `FEh` with zeros, then a short block of non-zero values that sets
  sub-address `00h` to `0x1004` (bit 2 set).

On the test system, a full reset of this kind (zeros for HParaTypes `01h`
to `04h`, the HParaType `03h` tables, and a HParaType `FEh` block that sets
sub-address `00h` bit 2) gave the same results in every test as the single
write of 2.1. The VIA sequence itself was not run. The tables in HParaType
`03h` were not tested, because no test used sRGB textures.

## 2.8 Not covered

- The meaning of HParaType `FEh` sub-address `00h` bit 2 beyond its effect on
  16-bit depth, and the meaning of the other sub-addresses.
- sRGB texture sampling and the HParaType `03h` tables.
- Sending HParaType `FEh` in an H2 block through the command stream.
- Resume from suspend.
- The 3D clock gated off (`SR3F` 3D field other than `10b`/`11b`).
