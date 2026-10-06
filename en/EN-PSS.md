# PSS — Pico-Speccy-Snapshot

← [EN-Snapshots](EN-Menu-Snapshots)

`.pss` is pico-speccy's own snapshot format (1.0.9). It exists because `.sna` and
`.z80` cannot describe half of the emulator's machines: Scorpion, Profi,
ATM-Turbo, ZX Evolution, Murmuzavr memory, General Sound. A `.pss` holds **the
whole machine state and the settings it was running with**, so after a load the
game continues exactly where it was — with the same disks, tape and joystick.

## Where it is used

* **Quick slots** (*Snapshots → Quick slots*, **F3** / **F4**, **Alt+F3** /
  **Alt+F4**) are saved as `.pss` since 1.0.9: the files
  `/pico-speccy/snapshots/persistN.pss`. The slot name is stored inside the file.
* **Loading a file** — a `.pss` opens from *Snapshots → Load from file* (**F2**)
  and from the **F5** file browser, from anywhere on the card. A `.pss` copied over
  from another board loads the same way.
* Old-format slots (`persistN.sna` + `persistN.esp`) still load. A slot holds one
  or the other: a save deletes the file of the other format. On **ALF TV Game** the
  slots are still written in the old format.

Saving into an empty slot suggests the name of the last file you **started**: a
snapshot, tape, disk, cartridge or HDD image (a `.pss` supplies its own name). If
nothing was started this session, it falls back to the tape name, then the disk in
drive A.

## Machines

| Saved as `.pss` | Not |
|---|---|
| Spectrum 48K / 128K / +2 / +3 / +3e / +3 DivIDE, Timex TC2048 / TC2068, Didaktik, Byte, Pentagon 128 / 512 / 1024 (with Murmuzavr), Scorpion (every revision, GMX, ProfROM, ScorpEvo), Nemo KAY, ZXM-Phoenix, Profi and Karabas-Pro, ATM-Turbo 1 / 2 / 2+ / 3, ZX Evolution (BaseConf, TS-Conf) | ALF TV Game |

A snapshot of a machine this board cannot run (no ATM-Turbo without QSPI PSRAM,
say) is refused with `PSS: <machine> <ROM> is not available on this board`.

## What is inside

* **CPU** — every register, I/R, IFF, IM, the frame T-state, the HALT and
  pending-EI flags, MEMPTR.
* **Memory** — every RAM page, including the hidden Pentagon 512/1024 cache and
  Murmuzavr pages above 256. Machines with more than 64 pages are stored
  "sparse": a page the program never touched is not written, and a page filled
  with one byte is stored as that byte.
* **Ports and latches** — border, `#7FFD`, `#1FFD`, `#EFF7`, `#AFF7`, Timex ports,
  the TR-DOS ROM paged state, the CPU multiplier; the machine state of Scorpion,
  Profi, ATM-Turbo and BaseConf (including the ZX-Evo font), TS-Conf.
* **Sound** — AY, the 2nd AY / TurboSound / TSFM, Covox, the **General Sound /
  NeoGS** card with its memory.
* **Video** — ULA+ (when on), the Timex SCLD registers.
* **DivMMC** — the control register and all sixteen 8 KB banks.
* **Settings** — the full emulator settings at save time, including the mounted
  disks A–D, +3 disks, tape, IDE and esxDOS images.
* **Joystick** — the profile name, type and map, see below.

**Not** stored: the tape position, the disk controller registers (WD1793, uPD765),
the FT812 (VDAC2) state, the ZX-Evo AVR keyboard log, the Z-Controller and IDE
registers, the MP3 stream inside NeoGS, the PQ-DOS keyboard queue and the Profi
mouse.

## Loading

1. If the snapshot's settings differ from the current ones, the firmware asks
   **"Snapshot settings"**: the differences (up to six menu row names, then
   `and N more`) and `Apply them?`.
   * **Yes** (the default) — take the snapshot's settings; if they need a reboot,
     `Snapshot hardware differs - restarting` appears and the snapshot loads after
     it.
   * **No** — load the state on the current settings. The machine still switches
     to the snapshot's one.
   * **Esc** — do not load.
2. Disks A–D, +3 disks and the tape are remounted on the fly when the path differs.
   If the file is missing from the card, the drive is left empty.
3. The joystick profile — see below.

UI, network and theme settings from a snapshot are never applied.

Errors: `PSS: not a pico-speccy snapshot`, `PSS: damaged file (no settings)`,
`PSS: damaged file (missing state)`, `PSS: <machine> snapshots are not supported yet`.

## Joystick

