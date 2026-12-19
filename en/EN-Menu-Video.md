# Video

← [EN-Menu](EN-Menu)

The output rows come first, then the rest sits indented under green group
headings (*Rendering*, *Picture*, *Display effects*, *Extended modes*). They are
headings, not submenus: every value shows at once (since 1.1.7; before, one flat
list).

| Row | Values | Applied |
|---|---|---|
| **Mode** | `640x480`, `720x480`, `720x576` at 50/60 Hz, at 378 MHz also at 90/75 Hz; `800x600`, `1024x768` and the 16:9 modes at the CPU clocks that can produce them (see below) | reboot |
| **HDMI** › | submenu (only while the output is HDMI) | live, with preview |
| **VGA** › | submenu (only while the output is VGA) | Colour: reboot; PWM phase and Colour depth: live preview |
| **TFT panel** › | submenu (TFT builds only) | reboot; *Brightness* — immediate |
| **Screen position** | `Even (48/192/48)`, `Middle (60/192/36)`, `Full top (64/192/32)` (288-line modes on Pentagon-raster machines) | live |
| **V-Sync** | `Yes` / `No` | persist only |
| **Frame skip** | `Yes` / `No` (default `No`) | immediate |
| *Rendering* | | |
| **Render type** | `Standard`, `Snow effect` | live |
| **Render border** | `Yes` / `No` | live |
| **Render paper** | `Yes` / `No` | live |
| *Picture* | | |
| **Palette** | `Pulsar`, `Alone`, `Grayscale`, `Mars`, `Ocean` | live, with preview |
| **Clash fix** | `Yes` / `No` (since 1.1.7) | live, with preview |
| **Remaster** | `Off`, `Tones` (since 1.1.7) | live, with preview |
| **De-dither** | `Yes` / `No` (since 1.1.7) | live, with preview |
| **TV soft** | `Yes` / `No` (since 1.1.7) | live, with preview |
| *Display effects* | | |
| **Scanlines** | `Off`, `1 Darkest` … `4 Lightest` | live, with preview |
| **CRT filter** | `Off`, `Soft`, `Medium`, `Strong`, `Grille soft`, `Grille med`, `Grille hard` | live, with preview |
| *Extended modes* | | |
| **Gigascreen** | `Off`, `On`, `Auto` | needs memory |
| **ULA+** | `Yes` / `No` | live |
| **Timex Gfx mode** | `Yes` / `No` | live |
| **DMA** | `Off`, `Z80 DMA`, `zxnDMA` | needs memory |
| **16col (Pentagon)** | `Yes` / `No` | live |

## Mode

The VGA/HDMI output modes. The mode is read once at start, so the menu asks for
a reboot.

Since 1.0.10 every row of the list reads `<W>x<H> @<Hz> <clock> Bx<n> <aspect>`,
for example `640x480 @90 D1.0 Bx2 4:3` at 378 MHz on a PIO build:

* `@<Hz>` is the display refresh.
* The clock field is the setting of the active video backend at the staged CPU
  clock:
  * **PIO:** `D…` is the state-machine divider; on VGA it accounts for the
    four sub-samples per pixel when PWM is running.
  * **HSTX HDMI:** `H/…` is the CPU-to-HSTX clock divider.
  * **HSTX VGA:** `K…` is the number of HSTX cycles per pixel.

  A dash in place of the number (`D-`, `H/-`, `K-`) means that the mode cannot
  be generated.
* `Bx<n>` is the scale: output pixels per framebuffer pixel (`Bx2` for the
  classic modes, `Bx1.5` … `Bx4` for the new ones).
* The aspect is `4:3` or `16:9`.

When the pane is too narrow, the spaces between the fields are dropped. The
collapsed **Mode** row shows only `<W>x<H> @<Hz> Bx<n>`. The TV and TFT builds
list only the four standard modes.

A staged mode stays visible when the CPU clock is changed, with the clock it
needs appended to the clock field (e.g. `D1.0@378`); the combination is resolved
when applying settings.

Two safety nets:

* **Black-screen rollback.** A rollback record is written before the change: if
  the new mode produces no picture, the firmware reverts to the previous one. Since
  1.1.6 this also holds when the new mode crashes or hangs the boot
  before its confirm dialog: the next boot restores the old mode before video starts
  (before, every boot retried the new one — an endless black screen).
