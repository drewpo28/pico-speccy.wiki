# Devices

← [EN-Menu](EN-Menu)

Everything the emulated machine is plugged into: tape, disk interfaces, IDE, the
clock. This used to be two top-level menus (Storage and Devices), which split one
question across two places.

From 1.1.2 the menu lists **only the selected machine's devices**:
interfaces it does not have are absent rather than greyed. Each disk interface is
**one row with a level of its own**, and the current value shows beside the chevron
(`DivMMC`, `NEMO`, `Yes`…). Inside a level the old pattern holds: **the feature is the
first row and its settings sit below**; while the feature is off its settings stay
greyed, so you can see what depends on what.

Since 1.1.8 the rows sit under group headings: *Disk interfaces*, *SD / HDD*,
*Cartridge / Interface* and *Other* (the clock and the mouse); the tape comes first.

| Row | What is inside | Where |
|---|---|---|
| **Tape** › | the tape, see below | everywhere |
| **Betadisk** › | `Betadisk` (`Yes` / `No`), `Drives A-D`, `Fast mode`, `Sound and LED`, `TR-DOS ROM`, `Auto-boot` | machines on the Spectrum bus except the +3 and the Byte 48K; the Pentagon, Profi, Scorpion, ATM, ZX-Evo and Quorum have the Betadisk built in and no on/off row |
| **+3DOS** › | `Drives A-B`, `Fast disk`, `Speedlock protection` | the Spectrum +3 |
| **SAM drives** | drives 1 / 2 | the SAM Coupé, see [EN-SAM-Coupe](EN-SAM-Coupe#disks) |
| **Enterprise drives** | drives A: / B: (EXDOS) | the Enterprise, see [EN-Enterprise](EN-Enterprise#disks-exdos) |
| **Lynx drives** | drives 0 / 1 (Lynx DOS, CP/M) | the Camputers Lynx 96K / 128K (1.1.8), see [EN-Lynx](EN-Lynx#disks-lynx-dos-and-cpm) |
| **ZX Interface 1** › | `ZX Interface 1` (`Yes` / `No`), `Microdrives 1-8`, `New cartridge` | 48K, 128K and the grey +2 (1.1.8), see [below](#zx-interface-1-and-microdrives) |
| **esxDOS** › | `Interface` (`Off`, `DivMMC`, `DivIDE`, `DivSD`), `Disks hd0 / hd1` | 48K/128K machines, Pentagon, Scorpion, Byte, Spectrum Next; not on the Profi, +3, TS-Conf, ATM, TC2068, Quorum, Navigator 256 or Hobbit |
| **MB-02+** › | `MB-02+` (`Yes` / `No`), `Drives 1-4`, `Sound and LED` | 48K/128K machines without a built-in Betadisk |
| **Plus D** › | `Plus D` (`Yes` / `No`), `Drives 1-2` | 48K and 128K / +2, not +2A / +3, TC2068, Hobbit or Quorum 64; see [EN-Plus-D-Opus](EN-Plus-D-Opus) |
| **Opus Discovery** › | `Opus Discovery` (`Yes` / `No`), `ROM version` (`2.22` / `QuickDOS 2.31`, 1.1.5), `Drives 1-2` | 48K; 128K / +2 since 1.1.5; see [EN-Plus-D-Opus](EN-Plus-D-Opus) |
| **Z-Controller** › | `Z-Controller` (`Yes` / `No`), `SD card / image` | machines on the Spectrum bus except the +3 |
| **IDE / HDD** › | `Interface` (the scheme), `Images hd0 / hd1`, `Create image` | everywhere except the Enterprise and the Next; the scheme list holds only what the machine can reach |
| **ZX Interface 2** › | `Insert cartridge` / `Eject cartridge` | a stock 48K (1.1.8; before, *Machine → Interface 2 cartridge*), see [EN-Menu-Machine](EN-Menu-Machine#interface-2-cartridge) |
| **Multiface 128** | `Yes` / `No` | 48K, 128K and +2 (1.1.8), see [below](#multiface-128) |
| **CMOS + NVRAM** | `Yes` / `No` | machines with a clock (not the 48K/128K, not the Enterprise) |
| **Mouse** › | `Swap buttons`, `Sensitivity` | everywhere |

Rows that need an SD card (esxDOS, Z-Controller, IDE / HDD) are not shown without one.

## Swapping the card or the USB drive while running

Storage can be changed without powering the board down — the firmware watches it
about every two seconds and says what happened with a toast:

| Message | What happened |
|---|---|
| `SD card mounted` | a card went in: the directory tree is created and the remembered disks and tape are restored |
| `SD card removed` | the card was pulled: the volume is dropped along with its FatFs cache, so that cache can never be written onto the next card |
| `Card changed - disks not restored` | a **different** card went in: the volume works, but nothing that was mounted from the old one is reopened |
| `USB drive mounted` / `USB drive removed` | a USB stick; with a card mounted it is simply a second volume and the root one does not change |

One special case is **a card inserted into a session that booted without one**.
Its settings cannot be applied to a running session, so the firmware offers:
"Settings found on card — Reboot to use them?". Decline and saving settings keeps
being refused, which the `Not saved - reboot to use card settings` line reminds
you of. If the card carries no settings for this firmware version, it says so:
`No settings on card for this version`.

With no card at boot the firmware waits up to 3 s for a USB stick and adopts it as
the root volume — settings, `/tmp` and `/pico-speccy` then all land on the stick.
A card always wins over a stick.

## Tape

| Row | What it does |
|---|---|
| **Select file** | pick a [`.tap`](https://sinclair.wiki.zxnet.co.uk/wiki/TAP_format) / [`.tzx`](https://sinclair.wiki.zxnet.co.uk/wiki/TZX_format) / [`.pzx`](https://sinclair.wiki.zxnet.co.uk/wiki/PZX_format) / [`.csw`](https://sinclair.wiki.zxnet.co.uk/wiki/CSW_format) |
| **Play / Stop** | start/stop the tape (same as F6) |
| **Tape browser** | block list with jump-to-block (F7); **F8** ejects the tape |
| **Player mode** | `Emulated` — normal operation; `Player` — tape-player mode: AY and SAA are disabled and the volume is forced to maximum |
| **Real sound input (GPxx)** | load from a real tape recorder or any audio source through the board's audio input; the pin number is in the row label |
| **Bluetooth (phone)** | *since 1.1.4, W modules only* — tape from a phone over Bluetooth, see [EN-Menu-Bluetooth](EN-Menu-Bluetooth#tape-in) |
| **Fast tape load** | flashload of standard loaders |
| **R.G. ROM timings** | Rodolfo Guerra's fast ROM routines, with on-the-fly translation of standard-speed blocks |
| **Auto-start** | start the tape automatically after loading a file |
| **Tape wear (for fun)** | a worn cassette: `Off`, `Light`, `Medium`, `Heavy` — see below |

**SAVE** to tape (since 1.1.8) appends every saved block to `/saved.tap` in the root of
the SD card; the tape in the deck is not touched. Before, each block overwrote a file
called `none`, so only the last one survived. (The Enterprise and the Lynx save to
new files in `/pico-speccy/tapes`.)

### Real sound input

The signal goes to the **board's audio input** — the pin is named in the menu row:
Murmulator 1.x and 2.0 `GP22`, Olimex PICO-PC `GP5`, Pico DV `GP20`,
RP2350-PiZero `GP17`. Switching it on forces the volume to maximum (like
`Player`), and a tape file that was loading at that moment is stopped: either the
file or the pin owns the EAR bit. The F8 stats show the source as `REAL AUDIO`.
The row is greyed while ZiFi owns that pin (*Network → Transport*); on Pico DV
*Debug → UART console* takes the same pin. External MIDI shares the pin on some
boards — the menu warns and undoes nothing.

### Tape wear

A cassette the recorder has been chewing. Four levels — `Off` (the default),
`Light`, `Medium`, `Heavy` — and three distinct faults, each with its own
signature:

| | |
|---|---|
| **Speed wander** | the capstan runs unevenly and pulses come out long or short. You can **hear** it: the tape signal goes to the speaker and the sound warbles. Harmless by itself — the ROM tells a 0 from a 1 with plenty of margin |
| **Lurch** | the tape binds, a pulse stretches one and a half to three times, and a 0 bit reads as a 1. That corrupts the block — but not always: a lurch over a run of 1 bits is survivable, exactly as on real hardware |
| **Dropout** | a crease or a bald patch: the tape lifts off the head, the EAR bit freezes and there is no edge at all. Data does not survive this |

The damage is spread unevenly, like a real cassette: there are bad patches and
clean stretches. So the outcome depends on where the load happened to start, and
**rewinding re-rolls all of it** — a game that failed the first time may well go
in on the second. Roughly, the chance of getting a big game all the way in:
`Light` — usually gets through, `Medium` — about 40%, `Heavy` — about 10%. A header and
a short loader get through far more often, so the usual picture is a load that
starts, paints its title screen and then dies on the main block with the familiar
`R Tape loading error`.

Worth knowing:

* **Any wear turns Fast tape load off** — the row goes grey and the menu says
  "Fast load off: the tape is worn". Otherwise the setting would be pointless:
  a fast load generates no pulses at all, so any tape would load perfectly. The
  automatic `LOAD ""` when a game is launched from the browser stays — it has
  nothing to do with loading speed.
* **`.wav` and `.mp3`** get dropouts only: those are recordings of a real tape
  already, with nowhere left to wander.
* Nothing breaks in the gaps between blocks — damage can only start where the
  tape carries a signal.

## Betadisk

[Beta Disk](https://en.wikipedia.org/wiki/Beta_Disk_Interface) (WD1793) emulation with four drives. Formats: **[TRD](https://sinclair.wiki.zxnet.co.uk/wiki/TRD_format), [UDI](https://sinclair.wiki.zxnet.co.uk/wiki/UDI_format), FDI**
(read and write); **[SCL](https://sinclair.wiki.zxnet.co.uk/wiki/SCL_format)** and **TD0** (Teledisk) are read-only. An `.scl` is never
rewritten: the first write attempt creates a `.trd` with the same content beside
it and carries on there (`SCL->TRD: creating ...` in the log).

From 1.1.3 **raw CP/M floppy images** with no header mount too — the
SteinBlume set: `.pro` and `.cpm` (as before), `.atm` and `.sco` (ATM-Turbo and Scorpion
CP/M, 16 × 256 bytes), `.kdi` (Korvet / Byte-01), `.odi` / `.od2` (Orion), `.qdi`
(Quorum), `.fdd` (Vector-06C) and `.xdi`. The geometry comes from the file size, the
format's native one tried first (`.atm` 16 × 256, the rest 5 × 1024; up to 85
cylinders). Such a disk gets no TR-DOS boot loader, and an ATM-Turbo boots straight
into CP/M from it. The images show up in the F5 browser and are read and written.

How to build and edit these images on a PC: [EN-Disk-Images](EN-Disk-Images).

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
* **TR-DOS ROM** — which [TR-DOS](https://en.wikipedia.org/wiki/TR-DOS) version to page in. The default
  (since 1.0.9) is `5.04T`: it sits in flash with no overlay and takes no PSRAM.
  `6.11e` is BetaDisk 128 v6.11e, a generation of its own rather than a 5.0x patch release.
  `Custom` comes from the flashed slot (*Options → Replace ZX rom → TR-DOS*).
* **Auto-boot** — if a TRD/SCL image has no boot loader, one is injected so that
  downloaded disks start by themselves.

For [Byte](https://speccy.info/%D0%91%D0%B0%D0%B9%D1%82) 48K the interface is switched off automatically — that machine has none.

## esxDOS

| Variant | What it is |
|---|---|
| `Off` | disabled |
| `DivMMC` | one image (hd0) |
| `DivIDE` | two images (hd0 + hd1): HDF, Fixed VHD, raw HDD/IMG |
| `DivSD` | raw access to the real SD card (SDHC, sector-addressed) |

### ROM version

*Since 1.1.4.* The built-in esxDOS ROM is **0.9.0** (`0.9.0`, the
default) or the older **0.8.9** (`0.8.9 (old /SYS)`). The 0.9.0 ROM loads `ESXDOS.SYS` of
its own release only, so for a card whose `/SYS` is still 0.8.9 pick `0.8.9` — or update
`/SYS`, see [EN-esxDOS](EN-esxDOS). Applied after a reboot. The row is not shown on the
TC2068: only 0.9.0 exists there (Hugo Pinto's Timex build). A 4 MB image whose extra-ROM
range went to the GM.DLS bank does not show it either — 0.9.0 stays.

### Disks hd0 / hd1

The level with esxDOS's disks. What it holds depends on the mode:

| Mode | Rows | Enter |
|---|---|---|
| `DivMMC` | `hd0` | pick an image |
| `DivIDE` | `hd0`, `hd1` | on `hd0` an image **or part of the SD card** (see below), on `hd1` an image |
| `DivSD` | `SD card` | which part of the card esxDOS sees |

The part of the card comes from the **Disk source** list: `SD card: whole card`, each
partition of the MBR table including the logical partitions 5-8 of an extended one
(`SD card: part 2  FAT32 1.9 GB`), or `SD card: manual window...` — a start and a
length in sectors. That way one card can keep a partition of its own for esxDOS.

| Key | Action |
|---|---|
| Enter | pick an image or a part of the card |
| F2 | write protect; on a DivIDE `hd0` given the card — enable writes (after the `Raw SD write` confirmation, default No) |
| F9 | edit the card window (start / length) |
| F8 | eject the image; in `DivSD` — back to the whole card |

The card on a DivIDE `hd0` starts **read-only**: writes go straight to the card's
sectors, past its file system, and a bad window can damage it. Changing the mode needs
a reboot.

From 1.1.2 esxDOS **no longer turns off IDE / HDD or MB-02+**: they run beside it, and
IDE schemes whose ports collide with esxDOS are simply not offered on such machines.
esxDOS and the Z-Controller also share one machine — see [Z-Controller](#z-controller).

Emulating the interface loads nothing by itself: esxDOS needs its system files
from the official site, [esxdos.org](https://esxdos.org/index.html) — the `BIN`,
`SYS` and `TMP` folders from the distribution archive. For `DivMMC` / `DivIDE` save
them into the MMC / IDE image (hd0); for `DivSD` put them straight into the root
of the SD card. Without them esxDOS starts but reports an error and offers
neither its commands nor the browser. **What to copy to the card and where to get
it, step by step**, is on the [EN-esxDOS](EN-esxDOS) page; how to build an image
and put files into it on a PC: [EN-Disk-Images](EN-Disk-Images).

The esxDOS file browser is entered via NMI — **Alt+F10** (see
[EN-Hot-keys](EN-Hot-keys)); on Profi/Karabas **Menu+F12** works as well. The
stock browser is worth swapping for [Bob Fossil](http://www.thefossilrecord.co.uk/)'s
[LFN Browser](http://www.thefossilrecord.co.uk/wp-content/uploads/zx/BROWSE_latest.zip) — it shows long file names and
goes into `/BIN` (plus its own `NMI.SYS` into `/SYS`). If it exits at once, run
`.brwscfg` and turn on *Advanced → Auto detect device*; if the card root shows
`TBUFILE <DIR>` or garbage, replace `BROWSE.BIN` with the fixed one. Both fixes are
on [EN-esxDOS](EN-esxDOS#lfn-browser).

For **MIDI files** there is the **PLAYMID** dot command: put the `PLAYMID` file
into `\BIN` and run `.playmid tune.mid` (or launch it from the browser via an
extension mapping). The original
[mcleod-ideafix/playmid](https://github.com/mcleod-ideafix/playmid) plays MID
type 0; the updated [drewpo28/playmid](https://github.com/drewpo28/playmid)
plays type 0 and 1 and streams files of any size from the card (the built file:
[PLAYMID](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PLAYMID)). It needs a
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
images, four drives, its own NMI menu. From 1.1.2 it works **beside esxDOS**: the
card's boot ROM takes page 0 only with a disk in drive A:, and once BS-DOS has booted
the NMI belongs to the card.

## Plus D and Opus Discovery

The **MGT Plus D** (G+DOS, `.mgt` images) and **Opus Discovery** (`.opd` / `.opu`
images) disk interfaces, from 1.1.4. The first row of the level turns the interface
on, the second is `Drives 1-2`: **Enter** mounts, **F2** toggles write protection,
**F8** ejects. One disk interface runs at a time: turning the Plus D or the Opus on
turns Betadisk, esxDOS and MB-02+ off. The easiest way to start a disk is **Enter in
the F5 browser**, then type `RUN` — the details are in [EN-Plus-D-Opus](EN-Plus-D-Opus).

## ZX Interface 1 and Microdrives

*New in 1.1.8.* Sinclair's [ZX Interface 1](https://en.wikipedia.org/wiki/ZX_Interface_1)
with up to eight [Microdrives](https://en.wikipedia.org/wiki/ZX_Microdrive), on the 48K,
128K and grey +2 (ROM edition 2). The level holds `ZX Interface 1` (on / off), `Microdrives
1-8` and `New cartridge`, which makes an empty cartridge.

* Cartridges are `.mdr` images, read and write, with the cartridge's own write-protect tab:
  **Enter** inserts, **F2** toggles write protection, **F8** ejects.
* The BASIC commands are the Interface 1's own: `FORMAT`, `SAVE`, `LOAD`, `CAT`, `MOVE`,
  `ERASE` with `*"m";1;...`.
* **Enter in the F5 browser** on an `.mdr` switches the interface on and restarts the
  machine; with it already on, it only changes the cartridge, as on the real one. `RUN`
  autoloads the program `run` only as the first thing after a reset, as the ROM does.
* **F1** on an `.mdr` lists the cartridge's files (also on `.opd` / `.opu` disks); **F8**
  shows the drive line.
* Saved in `.pss` snapshots. One disk system at a time: the Interface 1 is exclusive with
  esxDOS, MB-02+, Betadisk, the Plus D and the Opus. The RS-232 and network ports are not
  connected.
* With an Interface 2 cartridge in, the Interface 1 ROM stays off the bus, as on the
  hardware.

## Multiface 128

*New in 1.1.8.* The Romantic Robot
[Multiface 128](https://en.wikipedia.org/wiki/Multiface) (ROM 87.2) on the
48K, 128K and +2: **Alt+F10** is its red button. It stops the running program and saves it
to tape, Microdrive, Opus Discovery or Plus D, and lets you peek and poke.

* It works over the Opus Discovery and the Plus D. With the Plus D on, **Alt+F10** asks
  which button is meant: the Multiface's or the Plus D's own.
* Exclusive with esxDOS and MB-02+.
* Not available while an RZX recording or a Spec256 game runs
  (`Multiface: not during RZX / .256`).
* Over an Interface 2 cartridge it needs the 48K ROM: it pages itself out and runs the next
  bytes of the Spectrum ROM, so over a game cartridge (JetPac) the button may hang the
  machine, as on the hardware.
* Saved in `.pss` snapshots.

## +3DOS (the Spectrum +3 disk drive)

The **uPD765A** controller of the [Spectrum +3](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_%2B3) —
the rows appear while the `+3`, `+3 IDEDOS` or `+3 DivIDE` romset is selected (see
[EN-Menu-Machine](EN-Menu-Machine)) and have no on/off switch: the drive is part
of the machine. Two drives, **A:** and **B:** (the +3 decodes US0 only). Images are
**`.dsk`** — CPCEMU and Extended, read, write and `FORMAT "a:"`; weak sectors and
Speedlock/Alkatraz protections replay what the dump recorded.

On a drive row the verbs are Betadisk's: **Enter** mounts, **F2** toggles write
protect, **F8** ejects. Mounted images are remembered and come back after a reboot;
the same drive picker pops up when a `.dsk` is mounted from the browser (F5), and
**Enter on a `.dsk` in the browser** switches the machine to the +3 straight away
and starts the disk through `Loader`.

* **Fast disk** — drop the real 32 µs per transferred byte. Off by default: the
  real speed is what lights the drive lamp and keeps timed loaders honest.
* **Speedlock protection** — the Speedlock scheme reads one sector twice and
  expects the data to differ; dumps carry a single copy, so the difference is
  manufactured. On by default (matching Fuse), and it stands down on a dump that
  records the variation for real.

The corner drive lamp and the SD indicator light up for the +3 controller just as
for the WD1793; **F8** (stats) in disk mode shows its state
(`ST:READ TR:#27/SEC:#C9`; `ST:STOP` means the motor is off via `#1FFD`).

A `.dsk` is labelled "+3 disk" in the browser, and the right pane shows the image
kind (Standard/Extended DSK), cylinders and sides, and the layout of track 0. The
menu has no "create blank disk" yet — format any image from +3 BASIC with
`FORMAT "a:"`, or use a ready-made `.dsk`.

## Z-Controller

Raw SD card access through ports `#57`/`#77` (the way Wild Commander, NedoOS and
ZX-Evo software reach the card). The `SD card / image` row says **what exactly the
controller sees**:

* the whole card, an MBR/EBR partition 1-8 or a start/length window — picked from the
  same *Disk source* list as esxDOS's (row `Card  SD`);
* or a card **image** — a file on the SD (row `Card  image`).

| Key | Action |
|---|---|
| Enter | pick a part of the card or an image |
| F2 | write protect |
| F9 | edit the card window |
| F8 | eject the image / back to the whole card |

From 1.1.2 **the Z-Controller and esxDOS run on one machine** — as
two separate cards, each on its own medium: esxDOS on one partition, say, and the
Z-Controller on another or on an image. If the two windows overlap the menu asks
`One card, two guests` (default No): reading the same sectors is fine, but two file
systems writing one volume corrupt it. Such rows are tagged `shared`.

Since 1.1.4 a Z-Controller or IDE window that **starts on a
partition** gets a **virtual MBR** in front: one entry (type taken from the partition's
boot sector), guest sector N+1 = window sector N, writes to sector 0 are dropped. That is
how Karabas ROMain (*D → Change drive*) finds the partition — it wants an MBR with a
FAT32 entry. Whole-card windows, images and esxDOS / DivSD windows are unchanged.

### The SD2: volume

The card's other partitions (besides the one the firmware runs from) show up as the
`SD2:` volume in the F5 browser, the file pickers and the network folder pickers.

## IDE / HDD

Four schemes. Images: [`HDF`](https://sinclair.wiki.zxnet.co.uk/wiki/HDF_format) (+3e half-sector images included), raw `.hdd` / `.img`,
Fixed VHD and `.iso` (as an ATAPI CD-ROM). The formats, the geometry and how to
build images on a PC are covered in [EN-Disk-Images](EN-Disk-Images).

A scheme with **no image mounted** does not exist as far as the guest is
concerned: the controller ports stay silent, as if no card were plugged in.
One rule for NEMO, PROFI, SMUC, IDEDOS, DivIDE and ATM alike — an empty scheme used to
present a controller with no disks behind it, and software tripped over it.

| Scheme | What it is |
|---|---|
| `NEMO` | [NEMO IDE](https://speccy.info/Nemo_IDE) — the classic controller for the Pentagon and friends |
| `PROFI` | the Profi / Karabas controller; set by itself on entering the Profi and cleared on any other machine |
| `SMUC` | **SMUC** — the HDD/NVRAM/RTC controller for the **Scorpion**: IDE disks on `#xxBE`, a 24LC16 NVRAM (2 KB, port `#FFBA`), an MC146818 clock on `#DFBA`. This row only decides whether a **disk hangs on the card**; the card itself is fitted by the *CMOS + NVRAM* row (below) — which is why picking `SMUC` switches it on for you, with a "CMOS + NVRAM on: the SMUC HDD is on that card" note. Also present on **TS-Conf**, where this very row is what fits the card (details below); elsewhere the menu notes "SMUC is a Scorpion / TS-Conf card" |
| `IDEDOS` | the 8-bit IDE interface of the **+3e** (ports `#xxEF`). Not picked by hand: the scheme is set on entering `+3 IDEDOS` and cleared on any other machine; on a +3e NEMO/PROFI are unreachable and become IDEDOS. `Off` is allowed there and sticks |
| `DivIDE` | the **divIDE** card of the `+3 DivIDE` romset (ports `#A3`…`#BF`, a 16-bit bus). Set and cleared by the romset in the same way. It wants **full-sector** `.hdf` images, unlike IDEDOS's half-sector ones — see [EN-Menu-Machine](EN-Menu-Machine). While it is live, **General Sound is unavailable**: its host ports `#B3`/`#BB` are divIDE registers |
| `Atom Lite` | the **Atom Lite** IDE interface of the **SAM Coupé**, on drive 2's ports (`#F0`-`#F7`). On the SAM other schemes switch to it by themselves ("IDE set to the Atom Lite"); other machines drop it. See [EN-SAM-Coupe](EN-SAM-Coupe) |
| `ATM` | the on-board IDE controller of the **ATM-Turbo 2+** and **ATM-Turbo 3**. Set by itself when such a machine is selected (note "IDE: ATM-Turbo controller") and cleared on any other machine ("ATM IDE needs an ATM-Turbo 2+"). The ATM-Turbo 1 and ATM-Turbo 2 (BIOS 1.06.02) have no IDE, so the scheme drops to `Off` ("This ATM-Turbo has no IDE"). The ATM-Turbo 3 also accepts `NEMO`: the NedoOS ATM3 kernel is built with NEMO IDE. See [EN-Menu-Machine](EN-Menu-Machine#atm-turbo) |

**On TS-Conf** the same card sits on the ZXBUS and answers with its **ports
open**: a ZX-Evo has no SYSEN and enters TR-DOS only through the `#3Dxx` trap,
so the card is reachable from code running in RAM as well. There **this row
alone** fits it rather than *CMOS + NVRAM*, which on a ZX-Evo belongs to the
machine's own clock. That is how Wild Commander sees it, for one, where SMUC
disks are ordinary panel drives (`IDEsmucMaster` / `IDEsmucSlave`). The ZX-Evo's
own on-board IDE controller is the `NEMO` scheme and worked before.

**SMUC** is what the **ProfROM** and **GMX** firmware drive (see
[EN-Menu-Machine](EN-Menu-Machine)): their service monitor detects the card,
partitions the disk (one global MFS partition of up to 32 MB, with local TR-DOS
partitions inside it as collections of pseudo-floppies) and mounts a pseudo-disk
in two picks — the collection, then the disk. It is one board with two halves:
the clock and NVRAM stay live with no disk attached (that NVRAM is where ProfROM
keeps its Setup, which used to be lost on every F12 when the card was absent),
while a disk without the card is impossible. Which half is in use is shown in
*Help → Emulator info* on the `SMUC card` row. A fresh pseudo-disk is **blank and
needs `Quick format`** in the monitor's Disk Utility — until then TR-DOS honestly
reports no disk. The card's NVRAM image is kept per romset as
`nvram_<romset>.bin` beside the CMOS. The stock Scorpion 2.95 ROM knows nothing
about SMUC.

Large images (hundreds of megabytes) seek without walking the FAT — a cluster map
is built at mount (capped at 4096 fragments on boards without PSRAM; a heavily
fragmented image is best copied to the card afresh). A read past the end of the
disk reports an error like a real drive — that is how software sizes the disk.

On an image row:

| Key | Action |
|---|---|
| Enter | pick the disk source: an image or the SD card (see below) |
| F2 | write protect; on a slot on the card — enable writes (after a confirmation) |
| F9 | edit the image's CHS geometry or the card window |
| F8 | detach |

### The SD card as a disk

*From 1.1.2.* Enter on `hd0` / `hd1` opens the **Disk source** list:
`Image file...`, `SD card: whole card`, each MBR partition (`SD card: part N  FAT32 …`)
and `SD card: manual window...`. The chosen part of the card is handed to the guest as
a hard disk — sector by sector, no image. The slot row reads `SD card`, `SD part N` or
`SD window`.

A slot on the card starts **read-only**. **F2** enables writes after the
`Raw SD write` warning (default No): the guest writes straight to the card's sectors,
past its file system, and a wrong window or a bad write can damage the card and the
files on it.

**Create image** is a helper: slot, size (10 / 32 / 64 / 128 MB), name. What you
get is a raw, zero-filled `.hdd` — no partition table, no filesystem; the guest
partitions it (see [EN-Disk-Images](EN-Disk-Images)).

Note one port clash: `#C9` (an alias of the first SN76489) collides with NEMO's
write-latch decode — while the NEMO scheme is selected, NEMO wins.

## CMOS + NVRAM

An MC146818 clock (Pentagon "[Mr Gluk](https://speccy.info/Mr_Gluk)" TimeKeeper) on ports `#DFF7` (register) and
`#BFF7` (data), plus NVRAM persisted in the config directory **per romset** —
`cmos_<romset>.nvr` (the old shared `cmos.nvr` is adopted as the starting
contents). This is deliberate: Mr Gluk, ProfROM and GMX sign and checksum the same
chip differently, and one shared file produced "CMOS checksum error" on every
machine switch.

**Off by default.** Note that even when off the ports still answer statically:
reads float `0xFF` (Mr Gluk shows "NO CMOS"), but the status registers read UIP
and the flags clear, so the Karabas ROMain boot cannot hang waiting for them.

**On a Scorpion** this same row fits the **SMUC** card: its MC146818 sits on
`#DFBA` with the 24LC16 NVRAM next to it on `#FFBA` (2 KB, file
`nvram_<romset>.bin`). The card counts as fitted when this row is on **or** the
*IDE / HDD → SMUC* scheme is selected; while it is fitted the card's clock always
answers — it has no switch of its own — and both are independent of the disk:
ProfROM keeps its Setup settings in that NVRAM and they survive F12. Register 6
holds the datasheet's day of week (1 = Sunday … 7 = Saturday).

**On TS-Conf** this row has nothing to do with the SMUC card: the Mr Gluk-style
ports are that machine's own AVR keyboard controller and are always live. The
SMUC card is fitted there by the *IDE / HDD* row and brings its own clock.

Time is synchronised over WiFi by SNTP: *Network → Sync time*, see
[EN-Menu-Network](EN-Menu-Network). The clock is shown in the menu header.

## Mouse

A submenu (1.0.10; it used to be a single *Mouse sensitivity* row) with two rows.

### Swap buttons

Which physical button the [Kempston mouse](https://speccy.info/Kempston_Mouse) reports on bit 0 of `#FADF`.
Both orders live in the wild: the original Kempston interface (and Karabas-Pro,
ZEsarUX, the ZX Next) puts the **right** button on D0, while UnrealSpeccy — and
software tested on it — expects the **left** one there.

| Value | What it is |
|---|---|
| `Auto (1st press = left)` | the default: the first button pressed in a session lands on D0 and is treated as left |
| `On` | the physical left button on D0 (UnrealSpeccy convention) |
| `Off` | the original Kempston layout: right on D0, left on D1 |

`Auto` decides once per power-on session: a machine reset (F11) keeps the choice,
**F12** reboots and decides again. So with `Auto` simply click the button the
program should see as left first.

### Sensitivity

A multiplier on the raw HID counts before they reach the X/Y counters.

| Value | What it is |
|---|---|
| `x1/8` … `x1/2` | slower |
| `x1/4` | the default — exactly what the firmware always did |
| `x1` | one HID count per counter step |
| `x2`, `x4` | faster, for high-DPI mice |

The fraction is now **kept**: movement under four counts used to be dropped, and
dropped asymmetrically (left and up counted, right and down did not), so a slow
hand made the pointer creep. The remainder now accumulates.

The setting applies to the Kempston counters only. The **serial (COM) mouse**
(Profi/Karabas under CP/M) does not follow it — it has its own divisor, tuned on
hardware — and the **wheel** is not scaled either: one notch is one step of the
4-bit counter, as on the hardware.

### The wheel and the middle button

The wheel works **on every machine** with the standard layout (Karabas-Pro, the
"Bit/XXL" DIY interface from DonNews #19, the ZX Next): in the `#FADF` byte bit 0
is the right button, bit 1 the left (as seen with `Swap buttons` = `Off`), bit 2
the middle (all active low), bit 3 is tied to 1, and the high nibble is a 4-bit
wheel counter.

The counter powers up at `0x0F`, so an untouched wheel mouse answers `#FADF` with
exactly `0xFF` — bit-identical to a two-button mouse, so software like Workbench,
which compares that byte against `0xFF`, does not see a button held down. **A
machine reset (F11) re-centres the counter to `0x0F`**, which is the way out if a
program decides a button is stuck after you scrolled.

The wheel only arrives from mice whose HID report descriptor could be parsed;
the rest stay in boot protocol, which has no wheel at all. What happened is on the
*Help → HID devices* page: a `wheel rpt id=/len=/proto=` line, or
`wheel: none (boot mouse)`.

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
- [ZX Interface 1](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Interface_1) — the interface, its ROM editions and the Microdrive commands

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