The snapshot records the live pad: the profile name, the interface type and the
14-control map. On load, if `joystick.cfg` has a profile of that name it is used;
if not, the snapshot's map is used for this session and the firmware offers to
save it into a free slot (`Save joystick profile "…"?`). Details in
[EN-Menu-Joystick](EN-Menu-Joystick#the-profile-in-a-pss-snapshot).

## Viewing (F1 in the F5 browser)

**F1** on a `.pss` in the **F5** browser shows what is inside without loading it:

```
Name: Elite
Machine: Pentagon (512K)
PC:8F12 SP:FF4A IM:1 IFF:1
RAM: 32 pages (19 stored, 4 uniform)
Sound: AY, TurboSound, GS/NeoGS 2 MB
Also: ULA+ DivMMC Pentagon cache
Joystick: Kempston pad (Kempston)
A: elite.trd
Differs from now:
  AY stereo mode
```

The last lines compare with the current settings (`Settings: same as now` when
nothing differs). A snapshot of an unsupported machine is marked
`(not loadable on this firmware)`. The same **F1** describes a `.szx` (version,
machine, creator, PC/SP, pages, devices) — though the firmware cannot load `.szx`
yet.

## Conversion

A `.pss` can be exported to a standard format to open the snapshot in another
emulator. There is no way back (into `.pss` from other formats): load the
`.sna` / `.z80` as usual and then save it into a quick slot.

**Where:** **F5** in the quick slot list (hint `F5 Conv`), or **F5** (`Convert`) on
any `.pss` file in the **F5** browser.

1. `Convert to` — pick the format: `.szx  (keeps the most)`, `.z80`, `.sna`.
2. The target folder (remembered; `/pico-speccy/snapshots` by default).
3. The file name — Latin letters, digits, `-`, `_`, up to 32 characters. An
   existing file is overwritten after a question.
4. The result: `Saved <file>` and a `Not carried:` list — what did not fit into the
   chosen format.

| Machine | Formats |
|---|---|
| 48K, Timex, Didaktik, Byte, 128K / +2, Pentagon 128 | `.szx`, `.z80`, `.sna` |
| +3 / +3e / +3 DivIDE, Scorpion ZS-256 (Yellow / Green) | `.szx`, `.z80` |
| Pentagon 512 / 1024 | `.szx`, `.sna` |
| KAY, ZS-1024, GMX, ProfROM, ScorpEvo, Profi, ATM-Turbo, ZX Evolution | none — `No export format for <machine>` |

`.szx` carries the most. `Not carried` always lists the settings and, when
present, the joystick, mounted media, the 2nd AY, the hidden Pentagon memory and
the Murmuzavr memory. `.z80` and `.sna` also lose the ULA+ palette, Covox, the
HALT/EI state, IDE and DivMMC; `.sna` loses the AY registers and the Timex SCLD
too. The General Sound / NeoGS state is not exported to any format.

An old-format (`.sna`) slot offers only `.sna  (copy)` — a plain file copy.

## File layout

For tool writers. The file starts with an 8-byte header:

| Offset | Size | Value |
|---|---|---|
| 0 | 4 | `PSS1` |
| 4 | 1 | major version, `1` (a file with another major version is not loaded) |
| 5 | 1 | minor version, `0` |
| 6 | 1 | machine architecture |
| 7 | 1 | ROM set |

Blocks follow: a 4-byte id, a 4-byte length (little-endian) and the data. Unknown
blocks are skipped, so newer firmware can add its own.

| Block | Contents |
|---|---|
| `NAME` | the slot name, always first and always 64 bytes — so a rename edits the file in place |
| `CFG ` | the emulator settings as `key=value` lines |
| `JOY ` | the joystick profile — one line in the `joystick.cfg` format; name `*` = a map with no profile |
| `Z80R` | the Z80 registers (SZX layout) |
| `SPCR` | border, `#7FFD`, `#1FFD` / `#EFF7`, the last `#FE` |
| `PSPT` | paging latches, Timex ports, TR-DOS, the CPU multiplier |
| `AY\0\0`, `PSAY` | AY; the 2nd AY / TurboSound / TSFM |
| `SCLD`, `PLTT`, `COVX` | Timex SCLD, ULA+, Covox |
| `PSSC`, `PSPR`, `PSAT` (+`PSEF`), `PSTS` / `PSTC` / `PSTF` | Scorpion, Profi, ATM-Turbo and BaseConf (+font), TS-Conf |
| `DMMC` + 16× `DMRP` | DivMMC: register and RAM banks |
| `PSPG` | page count and the sparse flag |
| `RAMP`, `PSRP`, `PSPF` | a 16 KB RAM page; a page numbered ≥ 256; a page filled with one byte |
| `PSCH` | the hidden Pentagon 512/1024 cache pages |
| `PSGS`, `PSGP`, `PSGF` | General Sound / NeoGS: state and memory |

Pages are stored uncompressed. The file is first written to a temporary `.tmp`
and renamed afterwards, so a power cut during a save does not damage the previous
slot.

## Links

- [EN-Menu-Snapshots](EN-Menu-Snapshots) — quick slots and file loading
- [EN-RZX](EN-RZX) — playing back game recordings
- [SZX format](https://www.spectaculator.com/docs/zx-state/intro.shtml) — the `.szx` format (Spectaculator)
- [Z80 format](https://worldofspectrum.org/faq/reference/z80format.htm) — the `.z80` format (World of Spectrum)

---

[Русский](PSS)