* **Memory check.** The main framebuffer of `720x576` is 104,040 bytes **in one
  contiguous block** (against 77,120 for `640x480`). If that does not fit, the
  menu first offers to give up Gigascreen (which frees its previous-frame buffer),
  and if that is still not enough it reverts the mode with a "Not enough RAM for
  720x576" note. Should such a mode have been persisted earlier and fail to come
  up, the firmware downgrades it to the `640x480` sibling of the same refresh at
  boot and says so.

On main after 1.0.7, base **PIO VGA** modes use the 1.0.6 timings again;
HSTX VGA retains its own timings. The 720-wide **HDMI** modes use 832-pixel
lines with adjusted frame line counts to improve audio compatibility with
HDMI→VGA converters. Active width remains 720 pixels. Current timings are
shown in *Help → Speed test → Video*.

### The 90/75 Hz modes

Four "fast" modes: the same geometries at a 37.8 MHz pixel clock instead of 25.2 —
the same 800 pixels per line, the same line count, and a refresh exactly 1.5x
higher (90.17 Hz for `640x480 @90`, 73-75 Hz for the rest).

* **Only at a CPU clock of 378 MHz.** At other clocks new fast-mode choices
  are hidden; an already staged mode remains visible until settings are applied.
* **On HSTX builds, HDMI only.** The VGA path uses a 126 MHz HSTX clock and
  cannot generate the required 37.8 MHz pixel clock. PIO builds offer these modes
  on both outputs.
* **V-Sync is forced off with them**: one emulated frame is paced per display
  frame, so at 90/75 Hz the Spectrum would run 50% fast.
* Whether a monitor accepts 90 Hz is up to the monitor; the safety net is the same
  black-screen rollback as for every other mode.

### 800x600, 1024x768 and the 16:9 modes

New in 1.0.10. The framebuffer is scaled by `Bx` and centred; whatever of the
output the scaled picture does not cover is black. The 16:9 modes put a 4:3
picture between bars, so a 16:9 screen shows it with the correct shape.

| Mode | Picture | HDMI, PIO build | HDMI, HSTX build | VGA, PIO build |
|---|---|---|---|---|
| `800x600` `Bx2` | the full-border 360x288 frame | 378, 504, 540 MHz | 252, 378, 504, 540 MHz | any clock, 60 Hz |
| `800x600` `Bx3` | the centre 264x200: paper and a thin border | 378, 504, 540 MHz | 252, 378, 504, 540 MHz | any clock, 60 Hz |
| `1024x768` `Bx3` | the whole 320x240 frame as 960x720 | 504 (50 Hz), 540 (59 Hz) | 252, 378, 504 (50 Hz), 540 (59 Hz) | any clock, 60 Hz |
| `1024x768` `Bx4` | the centre 256x192, no border | 504 (50 Hz), 540 (59 Hz) | 252, 378, 504 (50 Hz), 540 (59 Hz) | any clock, 60 Hz |
| `720x576 @50` `16:9` | the 360x288 frame ×1.5 in the centre 540 pixels, with a 16:9 AVI InfoFrame | — | any clock | — |
| `1280x720 @50` | the 320x240 frame ×3 (960x720), 160-pixel bars | 504, 540 | 252, 378, 504, 540 | — |
| `1280x720 @60` | the same | — | 378 only | — |
| `1440x576 @50` | the 360x288 frame ×3 across, ×2 down (CEA VIC 30 at 540 MHz) | 504, 540 | 252, 504, 540 | — |
| `1440x480 @60` | the 360x240 frame ×3 across, ×2 down (CEA VIC 15 at 540 MHz) | 504, 540 | 252, 504, 540 | — |

* **Each mode is listed only at the CPU clocks that can produce its pixel
  clock.** Set *Options → Overclock → CPU frequency* first (see
  [EN-Menu-Options](EN-Menu-Options)), then pick the mode. If the clock is
  changed afterwards to one the staged mode cannot run, the later change wins:
  the mode reverts to `640x480 @60` with "This mode needs CPU … MHz" (or, if the
  mode was the later change, the CPU clock is set for it).
* **HSTX builds:** the hardware TMDS encoder of the release `-HSTX` images runs
  these modes on HDMI; the HSTX VGA output offers none of them.
