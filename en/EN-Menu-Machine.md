# Machine

← [EN-Menu](EN-Menu)

Picks the emulated machine. The thing to know about this menu: **a machine and
its ROM are one value**. Only the row of the machine that is currently running
shows a marked option; the other rows show none — which is exactly the "one of
these is active" reading.

Changing the machine restarts the emulated computer, like a power cycle.

| Row | ROM options | Notes |
|---|---|---|
| **Spectrum 48K** | `48K`, `48K Spanish`, `Custom` | [Sinclair 48K](https://en.wikipedia.org/wiki/ZX_Spectrum) |
| **Spectrum 128K** | `128K`, `128K Spanish`, `+2`, `+2 Spanish`, `ZX81+`, `Custom` | [Sinclair 128K](https://en.wikipedia.org/wiki/ZX_Spectrum#ZX_Spectrum_128); `ZX81+` is Paul Farrow's IF2 ROM for the [ZX81](https://en.wikipedia.org/wiki/ZX81), loads `.P` files |
| **Pentagon 128K** | `128K`, `128K + Mr Gluk`, `Custom` | [Pentagon](https://en.wikipedia.org/wiki/Pentagon_%28computer%29): no [contention](https://sinclair.wiki.zxnet.co.uk/wiki/Contended_memory), 71680 T/frame |
| **Pentagon 512K** | same | needs PSRAM or an SD card (pages above 128K) |
| **Pentagon 1024K** | same | needs PSRAM or SD; port `#EFF7` (16 colours, cache, turbo) |
| ↳ **Murmuzavr mode** | see below | Pentagon family only, and only with an SD card |
| **Scorpion** | `ZS-256 Turbo (Yellow)`, `ZS-256 Turbo+ (Green)`, `ZS-256 Turbo+ & GMX`, `ZS-1024 Turbo+` | [Scorpion ZS-256](https://en.wikipedia.org/wiki/Scorpion_ZS-256): v2.94 ROM; needs PSRAM or SD |
| **Byte** | `48K`, `128K`, `128K + Mr Gluk` | [Byte](https://speccy.info/%D0%91%D0%B0%D0%B9%D1%82) is not an architecture of its own — it is a ROM set over 48K/128K |
| ↳ **COBMECT. mode** | `Yes` / `No` | shown while Byte is selected |
| **Profi** | `Original` | [Profi](https://speccy.info/Profi): needs PSRAM **and** a VGA/HDMI build (DS80 mode) |
| **Karabas** | `ROMain`, `PQDOS`, `Flash Tool`, `FDImage` | same Profi hardware, but the four ROMSET slots of the real Karabas-Pro board |
| **ALF TV GAME** | `ALF cartridge` | [ALF TV Game](https://speccy.info/ALF_TV_Game): cartridges up to 1 MB are loaded from SD into flash |
| **Pico-Scwong** | — | the built-in game; no machine needed |

## ROM options

* **`Custom`** — your own ROM file, flashed from SD via
  *Options → Replace ZX rom* (see [EN-Menu-Options](EN-Menu-Options)).
* **`128K + Mr Gluk`** — 128K with the [Mr Gluk Reset Service](https://speccy.info/Mr_Gluk_Reset_Service) ROM; the RTC/NVRAM
  (ports `#DFF7`/`#BFF7`) goes with it, see *Devices → RTC + NVRAM*.
* The **Spanish** variants may be absent — they are excluded at build time.

## Murmuzavr mode → Extra RAM

Murmuzavr-style memory extension: the `#AFF7` plane latch on top of the ordinary
`#7FFD` paging. It is **not a machine** but a page count, which is why it gets its
own level.

| Value | Pages | Memory |
|---|---|---|
| `Off` | 64 | no extension |
| `4 MB` | 256 | |
| `8 MB` | 512 | |
| `16 MB` | 1024 | |
| `32 MB` | 2048 | |

* Pentagon family only. On another machine the live count is clamped off at boot
  anyway, so the row is simply not offered there, and switching the staged machine
  forces the value to `Off` with a note.
* Pages live in PSRAM as far as the budget reaches, and in the SD swap file beyond
  it (slower).
* Reboot-class. While the mode is on, the menu subheader shows a `+ MZ[8MB]` tag.

## COBMECT. mode (Byte)

The real Byte machine's "СОВМЕСТ." mode — a closer match to a plain ZX Spectrum
48/128 (the DD71 ROM overlay over the Sinclair 48K base). Applied live.

With COBMECT **off**, Byte's built-in ROM memory test is reachable: hold
**Ы+В+А** (S+D+F) through **F11**.

## Scorpion: what each revision means

| Variant | Frame | Notes |
|---|---|---|
| `ZS-256 Turbo (Yellow)` | 312 lines (69888 T) | even-M1 alignment |
| `ZS-256 Turbo+ (Green)` | 316 lines (70784 T) | no even-M1 |
| `ZS-1024 Turbo+` | as Green | 1 MB RAM (`#1FFD` D7/D6 as the top page bits) |
| `ZS-256 Turbo+ & GMX` | as Green | the [GMX](https://speccy.info/GMX) firmware: 2 MB RAM, ProfROM planes, 640×200×16 graphics |

GMX needs a Pico 2 module **with QSPI (butter) PSRAM**. Without it the menu
retargets the pick to Yellow with a "GMX needs QSPI PSRAM" note. On GMX, **F11**
performs a full cold boot (guest RAM is zeroed) — its firmware requires that.

The Scorpion service monitor is reached from *Reset → Reset to…* or the NMI hot
key.

Software for GMX and the rest of this section's material are under [Links](#links)
at the bottom of the page.

## Pico-Scwong

A built-in game (squash/pong, a tribute to andykarpov's Skvosh console) that runs
on the RP2350 itself: no ROM, no SD card. Solo squash, pong against the computer
with three difficulty levels, options for field/paddle/ball colours and sizes, and
a CPU-vs-CPU attract mode after ten idle seconds.

Second entrance: hold **S** during the boot-time R/M probe window.

---

## Links

- [ZX Byte](https://zxbyte.org/) — the machine described
- [Byte ROM test](https://zxbyte.org/test.htm) — the built-in memory test and how to start it
- [TheLink](https://www.pouet.net/prod.php?which=53778) — a Pentagon 1024SL + NeoGS + TSFM demo
- [Scorpion GMX software](https://drive.google.com/drive/folders/19-O-MY2XkgRUmUUZ98xZ83juCuaBe32I) — a Google Drive folder of programs and images for GMX
- [ZX Spectrum 16K/48K](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_16K/48K) — the original machine in detail (Sinclair Wiki)
- [ZX Spectrum 128](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_128) — the 128K model: paging, AY, the second ROM
- [Memory paging](https://sinclair.wiki.zxnet.co.uk/wiki/Memory_paging) — how `#7FFD` and the other latches page memory, model by model
- [Contended memory](https://sinclair.wiki.zxnet.co.uk/wiki/Contended_memory) — ULA contention, the thing the Pentagon does without

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
