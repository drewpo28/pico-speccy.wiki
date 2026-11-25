# ZX Spectrum Next

← [EN-Menu-Machine](EN-Menu-Machine)

**New in 1.1.0.** Emulation of the
[ZX Spectrum Next](https://www.specnext.com/): the Z80N CPU, the NextReg register
file, an MMU with 8 KB pages over up to 1.75 MB of RAM, NextZXOS booted from the
SD card (directly, or through the genuine TBBLUE.FW chain with its config menu and
the 48K / 128K / +3 / Pentagon personalities), DivMMC on the real SD card,
Multiface, the DS1307 clock and the NextZXOS Browser.

* **Video**: ULA / ULANext / ULA+ / LoRes / Timex hi-res, Layer 2 256x192,
  320x256 and 640x256x4, the tilemap (40 and 80 columns), 128 sprites and the
  copper; 640-wide screens are shown at full resolution.
* **Sound**: TurboSound Next (three AYs with panning) and the DAC ports.
* **Other**: the zxnDMA, the interrupt controller with CTC timers, the Next
  keyboard and joysticks, a Kempston mouse with a wheel, the UART for ZiFi.
* **Files**: `.nex`, `.snx` and `.bas` (NextBASIC) start from the **F5** browser,
  and a `.pss` snapshot saves the whole Next.

Without an SD card carrying NextZXOS the machine is close to useless — **prepare
the card first**, as described below.

## What the board needs

* An **RP2350** with a **QSPI (butter) PSRAM module of 2 MB or more** and a
  VGA/HDMI build. Without that PSRAM the *Spectrum Next* row is not in the menu,
  and Next `.nex` / `.pss` files answer `Spectrum Next needs 2MB+ PSRAM`.
* The Next CPU runs uncapped — up to 28 MHz when a program asks for it; at 504 MHz
  28 MHz runs at full speed. The Next has no *CPU cap* row.
* The Next runs at 50 or 60 Hz, whichever NextZXOS picks. With V-Sync on and a
  video mode that does not match you get
  `Next runs 60 Hz: pick a 60 Hz video mode` (or 50 Hz).

### Board: KS1 / KS2 / KS3

*New in 1.1.4 (in development).* *Machine → Spectrum Next → Options → Board* —
which Next board revision NextZXOS and programs see. A change reboots the board.

| Option | What changes |
|---|---|
| `KS1 (Issue 2)` | the default — the behaviour so far |
| `KS2 (Issue 4)` | a different board id; adds the XADC (temperature from the RP2350 sensor) and the FPGA DNA |
| `KS3 (Issue 5)` | as KS2, plus 4 MB of config-mode RAM instead of 2 MB — this takes 2 MB more butter PSRAM; if there is not enough, the upper 2 MB stay unmapped |

Ordinary programs and NextZXOS do not care; `KS3` is for, say, the `KS3TEST.NEX`
factory test, which checks all 4 MB.

## What goes on the SD card

The emulator carries neither the Next ROMs nor its system — everything comes from
the card. The easiest way is to copy **the whole official System/Next
distribution** to the card: the emulator understands its layout as is.

### What to download

| What | Where from | Note |
|---|---|---|
| **The System/Next distribution** (recommended) | [specnext.com/latestdistro](https://www.specnext.com/latestdistro/) — as of October 2026 that is **24.11** (NextZXOS 2.09): [sn-complete-24.11.zip](https://www.specnext.com/distro/24.11/sn-complete-24.11.zip) (~56 MB) or the lighter [sn-lite-24.11.zip](https://www.specnext.com/distro/24.11/sn-lite-24.11.zip) | **unpack into the card root** |
| or a fresh snapshot from git | [gitlab.com/thesmog358/tbblue](https://gitlab.com/thesmog358/tbblue/-/tree/master) — [tbblue-master.zip](https://gitlab.com/thesmog358/tbblue/-/archive/master/tbblue-master.zip) | the same tree as the distribution plus sources (`src/` is not needed) |
| **esxDOS** *(for the 48K / 128K / Pentagon personalities)* | [esxdos089.zip](http://www.esxdos.org/files/esxdos089.zip) | the `ESXMMC.BIN` file and the `BIN`, `SYS`, `TMP` folders, see below |

> `sn-emulator-24.11.zip` is a ready 1 GB image for PC emulators. It is not used
> here: the emulator works with the real card, not an image.

### What the emulator uses from the distribution

| In the card root | Needed? | What it is |
|---|---|---|
| `TBBLUE.FW` | **yes**, for the menu and the personalities | the Next boot firmware: boot screen, config menu, machine choice. **Must be in the root** |
| `machines/next/` | **yes** | ROMs: `enNextZX.rom` (64 KB, NextZXOS), `enNxtmmc.rom` (8 KB, the DivMMC part of NextZXOS), `enNextMF.rom` (Multiface), the personality ROMs (`48.rom`, `128.rom`, `plus3.rom`, `tc2048.rom` …), `keymap.bin`, `menu.def`; TBBLUE.FW writes `config.ini` here too |
| `nextzxos/` | **yes** | NextZXOS itself: the Browser, NextBASIC, `tapload.bas` etc. |
| `dot/` | **yes** | NextZXOS dot commands; `NEXLOAD` among them starts `.nex` files |
| `sys/` | **yes** | system files (`RTC.SYS`, `env.cfg` …) |
| `tmp/` | **yes** | temporary files; the emulator also uses `/tmp/next/` for browser and Web-catalog launches |
| `apps/`, `demos/`, `games/`, `home/`, `docs/`, `extras/` | optional | programs, demos and games, documentation |
| `TBBLUE.TBU` | no | the FPGA core update for the real board — not needed by the emulator |
| `src/` (git snapshot only) | no | sources |

What a missing file looks like:

| Missing | What happens |
|---|---|
| `TBBLUE.FW` in the root | NextZXOS boots **directly** from `enNextZX.rom`, with no boot screen and no personality menu |
| `enNextZX.rom` / `enNxtmmc.rom` | NextZXOS does not start; only the built-in 128K ROM remains — enough for `.nex` / `.sna` only |
| `enNextMF.rom` | no Multiface (Alt+F10 in NextZXOS), the NextZXOS Browser cannot launch snapshots |
| `dot/NEXLOAD` | `NextZXOS /dot/NEXLOAD is missing` when a `.nex` starts |
| `nextzxos/tapload.bas` | `NextZXOS /nextzxos/tapload.bas is missing` when a tape starts from the Web catalog |
| `machines/next/esxmmc.bin` | the 48K / 128K / +2 / TC2048 / Pentagon personalities start without esxDOS |
| `DivmmcROM = YES` in the TBBLUE.FW config menu | the same — DivMMC is off in the personalities and esxDOS never loads, see [below](#esxdos-for-the-48k--128k--pentagon-personalities) |

The emulator looks for the ROMs in `/roms/next/` first, then in
`/machines/next/`, so a minimal card for a direct boot only needs
`/machines/next/enNextZX.rom` + `enNxtmmc.rom` (+ `enNextMF.rom`) and the
`nextzxos/`, `dot/`, `sys/`, `tmp/` folders.

### esxDOS for the 48K / 128K / Pentagon personalities

NextZXOS itself does not use esxDOS, but the TBBLUE.FW personalities that name no
DivMMC ROM of their own in `menu.def` (ZX Spectrum 48K, 128k, +2, 48K Gosh
Wonderful, Looking Glass, Timex TC2048, Pentagon 128K) turn DivMMC on with the
**`esxmmc.bin`** ROM. The distribution does **not** ship it:

1. Copy `ESXMMC.BIN` from [esxdos089.zip](http://www.esxdos.org/files/esxdos089.zip)
   to **`/machines/next/esxmmc.bin`**.
2. Copy `BIN`, `SYS`, `TMP` from the same archive to the card root — the system
   files esxDOS loads (details: [EN-esxDOS](EN-esxDOS)). They do not collide with
   the Next distribution: `ESXDOS.SYS` and `RTC.SYS` live happily in one `/SYS`.
3. **Turn DivMMC on in the TBBLUE.FW config menu.** Press **Space** on the boot
   screen and, under *Options (not used by NextZXOS)*, set **`DivmmcROM`** to
   `YES` (cursors move, **Space** toggles, **Enter** saves). The default is `NO`
   (`divmmc=0` in `/machines/next/config.ini`), and with it the personalities
   start without esxDOS even when `esxmmc.bin` and the folders are in place.
   Leave `Divmmc HW` at `YES`.

![TBBLUE.FW config menu: DivmmcROM = YES](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/next/tbblue-divmmcrom.png)

In such a personality **Alt+F10** is the DivMMC Drive button and opens the esxDOS
NMI browser (or the [LFN Browser](EN-esxDOS#lfn-browser) — confirmed on real
hardware in the Pentagon personality).

### Step by step

1. Format the card as **FAT32** (FAT16 reads too; **exFAT does not**). On Windows
   cards of 32 GB and up are formatted with `format X: /FS:FAT32`.
2. Unpack `sn-complete-24.11.zip` (or `sn-lite`) **into the card root**. You
   should end up with `/TBBLUE.FW`, `/machines/next/enNextZX.rom`, `/nextzxos/`,
   `/dot/NEXLOAD`, `/sys/`, `/tmp/` — with no intermediate folder named after the
   archive.
3. *(Optional)* add esxDOS for the personalities as above.
4. Insert the card and pick *Machine → Spectrum Next* → `NextZXOS`. Switching to
   the Next and back always reboots the board.
5. The built-in FPGA bootrom starts `TBBLUE.FW`: the boot screen, then the default
   personality — usually *ZX Spectrum Next (standard)* — and NextZXOS with its
   Browser / NextBASIC menu.

On the TBBLUE.FW boot screen:

| Key | What it does |
|---|---|
| **Space** | the config menu: pick a personality and its settings; the choice is saved to `/machines/next/config.ini` |
| **N** + **X** (held) | reset `config.ini` to defaults |
| **C**, **U** | extra FPGA cores and the firmware updater — real-board features, not used by the emulator |

You can also keep one card for everything: the Next distribution sits next to the
games and the esxDOS files of the other machines. Its folders (`machines`,
`nextzxos`, `dot`, `sys`, `tmp`, `apps`, `demos`, `games`, `home`) do not clash
with the emulator's own files.

### The card and fragmentation

The Next always works with **the real SD card** through DivMMC (the `DivSD` mode is
switched on by itself; `.mmc` images are not used on the Next). Some games stream
their files from the card and refuse a fragmented file — such files can be made
contiguous with `tools/defrag.sh`, see [EN-esxDOS](EN-esxDOS#defragmenting-the-card).
Do not use the Windows defragmenter: it moves the FAT32 root, and the
[LFN Browser](EN-esxDOS#the-card-root-shows-tbufile-dir-or-garbage) can no longer
see the card.

NextZXOS gets file paths in 8.3 form; a file inside a folder whose name is longer
than 12 characters or has spaces gives `Cannot resolve Next file path on SD card`.

## Running programs

| What | How | Needs |
|---|---|---|
| `.nex` | **F5** / the file browser, Enter | with NextZXOS running it goes through `/dot/NEXLOAD`, otherwise through the built-in loader. From another machine the emulator reboots into the Next by itself |
| `.snx`, `.bas` (NextBASIC) | **F5**, Enter | NextZXOS running (`SNX needs running NextZXOS with raw SD access`); the `.bas` tokeniser needs NextZXOS 2.01+ |
| `.pss` | **F5** or the quick slots (F3 / F4) | the whole Next is saved and restored; old `.sna` slots do not load on the Next |
| Web-catalog games | *Web Archives* → **ZX Spectrum Next (itch.io)** | WiFi and NextZXOS running; the archive is unpacked to `/tmp/next/<id>/` and started through NextZXOS, a game already unpacked starts without a new download. See [EN-Web-Archives](EN-Web-Archives) |

Launch errors: `NextZXOS is not running (TBBLUE.FW on the SD card?)` — the machine
has not reached NextZXOS yet, or it is not on the card; `NextZXOS <kind> launch
failed (error N)` — an error inside NextZXOS.

## Keyboard and hot keys

| Keys | What they do on the Next |
|---|---|
| **Alt+~** | toggle the Next layout (`Next keyboard ON` / `OFF`). On: left Alt = EXTEND, right Alt = GRAPH, Tab = TRUE VIDEO, `\` = INV VIDEO. Off: Tab = EXTEND |
| Esc, \`, Backspace, Caps Lock | BREAK, EDIT, DELETE, CAPS LOCK — in both modes |
| **Alt+F10** | in NextZXOS — the Multiface NMI (NextZXOS switches the DivMMC NMI off itself, hence the `DivMMC NMI disabled` toast); in the esxDOS personalities — the DivMMC Drive button |
| **F11** | reset: NextZXOS restarts without the TBBLUE.FW screen; a hard reset goes through TBBLUE.FW again |

Everything else is as usual, see [EN-Hot-keys](EN-Hot-keys).

## Limitations

* RGB333 colours map to the nearest of the ~200 colours the output can show.
* Memory contention is modelled only at 3.5 MHz with 48K/128K/+3 timing.
* Not emulated yet: relative (unified) sprites, the copper's horizontal WAIT, the
  Next UART (apart from the ZiFi bridge), the zxnDMA prescaler.
* The extra FPGA cores (the **C** menu) and `TBBLUE.TBU` updates are not
  available: *Select Core → Flash* runs through without storing anything and
  shows `Flashing FPGA cores is not supported`, starting a core shows
  `FPGA core N: not supported`; the ZX80 / ZX81 personalities in `menu.def` may not work.

## Links

- [specnext.com — latest distro](https://www.specnext.com/latestdistro/) — the System/Next distribution
- [gitlab.com/thesmog358/tbblue](https://gitlab.com/thesmog358/tbblue/-/tree/master) — the distribution tree in git
- [wiki.specnext.dev](https://wiki.specnext.dev/Main_Page) and the [FAQ](https://wiki.specnext.dev/FAQ) — Next documentation, card requirements included
- [NextBench](https://zxnext.uk/nextbench/) — a windowed desktop and file manager for the Next (`NextBench.nex`; unpack the archive into the card root)
- [zxnext.uk/docs](https://zxnext.uk/docs/) — the NextBuild Studio documentation (developing for the Next)
- [EN-esxDOS](EN-esxDOS) — esxDOS and the LFN Browser
- [t.me/specnext](https://t.me/specnext) — the ZX Spectrum Next Telegram chat
