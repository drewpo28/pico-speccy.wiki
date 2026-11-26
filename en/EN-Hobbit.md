# PK Hobbit

← [EN-Menu-Machine](EN-Menu-Machine)

*From 1.1.3.* The **Hobbit** is a 48K-compatible computer made by the
InterCompex joint venture (St. Petersburg, early 1990s), aimed first of all at school
classrooms: next to the Sinclair 48K ROM it has a **shadow ROM** with a service system,
a built-in language (LOGO or FORTH), a WD1793 disk system, its own 88-key keyboard, a
second screen at `#E000` for CP/M and a classroom network. The model follows the
documentation and the ROM and PLM dumps in
[bw2012/pk-hobbit](https://github.com/bw2012/pk-hobbit).

## What you need

* any build — no PSRAM needed, the ROMs are built into the firmware;
* an **SD card** — only for floppies and tapes.

## Choosing the machine

*Machine → Hobbit* — three ROM dumps:

| Option | What it is |
|---|---|
| `Hobbit (LOGO)` | firmware 4.4: the power-on menu **1. BASIC 2. LOGO 3. CP/M 4. DOS**; the LOGO is the Russian "LOGO-R" |
| `Hobbit (FORTH)` | the same system with **Forth V6.4** as item 2 (it runs on the `#E000` screen) |
| `Hobbit (TR-DOS 5.03)` | firmware 2.9 with TR-DOS 5.03 and no LOGO; with a disk in the drive it goes straight to DOS. **16 MB** images only |

Changing the option changes the machine: a restart, as at power-on.

## Keyboard

The Hobbit has 88 keys: besides the Spectrum's 40 there are Del, cursor arrows,
Rus/Lat, separate keys for the signs and for the letters Х Ъ Ж Э Б Ю, and macro keys.
Some of them come from PC keys:

| PC key | On the Hobbit |
|---|---|
| Backspace | Del (delete a character) |
| arrows | the cursor keys |
| Right Alt | **Rus/Lat** |
| Shift + `= 8 9 0 ; , . 2 3 4 6 7 [ ]` | the signs `+ * ( ) : < > @ # $ ^ & [ ]` as on a PC — the Hobbit's own sign keys; in Rus mode Shift+2 and Shift+' give `"` |
| `. , / = - [ ] ;` etc. without Shift | in Lat mode the signs; in Rus mode the letters where a Russian PC layout has them (`[` = Х, `]` = Ъ, `;` = Ж, `'` = Э, `,` = Б, `.` = Ю; full stop and comma on `/` and Shift+`/`) |

**Alt+~** cycles the key mode (a toast names it):

| Mode | What the PC keys do |
|---|---|
| `BS, arrows, RAlt=Rus/Lat` | the default: the table above |
| `+ F1-F8, Ins/Del/Home/End/PgDn` | plus the macro keys: F1-F8 = CAT, OPEN#, MOVE, LPRINT, VERIFY, OVER, BRIGHT, PAPER; Ins = EDIT, Del = Del, Home = Rus/Lat, End = BREAK, PgDn = PAGE |
| `OFF (ZX combos)` | a plain 48K keyboard: Backspace and the arrows give Caps Shift + 0 / 5-8 — for games that read port `#FE` themselves |

The mode is not saved in the settings. LOGO starts in Rus (cursor "P", "C" = Lat),
BASIC and FORTH in Lat.

## The shadow system: Alt+F10

**Alt+F10** (NMI) opens the **shadow menu** — the Hobbit's SYSTEM PAGE: K, A, D, H, P,
I, X toggle modes, G and Z ask for parameters, **O — MAGIC OPTION** (dumps memory to a
floppy, then the program carries on), W writes macros. NETWORK PAGE opens, but the
network is not emulated.

## Disks and CP/M

The WD1793 works in every configuration: TR-DOS images (`.trd`, `.scl` …) mount as
usual — *Devices → Betadisk → Drives* or F5 → Enter on the image — and item **4. DOS**
of the power-on menu (or the `TR-DOS 5.03` option) enters DOS.

Item **3. CP/M** boots CP/M from the floppy in drive A: — it wants a raw 80 × 2 × 5 ×
1024-byte image with the `.cpm` extension. The ROM loader switches the machine to the
`#E000` screen and starts the system; the disk is read and written.

### Files

| File | What it is |
|---|---|
| [cpm-hobbit.cpm](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/Hobbit/cpm-hobbit.cpm) | CP/M 2.2 (Digital Research) with a BIOS written for the Hobbit MAME driver ([ajfa/hobbit-intercompex-mame](https://github.com/ajfa/hobbit-intercompex-mame), release v1.0, `cpm-hobbit.img` renamed to `.cpm`). No original Hobbit CP/M disk could be found. Its "Rus/Lat: F2" hint is about MAME — here Rus/Lat is Right Alt |
| [Building (1992)(InterComplex)(RU)(en).trd](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/Hobbit/Building%20%281992%29%28InterComplex%29%28RU%29%28en%29.trd) | a TR-DOS disk with the game **BUILDING** — "Joint Venture INTERCOMPEX presents", written by Dmitriy Lebedev, St. Petersburg, 1992. Checked: it loads and runs in the emulator |

To start CP/M: copy `cpm-hobbit.cpm` to the SD card, pick
*Machine → Hobbit → Hobbit (LOGO)*, mount the image in drive A (F5 → Enter → slot A)
and press **3** in the power-on menu — `a>` appears in a couple of seconds; then
`DIR`, `STAT` and so on.

## Tape and snapshots

* Tapes (`.tap`, `.tzx` …) auto-run from the F5 browser, as on a 48K.
* `.pss` keeps the whole Hobbit: the `#0F` configuration register, the shadow RAM, the
  `#E000` screen mode, the NMI and DOS state — a snapshot taken in SYSTEM PAGE or in
  FORTH resumes right there. See [EN-PSS](EN-PSS).
* Export to `.szx` / `.z80` / `.sna` drops the configuration and the shadow RAM.
* F8 (stats), the drive lamp and *Help → Info* know the Hobbit.
* esxDOS is forced off on the Hobbit *(from 1.1.4, in development)*: the machine takes
  an NMI into its shadow ROM on every `IN (#FE)`, and DivMMC gets in its way.

## What is emulated

* memory configurations via port `#0F`, entry to the shadow system by NMI, the DOS
  flip-flop on `#3Dxx`, the 28 interception addresses of the Sinclair ROM and the
  shadow API;
* the key scanner (port `#0F` read, the half-row register in `#05`), framing keys as
  NMIs;
* timings from the PLMs: 224 T × 312 lines, no contention, floating bus or snow; INT
  at line 246, 32 T long, the paper starts 260 T later than on a 48K;
* the `#E000` screen through the /DTR pin of the 8251.

**Not emulated**: the classroom network (8251), the printer, a separate "Reset to…"
choice.

## Not yet verified

Checked on the board: booting, MAGIC OPTION, the keys and the CP/M boot to `a>`. The
last keyboard round (signs by Rus/Lat, Shift combinations) has only been tested in the
PC build. No key for `;` has been found in FORTH (needed for `: name ... ;`). If
something misbehaves, an [issue](https://github.com/drewpo28/pico-speccy/issues) helps a
lot.

---

## Links

- [bw2012/pk-hobbit](https://github.com/bw2012/pk-hobbit) — documentation ("Architectura"), schematics, ROM and PLM dumps the model is built from
- [t.me/pkhobbit](https://t.me/pkhobbit) — the PK Hobbit Telegram chat
- [ajfa/hobbit-intercompex-mame](https://github.com/ajfa/hobbit-intercompex-mame) — a Hobbit driver for MAME and a CP/M 2.2 image
- [EN-Menu-Machine](EN-Menu-Machine) — the other machines
- [EN-Disk-Images](EN-Disk-Images) — disk images

<!-- Add links for this section here. Line format:
     - [Title](URL) — short note on what it is.
     Order: documentation and hardware descriptions first, then software and images. -->