* **VGA** (PIO builds) runs `800x600` and `1024x768` as VESA 60 Hz timings at any
  CPU clock; the 16:9 modes are HDMI only.
* **V-Sync is forced off** with `1024x768` at 540 MHz (59 Hz), `1280x720 @60`,
  `1440x480 @60` and every one of these modes on VGA: the display does not run at
  50 Hz there.

The **Alt+Ctrl+Home / Alt+Ctrl+End** hot keys, which switched the output to
`640x480 @60` / `@50`, are gone in 1.0.9: pick the mode with the **Mode** row.

## Screen position

New in 1.0.10. The Pentagon raster has 304 visible lines, and a 720x576 frame holds
288 of them. This row picks which 288 are shown, so that border effects in the top
lines (*Across the Edge*, for example) are not cut off:

| Value | Top border / paper / bottom border | Lines cut |
|---|---|---|
| `Even (48/192/48)` | 48 / 192 / 48 | 16 at the top |
| `Middle (60/192/36)` | 60 / 192 / 36 | 4 at the top, 12 at the bottom |
| `Full top (64/192/32)` | 64 / 192 / 32 | 16 at the bottom |

The row is shown for the 288-line modes (`720x576 @50`/`@75`, `720x576` 16:9,
`800x600` `Bx2`, `1440x576`) on Pentagon 128/512/1024, TS-Conf and ZX Evolution
in its Pentagon raster; everywhere else the window stays 48/192/48. It applies
live, and its Description block lists the border rows and the lines that are cut.

## Render border

`No` turns the border off and scales the paper to fill the screen. On the
RP2350 it scales in even 3:2 / 5:2 steps through the pixel-pair driver and,
where the output supports it, a scan-out line map. The F8 box, notifications
and LEDs stay readable: the scaler leaves their rectangles alone while they
are up.

It works while the standard beam renderer owns the screen. Machines and modes
with their own geometry — Profi DS80, GMX 640×200, Timex hi-res, the TS-Conf
whole-line modes and the ATM-Turbo video modes — are shown as usual. The pair
scaler is also off under ULA+ (it runs on the ZX palette). Menus and dialogs
suspend the line map while they are up, so they draw row for row.

## Render paper

A border-timing debugging aid. `No` means the paper area is not rendered and the
border state machine paints straight through it, per T-state: you see the border
colour that "runs under" the screen on the raster, multicolour effects included.

Known cosmetic gaps while paper is off: the OSD stats rows inside the screen area
are not drawn, and an OSD box in the paper area is only erased by the next border
repaint.

## Palette

Unreal Speccy format palettes. You can also drop a `/palette.nvs` file on the SD
card — up to 11 custom palettes (a 3×3 RGB transform matrix).

Since 1.0.10 two bands of 8 swatches under the options (normal and BRIGHT) show
the 16 ZX colours of the preset under the cursor, with the current CRT filter
applied, before it is picked. There is no preview on the Profi DS80 screen.

## Render type

`Snow effect` emulates the "snow" the real machine shows in certain bus states
(the model described by Weiv and MartianGirl).

## Clash fix

*Since 1.1.7.* Removes attribute clash: a sprite keeps its own colour where it
crosses a cell whose attribute belongs to the background (Willy's head under the
red ledge in Manic Miner), and the background keeps its colour where the game
painted the cell for the sprite (the ladder under a hen in Chuckie Egg).

How it works: the background is learned per 8×8 cell; whatever is drawn over it
is a sprite, touching sprite cells form one sprite, and its ink is picked by a
pixel vote. Masked sprites (that clear the background around them) are painted by
the pixels that changed, so the wall around the hero keeps its own colour; the
background is not relearned under a sprite and comes back as soon as it moves
away.

Classic ZX screen only (48K/128K, Pentagon and the like); on the Next, TS-Conf and
other machines the row does nothing and gives the memory back. About 31 KB of
memory, taken only while the row is on.

## Remaster, De-dither, TV soft

*Since 1.1.7.* Three picture filters for the plain ZX screen, in any combination:

* **Remaster** = `Tones` — every paper pixel gets one of five tones of its own
  colour from its diagonal neighbours: lighter on the upper-left edge of a shape,
  darker on the lower-right, a drop shadow under a brighter shape. (The PC build
  also offers `Scale2x`.)
