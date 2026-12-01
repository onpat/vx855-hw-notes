# Appendix B. Example software configuration

This appendix is informative. It describes one software configuration that
ran on the test system ([0.3](00-introduction.md#03-how-the-information-was-obtained))
and how it divides the hardware between its parts. It is an example, not a
requirement: the chapters do not depend on it. Unlike the rest of this
document, it names software, because the choices are easier to follow that
way. The interfaces between the parts are still out of scope.

## B.1 Parts

| Part | Hardware it drives | Chapters |
|---|---|---|
| Kernel DRM/KMS driver (Linux 6.1, derived from the OpenChrome DRM driver) | All of it. Display, cursors and overlay planes; the command regulator, fences and interrupts; DMA; video memory. It checks and submits the command streams of the user-space parts | [2](02-initialization.md)–[8](08-interrupts-dma.md) |
| X server (X.Org 21.1) with an EXA acceleration driver | 2D engine, V1 overlay (Xv) | [5](05-2d-engine.md), [4](04-video-overlay.md) |
| Mesa Gallium driver (OpenGL 2.0, OpenGL ES 2.0) | 3D engine and pixel shader | [9](09-3d-pipeline.md), [10](10-pixel-shader.md) |
| VA-API driver | Video decoder (H.264, MPEG-2) | [11](11-video-decoding.md) |
| Dedicated video player (no X server) | Overlay planes, alpha stream, graphics cursor, through the kernel driver | [4](04-video-overlay.md), [3](03-display.md) |

Only the kernel driver touches registers. The 2D engine, the 3D engine and
the decoder are fed through the one command ring of the command regulator
([6.5](06-command-submission.md#65-fetching-a-command-buffer)), on which the
kernel driver serialises the streams of all processes. The kernel driver
initialises the 3D engine ([Chapter 2](02-initialization.md)) once, before
the first 3D stream.

## B.2 Kernel driver

- **Display.** One IGA1 output, 1024 × 768, 32 bits per pixel for the
  desktop. Page flips take effect at the next frame
  ([3.1](03-display.md#when-a-new-start-address-takes-effect)), timed by the
  vertical sync interrupt ([8.2](08-interrupts-dma.md#82-vertical-sync)).
- **Planes.** Besides the primary, the driver offers four planes: an ARGB
  cursor (the Hardware Icon, [3.4](03-display.md#34-hardware-icon-hi)), the
  video overlay (HQV and V1, NV12 and YUYV, scaled by the hardware), the
  alpha stream (one byte of alpha per pixel,
  [4.7](04-video-overlay.md#47-alpha-stream)) and the graphics cursor (2 bits
  per pixel, [3.5](03-display.md#35-graphics-cursor)), which replaces the ARGB
  cursor while the alpha stream is in use. V3 is not used.
- **Completion.** Each submission ends with a mode 5 fence
  ([6.7](06-command-submission.md#67-fences)). Interrupting fences (mode 7,
  [8.3](08-interrupts-dma.md#83-fence-interrupt)) are used only while a
  process waits for a fence, so that ordinary submissions raise no
  interrupt.
- **DMA.** Transfers between system memory and VRAM for uploads and
  read-back ([8.4](08-interrupts-dma.md#84-dma-engine)), with the completion
  interrupt.
- **Video memory.** All 128 MiB of VRAM is managed as one pool; buffers that
  do not fit are moved out to system memory. The command ring is in VRAM
  (location S.L., [6.5](06-command-submission.md#65-fetching-a-command-buffer));
  the GART is not used. The command regulator fetched command buffers both
  from VRAM and through the GART ([7.2](07-memory.md#72-gart-sf)), and VRAM
  was chosen because it is simpler and was fast enough. A ring in system
  memory through the GART has not been tried in this configuration.

## B.3 X server

- 2D acceleration through EXA: solid fill, copy, and Composite with the Src
  operator between pictures of the same layout, all with the 2D engine.
  The operations are collected (up to 64) into one command stream and
  submitted when the server is about to wait for clients, so that the CPU
  does not wait for each operation. In x11perf, filling 10 × 10 rectangles
  went from 29,000 to 415,000 per second when operations were batched
  instead of being executed and waited for one at a time.
- Glyphs and other blending operations are drawn by the CPU.
- Pixmaps in VRAM are shared with OpenGL clients and the VA-API driver
  (DRI3); buffer swaps are synchronised to vertical sync (Present).
- Xv uses the video overlay plane. The overlay is placed with the primary
  colour key ([4.5](04-video-overlay.md#45-colour-keys)), so windows above the
  video hide it. The key is cleared when the video stops, so that the next
  user of the overlay does not inherit it
  ([12.2](12-errata.md#122-pitfalls)).
- The pointer is drawn by software in this configuration (the X driver's
  `SWCursor` option is set). With `SWCursor` set to false, the X server shows
  the pointer on the ARGB cursor plane instead ([3.4](03-display.md#34-hardware-icon-hi));
  on the test system the pointer was shown and followed the mouse.

## B.4 OpenGL

The 3D engine has no vertex processing, so the Gallium driver transforms
vertices on the CPU and sends screen-space vertices inline in the command
stream ([9.3](09-3d-pipeline.md#93-vertices-and-primitives)). Shaders are
compiled to the pixel shader instruction set of [Chapter 10](10-pixel-shader.md).

Two builds of the driver are installed side by side. They differ only in how
the CPU runs vertex shaders:

| Build | Vertex shaders | Used by |
|---|---|---|
| Interpreter | interpreted | Default: desktop toolkits, the web browser, compositors |
| LLVM | compiled to x86 code | Listed 3D applications (games, benchmarks), chosen per executable by a Mesa configuration file |

On the test system, a mesh benchmark took 24 ms per frame with the LLVM
build and 56 ms with the interpreter, and a simple spinning-gears demo ran at
243–278 frames per second instead of 61–63. The interpreter is the default
because it avoids loading the large LLVM library into every program that
uses OpenGL only for drawing a user interface.

## B.5 Video playback

The decoder is limited by memory bandwidth (the test system has DDR2-667
memory shared with the CPU and the display). Everything else that reads
memory during playback slows it down: the primary's scan-out, the alpha
stream ([4.7](04-video-overlay.md#cost)), copies. The configuration therefore
avoids copying decoded pictures. Decoded pictures are NV12 surfaces in VRAM
(pitch = width rounded up to 32 bytes, chroma plane directly after the luma
plane), which the overlay can show without conversion
([4.2](04-video-overlay.md#42-hqv)).

### B.5.1 Without the X server: dedicated player

Full-screen playback uses a dedicated player that runs without the X server
and owns the display:

1. libavcodec decodes through the VA-API driver into VRAM surfaces.
2. Each surface is exported as a buffer and shown directly on the overlay
   plane. The CPU does not touch the pixels. The kernel driver waits for the
   decoder to finish a picture before the overlay shows it.
3. During playback the primary is switched to a black 8 bits per pixel
   picture, which lowers its scan-out to a quarter of the 32-bit desktop
   (about 47 instead of 189 MB/s at 1024 × 768, 60 Hz).
4. An optional on-screen menu is drawn on a 16 bits per pixel primary with
   the 2D engine, and its translucency comes from the alpha stream plane,
   drawn with the 2D engine in 8 bits per pixel
   ([5.9](05-2d-engine.md#59-8-bits-per-pixel)). The pointer uses the
   graphics cursor plane, because the ARGB cursor cannot be used together
   with the alpha stream ([3.4](03-display.md#interactions)). Opening and
   closing the menu during 1080p24 playback dropped no frames.
5. Surfaces are allocated when the decoder first uses them, not all at once.
   A decoder library may ask for 20 or more 1080p surfaces (about 3 MB each);
   allocating them all made the memory manager move surfaces in and out of
   VRAM during playback and stalled the decoder for 100–300 ms at a time.

Results with a 1920 × 1080 H.264 High profile stream with B pictures, shown
scaled on the 1024 × 768 display:

| Frame rate | Frames shown | CPU load |
|---|---|---|
| 24 fps | all | 8 % |
| 30 fps | 98.4–99.8 % (frames dropped only in the most complex scenes, where the decoder alone reaches 30.4–31.0 fps) | 10.5 % |
| 30 fps with the 32-bit desktop left on the primary | 95.4 % | 12.3 % |

1280 × 720 at 24 and 30 fps played without dropped frames.

The frames dropped at 30 fps are probably a limit of the memory speed. The
VX855 supports DDR2-800 (SPM, "VX855 and VX875 Feature Comparison Table"),
but the test system runs its memory as DDR2-667 (DRAM clock 333 MHz, D0F3
`Rx90[2:0] = 101b`). Several measurements show that the decoder is limited by
memory bandwidth rather than by the size of the bitstream:

- The time per picture grew with the number of reference pictures, not with
  the number of bits: B pictures, with two references, took about 50 % longer
  than I and P pictures although they were the smallest.
- A picture pitch of 2048 bytes made decoding of 1920 × 1080 about 28 %
  slower than a pitch of 1920 bytes.
- Other memory readers slowed decoding: leaving the 32-bit desktop on the
  primary raised the dropped frames above (95.4 % instead of 98.4–99.8 %
  shown), and so did the alpha stream ([4.7](04-video-overlay.md#cost)).

DDR2-800 gives 20 % more peak bandwidth than DDR2-667, and the most complex
scenes missed 30 fps by only a few percent, so faster memory would likely
remove the drops. This was not tested: the test system's memory was not run
at 400 MHz.

### B.5.2 Under the X server

- A VA-API client that presents through the X server (for example the
  GStreamer VA-API video sink) has its decoded surface shown on the Xv
  overlay without a copy: the surface is handed to the X server as a shared
  pixmap, and the X server puts it on the overlay plane. 1280 × 720 at
  60 fps played without dropped frames.
- Clients that only produce YUV images in system memory use Xv as usual;
  the X server copies the image into an overlay buffer.
- The web browser (WebKitGTK) decodes `<video>` with the VA-API driver,
  imports the decoded surface into OpenGL ES as a texture, composites the
  page with the 3D engine, and hands the result to the X server as a shared
  pixmap that the 2D engine copies to the screen. 1280 × 720 at 30 fps
  played without dropped frames. This path copies every frame and runs the
  3D engine, so it is slower than the overlay paths: 1920 × 1080 reached
  about 16 frames per second.
