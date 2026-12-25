# Audio

← [EN-Menu](EN-Menu)

Since 1.1.8 the rows sit under four headings: *Output*, *AY / FM*, *Sound cards* and
*DAC / MIDI*.

| Row | Values | Applied |
|---|---|---|
| ***Output*** | | |
| **Audio driver** | `Auto`, `PWM`, `I2S`, `AY 595`, `HDMI`, `PCM5122` | reboot |
| **Volume boost** | `+0` … `+64` | persist only |
| ***AY / FM*** | | |
| **AY-3-8912** | `Yes` / `No` | live |
| **AY stereo mode** | `ABC`, `ACB`, `BAC`, `CBA`, `Mono` | live |
| **TurboSound** | `Off`, `On` | needs memory |
| **TurboSound FM** | `Yes` / `No` | needs memory |
| ***Sound cards*** | | |
| **General Sound** | `Off`, `General Sound`, `NeoGS` | reboot |
| ↳ Clock | `12` … `24 MHz` (classic GS only) | live |
| ↳ RAM | `512 KB`, `2 MB`, `4 MB` | reboot |
| **MoonSound (OPL4)** | `Yes` / `No` | reboot |
| **PI-CARD MUSICA** | `Yes` / `No` | reboot |
| **SAA1099** | `Yes` / `No` | needs memory |
| **VGM chips** › | submenu | needs memory |
| ***DAC / MIDI*** | | |
| **Covox port** | `Off`, `#FB`, `#DD` | needs memory |
| **SounDrive** | `Auto (Profi only)`, `On`, `Off` | needs memory |
| **MIDI** | `Off`, `AY`, `ShamaZX`, `DLS Wavetable` | live |
| ↳ Bank set | bank list | live |

Master volume is the **Volume** row in the root menu (range −16…0) or the
**F9 / F10** keys.

## Audio driver

Where sound goes. The list is per board: `HDMI` exists only in VGA/HDMI builds,
`PCM5122` only where that I2S DAC is wired (Waveshare PiZero boards). `Auto`
picks the best available, `AY 595` outputs through a 595 shift register (Murmulator 1.x and 2.0 only). Read
once at start.

**Sound over HDMI only with `HDMI`.** `Auto` plays on the analog output (PCM5122 /
I2S DAC / PWM), on an HDMI display too. In 1.1.5 Auto was named
`Auto (DAC or PWM, and HDMI)` in VGA/HDMI builds and on an HDMI display played over
HDMI and the analog output at once; 1.1.6 rolls that back: a DVI
monitor goes dark once audio packets are sent, and the board cannot tell DVI from
HDMI.

Since 1.1.5 HDMI audio sends its clock packets (ACR) during the picture as well, not
only in the blanking: some TVs dropped the sound for milliseconds in the 720×576 modes.

## AY and TurboSound

