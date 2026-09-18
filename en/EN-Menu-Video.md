# Video

← [EN-Menu](EN-Menu)

| Row | Values | Applied |
|---|---|---|
| **Mode** | `640x480 @60`, `640x480 @50`, `720x480 @60`, `720x576 @50`, and at 378 MHz `640x480 @90`, `640x480 @75`, `720x480 @90`, `720x576 @75` | reboot |
| **HDMI** › | submenu (only while the output is HDMI) | live, with preview |
| **VGA** › | submenu (only while the output is VGA) | live, with preview |
| **Palette** | `Pulsar`, `Alone`, `Grayscale`, `Mars`, `Ocean` | live, with preview |
| **Render type** | `Standard`, `Snow effect` | live |
| **Scanlines** | `Off`, `1 Darkest` … `4 Lightest` | live, with preview |
| **CRT filter** | `Off`, `Soft`, `Medium`, `Strong`, `Grille soft`, `Grille med`, `Grille hard` | live, with preview |
| **V-Sync** | `Yes` / `No` | persist only |
| **Gigascreen** | `Off`, `On`, `Auto` | needs memory |
| **ULA+** | `Yes` / `No` | live |
| **Timex Gfx mode** | `Yes` / `No` | live |
| **DMA** | `Off`, `#0B MB-02+`, `#6B DATA-GEAR` | needs memory |
| **16col (Pentagon)** | `Yes` / `No` | live |
| **TFT panel** › | submenu (TFT builds only) | reboot |

## Mode

The VGA/HDMI output modes. The mode is read once at start, so the menu asks for
a reboot.

The value pane shows each mode with the **PIO divider** it would run at under the
staged CPU clock: `640x480 @60 (div 1.0)`. That is not decoration — an integer
divider repeats its phase per pixel, a fractional one jitters, and 1.5 is the
half-integer the TMDS path tolerates. A mode the current clock cannot reach still
says what its divider would be, and at which clock: `(div 1.0/378)`.

Two safety nets:

* **Black-screen rollback.** A rollback record is written before the change: if
  the new mode produces no picture, the firmware reverts to the previous one.
* **Memory check.** The main framebuffer of `720x576` is 104,040 bytes **in one
  contiguous block** (against 77,120 for `640x480`). If that does not fit, the
  menu first offers to give up Gigascreen (which frees its previous-frame buffer),
  and if that is still not enough it reverts the mode with a "Not enough RAM for
  720x576" note. Should such a mode have been persisted earlier and fail to come
  up, the firmware downgrades it to the `640x480` sibling of the same refresh at
  boot and says so.

### The 90/75 Hz modes

Four "fast" modes: the same geometries at a 37.8 MHz pixel clock instead of 25.2 —
the same 800 pixels per line, the same line count, and a refresh exactly 1.5x
higher (90.17 Hz for `640x480 @90`, 73-75 Hz for the rest).

* **Only at a CPU clock of 378 MHz.** That is arithmetic, not policy: 252 MHz
  cannot reach that TMDS rate at all, and 504 would need a divider of 1.333, which
  is fractional. At any other clock these rows are simply **not listed**.
* **V-Sync is forced off with them**: one emulated frame is paced per display
  frame, so at 90/75 Hz the Spectrum would run 50% fast.
* Whether a monitor accepts 90 Hz is up to the monitor; the safety net is the same
  black-screen rollback as for every other mode.

The hot keys **Alt+Ctrl+Home / Alt+Ctrl+End** switch the output to `640x480 @60`
/ `@50` without a reboot.

## Palette

Unreal Speccy format palettes. You can also drop a `/palette.nvs` file on the SD
card — up to 11 custom palettes (a 3×3 RGB transform matrix).

## Render type

`Snow effect` emulates the "snow" the real machine shows in certain bus states
(the model described by Weiv and MartianGirl).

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

A submenu with the HDMI link's own settings. It is shown only while the picture
goes out over HDMI: on VGA and in the TV and TFT builds there is no link, so no row.

| Row | Values | What it does |
|---|---|---|
| **Dithering** | `Yes` / `No` | Bayer-look palette dithering applied in the ISR; smooths ULA+ gradients (the former "HDMI dither" row) |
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

The twin of the HDMI submenu, shown only while the picture goes out over VGA.

| Row | Values | What it does |
|---|---|---|
| **Colour depth** | `Dithered (2197 colours)`, `Solid 2:2:2 (64 colours)` | how arbitrary guest palettes are rendered |

The VGA DAC is two bits per channel, i.e. 64 colours. Anything off that grid is
either dithered (an ordered 2x2 Bayer — at 320x240 it lives entirely inside one
source pixel and costs no sharpness) or snapped to the grid.

The row governs **arbitrary palettes only** — above all the TS-Conf CRAM in `16c`
and `256c`. The standard 16 ZX colours always stay solid: an ordered dither over a
full screen of paper looks wrong, and every other machine keeps them solid too.

## ULA+

**[ULA+](https://sinclair.wiki.zxnet.co.uk/wiki/ULAplus)** is the extended palette (64 colours out of 256); the dithering
for its gradients is in *HDMI → Dithering* above.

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

Z80 DMA / zxnDMA emulation on a selectable port: `#0B` (as in MB-02+) or `#6B`
(DATA-GEAR).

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
