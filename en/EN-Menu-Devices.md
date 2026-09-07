# Devices

← [EN-Menu](EN-Menu)

Everything the emulated machine is plugged into: tape, disk interfaces, IDE, the
clock. This used to be two top-level menus (Storage and Devices), which split one
question across two places.

The pattern of this menu: **the feature itself is a `Yes`/`No` row, and its own
settings sit indented below it**. Those settings are always visible but stay
greyed and inert while the feature is off — so you can see what depends on what.

| Row | Values |
|---|---|
| **Tape** › | submenu, see below |
| **Betadisk** | `Yes` / `No` |
| ↳ Drives A-D | drive list |
| ↳ Fast mode | `Yes` / `No` |
| ↳ Sound and LED | `Off`, `LED`, `Sound`, `Sound + LED` |
| ↳ TR-DOS ROM | `5.03`, `5.04TM`, `5.05D`, `Custom` |
| ↳ Auto-boot | `Yes` / `No` |
| **esxDOS** | `Off`, `DivMMC`, `DivIDE`, `DivSD` |
| ↳ Images hd0 / hd1 | images (DivMMC/DivIDE) |
| **MB-02+** | `Yes` / `No` |
| ↳ Drives 1-4 | drive list |
| ↳ Sound and LED | as Betadisk |
| **Z-Controller** | `Yes` / `No` |
| **IDE / HDD** | `Off`, `NEMO`, `PROFI` |
| ↳ Images hd0 / hd1 | images |
| ↳ Create image | create an empty image |
| **RTC + NVRAM** | `Yes` / `No` |

## Tape

