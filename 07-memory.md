# 7. Memory and GART

## 7.1 Memory locations

Registers that take a graphics address usually also take a two-bit location
code (OGPM uses the same names throughout):

| Code | Name | Meaning | Confirmed use |
|---|---|---|---|
| `00b` | S.L. | system local frame buffer: the VRAM reserved by the BIOS ([Chapter 1](01-device.md)) | all engines |
| `01b` | S.F. | system dynamic frame buffer: system memory pages mapped through the GART (7.2) | command buffer fetch |
| `10b` | S.M. | system memory by physical address | none: command fetch from S.M. failed ([6.5](06-command-submission.md#65-fetching-a-command-buffer)). Fences and the DMA engine, which take plain physical addresses, did write to and read from system memory |

### Where the VRAM is

`SR68` gives the size of the S.L. area and `SR6D`/`SR6E` its physical base
address in system memory (OGPM Part I, "GTI Control"). On the test system
`SR68 = 0xC0` (128 MiB) and `SR6D = 0xC0`, `SR6E = 0x01`, i.e. base
`0x38000000`: the top 128 MiB of the 1 GiB of RAM.

### CPU access

BAR 0 maps the VRAM. With a write-combining mapping, the CPU wrote about
220–230 MB/s; reads through the same mapping ran at about 30 MB/s. Software
that needs to read pixels back should use the DMA engine
([Chapter 8](08-interrupts-dma.md)), which downloaded at about 290 MB/s.

## 7.2 GART (S.F.)

The GART maps 4 KiB pages of system memory into the S.F. address space. The
table lives in VRAM.

| Register (OGPM Part I, "GTI Control") | Use |
|---|---|
| `SR6A` | table address in VRAM, bits `[19:12]` |
| `SR6B` | table address, bits `[27:20]` |
| `SR6C[0]` | table address, bit 28 |
| `SR6C[7]` | table write protect |
| `SR6F[7]` | GTI cache flush: set by software, cleared by the hardware |

Table format used: one 32-bit entry per 4 KiB page; entry *i* maps S.F.
address `i × 4096`. A valid entry holds the page frame number (physical
address `>> 12`) masked with `0x3FFFFFFF`; `0x80000000` marks an invalid
entry.

Update sequence used:

1. `SR6C[7] = 0` (allow writes).
2. Write the entries.
3. Program `SR6A`, `SR6B`, `SR6C[0]` with the table address.
4. `SR6F[7] = 1` (flush).
5. `SR6C[7] = 1`.

With a one-page table mapping one system memory page at S.F. address
`0x1000`, the CR fetched command buffers from that page (location `01b`),
drew the expected triangle, ran the pause-and-kick ring of
[6.5](06-command-submission.md#a-ring-with-pause-and-kick) and wrote fences.

## 7.3 Not covered

- GART tables larger than one page, and engines other than the CR reading
  or writing S.F. memory (textures, render targets, the video decoder).
- Making the CR read from S.M. (no setting that allowed it was found).
- BIOS reservations other than 128 MiB.
