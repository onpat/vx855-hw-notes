# Appendix A. Register index

Every register named in Chapters 1 to 12, with the sections that describe
it. The names are short descriptions for this index; where a public manual
gives a register a name, the chapters use that name. Registers that the
chapters only mention as "not tested" or "left at zero" are included, so
that the index also shows what a driver may leave alone.

MMIO offsets are relative to PCI BAR 1 ([1.3](01-device.md#13-mmio-window)).


## A.1 2D engine (`0x000`–`0x1FF`)

| Register | Name | Use | Sections |
|---|---|---|---|
| `0x000` | GECMD | command: ROP, operation, direction, clipping | [5.1](05-2d-engine.md#51-programming-model) |
| `0x004` | GEMODE | destination depth, rotation | [5.1](05-2d-engine.md#51-programming-model), [5.12](05-2d-engine.md#512-not-covered) |
| `0x008` | pitch | destination and source pitch / 8 | [5.1](05-2d-engine.md#51-programming-model) |
| `0x00C` | size | height − 1, width − 1 | [5.1](05-2d-engine.md#51-programming-model), [5.7](05-2d-engine.md#57-lines) |
| `0x010` | destination position |  | [5.1](05-2d-engine.md#51-programming-model), [5.7](05-2d-engine.md#57-lines) |
| `0x014` | destination base | VRAM address / 8 | [5.1](05-2d-engine.md#51-programming-model) |
| `0x018` | source position | also line error terms | [5.1](05-2d-engine.md#51-programming-model), [5.6](05-2d-engine.md#56-mono-expansion-from-host-data), [5.7](05-2d-engine.md#57-lines) |
| `0x01C` | source base | VRAM address / 8 | [5.1](05-2d-engine.md#51-programming-model) |
| `0x020` | pattern address | 0 for mono patterns | [5.5](05-2d-engine.md#55-mono-pattern-fill) |
| `0x024` | mono pattern 0 | rows 0–3; line style mask | [5.5](05-2d-engine.md#55-mono-pattern-fill), [5.7](05-2d-engine.md#57-lines), [12.1](12-errata.md#121-differences-from-the-public-manuals) |
| `0x028` | mono pattern 1 | rows 4–7 | [5.5](05-2d-engine.md#55-mono-pattern-fill), [5.7](05-2d-engine.md#57-lines) |
| `0x02C` | line error |  | [5.7](05-2d-engine.md#57-lines) |
| `0x030` | colour conversion | not tested | [5.12](05-2d-engine.md#512-not-covered) |
| `0x040` | clip top/left |  | [5.8](05-2d-engine.md#58-clipping) |
| `0x044` | clip bottom/right |  | [5.8](05-2d-engine.md#58-clipping) |
| `0x048` | key control |  | [5.1](05-2d-engine.md#51-programming-model), [5.3](05-2d-engine.md#53-fill-and-copy), [5.4](05-2d-engine.md#54-colour-keys) |
| `0x04C` | destination colour key |  | [5.4](05-2d-engine.md#54-colour-keys), [5.6](05-2d-engine.md#56-mono-expansion-from-host-data), [5.7](05-2d-engine.md#57-lines) |
| `0x050` | source colour key |  | [5.4](05-2d-engine.md#54-colour-keys), [5.6](05-2d-engine.md#56-mono-expansion-from-host-data) |
| `0x058` | foreground colour | solid fill, mono foreground | [5.3](05-2d-engine.md#53-fill-and-copy), [5.5](05-2d-engine.md#55-mono-pattern-fill) |
| `0x05C` | background colour | mono background | [5.5](05-2d-engine.md#55-mono-pattern-fill) |
| `0x000`–`0x05C` | 2D registers | all | [5](05-2d-engine.md) |
| `0x000`–`0x1FF` | 2D engine range |  | [1.3](01-device.md#13-mmio-window), [6.1](06-command-submission.md#61-mmio-ports) |
| `0x004`–`0x05C` | 2D registers | written 0 before use | [5.1](05-2d-engine.md#51-programming-model) |
| `0x100`–`0x1FF` | pattern RAM |  | [5](05-2d-engine.md), [5.12](05-2d-engine.md#512-not-covered) |

## A.2 Video display, cursors and HQV (`0x200`–`0x3FF`, `0x1200`–`0x13FF`)

| Register | Name | Use | Sections |
|---|---|---|---|
| `0x200` | interrupt flags and masks | vertical sync and DMA enables and status | [6.4](06-command-submission.md#64-command-stream-format), [8.1](08-interrupts-dma.md#81-interrupt-registers), [8.2](08-interrupts-dma.md#82-vertical-sync), [8.4](08-interrupts-dma.md#84-dma-engine), [8.5](08-interrupts-dma.md#85-not-covered), [12.2](12-errata.md#122-pitfalls) |
| `0x204` | interrupt status 2 | fence interrupt status `[5]` | [8.1](08-interrupts-dma.md#81-interrupt-registers), [8.3](08-interrupts-dma.md#83-fence-interrupt), [12.2](12-errata.md#122-pitfalls) |
| `0x208` | alpha window start / scan line | reads back the IGA1 scan line | [3.1](03-display.md#31-primary-surface), [3.3](03-display.md#33-scan-line-counter), [4.6](04-video-overlay.md#46-alpha-blending), [4.7](04-video-overlay.md#47-alpha-stream) |
| `0x20C` | alpha window end |  | [3.3](03-display.md#33-scan-line-counter), [4.6](04-video-overlay.md#46-alpha-blending), [4.7](04-video-overlay.md#47-alpha-stream) |
| `0x210` | V1 alpha blending | α source and constant | [4.3.2](04-video-overlay.md#432-firing), [4.6](04-video-overlay.md#46-alpha-blending), [4.7](04-video-overlay.md#47-alpha-stream), [12.2](12-errata.md#122-pitfalls) |
| `0x21C` | alpha stream pitch |  | [4.7](04-video-overlay.md#47-alpha-stream) |
| `0x220` | primary colour key | keying enable `[30]` | [4.5](04-video-overlay.md#45-colour-keys), [4.8](04-video-overlay.md#48-video-window-3), [12.2](12-errata.md#122-pitfalls) |
| `0x224` | alpha stream address |  | [4.7](04-video-overlay.md#47-alpha-stream) |
| `0x228` | chroma key lower bound |  | [4.9](04-video-overlay.md#49-chroma-key) |
| `0x22C` | chroma key upper bound |  | [4.9](04-video-overlay.md#49-chroma-key) |
| `0x230` | V1 control | enable `[0]` | [4.2.1](04-video-overlay.md#421-control-and-flips-0x3d0), [4.3](04-video-overlay.md#43-video-window-1), [4.10](04-video-overlay.md#410-not-covered) |
| `0x234` | V1 fetch count |  | [4.3](04-video-overlay.md#43-video-window-1), [4.10](04-video-overlay.md#410-not-covered) |
| `0x238` | V1 address, buffer 1 |  | [4.3](04-video-overlay.md#43-video-window-1) |
| `0x23C` | V1 pitch |  | [4.3](04-video-overlay.md#43-video-window-1) |
| `0x240` | V1 window start |  | [4.3](04-video-overlay.md#43-video-window-1) |
| `0x244` | V1 window end |  | [4.3](04-video-overlay.md#43-video-window-1) |
| `0x248` | V1 address, buffer 2 |  | [4.3](04-video-overlay.md#43-video-window-1) |
| `0x24C` | V1 zoom |  | [4.3](04-video-overlay.md#43-video-window-1), [4.3.1](04-video-overlay.md#431-up-scaling) |
| `0x250` | V1 interpolation |  | [4.3](04-video-overlay.md#43-video-window-1), [4.3.1](04-video-overlay.md#431-up-scaling) |
| `0x254` | V1 address, buffer 0 |  | [4.3](04-video-overlay.md#43-video-window-1) |
| `0x258` | V1 FIFO |  | [4.3](04-video-overlay.md#43-video-window-1), [4.10](04-video-overlay.md#410-not-covered) |
| `0x264` | second display colour key |  | [4.5](04-video-overlay.md#45-colour-keys), [4.10](04-video-overlay.md#410-not-covered), [12.2](12-errata.md#122-pitfalls) |
| `0x268` | FIFO pre-thresholds | V3 `[7:0]`, alpha `[22:16]` | [4.7](04-video-overlay.md#47-alpha-stream), [4.8](04-video-overlay.md#48-video-window-3), [12.2](12-errata.md#122-pitfalls) |
| `0x26C` | V1 source size |  | [4.3](04-video-overlay.md#43-video-window-1) |
| `0x278` | FIFO | V3 `[15:0]`, alpha `[30:16]` | [4.7](04-video-overlay.md#47-alpha-stream), [4.8](04-video-overlay.md#48-video-window-3), [12.2](12-errata.md#122-pitfalls) |
| `0x27C` | V3 source width |  | [4.8](04-video-overlay.md#48-video-window-3) |
| `0x280` | V3 colour key |  | [4.8](04-video-overlay.md#48-video-window-3), [12.1](12-errata.md#121-differences-from-the-public-manuals) |
| `0x284` | colour space coefficients 1 |  | [4.3.2](04-video-overlay.md#432-firing), [4.4](04-video-overlay.md#44-colour-space-conversion) |
| `0x288` | colour space coefficients 2 |  | [4.3.2](04-video-overlay.md#432-firing), [4.4](04-video-overlay.md#44-colour-space-conversion) |
| `0x290` | (not isolated) | no effect on the V1 blend | [4.6](04-video-overlay.md#46-alpha-blending) |
| `0x298` | video window fire | V1 `[31]`, V3 `[30]`, stacking `[20]` | [4.2.1](04-video-overlay.md#421-control-and-flips-0x3d0), [4.3.2](04-video-overlay.md#432-firing), [4.5](04-video-overlay.md#45-colour-keys), [4.8](04-video-overlay.md#48-video-window-3) |
| `0x2A0` | V3 control |  | [4.8](04-video-overlay.md#48-video-window-3) |
| `0x2A4` | V3 address |  | [4.8](04-video-overlay.md#48-video-window-3) |
| `0x2AC` | V3 pitch |  | [4.8](04-video-overlay.md#48-video-window-3) |
| `0x2B0` | V3 window start |  | [4.8](04-video-overlay.md#48-video-window-3) |
| `0x2B4` | V3 window end |  | [4.8](04-video-overlay.md#48-video-window-3) |
| `0x2B8` | V3 fetch count | 16-byte units | [4.7](04-video-overlay.md#47-alpha-stream), [4.8](04-video-overlay.md#48-video-window-3), [12.1](12-errata.md#121-differences-from-the-public-manuals) |
| `0x2D0` | graphics cursor mode | enable, image address, IGA select | [3.5](03-display.md#35-graphics-cursor) |
| `0x2D4` | graphics cursor position |  | [3.5](03-display.md#35-graphics-cursor) |
| `0x2D8` | graphics cursor origin |  | [3.5](03-display.md#35-graphics-cursor) |
| `0x2DC` | graphics cursor background |  | [3.5](03-display.md#35-graphics-cursor), [12.1](12-errata.md#121-differences-from-the-public-manuals) |
| `0x2E0` | graphics cursor foreground |  | [3.5](03-display.md#35-graphics-cursor), [12.1](12-errata.md#121-differences-from-the-public-manuals) |
| `0x2E4` | HI inverse colour |  | [3.4](03-display.md#34-hardware-icon-hi) |
| `0x2E8` | HI FIFO |  | [3.4](03-display.md#34-hardware-icon-hi), [3.6](03-display.md#36-not-covered) |
| `0x2EC` | HI transparent colour |  | [3.4](03-display.md#34-hardware-icon-hi) |
| `0x2F0` | HI control |  | [3.4](03-display.md#34-hardware-icon-hi), [12.2](12-errata.md#122-pitfalls) |
| `0x2F4` | HI address |  | [3.4](03-display.md#34-hardware-icon-hi) |
| `0x2F8` | HI position |  | [3.4](03-display.md#34-hardware-icon-hi), [4.6](04-video-overlay.md#46-alpha-blending) |
| `0x2FC` | HI centre offset |  | [3.4](03-display.md#34-hardware-icon-hi) |
| `0x370` | HQV source start |  | [4.2](04-video-overlay.md#42-hqv) |
| `0x374` | HQV sub-picture start | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x378` | HQV source end |  | [4.2](04-video-overlay.md#42-hqv) |
| `0x37C` | HQV sub-picture end | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x380` | HQV destination start |  | [4.2](04-video-overlay.md#42-hqv), [4.2.2](04-video-overlay.md#422-down-scaling) |
| `0x384` | HQV (unused) | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x388` | HQV destination end |  | [4.2](04-video-overlay.md#42-hqv), [4.2.2](04-video-overlay.md#422-down-scaling) |
| `0x38C` | HQV (unused) | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x394` | HQV (unused) | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x3B0` | HQV horizontal down-scaling |  | [4.2](04-video-overlay.md#42-hqv), [4.2.2](04-video-overlay.md#422-down-scaling) |
| `0x3B4` | HQV vertical down-scaling |  | [4.2](04-video-overlay.md#42-hqv), [4.2.2](04-video-overlay.md#422-down-scaling) |
| `0x3B8` | HQV background colour |  | [4.2](04-video-overlay.md#42-hqv) |
| `0x3CC` | HQV destination end (copy) | required | [4.2](04-video-overlay.md#42-hqv), [4.2.3](04-video-overlay.md#423-hqv-hang), [12.2](12-errata.md#122-pitfalls) |
| `0x3D0` | HQV control | format, flips, status | [4.2](04-video-overlay.md#42-hqv), [4.2.1](04-video-overlay.md#421-control-and-flips-0x3d0), [4.2.3](04-video-overlay.md#423-hqv-hang) |
| `0x3D4` | HQV source luma address |  | [4.2](04-video-overlay.md#42-hqv), [4.2.1](04-video-overlay.md#421-control-and-flips-0x3d0) |
| `0x3D8` | HQV source chroma address |  | [4.2](04-video-overlay.md#42-hqv), [4.2.1](04-video-overlay.md#421-control-and-flips-0x3d0) |
| `0x3E0` | HQV (unused) | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x3E4` | HQV (unused) | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x3E8` | HQV (unused) | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x3EC` | HQV destination 0 |  | [4.2](04-video-overlay.md#42-hqv), [4.3](04-video-overlay.md#43-video-window-1) |
| `0x3F0` | HQV destination 1 |  | [4.2](04-video-overlay.md#42-hqv), [4.3](04-video-overlay.md#43-video-window-1) |
| `0x3F4` | HQV destination pitch |  | [4.2](04-video-overlay.md#42-hqv), [4.3](04-video-overlay.md#43-video-window-1) |
| `0x3F8` | HQV source pitch |  | [4.2](04-video-overlay.md#42-hqv) |
| `0x3FC` | HQV destination 2 |  | [4.2](04-video-overlay.md#42-hqv), [4.3](04-video-overlay.md#43-video-window-1) |
| `0x1CC` | HQV (unused) | left at 0 | [4.2](04-video-overlay.md#42-hqv) |
| `0x200`–`0x3FF` | video display range |  | [1.3](01-device.md#13-mmio-window) |
| `0x1200`–`0x1208` | V1 gamma table | not used | [4.10](04-video-overlay.md#410-not-covered) |
| `0x120C` | HI inverse colour 2 |  | [3.4](03-display.md#34-hardware-icon-hi) |
| `0x1200`–`0x13FF` | second video register space |  | [1.3](01-device.md#13-mmio-window) |

## A.3 Command regulator and status (`0x400`–`0x4FF`, `0x326C`)

| Register | Name | Use | Sections |
|---|---|---|---|
| `0x400` | engine status | 2D, 3D, CR and decoder busy bits | [1.3](01-device.md#13-mmio-window), [2.2](02-initialization.md#22-hparatype-feh), [5.1](05-2d-engine.md#51-programming-model), [5.6](05-2d-engine.md#56-mono-expansion-from-host-data), [5.10](05-2d-engine.md#510-hangs), [6.3](06-command-submission.md#63-engine-status-0x400), [6.5](06-command-submission.md#65-fetching-a-command-buffer), [9.7](09-3d-pipeline.md#97-fragment-operations), [10.7](10-pixel-shader.md#107-release-bits), [11.1](11-video-decoding.md#111-feeding-the-decoder), [11.8](11-video-decoding.md#118-codec-mode-and-engine-reset), [11.10](11-video-decoding.md#1110-status-bits), [11.11](11-video-decoding.md#1111-hangs), [12.2](12-errata.md#122-pitfalls) |
| `0x41C` | CR parameter type | HParaType `10h`/`11h` | [6.1](06-command-submission.md#61-mmio-ports), [6.2](06-command-submission.md#62-command-regulator-setup), [6.4](06-command-submission.md#64-command-stream-format), [6.5](06-command-submission.md#65-fetching-a-command-buffer), [6.7](06-command-submission.md#67-fences), [12.2](12-errata.md#122-pitfalls) |
| `0x420` | CR parameter data |  | [6.1](06-command-submission.md#61-mmio-ports), [6.2](06-command-submission.md#62-command-regulator-setup), [6.5](06-command-submission.md#65-fetching-a-command-buffer), [12.2](12-errata.md#122-pitfalls) |
| `0x43C` | 3D parameter type |  | [2.1](02-initialization.md#21-summary), [2.2](02-initialization.md#22-hparatype-feh), [2.5](02-initialization.md#25-cr-setting-through-the-3d-port), [2.6](02-initialization.md#26-order), [6.1](06-command-submission.md#61-mmio-ports), [6.2](06-command-submission.md#62-command-regulator-setup), [6.4](06-command-submission.md#64-command-stream-format), [6.5](06-command-submission.md#65-fetching-a-command-buffer), [9](09-3d-pipeline.md), [9.3](09-3d-pipeline.md#93-vertices-and-primitives), [12.2](12-errata.md#122-pitfalls) |
| `0x440` | 3D parameter data |  | [2.1](02-initialization.md#21-summary), [2.2](02-initialization.md#22-hparatype-feh), [2.5](02-initialization.md#25-cr-setting-through-the-3d-port), [2.6](02-initialization.md#26-order), [6.1](06-command-submission.md#61-mmio-ports), [6.2](06-command-submission.md#62-command-regulator-setup), [6.5](06-command-submission.md#65-fetching-a-command-buffer), [9](09-3d-pipeline.md), [9.3](09-3d-pipeline.md#93-vertices-and-primitives), [12.2](12-errata.md#122-pitfalls) |
| `0x444` | fetch status | paused `[31]` | [6.5](06-command-submission.md#65-fetching-a-command-buffer) |
| `0x45C` | fetch stop address |  | [6.5](06-command-submission.md#65-fetching-a-command-buffer) |
| `0x464` | fetch start address |  | [6.5](06-command-submission.md#65-fetching-a-command-buffer) |
| `0x494` | fence queue, peek |  | [8.3](08-interrupts-dma.md#83-fence-interrupt), [12.2](12-errata.md#122-pitfalls) |
| `0x49C` | fence queue, pop |  | [8.3](08-interrupts-dma.md#83-fence-interrupt), [12.2](12-errata.md#122-pitfalls) |
| `0x400`–`0x4FF` | command regulator range |  | [1.3](01-device.md#13-mmio-window) |
| `0x326C` | engine wait | inside an H5 block | [6.4](06-command-submission.md#64-command-stream-format), [11.1](11-video-decoding.md#111-feeding-the-decoder) |

## A.4 Video decoder (`0xC00`–`0xDFF`)

| Register | Name | Use | Sections |
|---|---|---|---|
| `0xC00` | picture / slice type |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2), [11.11](11-video-decoding.md#1111-hangs) |
| `0xC0C` | codec mode |  | [11.3](11-video-decoding.md#113-h264-commands-for-one-picture), [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.8](11-video-decoding.md#118-codec-mode-and-engine-reset), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC10` | engine setup | written 0 | [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC14` | engine setup | written 0 | [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC20` | engine setup | written 0 | [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC24` | engine setup | written 0 | [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC10`–`0xC3C` | engine setup | written 0 | [11.3](11-video-decoding.md#113-h264-commands-for-one-picture) |
| `0xC44` | reference luma address | slot `[3:0]` | [11.5](11-video-decoding.md#115-h264-references), [11.9](11-video-decoding.md#119-mpeg-2), [11.12](11-video-decoding.md#1112-not-covered) |
| `0xC48` | reference chroma address |  | [11.5](11-video-decoding.md#115-h264-references), [11.9](11-video-decoding.md#119-mpeg-2), [11.12](11-video-decoding.md#1112-not-covered) |
| `0xC4C` | reference motion vectors | MPEG-2: forward reference luma | [11.2](11-video-decoding.md#112-surfaces-and-buffers), [11.5](11-video-decoding.md#115-h264-references), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC50` | reference lists | MPEG-2: forward reference chroma | [11.5](11-video-decoding.md#115-h264-references), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC54` | motion vectors, current picture | MPEG-2: backward reference luma | [11.2](11-video-decoding.md#112-surfaces-and-buffers), [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC58` | backward reference chroma | MPEG-2 only | [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC5C` | row buffer |  | [11.2](11-video-decoding.md#112-surfaces-and-buffers), [11.4](11-video-decoding.md#114-h264-picture-and-slice-state) |
| `0xC68` | start-up write | MPEG-2, not isolated | [11.12](11-video-decoding.md#1112-not-covered) |
| `0xC6C` | picture size and pitch |  | [11.2](11-video-decoding.md#112-surfaces-and-buffers), [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xC9C` | MPEG-2 trailer |  | [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xCA0` | H.264 picture width |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xCA4` | padding register |  | [11.1](11-video-decoding.md#111-feeding-the-decoder), [11.7](11-video-decoding.md#117-h264-slice-data), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xCAC` | weighted prediction offsets |  | [11.6](11-video-decoding.md#116-h264-direct-prediction-and-weights) |
| `0xCB0` | weighted prediction weights |  | [11.6](11-video-decoding.md#116-h264-direct-prediction-and-weights) |
| `0xCD0` | auxiliary buffer |  | [11.2](11-video-decoding.md#112-surfaces-and-buffers), [11.4](11-video-decoding.md#114-h264-picture-and-slice-state) |
| `0xCD4` | output luma address |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xCD8` | output chroma address |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xD18` | slice QP |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state) |
| `0xD1C` | scaling matrix select |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state) |
| `0xD20` | scaling matrix data |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state) |
| `0xD80` | MPEG-2 matrix select |  | [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xD84` | MPEG-2 matrix data |  | [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xD90` | picture control | reset `[31]`, macroblock count (MPEG-2) | [11.3](11-video-decoding.md#113-h264-commands-for-one-picture), [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.8](11-video-decoding.md#118-codec-mode-and-engine-reset), [11.9](11-video-decoding.md#119-mpeg-2), [11.11](11-video-decoding.md#1111-hangs), [12.2](12-errata.md#122-pitfalls) |
| `0xD94` | picture flags |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2), [11.11](11-video-decoding.md#1111-hangs) |
| `0xD98` | slice flags |  | [11.3](11-video-decoding.md#113-h264-commands-for-one-picture), [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2), [11.11](11-video-decoding.md#1111-hangs) |
| `0xD9C` | MPEG-2 slice length | no effect for H.264 | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state), [11.9](11-video-decoding.md#119-mpeg-2), [11.11](11-video-decoding.md#1111-hangs) |
| `0xDA0` | bitstream port | H4 target | [11.1](11-video-decoding.md#111-feeding-the-decoder), [11.7](11-video-decoding.md#117-h264-slice-data), [11.9](11-video-decoding.md#119-mpeg-2) |
| `0xDA4` | co-located list map | temporal direct | [11.6](11-video-decoding.md#116-h264-direct-prediction-and-weights) |
| `0xDA8` | temporal direct scale |  | [11.6](11-video-decoding.md#116-h264-direct-prediction-and-weights) |
| `0xDB0` | current picture order count |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state) |
| `0xDF0` | (no effect) |  | [11.4](11-video-decoding.md#114-h264-picture-and-slice-state) |
| `0xDFC` | bitstream word valid bits |  | [11.7](11-video-decoding.md#117-h264-slice-data) |
| `0xC00`–`0xDFF` | decoder range |  | [1.3](01-device.md#13-mmio-window), [11](11-video-decoding.md) |

## A.5 DMA (`0xE00`–`0xFFF`, `0x2E00`–`0x2FFF`)

| Register | Name | Use | Sections |
|---|---|---|---|
| `0xE00` | MR0 | mode | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE04` | CSR0 | command and status | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE20` | MARL0 | memory address | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE24` | MARH0 | memory address, high | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE28` | DAR0 | VRAM address | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE2C` | DQWCR0 | count in 16-byte units | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE30` | TMR0 | tile mode | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE34` | DPRL0 | descriptor pointer | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE38` | DPRH0 | descriptor pointer, high | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xF34` | PMR0 | pitch mode | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `0xE00`–`0xFFF` | DMA range |  | [1.3](01-device.md#13-mmio-window) |
| `0x2E00`–`0x2FFF` | second DMA register space | the channel registers again at + `0x2000` | [1.3](01-device.md#13-mmio-window), [8.4](08-interrupts-dma.md#84-dma-engine) |

## A.6 VGA-style registers

| Register | Name | Use | Sections |
|---|---|---|---|
| `0x83C4`–`0x83C5` | sequencer index / data | I/O ports `0x3C4`/`0x3C5`; `SRxx` below | [1.3](01-device.md#13-mmio-window) |
| `0x83C6`–`0x83C9` | DAC (palette) ports | I/O ports `0x3C6`–`0x3C9` | [1.3](01-device.md#13-mmio-window), [3.1](03-display.md#31-primary-surface) |
| `0x83D4`–`0x83D5` | CRT controller index / data | I/O ports `0x3D4`/`0x3D5`; `CRxx` below | [1.3](01-device.md#13-mmio-window) |
| `SR15` | primary depth |  | [3.1](03-display.md#31-primary-surface) |
| `SR16` | display FIFO |  | [3.2](03-display.md#32-iga1-display-fifo) |
| `SR17` | display FIFO |  | [3.2](03-display.md#32-iga1-display-fifo) |
| `SR18` | display FIFO |  | [3.2](03-display.md#32-iga1-display-fifo) |
| `SR1A` | palette select |  | [3.1](03-display.md#31-primary-surface), [6.5](06-command-submission.md#65-fetching-a-command-buffer) |
| `SR1B` | palette select |  | [3.1](03-display.md#31-primary-surface) |
| `SR1C` | fetch count |  | [3.1](03-display.md#31-primary-surface), [12.2](12-errata.md#122-pitfalls) |
| `SR1D` | fetch count, high bits |  | [3.1](03-display.md#31-primary-surface), [12.2](12-errata.md#122-pitfalls) |
| `SR22` | display FIFO |  | [3.2](03-display.md#32-iga1-display-fifo) |
| `SR2E` | PCI master / DMA clock gate |  | [8.4](08-interrupts-dma.md#84-dma-engine) |
| `SR3F` | engine clock gates |  | [1.4](01-device.md#14-engines-and-clocks), [2.1](02-initialization.md#21-summary), [2.4](02-initialization.md#24-clock-gates-sr3f), [2.5](02-initialization.md#25-cr-setting-through-the-3d-port), [2.8](02-initialization.md#28-not-covered), [5.1](05-2d-engine.md#51-programming-model), [6.2](06-command-submission.md#62-command-regulator-setup) |
| `SR57` | display FIFO extension |  | [3.2](03-display.md#32-iga1-display-fifo) |
| `SR68` | S.L. area size |  | [7.1](07-memory.md#71-memory-locations) |
| `SR6A` | GART table address |  | [7.2](07-memory.md#72-gart-sf) |
| `SR6B` | GART table address |  | [7.2](07-memory.md#72-gart-sf) |
| `SR6C` | GART table address, write protect |  | [7.2](07-memory.md#72-gart-sf) |
| `SR6D` | S.L. area base |  | [7.1](07-memory.md#71-memory-locations) |
| `SR6E` | S.L. area base |  | [7.1](07-memory.md#71-memory-locations) |
| `SR6F` | GART cache flush |  | [7.2](07-memory.md#72-gart-sf) |
| `CR0C` | start address |  | [3.1](03-display.md#31-primary-surface) |
| `CR0D` | start address |  | [3.1](03-display.md#31-primary-surface) |
| `CR11` | vertical sync control |  | [3.1](03-display.md#31-primary-surface), [8.2](08-interrupts-dma.md#82-vertical-sync), [12.2](12-errata.md#122-pitfalls) |
| `CR13` | pitch |  | [3.1](03-display.md#31-primary-surface) |
| `CR32` | real-time flipping |  | [3.1](03-display.md#31-primary-surface), [12.2](12-errata.md#122-pitfalls) |
| `CR33` | gamma |  | [3.1](03-display.md#31-primary-surface) |
| `CR34` | start address |  | [3.1](03-display.md#31-primary-surface) |
| `CR35` | pitch, high bits |  | [3.1](03-display.md#31-primary-surface) |
| `CR48` | start address, high bits |  | [3.1](03-display.md#31-primary-surface) |

## A.7 Parameter types (HParaType) written through `0x41C`/`0x420`, `0x43C`/`0x440` or H2/H3 blocks

| Type / sub-address | Name | Use | Sections |
|---|---|---|---|
| `01h` / `00h`–`01h` | enable settings 1 and 2 | colour write, pixel shader, depth, stencil, blending, alpha test | [9.5](09-3d-pipeline.md#95-enables) |
| `01h` / `02h` | colour read cache | no effect on blending | [9.7](09-3d-pipeline.md#97-fragment-operations) |
| `01h` / `10h`–`13h` | depth/stencil buffer | address, pitch, format, function | [9.6](09-3d-pipeline.md#96-depth-and-stencil) |
| `01h` / `1Eh`–`20h` | Z clip | far, near | [9.2](09-3d-pipeline.md#92-windows-scissor-and-guard-band) |
| `01h` / `23h`–`26h` | stencil | reference, masks, function and operations per face | [9.6](09-3d-pipeline.md#96-depth-and-stencil) |
| `01h` / `33h` | alpha test |  | [9.7](09-3d-pipeline.md#97-fragment-operations) |
| `01h` / `34h`–`3Fh` | blending | equations, constant colours and alphas | [9.7](09-3d-pipeline.md#97-fragment-operations) |
| `01h` / `50h`–`53h` | render target | address, layout, format and pitch, ROP and write mask | [9.1](09-3d-pipeline.md#91-render-target), [9.7](09-3d-pipeline.md#97-fragment-operations) |
| `01h` / `80h`–`83h` | colour window, scissor |  | [9.2](09-3d-pipeline.md#92-windows-scissor-and-guard-band) |
| `01h` / `88h`–`89h` | guard band |  | [9.2](09-3d-pipeline.md#92-windows-scissor-and-guard-band) |
| `01h` / `90h`–`9Ah` | pixel shader program configuration |  | [10.1](10-pixel-shader.md#101-overview), [10.6](10-pixel-shader.md#106-program-configuration-01h-90h9ah) |
| `02h` / `00h`–`36h` | texture stage and sample stage *n* | address, size, format, filters, wrap, border | [9.8](09-3d-pipeline.md#98-textures) |
| `02h` / `FEh` | texture coordinate setup |  | [9.8](09-3d-pipeline.md#98-textures) |
| `03h` | program and constant upload | `0x20030000`, `0x21030000`, `0x22030000`; tables of the full reset | [10.1](10-pixel-shader.md#101-overview), [2.7](02-initialization.md#27-full-reset-optional) |
| `04h` / `00h`–`29h` | vertex layout and primitive setup |  | [9.3](09-3d-pipeline.md#93-vertices-and-primitives) |
| `04h` / `40h`–`52h` | viewport scale, offset and clamp |  | [9.4](09-3d-pipeline.md#94-screen-coordinates) |
| `10h` / `02h` | read-back setting | written before the first 3D use | [2.5](02-initialization.md#25-cr-setting-through-the-3d-port), [6.2](06-command-submission.md#62-command-regulator-setup) |
| `10h` / `60h`–`68h` | command buffer fetch | start, end, stop, trigger | [6.5](06-command-submission.md#65-fetching-a-command-buffer), [7.2](07-memory.md#72-gart-sf) |
| `10h` / `74h` | command queue FIFO thresholds |  | [6.2](06-command-submission.md#62-command-regulator-setup) |
| `11h` / `04h`–`07h` | fence | address, ID, mode | [6.7](06-command-submission.md#67-fences), [8.3](08-interrupts-dma.md#83-fence-interrupt) |
| `FEh` / `00h` | general texture attributes | bit 2 required for 16-bit depth | [2.1](02-initialization.md#21-summary), [2.2](02-initialization.md#22-hparatype-feh), [2.3](02-initialization.md#23-what-the-hardware-does-not-reset) |
| `FEh` / `0Bh` | (hazard) | writing it hangs the engine | [2.2](02-initialization.md#22-hparatype-feh) |
