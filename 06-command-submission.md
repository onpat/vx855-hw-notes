# 6. Command submission

The 2D and 3D engines can be fed in two ways: by writing registers through
MMIO, or by letting the command regulator (CR) fetch a command buffer from
memory. OGPM Part II, chapter "Command Regulator (CR) Registers", describes
the CR registers. This chapter gives a working setup and the behaviour found
on hardware.

## 6.1 MMIO ports

| Port | Use |
|---|---|
| `0x41C` / `0x420` | Parameter type / parameter data for CR settings (HParaType `10h` and `11h`) |
| `0x43C` / `0x440` | Parameter type / parameter data for the 3D engine (HParaType `00h`–`04h`, `FEh`) and CR settings. Writing CR settings here also turns the 3D clock on (OGPM Part II) |
| `0x000`–`0x1FF` | 2D registers ([Chapter 5](05-2d-engine.md)) |

Writing a parameter type to `0x43C` and then data words to `0x440` has the
same effect as the corresponding command stream (6.4): 3D state and vertices
written this way drew the same images as when fetched by the CR.

## 6.2 Command regulator setup

The setup used in all tests (written through `0x41C`/`0x420`):

| Write | Meaning (OGPM Part II, HParaType `10h`) |
|---|---|
| `0x41C = 0x00100000` | select HParaType `10h` |
| `0x420 = 0x680A0000` | sub-address `68h`: AGP command read threshold `0x0A` |
| `0x420 = 0x02000000` | sub-address `02h`: read-back setting 0 |
| `0x420 = 0x74301000` | sub-address `74h`: command queue FIFO thresholds; the command queue is not used |

