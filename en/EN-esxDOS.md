# esxDOS: what goes on the SD card

← [EN-Menu-Devices](EN-Menu-Devices#esxdos)

What to copy to the card, and where to get it, to run
[esxDOS](https://esxdos.org/index.html) in the emulator — the DOS for the
DivMMC / DivIDE interfaces: dot commands, the NMI browser (**Alt+F10**), loading
`.tap`, `.trd`, `.sna`, `.z80` from the card. The interface modes are described
in [EN-Menu-Devices](EN-Menu-Devices#esxdos), the image formats in
[EN-Disk-Images](EN-Disk-Images#esxdos-divmmc-divide-divsd).

The **ZX Spectrum Next** works differently — there esxDOS comes from the
NextZXOS distribution, see [EN-Spectrum-Next](EN-Spectrum-Next#what-goes-on-the-sd-card).

## What the firmware already has

**The esxDOS ROM is built into the firmware** — up to 1.1.3 version **0.8.9**
(`v0.8.9-DivMMC` for DivMMC and DivSD, `v0.8.9-DivIDE` for DivIDE). Since 1.1.4 (in
development) the default is **0.9.0**, with 0.8.9 picked in *Devices → esxDOS → ROM
version* (see [EN-Menu-Devices](EN-Menu-Devices#rom-version)); the TC2068 gets Hugo
Pinto's 0.9.0 build. There is no interface to flash
as on real hardware, and the archive's `ESXMMC.BIN` / `ESXIDE.BIN` / `*.TAP` are
not needed. Only the **system files** come from the card: the `ESXDOS.SYS`
kernel, the NMI browser, the drivers and the dot commands.

Without them the ROM starts but reports `No SYSTEM` and finds neither the commands
nor the browser. Use the archive of **the same release as the ROM** — the ROM and `SYS` must match:
`esxdos089.zip` below for 0.8.9, the 0.9.0 archive from
[esxdos.org](https://esxdos.org/index.html) for 0.9.0.

## What to download

| File | Where from | What you need from it |
|---|---|---|
| `esxdos089.zip` | [esxdos.org/files/esxdos089.zip](http://www.esxdos.org/files/esxdos089.zip) (page: [esxdos.org](https://esxdos.org/index.html)) | the **`BIN`**, **`SYS`**, **`TMP`** folders |
| LFN Browser *(optional)* | [BROWSE_latest.zip](http://www.thefossilrecord.co.uk/wp-content/uploads/zx/BROWSE_latest.zip) (Bob Fossil) | the `102/BIN` and `102/SYS` folders, see [below](#lfn-browser) |
| fixed `BROWSE.BIN` *(optional)* | [browser.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/LFN-browser/browser.zip) | the `BROWSE.BIN` file, see [below](#the-card-root-shows-tbufile-dir-or-garbage) |

What is inside `esxdos089.zip`:

| In the archive | Where | Why |
|---|---|---|
| `BIN/` | **copy** → `/BIN` | dot commands: `.ls`, `.cd`, `.cp`, `.mv`, `.rm`, `.mkdir`, `.tar`, `.launcher`, `.snapload`, `.playpt3`, `.scl2trd`, `.te`, `.gsc` … |
| `SYS/` | **copy** → `/SYS` | `ESXDOS.SYS` (kernel), `NMI.SYS` + `NMI_HELP.SCR` (NMI browser), `BETADISK.SYS` + `TRDOS54T.KO` + `TRDBOOT.BIN` (TR-DOS emulation for `.trd` / `.scl`), `*.KO`, `CONFIG/ESXDOS.CFG`, `CONFIG/TRDOS.CFG` |
| `TMP/` | **copy** → `/TMP` (empty) | temporary files of esxDOS and the browsers |
| `ESXMMC.BIN`, `ESXIDE.BIN`, `ESXMMC.TAP`, `ESXIDE.TAP`, `ESXMB03.TAP` | not needed | ROM flashers for real hardware — the emulator has the ROM built in |
| `DOCS/`, `README.TXT`, `ESX089.NFO` | not needed | documentation |

## Where to copy it

It depends on the mode in *Devices → esxDOS*:

| Mode | Where `BIN`, `SYS`, `TMP` must be |
|---|---|
| `DivSD` | **in the root of the SD card itself** — the guest sees the whole card sector by sector |
| `DivMMC` | **inside the** `.mmc` **image** — `/esxdos.mmc` in the card root by default (slot hd0) |
| `DivIDE` | **inside the** `.hdf` / Fixed `.vhd` / `.hdd` / `.img` **image** — `/esxdos.hdf` by default (hd0) |

The simplest route is **DivSD**: nothing to build, the folders are copied to the
card with any file manager. How to make and fill an image for DivMMC / DivIDE
(`hdfmonkey`, `mtools`, `create_mmc.py`) — [EN-Disk-Images](EN-Disk-Images#building-and-editing-images-on-a-pc).

> **If the firmware booted from a USB stick**, DivSD sees the **stick**, not the
> SD card — then `BIN` / `SYS` / `TMP` go on the stick.

From 1.1.2 DivSD (and DivIDE's `hd0`) can be given **one partition**
of the card or a sector window instead of the whole card — *Devices → esxDOS → Disks
hd0 / hd1*, Enter on the `SD card` row. `BIN` / `SYS` / `TMP` then go in that
partition's root. The firmware shows the card's other partitions as the `SD2:` volume.
Details: [EN-Menu-Devices](EN-Menu-Devices#disks-hd0--hd1).

## Step by step (DivSD)

1. Format the card as **FAT32** (FAT16 works too; esxDOS reads both). It can be
   the same card that holds your games and the emulator's files — esxDOS and the
   firmware do not get in each other's way.
2. Download `esxdos089.zip` and copy `BIN`, `SYS` and `TMP` from it to the card
   root.
3. Insert the card, open the menu (**F1**) → *Devices → esxDOS → Interface* = `DivSD`. The
   setting is applied at boot — accept the reboot.
4. On machine reset esxDOS shows its banner with the version and the card found,
   then drops to BASIC. To check: `.ls` in BASIC lists the folder, **Alt+F10**
   opens the NMI browser.

The resulting tree:

```text
/BIN/            esxDOS dot commands (+ BROWSE, BROWSE.BIN, BRWSCFG… of LFN Browser)
/BIN/BPLUGINS/   LFN Browser plugins (and the VGM player)
/SYS/            ESXDOS.SYS, NMI.SYS, BETADISK.SYS, CONFIG/ESXDOS.CFG…
/TMP/            temporary files
/esxdos.mmc      DivMMC mode only
/esxdos.hdf      DivIDE mode only
```

If esxDOS behaves oddly after `SYS` was replaced, the official README suggests a
reset with **Space** held — esxDOS re-initialises.

While an [Interface 2](EN-Menu-Machine#interface-2-cartridge) cartridge is in the
48K, esxDOS is taken off the bus (its automap would hit the cartridge's vectors)
and comes back after the eject.

## LFN Browser

Bob Fossil's [LFN Browser](http://www.thefossilrecord.co.uk/) replaces the stock
NMI browser: long names, sorting, previews, plugins for `.pt3`, `.scr`, `.trd`
and more. It is confirmed working on the emulator on real hardware (v1.02).

**Installation.** From `BROWSE_latest.zip` copy the contents of the `102` folder
**to the card root**:

| From the archive | Where | What it is |
|---|---|---|
| `102/BIN/*` (`BROWSE`, `BROWSE.BIN`, `BRWSCFG`, `BRWSFONT`, `PLUGCFG`, `NMIINIT`, `BPLUGINS/`) | `/BIN` | the browser, the `.browse` dot command, the `.brwscfg` configurator, plugins |
| `102/SYS/NMI.SYS` | `/SYS` (over the stock one) | so that **Alt+F10** opens the browser; skip it to keep the stock NMI browser and run `.browse` from BASIC |

It goes into **`/BIN`** (and `NMI.SYS` into `/SYS`), not into `/BIN/SYS`. Leave
the `No_MMC_Memory` folder alone — the emulated DivMMC has its 128 KB of memory
and needs the regular version.

### The browser exits at once or the border goes black

The browser does not know which device to read: there is no `/BIN/browse.cfg`
yet, or it holds the wrong device number. The configurator fixes it:

1. Type **`.brwscfg`** in BASIC and press Enter.
2. Move with cursor left/right to the **Advanced** category.
3. Turn **Auto detect device** on (Enter to select, Enter to confirm).
4. Press **S** — the settings are saved to `/BIN/browse.cfg`.

From then on `.browse` and **Alt+F10** open the browser. *Auto detect device*
overrides *Device Number* and is also what lets you move between disks
(`GOTO hd1`).

### The card root shows `TBUFILE <DIR>` or garbage

This is **a bug in LFN Browser v1.02 itself**, not in the emulator: on FAT32 it
takes cluster 2 (the first data sector) as the root directory and ignores the BPB
field holding the real root cluster. Usually the root really is at cluster 2, but
a **defragmenter** or **chkdsk** can move it — and the browser then parses some
file as a directory (on the author's Next card cluster 2 held `TBBLUE.FW`, hence
"`TBUFILE <DIR>`"). esxDOS itself reads the BPB correctly, so `.ls` still works.

**The fix** is a patched `BROWSE.BIN` (7981 bytes instead of 7941):

1. Download [browser.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/LFN-browser/browser.zip).
2. Copy its `BROWSE.BIN` **over `/BIN/BROWSE.BIN`** on the card. Both `.browse`
   and the NMI variant load this file.

The patch is binary (the browser has no published source): on FAT32 the root
comes from the BPB, the FAT16 path is unchanged. The archive also carries the
original `BROWSE_orig_v1.02.BIN` and a `README.txt` with the patch addresses.

### Defragmenting the card

Do not "defragment" the card with the Windows tool — that is what moves the root.
To make **individual files** contiguous (big `.hdf` images, Next games that
stream a file from the card and refuse a fragmented one), the repository has a
Linux script, [`tools/defrag.sh`](https://github.com/drewpo28/pico-speccy/blob/main/tools/defrag.sh):

```sh
tools/defrag.sh /media/sd/games/next/ATICATAC.NEX /media/sd/esxdos.hdf
```

It copies each file to a temporary one, verifies the copy (`cmp`), deletes the
original and writes the file back in one piece; `filefrag` shows the fragment
count before and after. It never touches the root. It needs `filefrag`
(the e2fsprogs package).

## What else to put there for esxDOS

* **PLAYMID** — a dot command for MIDI files: the
  [PLAYMID](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PLAYMID)
  file into `/BIN`, see [EN-MIDI](EN-MIDI).
* **The VGM player plugin** for the NMI browser — into `/BIN/BPLUGINS`, see
  [EN-Menu-Audio](EN-Menu-Audio) ("VGM chips").
* **Tracker player** (AlexZor) — an NMI browser plugin for MOD / S3M / XM / IT / MID
  through the PI-CARD MUSICA card: the five files of
  [Tracker-player-0.2.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PICARD-MUSICA/Tracker-player-0.2.zip) into `/BIN/BPLUGINS`, plus *Audio → PI-CARD
  MUSICA* (from 1.1.1). See [EN-Menu-Audio](EN-Menu-Audio#pi-card-musica).

## Links

- [esxdos.org](https://esxdos.org/index.html) — esxDOS distributions
- [The Fossil Record](http://www.thefossilrecord.co.uk/) — LFN Browser (Bob Fossil)
- [EN-Disk-Images](EN-Disk-Images) — MMC / HDF images and how to fill them
- [EN-Menu-Devices](EN-Menu-Devices#esxdos) — the DivMMC / DivIDE / DivSD modes
- [esxDOS plugins for the PI-CARD MUSICA](https://t.me/pentadiv/1/4290) — Telegram, PentaDiv
