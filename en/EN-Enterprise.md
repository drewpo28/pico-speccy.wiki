# Enterprise 64/128

← [EN-Menu-Machine](EN-Menu-Machine)

*From 1.1.2 (in development).* The **Enterprise • Elan** is a British 8-bit computer
from 1985 (the Enterprise 64 and 128), popular in Hungary: a 4 MHz Z80, the EXOS
operating system in ROM, the **Nick** video chip (up to 640 pixels a line, 256
colours — 128 here) and the **Dave** sound chip (three tone channels and noise,
stereo). The machine model follows István Varga's
[ep128emu](https://github.com/istvan-v/ep128emu).

## What you need

* a **VGA/HDMI** build — the TV and TFT builds have no *Enterprise* row;
* **no PSRAM**: the machine's RAM fits the RP2350's internal memory;
* **no ROMs to supply**: EXOS, IS-BASIC, EXDOS and the `FILE:` driver are built into
  the firmware.

## Choosing the machine

*Machine → Enterprise*:

| Option | What it is |
|---|---|
| `EP64` | Enterprise 64: EXOS 2.0 + IS-BASIC 2.0, 64 KB of RAM |
| `EP128` | Enterprise 128: EXOS 2.1 + IS-BASIC 2.1, 128 KB of RAM |

The machine starts with the EXOS logo and drops into IS-BASIC. Some programs need
128 KB (Amaurote, for one) — on the `EP64` they stop halfway through loading.

## Starting programs

**Enter in the F5 browser** (or a start from the Web catalog) on an Enterprise file
switches the machine, resets it and **types a command** on the emulated keyboard —
the way a person would:

| File | What happens |
|---|---|
| `.com`, `.128` | `LOAD "name"` from the `FILE:` device — the file's folder becomes the current one |
| `.bas` | `LOAD "name"` and `RUN` |
| tape (ep128emu `.tap`, `.ept`, `.wav`) | `LOAD "TAPE:"`, and the tape starts |
| disk (`.img`) | the image goes into drive A: and the machine boots with EXDOS |

If IS-BASIC is already at its `ok` prompt there is no reset — the command is just
typed. If no prompt shows up within 30 seconds, a hint asks you to type `LOAD`
yourself. A name longer than 28 characters, or one with characters the EP keyboard
lacks, is not typed — only the folder is set, and you type `LOAD` by hand.

## The FILE: device

`FILE:` is the SD card: EXOS opens and saves files straight in a folder on the card
(the launched file's folder, the root otherwise). `:DIR` and `:CD` work. With no disk
in, `FILE:` is the default device.

## Disks (EXDOS)

*Devices → Enterprise drives* — two drives on a WD1770 controller with FAT12 disk
images (`.img`, `.ima`, `.dsk` — an EP disk is recognised by its FAT boot sector).
The drive-row keys are the Betadisk ones: **Enter** inserts, **F2** write-protects,
**F8** ejects. **F9** in the browser creates a blank 720 KB image (`New IMG`).

* EXDOS is on the bus **only after a reset with a disk inserted**; `A:` is then the
  default device. Insert a disk from the menu on a running machine and you get the
  hint `F11: reset to start EXDOS`.
* Starting a `.com` / `.bas` from the browser with a disk inserted still runs from
  `FILE:`, and a tape start boots without EXDOS (tape loaders chain their blocks with
  a plain `LOAD "name"`).

## Tape

Formats: ep128emu's `.tap`, EPTE (`.ept`), WAV, plus CSW/TZX through the shared
deck. The Dave remote stops and starts the tape like a real recorder's motor, and the
tape signal is heard on the speaker. *Devices → Tape → Fast tape load* speeds the
load up (except MP3, which plays in real time).

**SAVE** writes a new file `/pico-speccy/tapes/EPnnnn.tap` (ep128emu format). While
an inserted tape is playing nothing is recorded — as on a real deck, which cannot
read and write at once; `SAVE` with no tape inserted always records.

## Keyboard and joysticks

* Keys map **by position**: STOP is **End**, HOLD **Home**, ERASE **Backspace**, ALT
  the **right Alt**.
* The Enterprise's **F1-F8** are the PC's F1-F8 under the same rule as on the SAM
  Coupé and TS-Conf: **PrtScr** (or **Alt+~**) cycles `ON` / `OFF` / `AUTO`. See
  [EN-Hot-keys](EN-Hot-keys).
* The external joystick EXT1 is the gamepad while *Joystick type* = `Kempston`; with
  `Cursor` the arrows act as the machine's built-in joystick.

## Reset

**F11** is the machine's RESET button, i.e. a **warm** EXOS start: a program that left
its restart address gets control back (as on the hardware). **Alt+F11** offers
*Soft reset (warm)* and *Hard reset (cold)* — the cold one goes through the EXOS logo.
See [EN-Menu-Reset](EN-Menu-Reset).

## Snapshots

`.pss` saves the whole Enterprise: Nick, Dave, the clock counters, the WD1770 and the
mounted disks. See [EN-PSS](EN-PSS).

## Not verified yet

Checked on the board: boot, IS-BASIC, `.com` launch, games from an EXDOS image,
ep128emu tapes and fast load. Only in the PC emulator so far: disk writes, drive B:,
a disk change on the fly, EXDOS on the `EP64` and `EXDOS.INI` auto-start. If something
misbehaves, an [issue](https://github.com/drewpo28/pico-speccy/issues) naming the
program helps a lot.

---

## Links

- [ep64.eu](https://www.ep64.eu/) — Enterprise 64/128: software, games, documentation
- [ep128.hu](https://www.ep128.hu/) — the Hungarian Enterprise archive: software, magazines, hardware descriptions
- [ep128emu](https://github.com/istvan-v/ep128emu) — István Varga's emulator the machine model follows
- [EN-Menu-Machine](EN-Menu-Machine) — the other machines
- [EN-Web-Archives](EN-Web-Archives) — online catalogs to start programs from

<!-- Add links for this section here. Line format:
     - [Title](URL) — what it is, briefly.
     Order: documentation and hardware descriptions first, then software and images. -->