* **De-dither** — a checkerboard of two ZX colours (at least 3×2 or 2×3 pixels)
  becomes their mean — the colour the artist was faking with the dither.
* **TV soft** — a pixel whose left neighbour is another colour becomes the mean of
  the two: the horizontal smear of a composite picture.

Where several apply to a pixel the order is De-dither, TV soft, then Tones. The
filters work on each line before it reaches the framebuffer, so HDMI never shows
an unfiltered line.

The tones and means take palette slots shared with the [Gigascreen](#gigascreen)
blend, so Gigascreen is suspended while any of the filters is on.

## Scanlines and CRT filter

Two independent effects; together they make a full dot mask.

* **Scanlines** — horizontal raster lines, four brightness levels.
* **CRT filter** — gamma correction, phosphor tint, black lift and a vertical
  aperture-grille mask:
  * `Soft` / `Medium` / `Strong` — a soft profile with a 4-pixel pitch;
  * `Grille soft` / `med` / `hard` — a hard 2-pixel grille. It beats harder
    against a display's own upscaler, and that slow horizontal moire is what a
    real tube's phosphor pitch produces — so on a monitor with non-integer
    scaling this often looks more natural than the softer profile.

## Frame skip

*Since 1.1.4.* When a frame starts more than 1 ms behind its time,
the machine **emulates it but does not draw it** — up to 8 frames in a row. Game
speed and sound hold when drawing cannot keep up (heavy HGFX demos on the
[eLeMeNt ZX](EN-eLeMeNt-ZX), the Spectrum Next at a low CPU clock). The F8 window
then shows the drawn frames beside the FPS.

Whatever this row says, late frames are paid back by the following shorter ones on
every machine — the average stays at 50 frames/s.

Before 1.1.4 *Options* had a *Frameskip* row (a delay in microseconds) — it is gone.

## Gigascreen

[Blends two alternating screens](https://speccy.info/Gigascreen) (more colours at the cost of flicker).

| Value | Behaviour |
|---|---|
| `Off` | disabled, the previous-frame buffer is freed |
| `On` | always on |
| `Auto` | turns itself on while software really alternates screens: every screen-page write (`#7FFD` D3) keeps it alive for 3 more frames |

It needs memory for the previous-frame buffer. This is the only feature the menu
may switch off **by itself** when another feature is short of memory — it is
purely cosmetic, frees live and comes back with one key, **Alt+PgUp**.

## HDMI

In the release `-HSTX` images, hardware TMDS encoding hides
**Capture card compatibility**: that setting applies to software-generated TMDS
symbols only.

A submenu with the HDMI link's own settings. It is shown only while the picture
goes out over HDMI: on VGA and in the TV and TFT builds there is no link, so no row.

| Row | Values | What it does |
|---|---|---|
| **Clock drive** | `Normal (12 mA, fast edge)`, `Soft (8 mA, slow edge)` | drive strength and slew of the TMDS clock pair |
| **Capture card compatibility** | `Yes` / `No` | snaps every colour channel to the nearest TMDS level that encodes as a single symbol |

**Clock drive** touches pad registers only, so it applies instantly and reverts
just as instantly. `Normal` is the usual setting. `Soft` gives a gentler edge and
less crosstalk into the neighbouring pair; it helps monitors that lose sync on the
margin (the option was born for a Murmulator 1 with a Samsung S27AG300N). This used
to be the `HDMI_SOFT_CLK` build flag; the flag now only sets the default, the pick
is in the menu.

**Capture card compatibility** only matters when you are capturing the output: USB
grabbers split a colour whose two doubled-pixel symbols differ into two alternating
columns, which a monitor never shows at all. The setting moves every channel to the
nearest single-symbol level (no more than five code units out of 256) and the
striping goes away. It covers ULA+, Gigascreen blends and the TS-Conf CRAM palette
as well.

## VGA

The submenu is visible only while VGA is the active output.

| Row | Values | Applied |
|---|---|---|
| **Colour** | `PWM (per pixel)`, `Dither (2x2 block)` | reboot |
| ↳ **PWM phase** | `0`, `1`, `2`, `3` | live preview; visible only with PWM |
| **Colour depth** | `Dithered (2197 colours)`, `Solid 2:2:2 (64 colours)` | live preview; visible only with Dither selected |

**PWM** represents colour with four sub-samples inside each pixel. The resistor
DAC and monitor input average them without a spatial dither pattern.
HSTX provides 13 levels per channel in `640x480 @50` and 29 in the base modes
with a 25.2 MHz pixel clock (`640x480 @60` and the 720-wide modes).
After enabling PWM, run **Auto Adjust** on the VGA monitor: an incorrect sampling
phase can distort colours.

On main after 1.0.7, PWM defaults to on only for HSTX; PIO defaults to
`Dither (2x2 block)` with PWM available as an opt-in. Saved settings take
precedence. The tagged 1.0.7 firmware defaulted to PWM on both backends.
On PIO it multiplies video-line
DMA traffic by four and uses about 21 KB of additional SRAM. Choose
`Dither (2x2 block)` to reduce resource use. While PWM is selected,
*Colour depth* and *Interface → VGA colors* are hidden.

**PWM phase** rotates the four sub-samples of every pixel by 0..3 phases, live.
It is for a monitor that samples **one point per pixel** instead of averaging
them: after its Auto Adjust every non-BRIGHT colour reads BRIGHT, or the dark
end crushes to black (it can differ between `640x480` and `720x576`). One step
moves the sample point onto the intended level — cycle the values while
looking at the picture.

**Dither** uses the 2:2:2 DAC grid (64 colours). *Colour depth* controls arbitrary
guest palettes, especially TS-Conf CRAM: ordered 2×2 Bayer dithering or rounding
to the nearest DAC colour. In this mode the standard 16 ZX colours stay solid.

## ULA+

**[ULA+](https://sinclair.wiki.zxnet.co.uk/wiki/ULAplus)** is the extended palette (64 colours out of 256). HDMI shows it
without dithering: the *HDMI → Dithering* row is gone in 1.1.6 — the
dither hit not only ULA+ but also eLeMeNt HGFX colours and Gigascreen blends (a
checkerboard). The VGA dither (*Colour depth*) stays.

## Timex Gfx mode

[Timex SCLD](https://en.wikipedia.org/wiki/Timex_Sinclair_2068) video modes: **hi-res 512×192**, hi-colour, dual screen.

Hi-res is native — 512 real pixels across, through the same packed-pair path Profi
DS80 and Scorpion GMX use (it used to be an OR-merge of the two screens into 256
pixels).

On the **Timex TC2048 / TC2068** machines the mode is always on and this row greys
out: there the SCLD *is* the ULA (see [EN-Menu-Machine](EN-Menu-Machine)).

**Not available on Profi/Karabas and Byte**: there port `#FF` is already taken
(the Beta-128 SYS register, the Karabas RTC latch, the SAA1099 select), and an
enabled Timex mode would steal those writes. The firmware switches it off
automatically, and the menu says so if you stage it together with Profi.

## DMA

An emulated Zilog Z80 DMA (Z8410 / UA858D) controller of the kind found in the
Czech and Slovak Spectrum expansions, with the ZX Spectrum Next zxnDMA variant
as the second mode.

### Where it comes from

| Hardware | Port | Notes |
|---|---|---|
| [DATA-GEAR](https://velesoft.speccy.cz/data-gear.htm) (Velesoft) | `#0B`; `#6B` with jumper JP1 | a Z80 DMA board that plugs into the CPU socket. It fits the ZX Spectrum 48/128/+2/+3, the clones and the SAM Coupé. `#0B` is the MB-02-compatible default |
| [MB-02+](EN-Menu-Devices) (Busysoft) | `#0B` | the DMA drives the WD2797 disk controller and memory-to-memory moves |
| ZX Spectrum Next | `#6B` zxnDMA, `#0B` Z80 DMA | on the Next, the port number selects how the block length is counted |

Software that uses the DMA: the Busysoft *Level 1–3* demos, the *DNA Demo* and
*NaPICu* (per-scanline multicolour), MB-02+ programs, games patched for DMA
(*Elite*, *International Karate*, *Ghostbusters 128*, *Visitors*), MULTITECH
multicolour pictures, and the DMA copy routines in EASY HDD for DivIDE.

### The two modes

The two menu values select the **controller behaviour**, not the port. **In
both modes the DMA answers on `#0B` and on `#6B`**. The ports are decoded on
the low address byte only.

| Value | Behaviour | Choose it for |
|---|---|---|
| `Z80 DMA` | Zilog Z80 DMA: a block of length *N* transfers *N+1* bytes | DATA-GEAR (on either port), MB-02+, everything written for a real Z8410/UA858D |
| `zxnDMA` | zxnDMA: a block of length *N* transfers exactly *N* bytes | software written for the Next's zxnDMA |

DATA-GEAR is a genuine Zilog chip, so DATA-GEAR software needs `Z80 DMA`, even
when it programs port `#6B`. Under `zxnDMA` its blocks come out one byte short.

Builds up to 1.0.7 label the same two values `#0B MB-02+` and `#6B DATA-GEAR`,
1.0.9 labels them `Z80 DMA (MB-02+/DATA-GEAR)` and `zxnDMA (Next)`.
The second 1.0.7 label is the zxnDMA mode, so DATA-GEAR software needs the
**first** value there too.

### What is emulated

* Memory→memory, memory→I/O, I/O→memory and I/O→I/O transfers in either
  direction (A→B, B→A). Each port address can increment, decrement or stay fixed.
* The WR0–WR6 registers, including the commands Load, Continue, Enable/Disable,
  the port timing resets and auto-restart, plus the status and register
  read-back through the read mask.
* **Timing:** the cycle length is taken from the port A/B timing bytes (2, 3 or
  4 T per side, default 3+3). The screen advances through the transfer, so
  writes to the attributes land on the correct scanline. RAM accesses by the DMA
  pay no ULA contention.
* **Per-scanline attributes:** when the DMA writes the same attribute row
  several times within one frame, the renderer uses a copy for each scanline.
  This is how 8×1 multicolour demos show correctly even though the DMA runs
  ahead of the beam.

Not emulated: burst/continuous interleaving with the CPU (a transfer runs
through to the end while the Z80 waits), the prescaler, and DMA interrupts.

### Machines and limits

* The DMA works on **every machine model** in the [Machine](EN-Menu-Machine)
  menu. The firmware does not tie it to a model, because DATA-GEAR fitted
  practically any Z80 computer.
* **MB-02+** turns the DMA on by itself (Zilog mode) when the DMA is off. In
  that setup, disk transfers wait for the WD2797 command, the same way the real
  hardware waits for DRQ.
* **ALF cartridge:** the cartridge's incomplete bank-latch decoding takes the
  `#0B`/`#6B` writes, so the DMA is not reachable there.
* **Memory:** about 8 KB of heap for the scanline buffer, plus a code overlay
  window. The row is *needs memory*: when switched on at run time after the heap
  has already grown into that window, the DMA stays off until a reboot.
  *Help → Info* shows the current mode.

## 16col (Pentagon)

[Pentagon](https://en.wikipedia.org/wiki/Pentagon_%28computer%29)'s per-pixel 16-colour attribute mode. On Pentagon 1024SL bit D0 of port
`#EFF7` enables it unconditionally; on the other Pentagons this menu row is in
charge.

## TFT panel

TFT (ST7789) builds only. All four values are read once by the display init, so
the rows are reboot-class.

| Row | What it does |
|---|---|
| **Inversion** | panel colour inversion |
| **RGB / BGR order** | colour component order |
| **Flip X** | mirror horizontally |
| **Flip Y** | mirror vertically |
| **Restore defaults** | the driver's own starting point: landscape, BGR, no flips |
| **Brightness** | *since 1.1.4* — backlight brightness, `0` … `10` (default `10`): PWM on the panel's backlight pin, applied live |

Every setter re-asserts landscape orientation, which makes "Restore defaults" a
guaranteed way back from a panel that came up mirrored or with inverted colours.

---

## Links

- [ULAplus](https://sinclair.wiki.zxnet.co.uk/wiki/ULAplus) — the extended palette specification
- [Snow effect](https://spectrumcomputing.co.uk/forums/viewtopic.php?t=8240) — the effect described by Weiv and MartianGirl
- [Spectrum Video Modes](https://sinclair.wiki.zxnet.co.uk/wiki/Spectrum_Video_Modes) — the standard screen, the Timex modes and the extensions
- [The Spectrum ULA](https://sinclair.wiki.zxnet.co.uk/wiki/The_Spectrum_ULA) — the chip that draws the picture, revision by revision
- [Floating bus](https://sinclair.wiki.zxnet.co.uk/wiki/Floating_bus) — what an unattached port reads while the ULA fetches

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
