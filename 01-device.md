# 1. Device overview

## 1.1 PCI function

The graphics core is PCI function 00:01.0 with ID `1106:5122`, class `0300`
(VGA compatible controller). On the test system it reported:

| Resource | Value |
|---|---|
| BAR 0 | 32-bit, prefetchable memory, 128 MiB: the VRAM aperture |
| BAR 1 | 32-bit, non-prefetchable memory, 16 MiB: the MMIO window |
| Expansion ROM | 128 KiB (the VGA BIOS shadow at `0xC0000`) |
| Interrupt | pin A |
| Capabilities | power management at `0x60`, MSI at `0x90` (one vector, 32-bit address) |

The host bridge functions are at 00:00.0 to 00:00.7 (`1106:0409` to
`1106:7409`). Function 00:00.3 (`1106:3409`, DRAM bus control) holds the size
of the memory reserved for graphics, see 1.2.

## 1.2 VRAM

The VX855 has no dedicated graphics memory. The BIOS reserves part of system
memory (UMA) and the graphics core addresses it as its local memory:

- BAR 0 maps the whole reserved area. Offset *n* in BAR 0 is graphics
  address *n*: the addresses programmed into the display, 2D, video and cursor
  registers are offsets from the start of this area.
- On the test system D0F3 register `0xA1` read `0xDF` and the reserved area
  was 128 MiB, the size of BAR 0. This matches
  size = 4 MiB << `0xA1[6:4]`. Other BIOS settings were not tried.

CPU reads from VRAM through BAR 0 are slow compared with writes (see the
measurements in [Chapter 5](05-2d-engine.md)); software should keep a CPU copy
of data it needs to read back.

## 1.3 MMIO window

OGPM Part II, chapter "Command Regulator (CR) Registers", lists the MMIO
partition. The ranges this document uses are (every register is listed in
[Appendix A](A-register-index.md)):

| Offset | Contents | Chapter |
|---|---|---|
| `0x000`–`0x1FF` | 2D engine registers | [5](05-2d-engine.md) |
| `0x200`–`0x3FF` | Video display (V1, V3, alpha, colour keys), cursors, HQV | [3](03-display.md), [4](04-video-overlay.md) |
| `0x400`–`0x4FF` | Engine status (`0x400`), command regulator and 3D parameter ports, fence queue | [6](06-command-submission.md), [8](08-interrupts-dma.md) |
| `0xC00`–`0xDFF` | Video decoder | [11](11-video-decoding.md) |
| `0xE00`–`0xFFF` | DMA controller | [8](08-interrupts-dma.md) |
| `0x1200`–`0x13FF` | Second video register space | [3](03-display.md) |
| `0x2E00`–`0x2FFF` | DMA controller, second register space | [8](08-interrupts-dma.md) |
| `0x83C4`–`0x83C5` | Sequencer index/data (`SRxx`), same as I/O ports `0x3C4`/`0x3C5` | [3](03-display.md) |
| `0x83C6`–`0x83C9` | VGA DAC (palette) ports, same as I/O ports `0x3C6`–`0x3C9` | [3](03-display.md) |
| `0x83D4`–`0x83D5` | CRT controller index/data (`CRxx`), same as I/O ports `0x3D4`/`0x3D5` | [3](03-display.md) |
| `0x200000`–`0x3FFFFF` | 2D host data window | [5](05-2d-engine.md) |

### Access width

Access MMIO registers with single, aligned 32-bit reads and writes. The 2D
host data window takes each write as one 32-bit unit of data: when a 32-bit
word was written as several narrower writes, the engine consumed each partial
write as a whole word, and the drawn image alternated between data and zero
words.

## 1.4 Engines and clocks

The core contains the display controllers (IGA1, IGA2), the video overlay
(HQV, V1, V3), the hardware cursors, the 2D engine, the 3D engine, a command
regulator that feeds the 2D and 3D engines, a DMA controller and a video
decoder. Later chapters describe each of them.

Each engine has a clock gate in `SR3F` (OGPM Part I, "Power Management Control
6"). All tests in this document ran with `SR3F = 0xAB`: the command regulator,
3D and 2D clocks always on (`10b`), the decoder clock gated by its idle status
(`11b`). The firmware leaves `SR3F = 0xFF`, which also worked for 3D
([2.4](02-initialization.md#24-clock-gates-sr3f)). Other settings were not
tested.

## 1.5 Not covered

- BIOS settings other than a 128 MiB reservation.
- MSI (the tests used the legacy INTx interrupt).