| Row | What it does |
|---|---|
| **Select file** | pick a [`.tap`](https://sinclair.wiki.zxnet.co.uk/wiki/TAP_format) / [`.tzx`](https://sinclair.wiki.zxnet.co.uk/wiki/TZX_format) / [`.pzx`](https://sinclair.wiki.zxnet.co.uk/wiki/PZX_format) |
| **Play / Stop** | start/stop the tape (same as F6) |
| **Tape browser** | block list with jump-to-block (F7) |
| **Player mode** | `Emulated` — normal operation; `Player` — tape-player mode: AY and SAA are disabled and the volume is forced to maximum |
| **Fast tape load** | flashload of standard loaders |
| **R.G. ROM timings** | Rodolfo Guerra's fast ROM routines, with on-the-fly translation of standard-speed blocks |
| **Auto-start** | start the tape automatically after loading a file |

## Betadisk

[Beta Disk](https://en.wikipedia.org/wiki/Beta_Disk_Interface) (WD1793) emulation with four drives. Formats: **[TRD](https://sinclair.wiki.zxnet.co.uk/wiki/TRD_format), [SCL](https://sinclair.wiki.zxnet.co.uk/wiki/SCL_format), [UDI](https://sinclair.wiki.zxnet.co.uk/wiki/UDI_format), FDI**
(read and write) and **TD0** (Teledisk, read-only).

**Drives A-D** is a level listing the drives. On a drive row:

| Key | Action |
|---|---|
| Enter | mount an image |
| F2 | toggle write protect |
| F8 | eject |

Drive status is shown inline in the row. The same slot picker appears as a popup
when an image is mounted from the file browser (F5).

* **Fast mode** — fast FDC instead of realtime.
* **Sound and LED** — drive indication: the corner LED, mechanical head
  click/seek sound, or both.
* **TR-DOS ROM** — which [TR-DOS](https://en.wikipedia.org/wiki/TR-DOS) version to page in. `Custom` comes from the
  flashed slot (*Options → Replace ZX rom → TR-DOS*).
* **Auto-boot** — if a TRD/SCL image has no boot loader, one is injected so that
  downloaded disks start by themselves.

For [Byte](https://speccy.info/%D0%91%D0%B0%D0%B9%D1%82) 48K the interface is switched off automatically — that machine has none.

## esxDOS

| Variant | What it is |
|---|---|
| `Off` | disabled |
| `DivMMC` | one image (hd0) |
| `DivIDE` | two images (hd0 + hd1) |
| `DivSD` | raw access to the real SD card (SDHC, sector-addressed) |

`DivSD` uses no images, so *Images hd0 / hd1* stays greyed there. Reboot-class.

Emulating the interface loads nothing by itself: esxDOS needs its system files
from the official site, [esxdos.org](https://esxdos.org/index.html) — the `BIN`
and `SYS` folders from the distribution archive. For `DivMMC` / `DivIDE` save
them into the MMC / IDE image (hd0); for `DivSD` put them straight into the root
of the SD card. Without them esxDOS starts but reports an error and offers
neither its commands nor the browser.

The esxDOS file browser is entered via NMI — **Alt+F10** (see
[EN-Hot-keys](EN-Hot-keys)); on Profi/Karabas **Menu+F12** works as well. The
stock browser is worth swapping for [Bob Fossil](http://www.thefossilrecord.co.uk/)'s
[LFN Browser](http://www.thefossilrecord.co.uk/wp-content/uploads/zx/BROWSE_latest.zip) — it shows long file names and
goes into `\BIN\SYS`.

For **MIDI files** there is the **PLAYMID** dot command: put the `PLAYMID` file
into `\BIN` and run `.playmid tune.mid` (or launch it from the browser via an
extension mapping). The original
[mcleod-ideafix/playmid](https://github.com/mcleod-ideafix/playmid) plays MID
type 0; the updated [drewpo28/playmid](https://github.com/drewpo28/playmid)
plays type 0 and 1 and streams files of any size from the card. It needs a
machine with 128K paging; where the sound goes is chosen in *Audio → MIDI* (see
[EN-MIDI](EN-MIDI)).

esxDOS is also what the **VGM player plugin** needs (the NMI browser): copy the
plugin to `\BIN\BPLUGINS` on the card or in the image and `.vgm` files play from
there (AY / YM2203 / OPL2 / OPL3 / OPLL / CMS / SN76489). To actually hear the
tunes, enable the sound chips they need in *Audio → VGM chips* — see the
"VGM chips" section of [EN-Menu-Audio](EN-Menu-Audio), which also says where to
get the plugin and what is new in 0.63. Since the chips serve only the plugin,
turning esxDOS off disables them — enabled and unreachable, they would only cost
memory. It does not work the other way round: you may enable any chip with
esxDOS already off and nothing reverts it.

## MB-02+

The MB-02+ interface: WD2797 FDC, Z80-DMA, 512 KB paged SRAM, BS-DOS 308, **MBD**
images, four drives, its own NMI menu. Mutually exclusive with Z-Controller.

## Z-Controller

Raw SD card access through ports `#57`/`#77`. Mutually exclusive with esxDOS and
MB-02+ — the menu resolves that itself.

## IDE / HDD

Two schemes: **[NEMO](https://speccy.info/Nemo_IDE)** and **PROFI**. Images: [`HDF`](https://sinclair.wiki.zxnet.co.uk/wiki/HDF_format), raw `.hdd`, Fixed VHD.

On an image row:

| Key | Action |
|---|---|
| Enter | mount an image |
| F2 | edit the CHS override (an HDD has no write protect, so F2 does this instead) |
| F8 | eject |

**Create image** is a helper that creates an empty image of a given size.

Note one port clash: `#C9` (an alias of the first SN76489) collides with NEMO's
write-latch decode — while the NEMO scheme is selected, NEMO wins.

## RTC + NVRAM

An MC146818 clock (Pentagon "[Mr Gluk](https://speccy.info/Mr_Gluk)" TimeKeeper) on ports `#DFF7` (register) and
`#BFF7` (data), plus 240 NVRAM cells persisted to `cmos.nvr` in the config
directory.

**Off by default.** Note that even when off the ports still answer statically:
reads float `0xFF` (Mr Gluk shows "NO CMOS"), but the status registers read UIP
and the flags clear, so the Karabas ROMain boot cannot hang waiting for them.

Time is synchronised over WiFi by SNTP: *Network → Sync time*, see
[EN-Menu-Network](EN-Menu-Network). The clock is shown in the menu header.

---

## Links

- [esxDOS](https://esxdos.org/index.html) — official site and downloads
- [LFN Browser](http://www.thefossilrecord.co.uk/wp-content/uploads/zx/BROWSE_latest.zip) — Bob Fossil's long-file-name browser (BROWSE_latest.zip), a replacement for the stock esxDOS NMI browser; also on [zxart.ee](https://zxart.ee/prod/353268)
- [PLAYMID](https://github.com/mcleod-ideafix/playmid) — esxDOS dot command that plays MIDI files (the original, MID type 0)
- [PLAYMID — fork](https://github.com/drewpo28/playmid) — the updated version, MID type 0 and 1
- [VGM Player plugin](https://github.com/Alex-Zor/VGM-Plugin-for-DivMMC) — the plugin for the esxDOS NMI browser (the original, 0.61)
- [VGM Player plugin — fork](https://github.com/drewpo28/VGM-Plugin-for-DivMMC) — 0.63, additions and fixes; the built plugin is in [compiled](https://github.com/drewpo28/VGM-Plugin-for-DivMMC/tree/main/compiled)
- [flash_pentadiv.rar](https://zxaaa.net/ARHIVE/flash_pentadiv.rar) — a ready-made collection of .vgm tunes
- [TR-DOS filesystem](https://sinclair.wiki.zxnet.co.uk/wiki/TR-DOS_filesystem) — the on-disk layout behind TRD/SCL images
- [DivIDE](https://sinclair.wiki.zxnet.co.uk/wiki/DivIDE) — the interface the esxDOS `DivIDE` mode emulates
- [IDEDOS](https://sinclair.wiki.zxnet.co.uk/wiki/IDEDOS) — the partitioning scheme used on Spectrum hard disks
- [Spectrum tape interface](https://sinclair.wiki.zxnet.co.uk/wiki/Spectrum_tape_interface) — the ROM save/load pulse format

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