* **AY-3-8912** — the [AY chip](https://en.wikipedia.org/wiki/General_Instrument_AY-3-8910) itself. 128K/Pentagon always need it; the row
  mostly matters for 48K.
* **AY stereo mode** — channel panning: `ABC`, `ACB`, `BAC`, `CBA` or mono.
  The letters give the channel order from left to right; `CBA` mirrors `ABC`.
  `BAC` and `CBA` were added to main after 1.0.7.
* **TurboSound** — [a second AY](https://speccy.info/Turbo_Sound) (two chips, selected through `#FFFD`).
* **TurboSound FM** (the row was *TurboSound FM(2xYM2203)* from 1.0.10 to 1.1.7) — the [TSFM board](https://speccy.info/TurboSound_FM): **two [YM2203](https://en.wikipedia.org/wiki/Yamaha_YM2203)**, i.e. two "AY + FM" pairs.
  Chip and mode selection go through the NedoPC `%11111frc` pseudo-registers
  (`#F8`…`#FF`), plus `#F0`/`#F1`, the scheme the VGM plugin uses.

  Worth knowing: **on the real board the FM output powers up muted**, and
  ordinary TurboSound software (which only ever writes `#FF`/`#FE`) never
  un-mutes it — that is not an emulation bug. And with the option off, a
  TSFM-targeting demo hangs exactly as it would on a real machine without the
  card.

## SAA1099

The single [SAA1099 chip](https://en.wikipedia.org/wiki/Philips_SAA1099) (port `#FF`, as on Karabas). If the **CMS** pair is
enabled at the same time, the pair owns the `#FF` ports — one card at a time, as
on real hardware.

## VGM chips

The chips only the **VGM player plugin** for the esxDOS NMI browser drives (see
[EN-Menu-Devices](EN-Menu-Devices)). Grouped into their own submenu so they do
not clutter the native-Spectrum rows.

| Row | Chip | Ports |
|---|---|---|
| **All** | flips the whole card family at once | — |
| **YMF262 (OPL3)** | [YMF262](https://en.wikipedia.org/wiki/Yamaha_OPL) | `#C4`/`#C5` (set 1), `#C6`/`#C7` (set 2) |
| **YM2413 (OPLL)** | [YM2413](https://en.wikipedia.org/wiki/Yamaha_YM2413) (SMS-FM / MSX-MUSIC) | address `#C0`, data `#C1` |
| **2x SAA1099 (CMS)** | CMS / Game Blaster, 2×SAA1099 @ 7.159 MHz | chip 1 on `#00FF`/`#01FF`, chip 2 on `#02FF`/`#03FF` |
| **2x SN76489** | the SN76489 pair (Sega arcades) | `#C3` (chip 1, `#C9` alias), `#C2` (chip 2) |
| ↳ **Clock** | master clock of the SN pair | `3.58 MHz`, `2 MHz`, `4 MHz` |

`All` reads `Yes` only when **every** chip is on; the individual rows reconcile
with it automatically.

About the SN clock: every known dual-chip arcade rip runs at 2 MHz (Sega
System 1/2) or 4 MHz (Super Locomotive), not at the SMS-standard 3.579545 MHz.
The plugin streams raw register writes and cannot rescale the clock upwards, so
the choice has to live here.

Turning esxDOS off disables all of these automatically (enabled and unreachable
they would only cost memory — about 27 KB with everything on). Enabling any of
them with esxDOS already off is fine and is never reverted.

**On TS-Conf** there is no esxDOS plugin, but there is a player of its own —
Wild Commander's `VGMPLAY.WMF`. It drives OPL3, AY and SAA only, so the
**YM2413 (OPLL)** and **2x SN76489** rows are greyed out here and `All` leaves
them alone. Leaving TS-Conf for another machine turns the whole VGM family off —
except for a chip you enabled after picking the machine.

### The plugin

The chips are useless on their own — what drives them is the **VGM Player**
plugin for the esxDOS NMI browser.

| Version | Repository |
|---|---|
| 0.61 | [Alex-Zor/VGM-Plugin-for-DivMMC](https://github.com/Alex-Zor/VGM-Plugin-for-DivMMC) — the original |
| 0.63 | [drewpo28/VGM-Plugin-for-DivMMC](https://github.com/drewpo28/VGM-Plugin-for-DivMMC) — a fork with additions and fixes; a pull request has been sent to the author |

The built plugin lives in the
[`compiled`](https://github.com/drewpo28/VGM-Plugin-for-DivMMC/tree/main/compiled)
folder (the `VGM` file, also [here](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/VGM)). Put it on the SD card, or into the DivMMC/DivIDE image,
under `\BIN\BPLUGINS`, and `.vgm` files then play straight from the NMI browser.

What came after 0.61:

* **0.62** (azesmbog) — SAA1099 / 2×SAA1099, YM2413 and SN76489 / 2×SN76489,
  plus the new "PLUG" plugin header. Those are exactly the chips added to the
  emulator.
* **0.63** — leaving the player now mutes **every** chip declared in the VGM
  header's `chips_mask`, not only the one shown on the "Chip:" line:
  multi-chip files (Robocop — YM2203 + YM3812) no longer leave a hanging note.
* **0.63** — YM2203 chip select for FPGA implementations: commands `0x55`/`0xA5`
  first write the canonical select to `#FFFD` (`$FB` = chip 1, `$FA` = chip 2,
  `f=0` clears `FM_DIS`) and only then the plugin-style `#F0`/`#F1`, so
  2×YM2203 files address both chips correctly on either kind of hardware. Note
  that bit 0 means the opposite thing in the two schemes.
* **0.63** — clock conversion for YM2203 and AY-3-8910. Arcade rips are logged
  at their own clock (1943 — 1.5 MHz, Amstrad CPC — 1 MHz, Atari ST — 2 MHz,
  Vectrex — 1.5 MHz) and used to play 10–15 semitones too high on TSFM/ZX. Now,
  when the header clock differs from the target by more than ~3%, F-num/block
  values and SSG periods are rescaled on the fly. Native rips (TSFM
  3.5/3.58 MHz, ZX/Pentagon/MSX 1.7734 MHz) pass through untouched.

Music: `.vgm` packs from [VGMRips](https://vgmrips.net/) — downloadable straight
from [EN-Network](EN-Network), where `.vgz` is unpacked on the way in — or the
ready-made [flash_pentadiv.rar](https://zxaaa.net/ARHIVE/flash_pentadiv.rar)
collection.

## ZXM-MoonSound (OPL4)

The row is *MoonSound (OPL4)* (*ZXM-MoonSound (OPL4)* before 1.1.8).

*From 1.1.1.* Emulates Mick's
[ZXM-MoonSound](http://micklab.ru/My%20Soundcard/ZXMMoonSound.htm) card built on the
[YMF278B (OPL4)](https://en.wikipedia.org/wiki/Yamaha_YMF278). The chip has two
halves:

![ZXM-MoonSound: the FM half on #C4-#C7, the wave half on #7E/#7F, the YRW801 ROM and 1 MB of sample RAM](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/audio/zxm-moonsound.svg)

| Half | Ports | What it is |
|---|---|---|
| FM | `#C4`-`#C7` | the same OPL3 (18 FM channels) as *VGM chips → YMF262 (OPL3)*; comes up with the card |
| Wavetable | `#7E` / `#7F` (outside TR-DOS) | 24 sample channels: the **YRW801** ROM (2 MB, Yamaha's General MIDI set) + 1 MB of sample RAM |

Both halves are synthesized on the second core (core1) and mixed with the rest of
the machine's sound.

**What it needs:**

* a module with **QSPI (butter) PSRAM** — it holds the card's 1 MB of RAM, and on
  the 4 MB firmware the ROM as well; without it the row is not shown;
* the **YRW801 ROM**: built into the `-16MB` firmware; the plain (4 MB) one reads
  it from the SD card as **`/pico-speccy/roms/yrw801.rom`** (a 2 097 152-byte dump).
  Which firmware you have: [EN-Firmware](EN-Firmware).

The `MoonSound` line of *Help → Emulator info* shows the state: `On (#C4-#C7, #7E/#7F)`,
`On, ROM from SD`, `No PSRAM` or `No yrw801.rom`.

On a **Quorum** `#7E` is also the extended keyboard: from 1.1.4 `#7E`
reads go to the keyboard there, while `#7F` reads and all writes stay the card's — see
[EN-Menu-Machine](EN-Menu-Machine#quorum).

What to run: **MoonService** (the card's test and flasher — the emulation answers
the AM29F016 flash autoselect, but nothing is written to the ROM), Mick's **MWM**
player (`moonsound_14.trd`), and on TS-Conf `VGMPLAY.WMF` from Wild Commander
(OPL4 VGMs). The built-in [EN-Pico-Zx-Player](EN-Pico-Zx-Player) plays YMF278B VGMs too.

## PI-CARD MUSICA

*From 1.1.1.* Emulates the **PI-CARD** with HRDY's
[PI-MUSICA](https://github.com/demyanenko-d/PICARD-MUSICA) firmware: the Spectrum
does not decode the music itself, it hands the file to the card, which plays it on
top of the machine's sound.

![PI-CARD MUSICA: the plugin sends the file over #63/#67, the card decodes it and mixes the sound in](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/audio/picard-musica.svg)

* Ports: `#63` — command code, `#67` — checksummed frames with the arguments and
  the file data.
* Formats: **MOD, S3M, XM, IT** and **MID**, decoded by the same decoders as the
  built-in [EN-Pico-Zx-Player](EN-Pico-Zx-Player); the sound follows the master
  volume together with the ZX and General Sound.
* Needs a module with **QSPI (butter) PSRAM** (the card's file lives there), as the
  Pico-Zx-Player does. Not available on the Profi.
* Turn it on with *Audio → PI-CARD MUSICA* = `Yes`; applied after a reboot. The
  `PI-CARD MUSICA` line of *Help → Emulator info* shows the state.

### The Tracker player plugin

The card is driven by AlexZor's **Tracker player** plugin for the esxDOS NMI
browser:

1. Download [Tracker-player-0.2.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PICARD-MUSICA/Tracker-player-0.2.zip) (v0.2, 18 October 2026) — it holds
   `IT`, `MID`, `MOD`, `S3M`, `XM` (one per extension) and `readme.txt`.
2. Copy the five files to the SD card (or into the DivMMC/DivIDE image) under
   **`/BIN/BPLUGINS`**.
3. Turn on esxDOS ([EN-Menu-Devices](EN-Menu-Devices#esxdos)) and *Audio → PI-CARD
   MUSICA*, reboot.
4. Open the NMI browser and pick a `.mod` / `.s3m` / `.xm` / `.it` / `.mid` file —
   the plugin starts playing. v0.2 has pause, fast-forward and a progress bar.

The plugin is an alpha. Updates and plugins for other cards are posted in the
[PentaDiv](https://t.me/pentadiv/1/4290) Telegram channel.

## Covox and SounDrive

* **Covox port** — an 8-bit [Covox DAC](https://speccy.info/Covox) on port `#FB` or `#DD`.
* **SounDrive** — an 8-bit [SounDrive stereo DAC](https://speccy.info/SounDrive): left channel on `#0F`/`#1F`/`#3F`, right
  on `#4F`/`#5F`, both on `#FB`. `Auto` enables it on Profi only, where CP/M games
  really do stream PCM there.

Covox and SounDrive share one buffer, which is why changing either makes the menu
reconcile the audio subsystems as a whole.

## MIDI

| Variant | What it is |
|---|---|
| `Off` | disabled |
| `AY` | MIDI out through the AY port (bit-bang) to an external UART |
| `ShamaZX` | the ShamaZX scheme |
| `DLS Wavetable` | the built-in wavetable synth playing a real [General MIDI](https://en.wikipedia.org/wiki/General_MIDI) bank (`GM.DLS`) from the SD card |

The row below applies to `DLS Wavetable` only:

* **Bank set** — the bank list plus on-device `.dls` conversion
  (**Enter** — select / install).

**Where the bank lives is decided automatically** — the *Bank storage* row is
gone. On a board with QSPI (butter) PSRAM the bank is reloaded from the card at
every boot and the ceiling is measured in megabytes; on a board without one it
lives in flash. If a bank does not fit the ordinary flash partition (1.69 MB) on a
board **without** QSPI PSRAM, the firmware gives it the region holding ROMs that
board can never use anyway (the Scorpion GMX boot ROM and the TS-BIOS pages) — the
`Scorpion ... GMX` and `TS-Conf` rows then disappear from the Machine menu until
the next reflash. The region is only given away **when a bank actually needs it**.
A bank that still does not fit is kept off the list (*Bank too big to install*).
Details are on the [EN-MIDI](EN-MIDI) page.

## General Sound

| Variant | What it is |
|---|---|
| `Off` | disabled |
| `General Sound` | the classic [GS](https://speccy.info/General_Sound): its own Z80 on core1, 2 MB of sample RAM, a ring-buffered DAC, a host→GS FIFO for no-handshake loaders |
| `NeoGS` | the [NedoPC card](https://speccy.info/NeoGS) with its original firmware 1.11: SD access through the card's own SPI ports, VS1011-style MP3 decoding (Neo Player Light, Z-Player), ZX-DMA transfers |

PSRAM is required (the row is absent without it). **NeoGS is offered only on
boards with QSPI (butter) PSRAM**: the card firmware *executes* from its physical
pages 0 and 1, which needs real pointers — something SPI PSRAM cannot hand out.

* **Clock** (classic GS only) — `12`, `13`, `14`, `20`, `24 MHz`. NeoGS has no
  Clock row since 1.0.10: it always runs on Auto — the card's own firmware picks
  the clock (CKSEL), as on the real card. A forced rate saved by an older build is
  reset to Auto at boot.
* **RAM** (NeoGS only) — `512 KB` / `2 MB` / `4 MB`; firmware 1.11 auto-detects
  the size. **On TS-Conf the ceiling is 2 MB**: the machine's fixed 4 MB of RAM
  and the card's sample RAM live on the same butter PSRAM chip, and 4 MB each
  does not fit. A `4 MB` pick is lowered by the menu here, with a
  "NeoGS RAM: 2 MB max on TS-Conf" note, and the card holds that ceiling anyway.

Like the real card, NeoGS is **not reset by a ZX reset** (only the host FIFOs are
flushed); **F11** resets the card fully.

## Volume boost

Extra amplification, 0…64, for quiet output configurations.

## Pico-Zx-Player

The *Audio → Pico-Zx-Player* submenu (`Loop count`, `Fade time`) existed from 1.0.10
to 1.1.3; since 1.1.4 it is gone. The loop count and the fade time are
set with the **L** and **F** keys in the player itself and saved when it closes, see
[EN-Pico-Zx-Player](EN-Pico-Zx-Player).

---

## Links

- [Philips SAA1099](https://en.wikipedia.org/wiki/Philips_SAA1099) — the chip
- [TurboSound FM (NedoPC)](http://nedopc.com/TURBOSOUND/ts-fm.php) — manual, schematic, CPLD firmware; the site has a self-signed certificate
- [NeoGS (tslabs mirror)](https://github.com/tslabs/neogs) — the NedoPC card's sources and documentation
- [VGM Player plugin](https://github.com/Alex-Zor/VGM-Plugin-for-DivMMC) — the plugin the VGM chips exist for (the original, 0.61)
- [VGM Player plugin — fork](https://github.com/drewpo28/VGM-Plugin-for-DivMMC) — 0.63, additions and fixes; the built plugin is in [compiled](https://github.com/drewpo28/VGM-Plugin-for-DivMMC/tree/main/compiled)
- [VGMRips](https://vgmrips.net/) — .vgm packs
- [flash_pentadiv.rar](https://zxaaa.net/ARHIVE/flash_pentadiv.rar) — a ready-made collection of .vgm tunes
- [embedded-midi-synth](https://github.com/xrip/embedded-midi-synth) — the wavetable engine and bank conversion tools
- [PCM5122 Audio Board](https://www.waveshare.com/wiki/PCM5122-Audio-Board-A) — the DAC board, an Audio driver option
- [EN-MIDI](EN-MIDI) — wiki page: the GM.DLS bank and its conversion
- [ZXM-MoonSound](http://micklab.ru/My%20Soundcard/ZXMMoonSound.htm) — Mick's YMF278B (OPL4) card: schematic, firmware, software (Russian)
- [Yamaha YMF278](https://en.wikipedia.org/wiki/Yamaha_YMF278) — the OPL4 chip
- [PICARD-MUSICA](https://github.com/demyanenko-d/PICARD-MUSICA) — HRDY's PI-MUSICA firmware for the PI-CARD, [releases](https://github.com/demyanenko-d/PICARD-MUSICA/releases)
- [Tracker-player-0.2.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PICARD-MUSICA/Tracker-player-0.2.zip) — AlexZor's esxDOS NMI browser plugin for the PI-CARD MUSICA, goes to `/BIN/BPLUGINS`
- [esxDOS plugins for the PI-CARD MUSICA](https://t.me/pentadiv/1/4290) — Telegram, PentaDiv
- [AY-3-8912](https://sinclair.wiki.zxnet.co.uk/wiki/AY-3-8912) — the AY on real machines: ports `#FFFD`/`#BFFD` and the clock of each model

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
