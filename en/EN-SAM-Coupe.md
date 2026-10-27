# SAM Coupé

← [EN-Menu-Machine](EN-Menu-Machine)

*From 1.1.1 (in development).* The [MGT SAM Coupé](https://www.worldofsam.org/) is a
1989 British 8-bit computer, the Spectrum's "big brother": a 6 MHz Z80B, 256 or
512 KB of RAM (plus 1-4 MB external), an ASIC with four screen modes and a
128-colour palette, an SAA1099 for sound and VL1772 floppy drives. The machine
model follows the [SimCoupe](https://github.com/simonowen/simcoupe) emulator,
which is verified against the hardware.

## What it needs

* a **VGA/HDMI** build;
* a module with **QSPI (butter) PSRAM of 1 MB or more** — the SAM screen is drawn
  straight out of the RAM pages, so all of the machine's RAM lives there. Without
  it the *SAM Coupé* row is not shown, and a saved pick boots as a Pentagon
  instead (`SAM Coupe needs QSPI PSRAM - using Pentagon`);
* **no ROM files**: ROM 3.0 is built into the firmware.

## Picking the machine

*Machine → SAM Coupé* — the option sets the memory:

| Option | Memory |
|---|---|
| `256K` | an early 256 KB SAM |
| `512K` | the usual SAM |
| `512K + 1 MB`, `512K + 2 MB`, `512K + 4 MB` | plus external memory (ports `#80`/`#81`, LEPR/HEPR) |

The machine boots to SAM BASIC. The SAM has no turbo: the CPU clock is fixed
(6 MHz) and *CPU speed* does not apply.

## Disks

Two drives — *Devices → SAM drives*: an image per drive, write protect, and the
mounted images are remembered. Writes go straight into the image file.

| Format | What it is |
|---|---|
| `.mgt` | a flat MGT image: 80 tracks × 2 sides × 10 sectors × 512 bytes (819 200 bytes) |
| `.sad` | a SAm Disk image |
| `.dsk` | EDSK; a SAM disk is recognised **by content** (80×2×10×512 geometry), so a [zxart](https://zxart.ee/) `.dsk` goes to the SAM, not the +3 |

* **Enter on an image in the F5 browser** (or a launch from the Web catalog)
  switches to the SAM, puts the image in drive 1, resets the machine and types
  `BOOT`. Switching machines reboots the board — a Web catalog image survives it.
* A `.dsk` that is really a ZIP (zxart has some) is unpacked first.
* **F9** in the browser on the SAM creates a blank image — `New MGT` instead of
  `New TRD`.

## Tape

`.tap` and `.tzx`. The ROM 3.0 loader is trapped — TAP blocks and TZX blocks
`0x10` / `0x11` / `0x14` load at once (like *Fast load* on the Spectrum), the rest
play in real time. **R** on a tape in the F5 browser resets the machine and types
`LOAD ""`; `LOAD ""` with a tape already inserted starts it by itself.

## Keyboard and mouse

* The SAM keyboard is its own 9-row matrix; the SAM's **F0-F9** are the PC's
  numeric keypad and **F1-F10**.
* Who gets the F-keys follows the TS-Conf rule: **PrtScr** (or **Alt+~**) cycles
  `ON` → `OFF` → `AUTO`, and the border shows `F-keys: ON` / `OFF` / `AUTO`. In
  `AUTO` (the default) the keys go to the guest as soon as a program reads the
  F-key row itself and return to the menu a couple of seconds after that. **F11**
  and **F12** always stay with the firmware; a machine reset brings back `AUTO`.
  More in [EN-Hot-keys](EN-Hot-keys).
* **SAM mouse** — a USB mouse, with the sensitivity from *Devices → Mouse*.

## Sound and peripherals

| Device | Ports | How to turn it on |
|---|---|---|
| SAA1099 and beeper | `#00FF` / `#01FF`, `#FE` | always, part of the machine |
| SAMVox (4 DACs) | `#7C`-`#7F` | goes through the Covox buffer: *Audio → Covox port* must not be `Off` |
| Paula | `#60` / `#61` | also through Covox |
| MIDI OUT | `#FD` | *Audio → MIDI* (external out or DLS Wavetable); MIDI IN is not connected |
| SAMBUS and Dallas DS12887 clocks | `#EF` | *Devices → CMOS + NVRAM*; kept in `nvram_sam.bin` |
| Atom Lite IDE | drive 2's ports `#F0`-`#F7` | *Devices → IDE / HDD* → `Atom Lite`; on the SAM other IDE schemes switch to it by themselves (`IDE set to the Atom Lite`) |

The SAM has no Betadisk, esxDOS, MB-02+ or Timex modes.

## Snapshots

`.pss` saves the whole SAM: the ASIC registers, the palette (CLUT), the memory
pages and both drives, down to a sector still being read. See [EN-PSS](EN-PSS).

## Not verified yet

Booting, BASIC, modes 1-4, disks, tape, the mouse and line interrupts (the
rainbow on the ROM 3.0 boot screen) are verified on a board. Tested only in the
PC emulator so far: `.pss` snapshots, the clocks, MIDI OUT, Atom Lite, Paula and
port changes in the middle of a line. If any of these misbehaves, an
[issue](https://github.com/drewpo28/pico-speccy/issues) naming the program helps a lot.

---

## Links

- [World of SAM](https://www.worldofsam.org/) — an archive of SAM Coupé software, magazines and documentation
- [sam.speccy.cz](https://sam.speccy.cz/) — a Czech SAM Coupé site: software, games, demos
- [SimCoupe](https://github.com/simonowen/simcoupe) — the SAM Coupé emulator the machine model follows
- [sam-coupe-datasheets](https://github.com/sam-users/sam-coupe-datasheets) — Technical Manual v3.0 and the WD1772, SAA1099, DS1287 datasheets
- [EN-Menu-Machine](EN-Menu-Machine) — the other machines
- [EN-Web-Archives](EN-Web-Archives) — the online catalogs `.dsk` images launch from

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
