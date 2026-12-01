# 12. Errata

Differences from the public manuals and hardware pitfalls found so far,
collected from the chapters. Each entry links to the section with details.

## 12.1 Differences from the public manuals

| Item | Manual | Hardware | Section |
|---|---|---|---|
| Graphics cursor colours `0x2DC`, `0x2E0` | in the primary's pixel format | RGB10 (`[29:20]` R, `[19:10]` G, `[9:0]` B) at every depth | [3.5](03-display.md#35-graphics-cursor) |
| Alpha window fetch count `0x2B8[9:0]` | unit: lines | unit: 16 bytes | [4.7](04-video-overlay.md#47-alpha-stream) |
| `0x280` "Primary Display Second Color Key" | a second primary colour key | the colour key of Video Window 3; no effect with V1 alone | [4.8](04-video-overlay.md#48-video-window-3) |
| Mono expansion source (`GECMD[6]`) | host or frame buffer | always host data | [5.6](05-2d-engine.md#56-mono-expansion-from-host-data) |
| Line style mask `0x024` | style line mask | only bit 0 has an effect (whole line on or off) | [5.7](05-2d-engine.md#57-lines) |

## 12.2 Pitfalls

| Pitfall | Effect | Avoidance | Section |
|---|---|---|---|
| Fetch count (`SR1D[1:0]:SR1C`) not changed with the depth | right part of the screen shows wrong data | set it to width × bytes per pixel / 16 | [3.1](03-display.md#31-primary-surface) |
| `CR32[0] = 1` (firmware setting) when flipping | tearing: the new address is used from the next scan line | clear `CR32[0]` for per-frame flips | [3.1](03-display.md#31-primary-surface) |
| HI left enabled by a previous program | cursor shows stale VRAM contents | clear `0x2F0[0]` when taking over the display | [3.4](03-display.md#34-hardware-icon-hi) |
| HI and alpha stream together | alpha stream has no effect | use one at a time | [3.4](03-display.md#34-hardware-icon-hi), [4.7](04-video-overlay.md#47-alpha-stream) |
| `0x3CC` zero | HQV software flip never completes | set it to the destination end | [4.2.3](04-video-overlay.md#423-hqv-hang) |
| Colour key, alpha (`0x220`, `0x264`, `0x210`) left set | later overlay users see no video or translucent video | write 0 / `0x001FFF00` when done; set them explicitly before use | [4.5](04-video-overlay.md#45-colour-keys), [4.6](04-video-overlay.md#46-alpha-blending) |
| Alpha FIFO at its power-on value | alpha shifted 256–320 pixels to the right | `0x278[30:16] = 0x0E0F`, `0x268[22:16] = 0x0E` | [4.7](04-video-overlay.md#47-alpha-stream) |
| Transparent pattern or mono with background = foreground | 0 bits painted too | use a different background value | [5.5](05-2d-engine.md#55-mono-pattern-fill) |
| Transparency, colour keys or byte mask with a ROP that does not use the matching input | silently ignored, every pixel written | check the ROP | [5.3](05-2d-engine.md#53-fill-and-copy)–[5.6](05-2d-engine.md#56-mono-expansion-from-host-data) |
| XOR (`0x5A`) lines | engine runs past the end point and hangs | use ROP `0xF0` | [5.7](05-2d-engine.md#57-lines) |
| Wrong amount of mono host data | engine waits; the machine froze | write exactly `ceil(w/32) × h` words | [5.6](05-2d-engine.md#56-mono-expansion-from-host-data) |
| MMIO 2D while the command regulator feeds the 2D engine | 2D and command regulator hang | do not mix the two paths | [5.10](05-2d-engine.md#510-hangs) |
| Narrow writes to the host data window | each partial write taken as a whole word | 32-bit writes only | [1.3](01-device.md#13-mmio-window) |
| Command buffer in system memory addressed physically (S.M.) | CR stalls with `0x400[15]` set; no recovery without reboot | put command buffers in VRAM or behind the GART | [6.5](06-command-submission.md#65-fetching-a-command-buffer) |
| Reading `0x43C` while the CR fetches | CR runs past the stop address | read it only when `0x400` is idle | [6.5](06-command-submission.md#status-registers) |
| Fetch registers written through `0x43C`/`0x440` | fetch does not start | use `0x41C`/`0x420` | [6.5](06-command-submission.md#65-fetching-a-command-buffer) |
| PCI bus mastering off (for example after a driver reload) | fences are never written; the CR stays busy | enable bus mastering before using fences or DMA | [6.7](06-command-submission.md#67-fences) |
| HParaType `FEh` sub-address `00h` bit 2 at its power-on value 0 | 16-bit depth test fails now and then (32-pixel blocks) | write `0x00000004` to it on every start, also after a warm reboot | [2.2](02-initialization.md#22-hparatype-feh) |
| Writing HParaType `FEh` sub-address `0Bh`, or writing HParaType `FEh` while the CR fetches | CR hangs; reboot needed | write only sub-address `00h`, with the ring stopped | [2.2](02-initialization.md#other-sub-addresses), [2.6](02-initialization.md#26-order) |
| Relying on 3D state after a warm reboot | old state from the previous boot is used | set all state for each draw | [2.3](02-initialization.md#23-what-the-hardware-does-not-reset) |
| Wrong MPEG-2 picture parameters or slice byte counts | the video decoder stops (`0x400 = 0x18`) and the CR with it; reboot needed | check the parameters before submitting | [11.11](11-video-decoding.md#1111-hangs) |
| MPEG-2 after H.264 without the decoder reset | the first MPEG-2 picture stops the decoder | write `0xD90 = 0x80000000` before each MPEG-2 picture | [11.8](11-video-decoding.md#118-codec-mode-and-engine-reset) |
| Relying on video decoder registers from an earlier picture or program | wrong pictures | write every register for each picture | [11.1](11-video-decoding.md#111-feeding-the-decoder) |
| `CR11[4] = 0` (firmware value) or `CR11[5] = 0` (set by other software) | no vertical sync status / no vertical sync interrupt | set `CR11[5:4] = 11b`, and again after other software has run | [8.2](08-interrupts-dma.md#82-vertical-sync) |
| More than 4 mode 7 fences without queue full skip | CR stops until an entry is read | set bit 22, or drain the queue | [8.3](08-interrupts-dma.md#83-fence-interrupt) |
| Fence interrupt handler reading only `0x49C` | queue not drained, interrupt keeps firing | write `0x204[5]`, read `0x494`, then `0x49C`, until clear | [8.3](08-interrupts-dma.md#83-fence-interrupt) |
| Acknowledging `0x200[5]` before reading `CSR0` | DMA completion lost (`CSR0[3]` cleared too) | read `CSR0` first | [8.4](08-interrupts-dma.md#completion) |
| Read-modify-write of `0x200` | DMA interrupt enable `[21]` lost (it reads as 0) | set `[21]` explicitly in every write | [8.1](08-interrupts-dma.md#81-interrupt-registers) |
| Screen clamp `04h:50h`–`52h` left at zero | nothing drawn, engine reports idle | set the clamp (for example `0x147FFF` in `52h`) | [9.4](09-3d-pipeline.md#94-screen-coordinates) |
| Viewport offset 0 | nothing drawn | use 786431.5 (`0x493FFFF8`) | [9.4](09-3d-pipeline.md#94-screen-coordinates) |
| Guard band left = right = 0 | wrong triangle shapes | set it wider than the render target | [9.2](09-3d-pipeline.md#92-windows-scissor-and-guard-band) |
| Pixel shader without release bits on the last read of a texture coordinate register, or reading a temporary after its release | 3D engine hangs | set release bits on last accesses only | [10.7](10-pixel-shader.md#107-release-bits) |
| Pixel shader reading the pixel position (texture coordinate register 15) | 3D engine hung in every configuration tried | avoid | [10.9](10-pixel-shader.md#109-not-covered) |
