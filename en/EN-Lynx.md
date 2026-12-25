# Camputers Lynx 48K / 96K / 128K

← [EN-Menu-Machine](EN-Menu-Machine)

*From 1.1.8 (in development).* The **Camputers Lynx** is a British 8-bit computer from
1983: a Z80 at 4 MHz (6 MHz on the 128K), a 6845 CRT controller with one bit plane per
primary colour (8 colours; 512 pixels a line on the 128K), a
6-bit DAC for sound and Lynx BASIC in ROM. The 96K and 128K have a disk interface with
Lynx DOS and CP/M 2.2. The model follows the board schematics as the MiSTer Lynx core has
them, cross-checked with MAME.

## What you need

* **any image**: the Lynx is in the 4 MB and the 16 MB images;
* **no ROMs to supply**: the 48K, 96K and 128K ROMs and the DOS ROM are built into the
  firmware;
* the **720x576** video mode shows the whole picture (252 lines); the 240-line modes cut 6
  lines at the top and 6 at the bottom.

## Choosing the machine

*Machine → Camputers Lynx*:

| Option | What it is |
|---|---|
| `48K` | Lynx 48K: BASIC, tape, no disk interface |
| `96K` | Lynx 96K: 4 MHz, more RAM, disks |
| `128K` | Lynx 128K: 6 MHz, 512-pixel lines, disks and CP/M |

The machine starts at the BASIC `>` prompt.

### Options

*Machine → Camputers Lynx → Options* (shown while the Lynx is running):

| Row | Default | What it does |
|---|---|---|
| **CAS dashes (48K/96K)** | `Yes` | the short coloured dashes over text while BASIC prints, as on the real board (the CPU blanks a colour plane while it writes to it). `No` hides them; the MiSTer core has the same switch |
| **CRT aspect** | `No` | pixels 1.25 times wider than tall, as on a PAL CRT: the line is stretched 5:4. Off, the pixels are square and text looks narrower |

## Keyboard

Keys go **by position**, the way they sit on the Lynx keyboard:

| PC key | Lynx key |
|---|---|
| **Pause** | BREAK |
| **Esc** | ESC |
| **Caps Lock** | LOCK |
| **Ctrl** | CONTROL |
| **Backspace** | DELETE |
| arrows | the cursor keys |
| **=** | @ |
| **'** (quote) | : |

## Tapes

**Enter in the F5 browser** on a Lynx `.tap` resets the machine and types `LOAD "name"` (or
`MLOAD "name"` for machine code), then `RUN` when the program does not start by itself.
If BASIC is already waiting in `LOAD` with the motor on, the tape just goes in, without a
reset. A Lynx `.tap` is told from a Spectrum one by its content; a tape with no name is
taken as a Lynx one only while the machine is a Lynx (on another machine:
`Lynx tape: select a Camputers Lynx`).

* **Fast load**: *Devices → Tape → Fast tape load* loads through the ROM's own routines at
  once; with it off the tape plays in real time. The motor starts and stops the deck, as on
  the real machine.
* **Multi-part programs**: a second part the program asks for with the motor off is started
  with a reset like any other. Turn *Devices → Tape → Auto-start* off for it.
* **Tape sound**: the speaker of a real Lynx is silent while it loads and saves. *Devices →
  Tape → Tape sound* (off by default, shown only on the Lynx) lets you hear the tape quietly
  in `LOAD` and `SAVE`. A fast load has nothing to hear: turn *Fast tape load* off.
* **SAVE** writes a new file, `/pico-speccy/tapes/LYNXnnnn.tap`. All three models write the
  same format.

Of the 116 tapes in the TOSEC collection (see the links) nearly all load and start on the
48K. What does not is broken dumps (Power Blaster, 3D City [b], User-Defined Characters
[b], Assembler [b2]) and titles made for the 96K / 128K.

## Disks (Lynx DOS and CP/M)

The 96K and 128K have the disk interface: an FD1793 controller with two drives. The drives
are in *Devices → Lynx drives* (Enter inserts, F2 write-protects, F8 ejects). Disk images
are `.ldf`: raw 512-byte sectors, 10 a track — 200 KB (40 tracks, one side) or 800 KB (80
tracks, two sides).

**Enter in the F5 browser** on an `.ldf` puts it in drive 0, resets the machine and types
`XROM`, then `EXT BOOT` for a CP/M disk or `EXT DIR` for a DOS one. A 48K, or a 96K with a
CP/M disk, is switched to the 128K. **F9** in the browser creates a new, already formatted
200 KB disk (`New LDF`).

DOS commands take drive letters: `EXT DIR "B:"`, `EXT LOAD "X"`, `EXT SAVE "B:X"`,
`EXT CHECK`, `EXT FORMAT "B:"` (asks for `Y` and Return). CP/M 2.2 runs `DIR`, `STAT` and
`PIP`.

## Joysticks

The Lynx has two joystick sockets, ports `7A` (left) and `7B` (right). Pad 1 goes to one of
them and pad 2 to the other; *Joystick → Preferences → Lynx socket* (`Left (7A)` /
`Right (7B)`, default left) picks pad 1's. Pad 1 must have the Kempston type in its
[profile](EN-Menu-Joystick#profile). Games differ: Centipede reads only the right socket,
Mazeman only the left.

## Snapshots

`.pss` ([EN-PSS](EN-PSS)) saves the Lynx with its memory, video, the disk controller and the
mounted images.

## Links

- [Camputers Lynx TOSEC (2012-04-23)](https://archive.org/details/Camputers_Lynx_TOSEC_2012_04_23) — the tape collection on archive.org
- [Camputers Lynx — Wikipedia](https://en.wikipedia.org/wiki/Camputers_Lynx) — history and specifications
- [Camputers Lynx — Wikipedia (Russian)](https://ru.wikipedia.org/wiki/Camputers_Lynx)
- [Camputers Lynx 96 — Centre for Computing History](https://www.computinghistory.org.uk/det/2926/Camputers-Lynx-96/) — the 96K model, photos and documents

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly. -->
