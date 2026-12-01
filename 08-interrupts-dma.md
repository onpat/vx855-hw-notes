# 8. Interrupts and DMA

## 8.1 Interrupt registers

The graphics core has one interrupt line (PCI interrupt pin A). On the test
system it was shared with the network controller, so a handler must check
the status bits of its own sources and ignore the interrupt otherwise.

`0x200` ("Interrupt Flags & Masks Control", OGPM Part II) and `0x204[5]`
hold the bits used here:

| Bit | Use |
|---|---|
| `0x200[31]` | global enable. With it clear, status bits still latch, and the pending interrupt is delivered as soon as it is set. It also gates the command regulator interrupt, which has no enable bit of its own |
| `0x200[19]` | IGA1 vertical sync interrupt enable |
| `0x200[3]` | IGA1 vertical sync status; write 1 to clear |
| `0x200[21]` | DMA channel 0 interrupt enable |
| `0x200[5]` | DMA channel 0 status; write 1 to clear |
| `0x204[5]` | command regulator (fence) interrupt status (8.3) |

Status bits in `0x200` are cleared by writing 1. When writing the register,
write 0 to the status bits you do not mean to clear.

**`0x200[21]` does not read back.** It read 0 right after being written and
before a transfer, and 1 only inside the interrupt handler while `0x200[5]`
was set. A read-modify-write of `0x200` therefore clears it: set `[21]`
explicitly in every write of `0x200` while DMA interrupts are wanted.

## 8.2 Vertical sync

`0x200[3]` latches once per IGA1 frame (60 times per second at 60 Hz) only
while `CR11[4] = 1`; with `CR11[4] = 0` it never latched. `CR11[5]` did not
affect the latch, but with `CR11[5] = 0` the interrupt was not delivered:
vertical sync interrupts stopped until `CR11[5]` was set again. Use
`CR11[5:4] = 11b`.

- The test system's firmware left `CR11 = 0xA8` (`[4] = 0`, no latching).
- Other software that programs the CRT controller may rewrite `CR11`; an
  X server was seen to write `0x98` (`[5] = 0`) when it started and when it
  exited. A driver that depends on the interrupt should set `CR11[5:4]` again
  when it takes over the display, and recover when interrupts stop arriving.
- No hardware frame counter was used; software counts the interrupts.

## 8.3 Fence interrupt

A fence in mode 7 (`0x07170000`, OGPM Part II "Fence Command 4": write the ID
to memory, write the fence queue, raise the interrupt, after all engines are
idle) sets `0x204[5]`. Behaviour found:

- The ID is written to system memory before it enters the fence queue, so
  the memory copy can be trusted when the interrupt arrives.
- The fence queue holds **4** entries. Without "queue full skip" (sub-address
  `07h` bit 22) the CR stops at the fifth mode 7 fence until an entry is
  removed.
- Reading `0x49C` removes the oldest entry; reading `0x494` returns the oldest
  entry without removing it. When the queue becomes empty, `0x204[5]` clears
  by itself and later reads return stale values.
- Writing 1 to `0x204[5]` does not clear it.
- With bit 22 set (`0x07570000`) the CR never stops, and one read of `0x49C`
  cleared `0x204[5]`.
- An interrupt handler that wrote 1 to `0x204[5]` and then read `0x494` and
  `0x49C`, repeating while `0x204[5]` was set, drained the queue. A handler
  that read only `0x49C` did not: the interrupt kept firing.

Mode 7 with queue full skip, issued only when a waiter needs to sleep,
lowered the CPU time spent waiting: waiting for sixteen 512 × 384 fills (about
2.9 ms of GPU work) cost 162–197 µs of CPU time instead of 673–679 µs with
polling every 50–200 µs.

## 8.4 DMA engine

The DMA engine copies between system memory and VRAM. Its registers are
described in OGPM Part I, "DMA Registers"; channel 0 starts at `0xE00`.
OGPM Part I also lists a second DMA register space at `0x2E00`–`0x2FFF`.
Only channel 0 was used. Its registers (offsets in the `0xE00` space; add
`0x2000` for the second space):

| Offset | Register |
|---|---|
| `0xE00` | `MR0`, mode |
| `0xE04` | `CSR0`, command and status |
| `0xE20` / `0xE24` | `MARL0` / `MARH0`, memory address |
| `0xE28` | `DAR0`, device (VRAM) address |
| `0xE2C` | `DQWCR0`, count in 16-byte units |
| `0xE30` | `TMR0`, tile mode (0) |
| `0xE34` / `0xE38` | `DPRL0` / `DPRH0`, descriptor pointer |
| `0xF34` | `PMR0`, pitch mode (0) |

### Setup used

- `SR2E[3:2] = 10b` (PCI master/DMA clock always on). The test system's
  firmware left `11b` (gated by idle status). Whether the gated setting works
  was not tested.
- PCI bus mastering enabled (as for fences, [6.7](06-command-submission.md#67-fences)).
- Mode, address, count and descriptor registers, and the start command, were
  written through the `0x2E00` space; `CSR0` was read, and the done and
  abort bits written, through the `0xE00` space. Other combinations were not
  tested.

### Transfers

- **Single transfer** (non-chaining): for data that is contiguous in both
  system memory and VRAM.
- **Chaining mode** (`MR0[0] = 1`): for rows with different pitches, one
  descriptor per row. Descriptors are read by the engine from system memory.
  Layout used, 32 bytes, 16-byte aligned:

  | Word | Contents |
  |---|---|
  | 0 | memory address, low (as `MARL`) |
  | 1 | memory address, high (as `MARH`) |
  | 2 | device (VRAM) address (as `DAR`) |
  | 3 | count in 16-byte units (as `DQWCR`) |
  | 4 | tile mode (as `TMR`, 0) |
  | 5 | next descriptor address, low, with the direction and end-of-chain bits (as `DPRL`) |
  | 6 | next descriptor address, high (as `DPRH`) |
  | 7 | `0xFFFFFFFF` |

  Chains of up to 4096 descriptors were used. Whether word 7 matters was not
  tested.
- Both directions worked: system memory to VRAM, and VRAM to pinned user
  pages (download).

### Completion

- `CSR0[3]` (transfer done) is set when the transfer completes.
- With `MR0[1]` (transfer done interrupt enable) and `0x200[21]` set, the
  engine raises the interrupt and sets `0x200[5]`.
- **Clearing `0x200[5]` also clears `CSR0[3]`.** A handler must read `CSR0`
  before acknowledging `0x200[5]`, or the completion is lost. Sequence that
  worked: read `CSR0`, rewrite `MR0` without `[1]`, write 1 to `0x200[5]`.
- After `MR0[1]` was cleared, the interrupt did not repeat.

### Performance

| Transfer | Time |
|---|---|
| Upload, 1024 × 768 × 4 bytes (3 MiB, one transfer) | 14.0 ms (≈ 225 MB/s) |
| Upload, 4096 rows of 16 bytes (chain) | 4.4 ms |
| Upload, 64 × 64 × 4 bytes (16 KiB) | 0.14 ms |
| Download, 2048 × 1024 × 4 bytes (8 MiB, to user pages) | 29 ms (≈ 290 MB/s) |

Waiting for the interrupt instead of polling `CSR0` did not change the
transfer time (±3 %), and lowered the CPU time by 15–66 % for transfers of
64 KiB and more.

## 8.5 Not covered

- IGA2 vertical sync, and the other interrupt sources of `0x200`.
- DMA channels 1–3, tile mode, pitch mode and the byte-enable registers.
- MSI.
- Suspend and resume.
