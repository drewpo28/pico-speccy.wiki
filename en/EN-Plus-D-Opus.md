# Plus D and Opus Discovery

← [Menu](EN-Menu) · [Devices](EN-Menu-Devices)

Two 1980s disk interfaces for the plain Spectrum — the **MGT Plus D** (G+DOS, `.mgt`
images) and the **Opus Discovery** (Opus 2.22 or QuickDOS 2.31, `.opd` / `.opu`
images). New in 1.1.4 (see [EN-Change-History](EN-Change-History#v114)); the Opus on
the 128K / +2 and QuickDOS 2.31 are in 1.1.5 (in development). All ROMs are built into
the firmware — the SD card needs nothing but the disk images.

| | Plus D | Opus Discovery |
|---|---|---|
| Menu | *Devices → Plus D* | *Devices → Opus Discovery* |
| Machines | 48K and 128K / +2 (not +2A / +3, TC2068, Hobbit or Quorum 64) | 48K; 128K / +2 since 1.1.5 (not +2A / +3, TC2068, Hobbit or Quorum 64) |
| ROM | G+DOS, boot ROM 1.A, 8 KB + 8 KB RAM | Opus 2.22 or QuickDOS 2.31 (*ROM version*), 8 KB + 2 KB RAM |
| Images | `.mgt` — 819,200 bytes (80 × 2 × 10 × 512) | `.opd` / `.opu` — 180 KB (40 × 1), 360 KB (80 × 1), 720 KB (80 × 2) |
| Drives | 1 and 2 | 1 and 2 |
| Boot command | `RUN` — loads `+SYS`, then `AUTO` | `RUN` — loads the file `run` |
| Catalogue | `CAT 1` | `CAT 1` |

**One disk interface at a time:** turning the Plus D or the Opus on turns Betadisk,
esxDOS, MB-02+ and the other one of the pair off (and the other way round — the one
set last wins). On a machine that cannot carry the interface its row is not shown
in *Devices*.

## How to start a disk

The shortest way is the **F5 browser**:

1. **F5**, find the image (`.mgt` for the Plus D, `.opd` / `.opu` for the Opus) and
   press **Enter**.
2. The firmware puts the disk in **drive 1**, turns the interface on (and the others
   off), and resets the machine **like a power-on** — the interface RAM is cleared.
   - If the running machine can carry the interface, it **stays** — so start a
     128K Plus D game from a 128K.
   - If not, the machine is switched: to a 128K for the Plus D, to a 48K for the Opus
     (in 1.1.4 the Opus also switched a 128K to a 48K).
3. The disk **does not start by itself** — type **`RUN`** and Enter:
   - the **Plus D** loads the G+DOS system (`+SYS`) from the disk, then the file
     `AUTO`. On a 48K that is the `RUN` keyword (the R key); on a 128K, `RUN` in
     *128 BASIC*.
   - the **Opus** loads the file `run`.

**F5** (instead of Enter) on an image in the browser opens the drive picker — that is
how a disk goes into **drive 2**, or in without a reset. The drives are in the menu as
well: *Devices → Plus D → Drives 1-2* and *Devices → Opus Discovery → Drives 1-2* —
**Enter** mounts an image, **F2** toggles write protection, **F8** ejects. Mounted
images are remembered across reboots.

### Changing disks (multi-disk games)

With the interface **already on** on a machine that carries it, **Enter** on the next
image in F5 is **just a disk change** in drive 1: no reset, the loaded DOS stays in
memory, the game carries on. That is how disks 1–3 of "The Secret of Monkey Island"
(OutSoftware, 2026, 128K + Plus D) are swapped.

### If `RUN` says `O.K. G+DOS`

As on a real Plus D, the interface RAM **survives F11** (reset). With G+DOS already
loaded, `RUN` only answers `O.K. G+DOS` and does not start `AUTO`. Then:

- start it yourself: **`LOAD d1"AUTO"`**, or
- put the disk in again with **Enter in F5** while the interface is off, or switch
  machines — that is a power-on, the RAM is cleared, and `RUN` loads `+SYS` again.

The disk must carry the G+DOS system file: on a blank disk the boot ROM says
`No "+SYS " file, 0:1`.

## Plus D

The **MGT Plus D** (Miles Gordon Technology): WD1772 controller, two drives, a
printer port and a snapshot button. Modelled on Fuse 1.6.0; the ROM is Fuse's
`plusd.rom` (G+DOS 1.A boot ROM, distribution allowed by Datel).

- Basic G+DOS commands: `CAT 1`, `LOAD d1"name"`, `SAVE d1"name"`, `FORMAT d1`;
  the drive is `d1` / `d2`.
- **`.mgt` is the same format the SAM Coupé uses.** The firmware tells them apart **by
  the directory**: more Spectrum files (G+DOS types 1–11) than SAM files and Enter
  starts the Plus D, otherwise the [SAM Coupé](EN-SAM-Coupe). The Plus D and the SAM
  share one pair of drives in the settings, as they never run together.
- On a 48K G+DOS pages in at reset, as in Fuse; on a 128K / +2 it does not (the 128K
  would crash at power-on) and comes in through its traps from 48 BASIC instead —
  invisible to programs.
- Not done: printer output, the snapshot button as its own key (the usual NMI key
  reaches G+DOS), DISCiPLE and UNI-DOS.

## Opus Discovery

The **Opus Discovery** (Opus Supplies): WD1770 controller, a printer port on a
6821 PIA, Microdrive-style command syntax.

- **ROM version** (*Devices → Opus Discovery → ROM version*, since 1.1.5): `2.22`
  (default, "(c) 1984-86 Dave Corne") or `QuickDOS 2.31`. A change clears the
  interface RAM (the two ROMs keep their tables in different places); the choice is
  saved in `.pss`.
- **48K, 128K and the grey +2** since 1.1.5 (1.1.4: 48K only). Enter on an `.opd`
  keeps such a machine; from any other one it switches to a 48K (the last chosen 48K
  romset, if it fits).
- Microdrive-style commands, drive `1` / `2`:

  | What | Command |
  |---|---|
  | catalogue | `CAT 1` |
  | load | `LOAD *"m";1;"name"` |
  | save with autostart | `SAVE *"m";1;"run" LINE 10` |
  | format | `FORMAT "m";1;"disk name"` |

  `RUN` after a power-on or `NEW` loads and runs the file `run` — that is how game
  disks start (Exolon, for one: the Hewson / OPUS screen → menu → game).
- The image size sets the geometry: 184,320 bytes — 40 tracks, one side; 368,640 —
  80 × 1; 737,280 — 80 × 2 (40 × 2 cannot be told from 80 × 1 by size).
- A blank image cannot be made from the menu yet — take a ready `.opd` and format it
  with `FORMAT "m";1;"name"`.
- Not done: printer.

## F8 and snapshots

- **F8**, the disk page, shows the controller in one line: `D1 READ  TR:#07/SEC:#02` —
  the drive of the last command, the state (`READ`, `WRITE`…, `IDLE`, `STOP` = motor
  off), the track and the sector.
- **`.pss`** ([EN-PSS](EN-PSS)) saves the whole interface: whether the ROM is paged
  in, the drive, the interface RAM and the controller — a snapshot resumes where it
  left off.

## Links

- [EN-Menu-Devices](EN-Menu-Devices) — the *Devices* menu
- [EN-SAM-Coupe](EN-SAM-Coupe) — the same `.mgt` format on the SAM
- [MGT Plus D — Sinclair Wiki](https://sinclair.wiki.zxnet.co.uk/wiki/Plus_D)
- [Opus Discovery — Sinclair Wiki](https://sinclair.wiki.zxnet.co.uk/wiki/Opus_Discovery)

---

[Русский](Plus-D-Opus)
