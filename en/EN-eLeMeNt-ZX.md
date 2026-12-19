# eLeMeNt ZX

← [EN-Menu-Machine](EN-Menu-Machine)

*Since 1.1.4.* The **eLeMeNt ZX** is a modern FPGA Spectrum (an
Alchitry board with a real Z80) by LMN128. Its classic part is a Pentagon 1024, DivSD
with esxDOS, ULA+, Timex, TurboSound FM, SAA1099, Z80 DMA and a Z-Controller; on top of
that comes its own hardware behind the ZXi ports: **HGFX** graphics, URAM extended
memory, FastDMA, SoundDMA, SID. All the extended hardware is off by default and a
program switches it on itself — so ordinary Spectrum software runs as on a Pentagon.

## What you need

* a **VGA/HDMI** build on the RP2350, a **16 MB** image (4 MB images have no eLeMeNt ZX, see [EN-Firmware](EN-Firmware));
* a module with **at least 4 MB of QSPI (butter) PSRAM** — without it there is no
  *eLeMeNt ZX* row in the menu; the **AA-SRAM** board (4 MB more URAM) needs 8 MB of PSRAM;
* an **SD card** with esxDOS (`/SYS`, `/BIN`) — eLeMeNt software is started from esxDOS,
  see [EN-esxDOS](EN-esxDOS).

## Choosing the machine

*Machine → eLeMeNt ZX* — one machine with the board's eight personalities (register
`e_zxi_000`, the *Machine* item in SetUp):

| Option | What it is |
|---|---|
| `ZX Spectrum 48` | 48K |
| `ZX Spectrum 128/+2` | 128K |
| `ZX Spectrum +2A` | +2A |
| `Pentagon 128` / `512` / `1024` / `4096` | Pentagon with that much memory |
| `Didaktik Gama 80` | Didaktik Gama |

The menu subheader names the running personality. The personality can also be changed
from SetUp itself — the menu and SetUp always show the same one.

## SetUp — the board settings

The real board has its own settings firmware, **SetUp**: the personality, CPU speed,
the DivSD / esxDOS mode, sound, video and so on. In the emulator it opens the same way as
on the hardware:

* **hold F11 for longer than 1.5 seconds** — a long press of the board's RESET button.
  F11 released sooner is a plain reset;
* or **Alt+F11 → SetUp (firmware)**.

The SetUp options and the emulator's settings follow each other both ways: what you
change in SetUp shows in the menu and the other way round. Leaving SetUp restarts the
machine, as on the board. Since 1.1.5 that restart (Shift+R / Shift+L,
or a personality picked in the menu) is a power cycle of the machine without rebooting
the RP2350, unless a saved setting needs one; and **F11 pressed inside SetUp** leaves it
the way Shift+R does — before, what SetUp had saved was not applied.

**Nothing needs to be flashed or downloaded.** The board's SetUp and its esxDOS (the
MB03+SD build) are **built into the pico-speccy firmware** and write themselves into the
FlashRAM on the machine's first start (SetUp into block 7, esxDOS into block 4 of the ROM
Areas). The flashers from the board's site (`FlashSetup.tap` / `FlashSetUp_V2.tap`,
`ElCoreUp.tap`) are not needed by the emulator — only if you want a newer SetUp than the
built-in one (20260406). The FPGA core (`ElCoreUp.tap`) means nothing to the emulator at all.

The FlashRAM image (the four ROM Areas) is kept on the SD card in
`/pico-speccy/roms/element/flash.bin`, the non-volatile FRAM (SetUp settings, counters) in
`/pico-speccy/roms/element/fram.bin`. Missing files are created automatically.

## Keys

| Key | On the board |
|---|---|
| **F11** | RESET: a short press resets |
| **F11, held > 1.5 s** | RESET held — enters **SetUp** |
| **Alt+F11** | the *Reset to…* menu: `SetUp (firmware)`, `Soft reset (warm)`, `Hard reset (cold)` |
| **Win+F11** | the **EXTRA** button ("ZX + F11" in the board manual) |

## Disks and esxDOS

The eLeMeNt has no floppy drive: esxDOS emulates disks over the SD card (DivSD).
*Devices → esxDOS* defaults to `DivSD` with the **built-in** esxDOS; SetUp can switch the
board to its own "MB03+SD" esxDOS build from FlashRAM. The SetUp mode **divSD + MB02+**
gives an MB-02+ with BS-DOS beside esxDOS over the shared 512 KB. The board has its own
Z-Controller.

## What is emulated

* the ZXi registers (`#7C3B/#7D3B`, `#783B/#793B`), the ZX-Uno registers on `#FC3B/#FD3B`
  (shared with the ZiFi bridge);
* **URAM** — 2 MB, 4 MB more with AA-SRAM; **LCU**, **FastDMA** and the Z80 DMA, LIFO;
* **HGFX 1–7**, **HRC** (with Gigascreen), **HRXC**, KeyLayer, Radastan and **HAM8**
  graphics — drawn on the second core;
* sound: **SoundDMA** (8 channels), **SID** on `#6C3B/#6D3B`, TurboSound FM, SAA1099, the
  DACs (Covox / Soundrive);
* CPU speed modes, the **RTC72421** clock, FlashRAM with four ROM Areas and the FRAM, UART.

Missing or approximate: there are no FPGA core sources, so the references are the
documentation, LnxSpectrum and the programs themselves. 256-colour modes are shown with a
limited palette (per frame, as many colours as the video output gives: 222 on HDMI, through HSTX
since 1.1.6 and through PIO since 1.1.7, 168 before; with more colours than that, the most used in the picture get their
own slots and the rest take the nearest), HGFX 3 (512×384)
with skipped lines. Heavy HGFX demos (HAMCOLOR, PLANETOS, NETHER EARTH) hold 48.8 frames/s;
if frames run late, turn on *Video → Frame skip* (see [EN-Menu-Video](EN-Menu-Video)).

## Where to get software

eLeMeNt programs come as `.TAR` or `.TAP` and are started from esxDOS (F5 browser, NMI
browser). Some software is marked `eZX` — it runs only on the eLeMeNt, not on an MB03+
(Another World, HGFX-HAM videos, PF 2026, LnxView).

## Links

- [eLeMeNt ZX — board site](https://sites.google.com/view/elementzx/home?authuser=0) — news and the author's diary (LMN128's Diary), Telegram and Facebook links
- [eLeMeNt ZX — Download](https://sites.google.com/view/elementzx/download) — the update pack for the real board (`FlashSetup.tap`, `ElCoreUp.tap`) and programs; the emulator does not need the pack — SetUp and esxDOS are already built in
- [eLeMeNt ZX / MB03+ documentation](https://element.zxfiles.net/DOCS/INFO.HTM) — index: manuals, programmer's reference, esxDOS and WiFi utilities, emulators, schematics
- [eLeMeNt ZX — Programmer's Reference](https://element.zxfiles.net/prog/eLeMeNt%20ZX%20-%20Programmer's%20Reference.pdf) — programmer's reference (PDF): ZXi registers, HGFX, URAM, DMA, sound
- [ELMB-GFX.TXT](https://element.zxfiles.net/DOCS/ELZXMB/ELMB-GFX.TXT) — table of eLeMeNt ZX / MB03+ graphics modes: resolution, colours, file size and extension
- [ZX Files: eLeMeNt / MB03+ software](https://zxfiles.net/zxmb03.php) — programs, games, music, HGFX demos and flashers (core update, SetUp)