Then, before the first 3D use, `0x43C = 0x00100000`, `0x440 = 0x02000000`
(the same CR setting written through the 3D port), followed by the 3D engine
initialisation of [Chapter 2](02-initialization.md). With the firmware's
`SR3F` value the 3D-port write was not needed
([2.5](02-initialization.md#25-cr-setting-through-the-3d-port)).

The command queue ("virtual queue") was not used; all results in this
document were obtained with it off.

## 6.3 Engine status (`0x400`)

Reading `0x400` returns busy bits. It reads 0 when every engine is idle.
Bits seen set:

| Activity | Bits seen |
|---|---|
| 2D operation (MMIO) | 1, 16 |
| 3D drawing fed by the CR | 0, 4, 5, 6, 7, 8, 9, 10, 12, 13, 16 (in varying combinations) |
| CR stalled on an unreadable buffer (6.5) | 4, 15 |
| Video decoding ([11.10](11-video-decoding.md#1110-status-bits)) | 3 and 4, always together |

Bit 15 stays set after the fault described in 6.5 and does not clear
without a reboot. To wait for idle, wait until `0x400` reads 0, and treat
bit 15 as a fault.

## 6.4 Command stream format

A command stream is a sequence of 32-bit words. It consists of blocks, each
starting with a 4-word header on a 16-byte boundary. The filler word
`0xCC000000` pads the space between blocks and is also the fourth word of
every header.

| Header | Words | Followed by |
|---|---|---|
| H0 | `0xFE000000`, *n*, `0`, `0xCC000000` | *n* pairs (2D register offset, value). Registers below `0x200` |
| H1 | `0xFE010000`, *n*, `0`, `0xCC000000` | *n* words of 2D host data (the mono bitmap of [5.6](05-2d-engine.md#56-mono-expansion-from-host-data)) |
| H2 | `0xFE020000 \| data port`, address port, parameter type, `0xCC000000` | parameter words `(sub-address << 24) \| value` |
| H3 | `0xFE03043C`, *n*, parameter type, `0xCC000000` | *n* raw words (vertices, shader words, constants) |
| H4 | `0xFE040000 \| register`, *n*, `0x00F50000`, `0` | *n* words written to one register (the video decoder's bitstream port, [11.1](11-video-decoding.md#111-feeding-the-decoder)) |
| H5 | `0xFE050000`, *n*, `0x00F60000`, `0` | *n* pairs (register offset, value), used here for `0x326C` and the video decoder |

H2 examples: `0xFE020440, 0x43C, 0x00010000, 0xCC000000` followed by HParaType
`01h` words; `0xFE020420, 0x41C, 0x00110000, 0xCC000000` followed by CR
settings of HParaType `11h` (for example a fence, 6.7). In H3 the count is in
words, not bytes; raw words carry no sub-address.

- A 2D operation in an H0 block is a list of its register writes, GECMD
  last, exactly as for MMIO. A mono expansion closes the H0 block after its
  GECMD, puts the bitmap in an H1 block of exactly `ceil(width / 32) × height`
  words, and continues with a new H0 block. Over 170,000 2D operations sent
  this way matched a software model.
- The third word of H5 was used as given; its meaning was not isolated.

### Waiting inside a stream

The wait-control registers of OGPM Part II ("CR Registers in 2D Register
Space", `0x6C`, and "in Video Control Register Space", `0x326C`) can be
written from the stream. Before 2D or video work in a stream that also
contains 3D work, an H5 block writing `0x326C = 0xC0000000` (wait for 3D and
2D idle) was used; with it, video decoding and 2D operations interleaved with
3D drawing in one ring gave correct results.

## 6.5 Fetching a command buffer

The CR fetches a command buffer described by HParaType `10h`, sub-addresses
`60h`–`68h` (OGPM Part II, "AGP Command Setting"). Sequence that works
(written through `0x41C`/`0x420`, `0x41C = 0x00100000` first):

```
0x420 = 0x60000000 | (start & 0x00FFFFF0) | location
0x420 = 0x61000000 | (start >> 24)
0x420 = 0x62000000 | (end & 0x00FFFFF0)
0x420 = 0x63000000 | (end >> 24)
0x420 = 0x64000000 | (stop & 0x00FFFFF0)
0x420 = 0x65000000 | (stop >> 24) | (stop_id << 8)
0x420 = 0x66000000
0x420 = 0x67000000
0x420 = 0x680A0001                      threshold 0x0A, trigger
```

Writing the same sequence through `0x43C`/`0x440` did not start a fetch.

| Item | Behaviour |
|---|---|
| Location `00b` (S.L., VRAM) | works |
| Location `01b` (S.F., through the GART, [Chapter 7](07-memory.md)) | works |
| Location `10b` (S.M., system memory by physical address) | **does not work**: the CR stays busy (`0x400 = 0x8010`) and the fetch address never advances. "Clear AGP Cycle" (sub-address `68h` bit 3) and the ECK software reset (`SR1A[1]`) clear bit 4 but not bit 15, and afterwards fetches from VRAM fail as well. Only a reboot recovered |
| Stop address | The CR fetches up to **and including** the 16-byte block at the stop address. Put a filler block there |
| Stop ID `2` | the CR stops at the stop address; the same sequence restarts it |
| Stop ID `0` | the CR pauses at the stop address; rewriting only sub-addresses `64h`/`65h` with a later address makes it continue ("kick") |

### Status registers

| Register | Read value | Notes |
|---|---|---|
| `0x43C` | current fetch address | **Read only when `0x400` reads idle.** Reading it while the CR fetches made the CR run past the stop address into unused memory |
| `0x444` | bit 31 = paused | read when idle |
| `0x45C` | stop (pause) address | |
| `0x464` | start address \| location | |

### A ring with pause and kick

A resident ring was run for all GL, video and 2D work in this project:

1. Start the fetch at the ring start with stop ID 0 and the stop address at
   the end of a 256-byte block of filler.
2. To submit, append the commands and a fence (6.7) behind the current
   stop address, pad with filler to a 256-byte boundary, and write only
   sub-addresses `64h`/`65h` with the new stop address (end of the padding −
   16) and stop ID 0.
3. To wrap around, or to use the engines through MMIO, append a filler block
   and set stop ID 2, wait for idle, and later restart from step 1.

Stop addresses were always 256-byte aligned. After each submission, 512
bytes of filler were also written behind the stop block (never fetched),
so that write-combined CPU writes of the next submission could not be seen
early.

With the ring in VRAM, 100 submissions of 57 KiB each completed in 40 ms
(about 142 MB/s of commands); one small submission took about 85 µs to
queue.

## 6.6 Mixing MMIO and the command stream

Do not start 2D operations through MMIO while the CR may be feeding the 2D
engine: in the test where this happened the 2D engine and the CR stopped
and only a reboot recovered. Stop the ring (stop ID 2) and wait for idle
first.

## 6.7 Fences

A fence is an HParaType `11h` command, sub-addresses `04h`–`07h` (OGPM Part
II, "Fence Command"), sent in an H2 block to `0x41C`. Words used:

```
0x04000000 | (address >> 24)
0x05000000 | (address & 0x00FFFFF0)
0x06000000 | (id & 0x00FFFFFF)
0x07150000 | ((id >> 24) << 8)          trigger, mode 5
```

- **Mode 5** waits until every engine is idle and then writes the 32-bit ID
  to the 16-byte aligned system memory address. IDs above `0x00FFFFFF` and
  the wrap past `0xFFFFFFFF` were written correctly.
- The write is a PCI bus-master write. With bus mastering disabled in the
  PCI command register (it was off after the driver had been unloaded and
  loaded again), the CR fetched the whole buffer, then stayed busy at the
  fence and never wrote it.
- Mode 0 only records the ID and does not wait for the engines; it is not a
  completion signal.
- Interrupting fences (mode 7) are described in [Chapter 8](08-interrupts-dma.md).

## 6.8 Not covered

- The command queue (`74h` with the queue enabled).
- Branch commands (sub-address `69h`) and the restore cycles of `68h`.
- Reading command buffers from system memory by physical address (S.M.),
  which failed.
- The meaning of the third word of the H5 header.
