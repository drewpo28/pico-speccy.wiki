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
| **Spectrum 128K** | `128K`, `128K Spanish`, `+2`, `+2 Spanish`, `ZX81+`, `+3`, `+3 (IDEDOS)`, `Custom` | [Sinclair 128K](https://en.wikipedia.org/wiki/ZX_Spectrum#ZX_Spectrum_128); `ZX81+` is Paul Farrow's IF2 ROM for the [ZX81](https://en.wikipedia.org/wiki/ZX81), loads `.P` files; `+3` and `+3 (IDEDOS)` are the [Spectrum +3](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_%2B3) with its disk drive and its +3e variant, see below |
| **Pentagon 128K** | `128K`, `128K + Mr Gluk`, `Custom` | [Pentagon](https://en.wikipedia.org/wiki/Pentagon_%28computer%29): no [contention](https://sinclair.wiki.zxnet.co.uk/wiki/Contended_memory), 71680 T/frame |
| **Pentagon 512K** | same | needs PSRAM or an SD card (pages above 128K) |
| **Pentagon 1024K** | same | needs PSRAM or SD; port `#EFF7` (16 colours, cache, turbo) |
| ↳ **Murmuzavr mode** | see below | Pentagon family only, and only with an SD card |
| **Scorpion** | `ZS-256 Turbo (Yellow)`, `ZS-256 Turbo+ (Green)`, `ZS-256 Turbo+ & GMX`, `ZS-1024 Turbo+`, `ZS-1024 + ProfROM` | [Scorpion ZS-256](https://en.wikipedia.org/wiki/Scorpion_ZS-256): v2.94 ROM or the ProfROM firmware; needs PSRAM or SD |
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

## Spectrum +3 and +3 (IDEDOS)

**`+3`** is not a machine of its own but a romset of the 128K machine, like `+2`:
the four [Spectrum +3](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_%2B3)
v4.0 ROMs (128 editor, syntax, +3DOS, 48 BASIC), port `#1FFD` (the high ROM
select bit, the four all-RAM configurations, the drive motor), +2A/+3 contention —
and no floating bus or snow. Frame timing is the 128K's.

The disk drive is a **uPD765A** controller with drives **A:** and **B:**, and
**`.dsk`** images (CPCEMU and Extended) with read, write and `FORMAT`, weak and
copy-protected sectors (Speedlock, Alkatraz) included. The drive rows and the two
controller toggles live in *Devices → +3DOS* (see
[EN-Menu-Devices](EN-Menu-Devices)); they show while a +3 is selected and cannot
be switched off — the drive is part of the machine.

What changes with it:

* **Betadisk, MB-02+, Timex, esxDOS and Z-Controller are switched off on a +3** —
  the first three collide with the +3 on the port map, the last two automap on
  addresses inside the +3's own ROMs. The menu says so on exit.
* **Reset to…** (Alt+F11) offers `+3` (boot into the 128 menu) and `48 BASIC`.
* **Snapshots**: a `.z80` with hardware mode 7 (+3) or 13 (+2A) switches the
  machine to the +3 romset by itself; port `#1FFD` comes from the v3 header. Disk
  state is not part of a snapshot — mounted images are remembered separately and
  survive a reboot.
* **A `.dsk` from the file browser** (F5, Web Archives included) mounts into A:,
  switches the machine to the +3 and, after the reset, the firmware picks
  `Loader` in the 128 menu for you — the +3 ROM never boots a disk unprompted.

**`+3 (IDEDOS)`** is the same +3 with Garry Lancaster's **+3e v1.4** ROM (the
`sm8` build: the simple 8-bit IDE interface on ports `#xxEF`). Its hard disk is an
IDEDOS **`.hdf`** image in *Devices → IDE / HDD*: picking the +3e sets the scheme
to `IDEDOS` by itself, images mount into `hd0` / `hd1` (or from the browser:
`.hdf` → `hd0`); the interface may also be turned off — it is a card, not part of
the machine, and `Off` sticks. Half-sector HDF images (256 bytes per sector, what
the 8-bit interface writes) are supported; `CAT TAB` lists the partitions. Since
the interface sits on `#xxEF`, **ZiFi NIC is switched off on the +3e** — WiFi, the
catalog and FTP keep working.

Ready-made game compilations as `.hdf` are on [spectrum3.es](https://spectrum3.es/),
but **they are full of authoring errors** (menu entries without their program,
files never copied, a full directory) — what exactly, and how to audit an image in
advance, is in the "HDF images from spectrum3.es" section of
[EN-Web-Archives](EN-Web-Archives).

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
| `ZS-1024 + ProfROM` | as Green | 1 MB RAM and the Scorpion **PROF-ROM 4.xx.015** firmware instead of the 2.94 ROM: `HDD boot` / `Monitor` / `Navigator` menu, the Shadow service monitor with its own partition manager, four 64 KB ROM planes |
| `ZS-256 Turbo+ & GMX` | as Green | the [GMX](https://speccy.info/GMX) firmware: 2 MB RAM, ProfROM planes, 640×200×16 graphics |

GMX needs a Pico 2 module **with QSPI (butter) PSRAM**. Without it the menu
retargets the pick to Yellow with a "GMX needs QSPI PSRAM" note. On GMX, **F11**
performs a full cold boot (guest RAM is zeroed) — its firmware requires that.

The Scorpion service monitor is reached from *Reset → Reset to…* or the NMI hot
key.

**ProfROM** is the firmware a real ZS-1024 Turbo+ shipped with, and it (like GMX)
carries the driver for the **SMUC** controller — hard disk, NVRAM and clock for the
Scorpion. Enable it in *Devices → IDE / HDD → SMUC* (see
[EN-Menu-Devices](EN-Menu-Devices)): the monitor detects the card, partitions the
disk and mounts TR-DOS pseudo-disks on it. The stock 2.94 ROM knows nothing about
SMUC.

Every romset keeps **its own CMOS/NVRAM image** (`cmos_<romset>.nvr` and
`nvram_<romset>.bin` in the config directory), so switching between Mr Gluk,
ProfROM and GMX no longer ends in "CMOS checksum error" — the firmwares sign the
same chip differently.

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
- [ZX Spectrum +3e](https://worldofspectrum.org/zxplus3e/) — Garry Lancaster's +3e ROMs, the IDE interfaces and the IDEDOS specification
- [+3DOS](https://sinclair.wiki.zxnet.co.uk/wiki/%2B3DOS) — the +3 disk operating system: disk format, API
- [IDEDOS](https://sinclair.wiki.zxnet.co.uk/wiki/IDEDOS) — hard-disk partitioning for the +3e
- [spectrum3.es](https://spectrum3.es/) — +3 software: `.dsk` conversions and `.hdf` compilations for the +3e; also a Web Archives source (see [EN-Web-Archives](EN-Web-Archives))
- [ZX Spectrum 16K/48K](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_16K/48K) — the original machine in detail (Sinclair Wiki)
- [ZX Spectrum 128](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_128) — the 128K model: paging, AY, the second ROM
- [Memory paging](https://sinclair.wiki.zxnet.co.uk/wiki/Memory_paging) — how `#7FFD` and the other latches page memory, model by model
- [Contended memory](https://sinclair.wiki.zxnet.co.uk/wiki/Contended_memory) — ULA contention, the thing the Pentagon does without

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
