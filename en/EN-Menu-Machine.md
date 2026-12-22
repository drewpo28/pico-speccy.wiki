# Machine

← [EN-Menu](EN-Menu)

Picks the emulated machine. The thing to know about this menu: **a machine and
its ROM are one value**. Only the row of the machine that is currently running
shows a marked option; the other rows show none — which is exactly the "one of
these is active" reading.

The rows are grouped **by family**: `Spectrum`, `Timex` and `Pentagon` are one
row each, and the specific machine is the option inside that row. That is why the
menu subheader names both halves of the choice:
`Machine: Pentagon (128K+Gluk)`.

The menu **opens on the running machine**: its family row, with its indented rows,
comes first, drawn in green and ruled off from the rest (from 1.1.2).
The order does not change while the menu is open — picking another machine does not
reshuffle the list under the cursor.

Changing the machine restarts the emulated computer, like a power cycle.

| Row | ROM options | Notes |
|---|---|---|
| **Spectrum** | `48K`, `48K Spanish`, `128K`, `128K Spanish`, `+2`, `+2 Spanish`, `+3`, `+3 IDEDOS`, `+3 DivIDE`, `ZX81+`, `Custom 48K`, `Custom 128K` | [Sinclair 48K](https://en.wikipedia.org/wiki/ZX_Spectrum) and [128K](https://en.wikipedia.org/wiki/ZX_Spectrum#ZX_Spectrum_128); `ZX81+` is Paul Farrow's IF2 ROM for the [ZX81](https://en.wikipedia.org/wiki/ZX81), loads `.P` files; the three `+3` romsets are described below |
| **Timex** | `TC2048`, `TC2068` | the Timex machines, whose ULA is the [SCLD](https://en.wikipedia.org/wiki/Timex_Sinclair_2068); Timex video is forced on there, see below |
| ↳ **Cartridge (DOCK)** | `Insert` / `Eject` | shown while the TC2068 is selected |
| **Didaktik** | `48K (Gama 89)` | [Didaktik Gama](https://en.wikipedia.org/wiki/Didaktik) — the Czechoslovak 48K with its own ROM: the Czech character set and a printer driver, see below |
| **Leningrad** | `Leningrad-1 (48K)`, `Leningrad-2 (48K)` | Leningrad 48K clones with their own timings (from 1.1.2), see below |
| **Quorum** | `Quorum 64 (CP/M)`, `Quorum 64 (TR-DOS)`, `Quorum 128`, `Quorum 128+ (AY)`, `Quorum 256 (AY)`, `Navigator 256 (AY)`, `Quorum 1024 (AY)` | [Quorum](https://speccy.info/Quorum) (from 1.1.2; Navigator 256 from 1.1.3); 256 and 1024 only with PSRAM or an SD card, see below |
| **Hobbit** | `Hobbit (LOGO)`, `Hobbit (FORTH)`, `Hobbit (TR-DOS 5.03)` | the InterCompex PK Hobbit with its shadow ROM, LOGO / FORTH and CP/M (from 1.1.3); `TR-DOS 5.03` only on 16 MB images, see [EN-Hobbit](EN-Hobbit) |
| **Pentagon** | `128K`, `128K + Mr Gluk`, `512K`, `512K + Mr Gluk`, `1024K`, `1024K + Mr Gluk`, `Custom` | [Pentagon](https://en.wikipedia.org/wiki/Pentagon_%28computer%29): no [contention](https://sinclair.wiki.zxnet.co.uk/wiki/Contended_memory), 71680 T/frame. The 512K and 1024K options appear only with PSRAM or an SD card; the 1024K has port `#EFF7` (16 colours, cache, turbo) |
| ↳ **Murmuzavr mode** | see below | Pentagon family only (not the Quorum 128 / 256 / 1024 or the Navigator 256), and only with an SD card |
| **SAM Coupé** | `256K`, `512K`, `512K + 1 MB`, `512K + 2 MB`, `512K + 4 MB` | [MGT SAM Coupé](https://www.worldofsam.org/) (from 1.1.1): needs a QSPI (butter) PSRAM module of 1 MB or more and a VGA/HDMI build — see [EN-SAM-Coupe](EN-SAM-Coupe) |
| **Enterprise** | `EP64`, `EP128` | [Enterprise • Elan](https://www.ep128.hu/) (from 1.1.2): a VGA/HDMI build, no PSRAM needed — see [EN-Enterprise](EN-Enterprise) |
| **Camputers Lynx** | `48K`, `96K`, `128K` | [Camputers Lynx](https://en.wikipedia.org/wiki/Camputers_Lynx) (from 1.1.8): in every image, no PSRAM needed — see [EN-Lynx](EN-Lynx) |
| ↳ **Options** | `CAS dashes (48K/96K)`, `CRT aspect` | shown while the Lynx is selected |
| **Scorpion** | `ZS-256 Turbo (Yellow)`, `ZS-256 Turbo+ (Green)`, `ZS-256 Turbo+ & GMX`, `ZS-1024 Turbo+`, `ZS-1024 + ProfROM` | [Scorpion ZS-256](https://en.wikipedia.org/wiki/Scorpion_ZS-256): v2.95 ROM or the ProfROM firmware; needs PSRAM or SD; `ZS-1024 + ProfROM` only in the 16 MB images (since 1.1.8) |
| **Kay** | `KAY256 Turbo`, `KAY1024`, `KAY1024 v2010/v2018` | the St. Petersburg Nemo KAY boards — a Scorpion-family machine with its own paging; needs PSRAM or SD, see below |
| **ZXM-Phoenix** | `ZXM-Phoenix 2MB` | the 2 MB ZXM-Phoenix board — the KAY paging scheme; needs PSRAM or SD, see the KAY section below |
| **Byte** | `48K`, `128K`, `128K + Mr Gluk` | [Byte («Байт»)](https://zxbyte.org/) (BEMZ, Brest) is not an architecture of its own — a ROM set and port quirks over 48K/128K, see below |
| ↳ **COBMECT. mode** | `Yes` / `No` | shown while Byte is selected |
| **Profi** | `Original` | [Profi](https://speccy.info/Profi): needs PSRAM **and** a VGA/HDMI build (DS80 mode), see below |
| **Karabas** | `Main`, `PQDOS`, `Flash Tool`, `FDImage` | same Profi hardware, but the four ROMSET slots of the real [Karabas-Pro](https://github.com/andykarpov/karabas-pro) board, see below |
| **ATM-Turbo** | `ATM-Turbo 1 (BIOS 1.04rs)`, `ATM-Turbo 2 (BIOS 1.06.02)`, `ATM-Turbo 2+ (BIOS 1.07.13)`, `ATM-Turbo 2+ (xBIOS 1.37)`, `ATM-Turbo 3 (BIOS 1.07.13EC)`, `ATM-Turbo 3 (xBIOS 1.37)` | the ATM-Turbo with its memory manager, EGA/hires/text video modes and CP/M: needs a module with QSPI (butter) PSRAM of 1 MB or more and a VGA/HDMI build, see below |
| **ZX Evolution** | `BaseConf`, `TSConf: TS-BIOS`, `TSConf: TS-BIOS + Mr Gluk`, `ScorpEvo` | [ZX Evolution](http://nedopc.com/zxevo/zxevo_eng.php) with three FPGA configurations: needs a module with at least 1 MB of QSPI (butter) PSRAM and a VGA/HDMI build, see below; `ScorpEvo` only in the 16 MB images (since 1.1.8) |
| ↳ **Options** | `CPU cap`, `VDAC2 (FT812)`, `VDAC2 smooth`, `VDAC2 adaptive palette` | shown while TSConf is selected |
| ↳ **BaseConf options** | `Raster` | shown while BaseConf is selected |
| **Spectrum Next** | `NextZXOS` | [ZX Spectrum Next](https://www.specnext.com/): needs a QSPI (butter) PSRAM module of 2 MB or more, the system comes from the SD card — see [EN-Spectrum-Next](EN-Spectrum-Next) |
| **eLeMeNt ZX** | `ZX Spectrum 48`, `ZX Spectrum 128/+2`, `ZX Spectrum +2A`, `Pentagon 128`, `Pentagon 512`, `Pentagon 1024`, `Pentagon 4096`, `Didaktik Gama 80` | [eLeMeNt ZX](https://sites.google.com/view/elementzx/home) (since 1.1.4) — the board's personalities; needs at least 4 MB of butter PSRAM, a VGA/HDMI build and a 16 MB image. The board's SetUp settings — **F11 held for longer than 1.5 s**, see [EN-eLeMeNt-ZX](EN-eLeMeNt-ZX) |
| **ALF TV GAME** | `ALF cartridge` | [ALF TV Game](https://speccy.info/ALF_TV_Game): cartridges up to 1 MB are loaded from SD into flash |
| **Pico-Scwong** | — | the built-in game; no machine needed |

## ROM options

* **`Custom 48K` / `Custom 128K`** — your own ROM file. These are two different
  flash images, hence two rows; both are flashed from SD via
  *Options → Replace ZX rom* (see [EN-Menu-Options](EN-Menu-Options)). Pentagon's
  `Custom` is the SAME image as "Custom 128K" on Pentagon timing and paging (the
  *Replace ZX rom → Custom Pentagon* slot writes that same array). A custom ROM
  is not offered on the 512K/1024K Pentagons.
* **`128K + Mr Gluk`** — 128K with the [Mr Gluk Reset Service](https://speccy.info/Mr_Gluk_Reset_Service) ROM; the RTC/NVRAM
  (ports `#DFF7`/`#BFF7`) goes with it, see *Devices → CMOS + NVRAM*.
* The **Spanish** variants may be absent — they are excluded at build time.

## Spectrum +3, +3 IDEDOS and +3 DivIDE

**`+3`** is not a machine of its own but a romset of the 128K machine, like `+2`:
the four [Spectrum +3](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_%2B3)
v4.0 ROMs (128 editor, syntax, +3DOS, 48 BASIC), port `#1FFD` (the high ROM
select bit, the four all-RAM configurations, the drive motor), +2A/+3 contention —
and no floating bus or snow. Frame timing is the 128K's.

The disk drive is a **uPD765A** controller with drives **A:** and **B:**, and
**`.dsk`** images (CPCEMU and Extended) with read, write and `FORMAT`, weak and
copy-protected sectors (Speedlock, Alkatraz) included. The drive rows and the two
controller toggles live in *Devices → +3DOS* (see
[EN-Menu-Devices](EN-Menu-Devices)); they show while a +3 is selected and cannot
be switched off — the drive is part of the machine.

What changes with it:

* **Betadisk, MB-02+, Timex, esxDOS and Z-Controller are switched off on a +3** —
  the first three collide with the +3 on the port map, the last two automap on
  addresses inside the +3's own ROMs. The menu says so on exit.
* **Reset to…** (Alt+F11) offers `+3` (boot into the 128 menu) and `48 BASIC`.
* **Snapshots**: a `.z80` with hardware mode 7 (+3) or 13 (+2A) switches the
  machine to the +3 romset by itself; port `#1FFD` comes from the v3 header. Disk
  state is not part of a snapshot — mounted images are remembered separately and
  survive a reboot.
* **A `.dsk` from the file browser** (F5, Web Archives included) mounts into A:,
  switches the machine to the +3 and, after the reset, the firmware picks
  `Loader` in the 128 menu for you — the +3 ROM never boots a disk unprompted.

**`+3 IDEDOS`** is the same +3 with Garry Lancaster's **+3e v1.4** ROM (the
`sm8` build: the simple 8-bit IDE interface on ports `#xxEF`). Its hard disk is an
IDEDOS **`.hdf`** image in *Devices → IDE / HDD*: picking the +3e sets the scheme
to `IDEDOS` by itself, images mount into `hd0` / `hd1` (or from the browser:
`.hdf` → `hd0`); the interface may also be turned off — it is a card, not part of
the machine, and `Off` sticks. Half-sector HDF images (256 bytes per sector, what
the 8-bit interface writes) are supported; `CAT TAB` lists the partitions. Since
the interface sits on `#xxEF`, **ZiFi NIC is switched off on the +3e** — WiFi, the
catalog and FTP keep working.

**`+3 DivIDE`** is the same +3e ROM built for a **divIDE** card instead (the `div`
build): ports `#A3`, `#A7`, `#AB`, `#AF`, `#B3`, `#B7`, `#BB`, `#BF` (the high
address byte is not decoded) and a **16-bit** bus. In *Devices → IDE / HDD* the
scheme is called `DivIDE` and, like `IDEDOS`, it is set by the romset rather than
picked by hand.

The one practical difference is which images it wants: the 8-bit `+3 IDEDOS`
takes half-sector `.hdf` files (256 bytes per sector), while `+3 DivIDE` takes
**ordinary, full-sector** ones. Those are what the 16-bit editions of the IDEDOS
disks (Workbench and the rest) ship, and that is the configuration their author's
own setup guide targets. Mount the wrong edition and IDEDOS sees garbage — that is
the hardware being faithful, not a bug.

Two more consequences:

* **This is not the full divIDE card.** It needs no EPROM, no 32 KB of RAM and no
  automap: the driver lives in the machine's own ROM, and paging the card in would
  replace the very banks it runs from. The full divIDE IS in the firmware — it is
  *Devices → esxDOS → DivIDE* — and the two decode the same ports, so only one can
  be live at a time (the existing "enabling esxDOS turns the IDE scheme off" rule
  already covers it).
* **General Sound is unavailable on `+3 DivIDE`**: its host ports `#B3`/`#BB` ARE
  divIDE's cylinder-low and device/head registers, and they are decoded first.

The `+3 DivIDE` row only appears in firmware images that could pack that ROM (it is
not redistributable and has to be built locally); elsewhere the row is absent and a
stored pick falls back to the plain `+3`.

Ready-made game compilations as `.hdf` are on [spectrum3.es](https://spectrum3.es/),
but **they are full of authoring errors** (menu entries without their program,
files never copied, a full directory) — what exactly, and how to audit an image in
advance, is in the "HDF images from spectrum3.es" section of
[EN-Web-Archives](EN-Web-Archives).

## Interface 2 cartridge

*New in 1.1.0.* The [ZX Interface 2](https://en.wikipedia.org/wiki/ZX_Interface_2)
is Sinclair's add-on with two joystick ports and a cartridge slot: the cartridge's
16 KB ROM replaces the 48K ROM, and the game starts right at power-on.

Since 1.1.8 the cartridge goes in through *Devices → ZX Interface 2* (before, the
*Machine → Interface 2 cartridge* row). The row is shown while a 48K is running (or
staged), under the *Cartridge / Interface* heading:

| Row | What it does |
|---|---|
| **Insert cartridge** | pick a file (`Select IF2 cartridge (16K .rom)`): the machine switches to a stock 48K and starts from the cartridge at `#0000` |
| **Eject cartridge** | put the 48K ROM back and restart the machine |

A cartridge can also be plugged in straight from the file browser (**F5**):
**Enter** on a `.rom` / `.bin` file of **up to 16 KB** (or on one inside a
`.zip`). The size decides what it is: up to 16 KB is an IF2 cartridge, anything
larger an [ALF](https://speccy.info/ALF_TV_Game) cartridge. **F1** on such a file shows the type,
the CRC32 and whether the cartridge has its own IM 1 interrupt handler:

| F1 shows | What it is |
|---|---|
| `ZX Interface 2 cartridge` | an IF2 cartridge: `Enter: plug in, restart as 48K` |
| `48K system ROM (BASIC)` | exactly 16 KB and opens like the 48K ROM (`F3 AF 11 FF FF`) — most likely a system ROM, not a game |
| `ALF cartridge, N x 16K banks` | larger than 16 KB — an ALF cartridge: `Enter: plug in, machine -> ALF` |

How it works:

* The file stays on the SD card — nothing is written to flash and the board does
  not reboot. Program writes to the cartridge area are ignored.
* The cartridge path is remembered — it is plugged in again after a reboot.
* The cartridge comes out by itself on **F11** (the `Cartridge ejected` toast) and
  when switching to any machine other than a stock 48K.
* While a cartridge is in, **esxDOS is taken off the bus** (its automap would hit
  the cartridge's vectors) and comes back after the eject; the TR-DOS `#3Dxx` trap
  and fast tape loading do not work.
* Only one of an IF2 or an ALF cartridge is in at a time.
* The Interface 2 joysticks are *Sinclair 1* / *Sinclair 2* in
  [EN-Menu-Joystick](EN-Menu-Joystick).

### A cartridge set

A ready set of 23 16 KB cartridges (the Spanish collection "Juegos de cartucho de
16K") — **[roms.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/roms.zip)**.
Unpack it to the card and plug them in with *Insert cartridge* or Enter in the
browser. The checksums below were verified against the files in the archive.

Some of the games came out on Sinclair cartridges originally (Psion, Ultimate,
Parker), others are 48K games squeezed into a 16 KB ROM. Who adapted them is
stated in the archive's `readme.txt`: **Antonio Villena**, a well-known Spanish
developer of ZX hardware and software.

| File | CRC32 | Game | Publisher | Year | Note |
|---|---|---|---|---|---|
| `Backgammon.rom` | `40E78B48` | Backgammon | Psion | 1983 |  |
| `Chess.rom` | `08C6A8C6` | Chess | Psion & Mikro-Gen | 1983 |  |
| `Cookie.rom` | `7108E9A8` | Cookie | Ultimate | 1983 |  |
| `Deathchase.rom` | `144EF070` | Deathchase | Micromega | 1983 | 16K game adapted by Antonio Villena |
| `Gyruss.rom` | `0DD3BCEB` | Gyruss | Parker Software | 1984 |  |
| `HoraceSpiders.rom` | `8CE28FFE` | Horace & the Spiders | Psion | 1983 |  |
| `HungryHorace.rom` | `BEF35699` | Hungry Horace | Psion & Melbourne House | 1982 | F1 shows `48K system ROM (BASIC)` — the file opens like the 48K ROM; Enter still plugs it in |
| `JetPac.rom` | `1D194E5B` | Jetpac | Ultimate | 1983 |  |
| `JetSetWilly.rom` | `3CDDE27A` | Jet Set Willy | Software Projects | 1984 | 48K game adapted to a 16K cartridge by Antonio Villena |
| `LalaPrologue.rom` | `6BEDB1E5` | Lala Prologue | Ubhres Productions | 2010 | 48K game adapted to a 16K cartridge by Antonio Villena |
| `LocoMotion.rom` | `33B8AE50` | Loco Motion | Amazon Software | 1984 |  |
| `ManicMiner.rom` | `6D851F07` | Manic Miner | Bug-Byte | 1983 | 48K game adapted to a 16K cartridge by Antonio Villena |
| `MiscoJones.rom` | `8D6B43C5` | Misco Jones | Radastan | 2013 | 48K game adapted to a 16K cartridge by Antonio Villena |
| `PanamaJoe.rom` | `FF8D7DC3` | Montezuma's Revenge | Parker Software | 1984 |  |
| `Planetoids.rom` | `06E43FA2` | Planetoids | Psion | 1982 |  |
| `Popeye.rom` | `85C189C1` | Popeye | Parker Software | 1984 |  |
| `Pssst.rom` | `464CD4F6` | Pssst | Ultimate | 1983 |  |
| `QBert.rom` | `5DE868DB` | Q*bert | Parker Software | 1984 |  |
| `ReturnJedi.rom` | `5F5BF622` | Return of the Jedi — Death Star Battle | Parker Software | 1984 |  |
| `ShadowUnicorn.rom` | `7085A0FD` | Shadow of the Unicorn | Ross, Fraser | 2001 | loader only (*sólo cargador*) — the ROM shipped with the game, the game itself loads from tape |
| `SpaceRaiders.rom` | `A570BD3D` | Space Raiders | Psion | 1982 |  |
| `StarWars.rom` | `732C6F5D` | Star Wars | Parker Software | 1984 |  |
| `TranzAm.rom` | `03DA9BE7` | Tranz Am | Ultimate | 1983 |  |

## Timex TC2048 and TC2068

Two Timex Computer Corporation machines whose ULA is the **SCLD** rather than
Sinclair's. In the menu they are the `Timex` family; both are romsets of the 48K
architecture, so the frame is the 48K's own (312 lines, 69888 T, 3.5 MHz).

| | TC2048 | TC2068 |
|---|---|---|
| ROM | the 48K ROM with a 37-byte patch | its own 16 KB HOME ROM + an 8 KB EX-ROM |
| Ports | `#FE` (ULA) and `#FF` (SCLD) | plus `#F4` (memory map), `#F5`/`#F6` (AY) |
| Memory | ROM 0000-3FFF, RAM above | eight 8 KB slots over HOME / DOCK / EX-ROM |
| Cartridges | none | yes, the DOCK port |
| Sound | beeper | beeper + AY |

* **Timex video is forced on** and cannot be turned off there (*Video → Timex Gfx
  mode* greys out), and the SAA1099 is forced off instead: on the real machine
  port `#FF` belongs to the SCLD.
* **Hi-res 512×192 is native** — 512 real pixels across, through the same
  packed-pair path Profi DS80 and Scorpion GMX use.
* Hi-res software drives port `#FF` itself, so it also runs on a plain 48K/128K
  with *Timex Gfx mode* on; the machines exist so you can have their ROMs,
  keyboard and memory map.
* **Snapshots.** A `.z80` with hardware mode 14 (TC2048) loads onto the TC2048;
  modes 15 (TC2068) and 128 (TS2068) load onto the TC2068. A TS2068 snapshot runs
  as-is, but its frame is 60 Hz, so the firmware says so — "TS2068 snapshot:
  running at 50 Hz" — and the program runs about 17% slow.
* **The TS2068 is not a separate machine here**: it differs from the TC2068 in
  exactly three numbers (60 Hz frame, 3.528 MHz Z80, and the AY clock).

### Cartridge (DOCK)

`.dck` cartridges are the TC2068's "tapes". *Machine → Cartridge (DOCK)* appears
while the TC2068 is selected:

| Row | What it does |
|---|---|
| **Insert cartridge** | pick a `.dck` and insert it — the machine restarts on it, because the HOME ROM probes the DOCK at reset and starts what it finds |
| **Eject cartridge** | take the cartridge out |

* A cartridge **survives a reboot**: the path is remembered and re-mounted at
  boot, like a disk or a tape. **A machine reset (F11) does NOT eject it** — that
  is how the ROM finds it. To get back to BASIC, eject it.
* A `.dck` can also be opened from the file browser (F5) and from Web Archives;
  the machine switches to the TC2068 by itself.
* Bank 0 (DOCK) and bank 1 (EX-ROM) are supported; RAM chunks are not written back
  to the `.dck` (Fuse does not either).

## Didaktik Gama 89

[Didaktik](https://en.wikipedia.org/wiki/Didaktik) is the Czechoslovak Spectrum clone (Didaktik Skalica, 1989). Here it
is **an ordinary 48K**: the same ULA, the same 69888 T frame, the same ports —
only the ROM differs. Hence a menu row of its own rather than an entry inside
`Spectrum`: a different manufacturer, not a ROM set (the same reason Timex has
one).

The ROM is the Sinclair 48K one with 924 changed bytes, nearly all of them in two
places:

* **the Czech character set** — 517 bytes from `#3D00`, where a Spectrum keeps
  its graphics blocks;
* **a Centronics printer driver** — about 282 bytes the factory wrote into the
  ROM's unused tail, with a handful of calls redirected into it. Data goes to
  port `#1F`, busy is read from `#5F` (bit 3), and CAPS SHIFT + Q is polled as
  BREAK while it waits.

**The printer is not emulated**, so `LPRINT` and `LLIST` simply print nothing: an
unattached port reads as all ones and the machine does not hang on them.
Everything else — fast tape load, the automatic `LOAD ""`, Betadisk, snapshots —
works as on any 48K. It costs 1692 bytes of flash: the ROM is stored as the
difference against the Sinclair one.

## Murmuzavr mode → Extra RAM

Murmuzavr-style memory extension: the `#AFF7` plane latch on top of the ordinary
`#7FFD` paging. It is **not a machine** but a page count, which is why it gets its
own level.

| Value | Pages | Memory |
|---|---|---|
| `Off` | 64 | no extension |
| `4 MB` | 256 | |
| `8 MB` | 512 | |
| `16 MB` | 1024 | |
| `32 MB` | 2048 | |

* Pentagon family only, except the Quorum 128 / 256 / 1024 and the Navigator 256: they have their own
  port map and no `#AFF7` latch. On another machine the live count is clamped off at boot
  anyway, so the row is simply not offered there, and switching the staged machine
  forces the value to `Off` with a note.
* Pages live in PSRAM as far as the budget reaches, and in the SD swap file beyond
  it (slower).
* Reboot-class. While the mode is on, the menu subheader shows a `+ MZ[8MB]` tag.

## Byte («Байт»)

[Byte](https://zxbyte.org/) is a Spectrum-compatible computer from the Brest
Electromechanical Plant (BEMZ / BPO SVT, Belarus): designed in 1989, produced
from late 1989 to 1995, over 63,000 units — one of the most mass-produced Soviet
clones. The whole computer is one eight-layer board inside the keyboard: a Z80A
(or KR1858VM1 / U880) at 3.5 MHz, 48 KB RAM, 16 KB ROM, the ULA replaced by
discrete logic with KR556RT5 PROM state machines (DD10/DD11), a SECAM encoder
with an RF modulator, and an RGB output. The frame is 69888 T like a 48K, but
with its own RAM delay map, which the firmware takes from dumps of those very
DD10/DD11 PROMs.

What sets the Byte apart from a Sinclair 48K, and what is emulated:

* **The ROM** (DD72 + DD73) is its own: a Cyrillic font and an extended keyboard
  with Cyrillic keys. The firmware ships the genuine dumps.
* **The "СОВМЕСТ." (compat) button.** Instead of a second ROM the board carries a
  2 KB KR556RT7 (DD71), and an RT5 state machine (DD66) substitutes it for blocks
  of the main ROM, bringing it closer to Sinclair's; the match is still not
  complete. The mode engages only after **a read of port `#1F`** (Kempston) —
  after a reset it is off even with the button pressed. In the menu it is the
  **COBMECT. mode** row (`Yes`/`No`), applied live.
* **Ports are fully decoded.** The ULA settles for A0 = 0, but the Byte answers
  writes only on `#FE` (border/tape/beeper) and `#8E`/`#AE`/`#CE`/`#EE` (the
  synthesizer) — so a write to any other even port leaves the border alone.
* **Betadisk is switched off on Byte 48K** — the machine had none; on Byte 128K it
  stays. **Timex** is unavailable (port `#FF`).

### The KR580VI53 music synthesizer

Besides the beeper the Byte has a three-channel **KR580VI53** timer (an Intel 8253
clone) working as a music synthesizer: three square waves mixed into one mono
signal, fed to the built-in speaker and the RGB connector. It is clocked by the
CPU clock, 3.5 MHz.

| Port | What |
|---|---|
| `#EE` | control register: channel (bits 7-6), counter load mode (bits 5-4: LSB / MSB / LSB+MSB), timer mode, BCD bit |
| `#8E` | channel 0 counter (the frequency divisor, one or two bytes) |
| `#AE` | channel 1 counter |
| `#CE` | channel 2 counter |

A note is a divisor: in mode 3 the output toggles every `N/2` clocks, so the
frequency is 3,500,000 / N. At power-on all three channels of a real VI53 come up
in mode 3 with divisor 5602 — that is the 624.7 Hz squeal a Byte makes when
switched on, which the ROM mutes at once with three writes to `#EE` (the short
speaker hum at start-up is exactly that). Music for the VI53 is scarce: the intro
of the "Художник" (Painter) program, the built-in memory test's tune, the `ww`
program and the test for the Byte-01, and the listings from the article
"A three-voice sound synthesizer in the Byte" in the magazine *Радиолюбитель.
Ваш компьютер*.

In the emulator the synthesizer is on whenever a Byte is selected: the load
modes, **binary and BCD counting** (the memory test programs its notes in BCD;
without it the Dog Waltz played two octaves low), a counter-latch command that
does not disturb the note, and mixing into the common audio with the AY and
beeper. Counter read-back is not implemented (IN `#8E` reads the keyboard).

### COBMECT. mode

The real machine's "СОВМЕСТ." mode — the DD71 overlay over the Byte ROM, a closer
match to a plain ZX Spectrum 48/128. The row is shown while Byte is selected and
applies live. For the built-in test the mode must be **off**.

### The built-in memory test

As on the real machine: hold **Ы+В+А** (S+D+F) and press **F11** (reset). F11
only — after F12 a USB keyboard cannot finish enumeration before the ROM samples
the matrix. The sequence:

1. The border cycles through black, white, cyan, yellow, green, magenta, red,
   blue. Then the ROM checksum is taken: a **yellow** border means the ROM is
   fine, blue is a DD72 error, magenta a DD73 error.
2. RAM `#4000-#5AFF` (the screen) is tested with `#17`, `#0F`, `#F0`, `#00`; on
   an error the test simply stops.
3. RAM `#5B00-#FFFF`: 16 cyan squares on a blue background, one per RAM chip; a
   faulty chip changes its square's colour. The coloured field afterwards shows
   colours, brightness and flash working.
4. The keyboard test from DD71: a pressed key blackens the square where its
   address and data lines cross. With nothing pressed, the Dog Waltz plays on
   the three VI53 channels.

The test runs to the end on the genuine DD72/DD73/DD71 dumps with the
additional-ROM switch, as on the board.

### Byte 128K and 128K + Mr Gluk

A factory Byte has 48 KB. The `128K` and `128K + Mr Gluk` options correspond to
the common 128K upgrade with a ROM replacement (described on zxbyte.org): `#7FFD`
paging, an AY and, optionally, the Mr Gluk service ROM with its RTC (*Devices →
CMOS + NVRAM*). The VI53 synthesizer and the full port decode stay; Betadisk is
available.

## Scorpion: what each revision means

| Variant | Frame | Notes |
|---|---|---|
| `ZS-256 Turbo (Yellow)` | 312 lines (69888 T) | even-M1 alignment |
| `ZS-256 Turbo+ (Green)` | 316 lines (70784 T) | no even-M1 |
| `ZS-1024 Turbo+` | as Green | 1 MB RAM (`#1FFD` D7/D6 as the top page bits) |
| `ZS-1024 + ProfROM` | as Green | 1 MB RAM and the Scorpion **PROF-ROM v4.44s** (MOA Shadow Service Monitor) firmware instead of the 2.95 ROM: an `HDD boot` entry, the Shadow service monitor with its own partition manager, four 64 KB ROM planes |
| `ZS-256 Turbo+ & GMX` | as Green | the [GMX](https://speccy.info/GMX) firmware (**ProfROM GMX v5.44**): 2 MB RAM, ProfROM planes, 640×200×16 graphics |

GMX needs a Pico 2 module **with QSPI (butter) PSRAM**. Without it the
`ZS-256 Turbo+ & GMX` entry is not offered at all — neither in the machine pick
nor in the preferred-ROM list; it used to be listed and then retargeted to Yellow
once picked. The "GMX needs QSPI PSRAM" fallback now only catches a setting
carried over from a board that does have the chip. Switching machines from the
menu fills guest RAM with the power-on garbage, as a real power cycle does — the
GMX firmware keeps its settings in RAM and will not start on someone else's.

The Scorpion service monitor is reached from *Reset → Reset to…* or the NMI hot
key.

**The 7 MHz turbo is switched by the guest itself** on every revision but the
Yellow one. It is a port read rather than a write, as on the real board, which is
why `S. Set Up → V. Computer speed` in the Shadow monitor really does change the
clock. On GMX bit 7 of port `#7EFD` does the same: the machine owns its clock, and
**Alt+F2** is a manual override that lasts until the guest writes the register
again. Either way the change is announced in the top border.

**ProfROM** is the firmware a real ZS-1024 Turbo+ shipped with, and it (like GMX)
carries the driver for the **SMUC** controller — hard disk, NVRAM and clock for the
Scorpion. The card is fitted by *Devices → CMOS + NVRAM* and a disk is hung on it
in *Devices → IDE / HDD → SMUC*, a scheme that fits the card by itself (see
[EN-Menu-Devices](EN-Menu-Devices)): the monitor detects the card, partitions the
disk and mounts TR-DOS pseudo-disks on it. The clock and NVRAM alone, with no
disk, are already enough for ProfROM's Setup to keep its settings. The stock 2.95
ROM knows nothing about SMUC.

The ProfROM shipped here is **v4.44s** (a 2022-2025 build for the ZS-1024 `#1FFD`
paging). Its shell has `H. HDD boot`, a third device `sd0` beside master/slave,
FAT32, a Z-Controller row and mounting onto `A:`/`B:`/`C:`/`D:` and onto tape; it
loads `.spg`, `.sna` and Hobeta files. On the first boot the monitor complains
once about the CMOS checksum and rewrites it for itself — that is expected, each
ROM set keeps its own CMOS file.

Every romset keeps **its own CMOS/NVRAM image** (`cmos_<romset>.nvr` and
`nvram_<romset>.bin` in the config directory), so switching between Mr Gluk,
ProfROM and GMX no longer ends in "CMOS checksum error" — the firmwares sign the
same chip differently.

Software for GMX and the rest of this section's material are under [Links](#links)
at the bottom of the page.

## Nemo KAY and ZXM-Phoenix

[KAY](https://github.com/z00m128/kay1024) are the St. Petersburg Nemo boards.
In the emulator they are not an architecture of their own but ROM sets on top
of the Scorpion: the same four ROM roles (BASIC-128, BASIC-48, service, TR-DOS),
the uncontended 48K frame (as on the Yellow Scorpion, 69888 T), and TR-DOS as
the board's own bank. What differs is the `#1FFD` decode, the ROM select and the
page bits. The menu subheader reads `Machine: Kay (1024)`.

| Option | RAM | Paging | ROM |
|---|---|---|---|
| `KAY256 Turbo` | 256 KB | `#1FFD` D4 | the 1994 Nemo KAY-256 ROM, no service ROM |
| `KAY1024` | 1 MB | `#1FFD` D4/D7 and `#7FFD` D7 | JV Kramis V0.3 2000 |
| `KAY1024 v2010/v2018` | 1 MB | as KAY1024 | Reset Service V0.2d with the 2002 BASIC/TR-DOS |
| `ZXM-Phoenix 2MB` (*Machine → ZXM-Phoenix*) | 2 MB | `#1FFD` D4/D6/D7 and `#7FFD` D7 | ZXM BIOS 5.04T, no service ROM |

Common to all of them:

* **`#1FFD` D3** switches to the service ROM — reset with **Caps Shift** held,
  or *Reset to… → Service* (**Alt+F11**). On the ZXM-Phoenix D1 does the same.
* **`#1FFD` D0** maps RAM page 0 over the ROM.
* **`#1FFD` D2** turns the 7 MHz turbo off while turbo is enabled.
* On-board TR-DOS, and optionally the Gluk clock (*Devices → CMOS + NVRAM*) and
  the SMUC card (*Devices → IDE / HDD → SMUC*, see [EN-Menu-Devices](EN-Menu-Devices)).

The **ZXM-Phoenix** is not a KAY (there never was a "KAY2048"), but it is the
same paging family grown to 2 MB, so it is emulated here; in the menu it has a
row of its own, *ZXM-Phoenix*, right under *Kay* (before 1.1.2 it was *Other*).

## Profi and Karabas-Pro

[Profi](https://speccy.info/Profi) («Профи») is the "professional" Spectrum clone
of the early 1990s: up to 1024 KB of RAM, a disk drive, parallel and serial ports,
an IBM keyboard and — the point of the machine — **CP/M** (MicroDOS) plus a
**512×240** hi-res mode, i.e. 80 columns and software that simply does not exist
on a 128K. A write-up of the machine: [an article on Habr](https://habr.com/ru/articles/836836/) (Russian).

[Karabas-Pro](https://github.com/andykarpov/karabas-pro) by Andrey Karpov is the
modern FPGA recreation of it, on a board that fits a 3.5" floppy drive: Altera
EP4CE10, a T80 soft CPU, 2 MB SRAM, VGA, PS/2 keyboard and mouse, real FDD and CF
controllers, ESP8266 over UART. Its four switchable ROMSET slots and its **Menu**
key combinations are what this firmware takes from it.

The machine underneath is the same either way, so the **Profi** and **Karabas**
rows are two ROM sets over one piece of hardware (exactly like Byte over 48K/128K).

**Requirements: any PSRAM (QSPI or SPI) and a VGA/HDMI build.** The DS80
framebuffer — 512 pixels per line — does not fit beside the RAM pages without
external memory, and the mode itself exists only in the VGA and HDMI drivers: on
TFT/SOFTTV/TV builds there is no DS80 and therefore neither menu row.

The frame is 69888 T (~50.08 Hz), with no contention. In DS80 mode since 1.1.5 (in
development) the clock is the Karabas-Pro's: the CPU runs at 3.0 MHz, the AY / TurboSound
at 1.5 MHz, and the frame is 312 lines × 192 T = 59904 T — the same 20 ms, so programs
timed for the hardware (prof_v11's IM2 sync) line up. Palette levels follow the board's
linear DAC (n × 255 / 7).

### ROM sets

| Menu entry | What it is |
|---|---|
| **Profi → `Original`** | the stock Profi ROM: service ROM, its own TR-DOS and both 128K halves |
| **Karabas → `Main`** | the board's ROMSET 0 — **ROMain**, with the graphical boot menu (CP/M, boot from SD, TR-DOS, Sinclair, Test&Tools) and the ramdisk TR-DOS |
| **Karabas → `PQDOS`** | ROMSET 1 — the **PQ-DOS** BIOS 0.41h1 |
| **Karabas → `Flash Tool`** | ROMSET 2 — Flash Tool v2.7 by Doctor Max: on the real board it reflashes the FPGA firmware and the ROM banks without a programmer |
| **Karabas → `FDImage`** | ROMSET 3 — FDImage v0.87 by the same author: writes TRD, SCL, PRO, TD0 and FDI images onto real floppies |

The set can also be switched without the menu — **Menu+F1…F4**, as on the board
(see [EN-Hot-keys](EN-Hot-keys)).

**`karabas_boot.$c` is written to the card by the firmware itself.** ROMain's
"Loading boot from SD" runs that file (the FATALL 0.26 file manager) off the
volume root through the Z-Controller, so it has to exist on the card as a real
file; a copy sits in flash next to the ROMs and is dropped there the first time a
Karabas set boots. An existing file is never touched — you may have your own,
newer FATALL.

### DS80 — 512×240

The guest turns the mode on itself (bit 7 of port `#DFFD`); no menu row is
involved. 512 real pixels across, 240 lines and **16 colours out of 512**: the
palette is written by any `OUT` with A0=0 and A7=0 (the `#7E` port family), the
entry index comes from the last border write and the colour is 3:3:3.

It is rendered through the "two pixels in one framebuffer byte" path — the same
one Scorpion [GMX](https://speccy.info/GMX) 640×200 and Timex hi-res use. Three consequences:

* **Gigascreen** is suspended while DS80 owns the screen and resumes on the way
  back, keeping your setting (see [EN-Menu-Video](EN-Menu-Video)).
* **Screenshots** (BMP) are written at full resolution, decoding the packed
  framebuffer correctly.
* **Timex mode is unavailable on Profi/Karabas** — but for a different reason:
  port `#FF` here is already the Beta-128 SYS register, the Karabas clock latch
  and the SAA1099 select. The firmware turns Timex off by itself and the menu says
  so if you try to have both.

The DS80 sync generator runs 192 T-states per line (not 224 as in the normal
mode); cycle-exact border effects depend on that.

**Palette per row** *(from 1.1.4)*. A `#7E` palette write in the middle
of the frame changes the colours from the screen row it lands on — as on the real board,
not for the whole frame at once. Palette raster effects and ROMain's Test&Tools
*Palette Test* rely on it. It works on HDMI and VGA; with the CRT filter, dithering or
the big video modes on VGA and HSTX the palette stays one per frame, as before.

### Options › DS80 edges

*From 1.1.4.* The **Profi** and **Karabas** rows get an *Options*
level with one row — **DS80 edges**: what the 720×576 window shows at its edges in DS80
mode, where a Karabas-Pro blanks the picture.

| Option | What it is |
|---|---|
| `Timed (as output)` | the default: the Profi raster — the whole 288-line × 180 T border as the machine outputs it, paper from line 48 |
| `Black (as Karabas)` | the Karabas-Pro raster: a 152 T × 272-line visible window, paper from line 55, black around it, as a Karabas shows it |

Applies at once.

The `Karabas → Main` set is updated to **ROMain 2.A1**. In 1.1.4 its *Palette Test* was
patched to paint all 288 rows of the window; since 1.1.5 it is stock
again (rows 37…310), as the 59904 T DS80 frame needs.

### CP/M, PQ-DOS and disks

CP/M mode is bit 5 of the same `#DFFD` port. While it is on the machine changes
noticeably:

* **The floppy controller registers move** to `#83`/`#A3`/`#C3`/`#E3` (the plain
  Beta-128 ports stay where they are for TR-DOS);
* **a COM mouse appears** — a KR580VV51 (i8251) on ports `#F3`/`#D3` speaking the
  Microsoft protocol, exactly as on the board. It has no setting of its own: it
  follows the ordinary USB mouse. PQ-DOS hangs its own serial keyboard on the same
  two ports, and the firmware tells them apart by the selected ROM set;
* **the hard disk works** — the `PROFI` scheme in *Devices → IDE / HDD* (see
  [EN-Menu-Devices](EN-Menu-Devices)).

The PQ-DOS extended ports `#008B`/`#018B`/`#028B` are there too. The one that
matters in practice is `#028B`: bits 5-6 are the **CPU clock multiplier**
(3.5 / 7 / 14 MHz), and ROMain sets 7 MHz itself around heavy operations, just
like the latch on the real board. So the clock can change without your
involvement — that is not a fault.

*Reset → Reset to…* (**Alt+F11**) offers `Service ROM`, `TR-DOS`, `128K` and `48K`
on this machine.

### What else is emulated

| | |
|---|---|
| **Sound** | TurboSound (2×AY-3-8912), [SAA1099](https://speccy.info/SAA1099), Covox and [SounDrive](https://speccy.info/SounDrive) — in *Audio → SounDrive* the `Auto` setting enables it on Profi precisely because CP/M games really do stream PCM there |
| **Mouse** | Kempston (`#FADF`/`#FBDF`/`#FFDF`) with the wheel and middle button, plus the COM mouse in CP/M |
| **Keyboard** | the ordinary matrix and the **XT mode**, toggled with **PrtScr** (it has no menu row), which is why the screenshot key moved to **Alt+PrtScr** here; the same toggle is also **Alt+~** |
| **Clock** | both paths at once — the Mr Gluk-style `#DFF7`/`#BFF7` and Karabas's own `#FF`/`#BF` (address) and `#DF`/`#9F` (data). Enabled by *Devices → CMOS + NVRAM*; switched off they still answer statically, or ROMain's boot hangs waiting for the UIP bit |
| **SD card** | Z-Controller; from 1.1.2 esxDOS is forced off on the Profi — its automap and `#EB` decoding broke the machine |
| **Networking** | the ZX UNO UART for an ESP8266 and the ZiFi API — see [EN-Network](EN-Network) |

The **Menu** (Win) key carries the rest of the board's combinations: Turbo FDC, AY
stereo mode, swapping drives A/B, NMI. The full list is in [EN-Hot-keys](EN-Hot-keys).

## ATM-Turbo

The ATM-Turbo family: its own memory manager, a 16-entry palette with a 4-bit
border, the **EGA 320×200×16**, **hires 640×200** and **80×25 text** video modes
(on the 2+ and 3) beside the plain ZX screen, a 7 MHz turbo and CP/M.

**Requirements: a module with QSPI (butter) PSRAM of 1 MB or more, and a VGA/HDMI
build.** On the ATM any ROM page may be paged into any CPU window, so the ROM
pages live in PSRAM; without it the row is not in the menu.

| Option | RAM | Notes |
|---|---|---|
| `ATM-Turbo 1 (BIOS 1.04rs)` | 1 MB | paging through the `#FE` address latch, the top bit in `#FDFD` D2 (passes the UMT ATM4.5 1024 test); no IDE |
| `ATM-Turbo 2 (BIOS 1.06.02)` | 1 MB | the 2+'s memory manager (`#77` / `#F7`), without the IDE |
| `ATM-Turbo 2+ (BIOS 1.07.13)` / `(xBIOS 1.37)` | 1 MB | the `#77` / `#F7` memory manager, on-board IDE (*IDE / HDD → ATM*) |
| `ATM-Turbo 3 (BIOS 1.07.13EC)` / `(xBIOS 1.37)` | 4 MB | modelled on the NedoPC ATM-Turbo 3 v8.0 board: the `#BF`, `#x7F7` and `#xxE7` ports, the extended palette (4 bits per channel); IDE is `ATM` or `NEMO` |

The ATM3 xBIOS option also carries MSD888's "Test v1.4 for ATM-Turbo 3.0" ROM —
start it with *Reset to… → ATM3 test*; the next reset returns to xBIOS.

**Reset to… (Alt+F11)**: `BIOS`, `CP/M`, `TR-DOS`, `128K`, `48K` (plus `ATM3 test`
on the ATM3). `BIOS` is a plain reset; `CP/M` goes through the BIOS with its boot
menu answered; the rest start that ROM directly, skipping the BIOS menu. TR-DOS
types `RUN` at its prompt by itself, so an inserted disk starts.

**CP/M.** In the default BIOS configuration CP/M starts on RAM disk **A:**, and the
image in physical floppy drive **A** is CP/M drive **B:** — enter `B:`, then `DIR`.
For the CP/M Prince of Persia image (`PRINCE.TRD`) run `PR2` on the ATM2/2+ (`PR`
on the ATM1, as the archive says). The `.trd` extension only describes the image
layout; the files inside are CP/M, not TR-DOS. Opening such a disk from the file
browser boots the machine into CP/M rather than TR-DOS.

Also: the **Z-Controller** (SD) and **General Sound** work alongside the ATM ports.
Betadisk is always on — it is part of the machine; **Timex**, **MB-02+**,
**esxDOS**, **16col** and Murmuzavr are switched off. *Video → Render border* has
no effect on the ATM video modes.

**NedoOS** runs on the ATM-Turbo 2+ and ATM-Turbo 3 from the SD card through the
Z-Controller; the boot disks, the card layout and the boot steps are on
[EN-NedoOS](EN-NedoOS).

> The ATM-Turbo has not been tested on real hardware — neither the ATM3 test ROM,
> xBIOS nor IDE on the ATM3.

## ZX Evolution

[ZX Evolution](http://nedopc.com/zxevo/zxevo_eng.php) (NedoPC) is an FPGA board
that loads one of several **configurations** at power-on and becomes a different
computer. The firmware's *Machine → ZX Evolution* row (*TS-Conf* before 1.0.9)
holds three of them:

| Option | Configuration | What it is |
|---|---|---|
| `BaseConf` | NedoPC's base configuration | an ATM-compatible machine with the **EVO Reset Service** firmware, see [below](#baseconf) |
| `TSConf: TS-BIOS` | TS-Labs' TS-Conf | TS-BIOS with the Pentagon 128 service ROM, see [below](#ts-conf) |
| `TSConf: TS-BIOS + Mr Gluk` | TS-Labs' TS-Conf | the same with Mr Gluk Reset Service |
| `ScorpEvo` | the Scorpion for ZX-Evo | Scorpion ZS-1024 Turbo+ with ProfROM, see [below](#scorpevo) |

**Requirements.** The row is offered only on a module with **at least 1 MB of QSPI
(butter) PSRAM** and only in VGA/HDMI builds: the renderers and the DMA read every
RAM page through a pointer, and PIO-SPI PSRAM (Murmulator 1) hands out none. If
the ROMs in flash have been given away to an oversized GM.DLS bank (see
[EN-MIDI](EN-MIDI)), the row disappears and ScorpEvo falls back to
`ZS-1024 + ProfROM`.

All three share: the Gluk clock (`#DFF7`/`#BFF7`) with no add-on card, the
Z-Controller (the board's SD card) switched on by itself, and the Pentagon raster
(71680 T-states). The AVR keyboard controller with its PS/2 scancode log works on
BaseConf and TS-Conf.

### BaseConf

The ZX-Evo base configuration is the **ATM-Turbo 2+** memory manager (ports
`#xxF7` / `#x7F7`, `#77`) plus the board's own ports: the shadow port `#BF` (font
RAM, the 4096-colour palette, NMI), `#BE` / `#BD`, `#EFF7` (128K or Pentagon 1024
mode), a strict `#7FFD`. The video modes are ATM-Turbo's: ZX, EGA 320×200×16,
hires 640×200 and 80×25 text (including the one-page text mode the ERS menu draws
in). The clock is 3.5 / 7 / 14 MHz through `#77` (7 MHz after a reset). There is a
Z-Controller, IDE in the `NEMO` scheme and the Gluk clock.

The ROM is the `zxevo_fe.rom` build: [EVO Reset Service](http://svn.zxevo.ru/filedetails.php?repname=pentevo&path=%2Fdocs%2F%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5%20%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81-%D0%BF%D1%80%D0%BE%D1%88%D0%B8%D0%B2%D0%BA%D0%B8%20%27%27EVO%20Reset%20Service%27%27.pdf)
(ERS — a boot menu with an SD-card file browser, a floppy emulator and an NMI
menu; the manual is in Russian), ATM CP/M, 48/128 BASIC, Pentagon with Mr Gluk and
ProfROM for the Evo. ERS can serve `.trd` / `.scl` / `.fdi` images from the card in
place of a floppy drive (the FDD emulator) and loads `.spg`, `.$C`, tapes and
snapshots from the card.

**Reset to… (Alt+F11)**: `EVO Reset Service`, `TR-DOS`, `128K`, `48K`.

**BaseConf options → Raster**: `Pentagon`, `60 Hz`, `48K`, `128K` — the real
board's raster (an AVR controller setting). It sets the frame length, the
interrupt position and, in `48K` / `128K`, memory contention as on the Sinclair
machines. On the real board **Scroll Lock** switches the raster, and so it does
here: each press picks the next raster, saves it and restarts the machine
(instead of the usual "cursor as joystick").

BaseConf powers on with zeroed RAM, as the board does: on power-on garbage a bug in
ProfROM itself sent TR-DOS from the 128 menu into the service monitor.

What runs on it: [Dune II for ZX-Evo](https://github.com/lordamot/retro-game-zxevo-dune)
(a BaseConf program: its SD loader does not work on TS-Conf), GOB2, CP/M,
[NedoOS](EN-NedoOS#zx-evolution-baseconf) — the Evo kernel takes the keyboard from
the AVR scancode log.

### ScorpEvo

The **Scorpion** configuration for ZX-Evo built by Ewgeny7: a Scorpion ZS-1024
Turbo+ running **ProfROM 4.44s** in its Evo build (with the SMUC driver). The model
is that of `ZS-1024 + ProfROM` (see [Scorpion](#scorpion-what-each-revision-means)):
1 MB through `#1FFD` D6/D7, the ProfROM planes, the Turbo+ speed toggle. The
differences come from the Evo board: the Pentagon raster (71680 T-states, Pentagon
interrupt and sound), unattached ports read `#FF` (the Evo has no ULA floating
bus), the Gluk clock is built in, and the Z-Controller turns on by itself.
*Reset to…* is the Scorpion's.

### TS-Conf

[TS-Conf](https://speccy.info/ZX_Evolution) is TS-Labs' configuration of the
**ZX Evolution** board: 4 MB of RAM in 16 KB pages, its own video modes, the TSU
tile/sprite unit, a DMA controller and the `.spg` program format.

The machine's RAM is a fixed **4 MB**, so the free butter PSRAM arena has to hold
4 MB of pages. When it cannot, the machine starts with an incomplete strip: the
menu warns `TS-Conf: PSRAM short - RAM will be incomplete` as you switch to it, and
the boot says `TS-Conf: not enough PSRAM for 4 MB - RAM incomplete`. The usual
claimant on that memory is NeoGS, which is why the card is capped at 2 MB on
TS-Conf (see [EN-Menu-Audio](EN-Menu-Audio)).

#### Recommended overclock settings

TS-Conf is the heaviest machine in the firmware: the whole-line renderer, the TSU,
the DMA and the DRAM model all run every frame, and the guest may ask for 14 MHz.
So it is worth raising *Options → Overclock* (see [EN-Menu-Options](EN-Menu-Options)):

| Row | Recommended |
|---|---|
| **CPU frequency** | `504 MHz` |
| **Core voltage** | `1.60 V` or higher — **per chip**: silicon varies, and on some units 504 MHz only holds at a higher voltage |
| **Flash frequency** | `166 MHz` |

> ⚠ Overclocking can stop the board from booting. Raise the voltage one step at a
> time and check that it still comes up; the way back is *Reset → Reset to
> defaults*, or a factory reset by holding **R** at power-on.

Note that at 504 MHz the **90/75 Hz video modes are unavailable** — they exist only
at 378 MHz (see [EN-Menu-Video](EN-Menu-Video)). If the board cannot hold 504 MHz,
TS-Conf still runs at a lower clock, but heavy demos and games will drop frames;
the *Machine → Options → CPU cap* row below takes some of that back.

#### ROM options

The two sets differ in **one ROM page** — the 128 service ROM; the TS-BIOS itself
and its TR-DOS 5.04T are byte-identical in both.

| Option | Page 2 | Page 3 |
|---|---|---|
| `TSConf: TS-BIOS` | the Pentagon 128 ROM | 128K second half |
| `TSConf: TS-BIOS + Mr Gluk` | [Mr Gluk Reset Service](https://speccy.info/Mr_Gluk_Reset_Service) | 48 BASIC |

Both sets **share one CMOS file**: its owner is page 0, which is identical in
both, so switching sets does not throw away what you configured in Setup.

#### Options

| Row | Values | What it is |
|---|---|---|
| **CPU cap** | `3.5 MHz`, `7 MHz`, `14 MHz` | a ceiling for the ZCLK the guest sets itself |
| **VDAC2 (FT812)** | `Yes` / `No` | the VDAC2 video board, **beta**, see below; switching it reboots the board |
| **VDAC2 smooth** | `Yes` / `No` | smoothing of VDAC2's scaled-down pictures (slower) |
| **VDAC2 adaptive palette** | `Yes` / `No` | a VDAC2 palette fitted to each frame instead of the fixed one |

There is no RAM size to pick here: it is always 4 MB, what every real ZX-Evo has
(the 1 and 2 MB options were dropped in September 2026).

**CPU cap** is a ceiling, not a turbo switch. On TS-Conf the clock is chosen by the
guest (the SysConfig register): TS-BIOS Setup writes it, so does an `.spg` header,
so do programs. A 14 MHz frame costs roughly four times the core time of a
3.5 MHz one, so on a board that cannot keep up the cap can be dropped to 7 MHz —
the guest keeps its own timing, it just gets fewer T-states per frame.

#### VDAC2 (FT812) — beta

**VDAC2** is a ZX-Evo video board with the **FT812** (Bridgetek EVE) graphics chip:
a megabyte of its own video memory, display lists, bitmaps with scaling and
rotation, a coprocessor with zlib inflate and a hardware MJPEG player. A TS-Conf
program talks to it over the Z-Controller SPI and hands the video output to it;
meanwhile the LINE interrupt comes from the chip.

In the firmware this is a **beta**: programs run, but slowly — the slowdown shows
even at 504 MHz. Good for a look, not yet for comfortable play.

* **Memory.** On top of TS-Conf's 4 MB of RAM the chip needs about 1.2 MB more of
  butter PSRAM (1 MB of video memory, fonts, state). When it is not there the boot
  says `VDAC2 (FT812) off: no PSRAM for its 1 MB RAM_G` and the machine starts
  without the board. Turning off NeoGS and other large PSRAM users frees memory.
* **Screen.** The FT812 frame is 1024×768; it is scaled into the emulator's frame
  (about 5/16) and mapped onto a palette. `VDAC2 smooth` averages four points per
  pixel of a scaled-down picture — cleaner, but about four times the cost.
  `VDAC2 adaptive palette` fits the palette to each frame's colours instead of the
  fixed 6×6×5 cube, which dithers gradients into a checkerboard.
* **Video.** The chip's MJPEG player works: Wild Commander's video player plugin
  (`FTVIEW.WMF`) plays `.avi` files (MJPEG with 8-bit PCM sound). A frame that
  cannot be decoded in time is skipped whole.
* **Not supported:** stencil, tag (touch input) and the coprocessor widgets. The
  FT812 state is not stored in [PSS](EN-PSS) snapshots.
* The board's state is shown in *Help → Hardware info* (the `VDAC2 (FT812)` row).

Software for VDAC2:
[Zuma Deluxe VDAC2](https://github.com/andrewinsidelazarev/Zuna-Deluxe-VDAC2-FT812),
[R-Type Arcade VDAC2](https://github.com/andrewinsidelazarev/R-Type-Arcade-VDAC2-FT812).

#### Reset to… (Alt+F11)

TS-Conf has its own list, and it depends on the ROM set:

| | `TSConf: TS-BIOS` | `TSConf: TS-BIOS + Mr Gluk` |
|---|---|---|
| 1 | TS-BIOS Setup | TS-BIOS Setup |
| 2 | Boot from SD (boot.$c) | Boot from SD (boot.$c) |
| 3 | TR-DOS | Mr Gluk Reset Srvs |
| 4 | 128K | TR-DOS |
| 5 | 48K | 48K |

* **TS-BIOS Setup** is the one entry that still goes through the BIOS (it samples
  Symbol Shift at start). The rest are direct cold boots of a ROM page, like the
  Pentagon and Scorpion entries.
* **Boot from SD (boot.$c)** is the BIOS's own alternate boot target (the Caps
  Shift key). By default that is `boot.$C` on the card; a Setup that points it
  elsewhere goes there instead. The booter needs a card with an **MBR and a FAT32
  partition**.
* A direct page boot applies the same NVRAM cells the BIOS's own reset does,
  including the ZX palette picked in Setup — otherwise the 128 menu would inherit
  Setup's palette and come up dim.

#### What is emulated

* **Video modes**: ZX, `16c`, `256c`, `TEXT` (80×30) and `NOGFX`, the RRES
  resolutions, and the 256-colour CRAM palette.
* **TSU** — tiles (layers T0/T1) and sprites (S0/S1/S2), with flips and the
  layering order of the RTL.
* **DMA**: RAM→RAM, BLT1 (transparent), BLT2 (additive, saturating), FILL,
  RAM→CRAM, RAM→SFILE, and SD transfers through the Z-Controller.
* **FRAME / LINE / DMA interrupts** with their own vectors and priority.
* **A DRAM model** — CPU/video/DMA contention plus the 14 MHz wait states; without
  it some demos and games drift off their timing.
* **`.spg`**, the TS-Conf program format: it opens from the file browser and from
  Web Archives, with MegaLZ and Hrust1 depacking built in. Loading one switches the
  machine to TS-Conf.
* **The ZX-Evo AVR keyboard controller** behind the Gluk ports: the PS/2 scancode
  log, the version and configuration registers — what `avrconf.spg` asks for. A
  program that reads that log thereby takes F1-F10 and the keys beside them from
  the menu — see [EN-Hot-keys](EN-Hot-keys).
* **Virtual floppies (VDOS)** — the `FDDVirt` register marks drives virtual and
  opens the controller ports outside TR-DOS; an access to them puts RAM page
  `#FF` in the window in place of the TR-DOS ROM, and the guest's own handler
  serves the images from there. The TRD/SCL mounters run on this.
* **The SMUC card** — *Devices → IDE / HDD → SMUC* works here too, with its ports
  open (see [EN-Menu-Devices](EN-Menu-Devices)); the ZX-Evo's own on-board IDE
  controller is the `NEMO` scheme.

Notes:

* **Gigascreen is suspended on TS-Conf** in the wide video modes — they go through
  the whole-line renderer, where it does not fit; in the ordinary ZX mode it works.
* The CRAM palette is **dithered on VGA** (2197 colours); that is
  *Video → VGA → Colour depth*, see [EN-Menu-Video](EN-Menu-Video). The standard 16
  ZX colours always stay solid.
* **esxDOS is switched off on TS-Conf** — it collides on port `#AF`.

## Spectrum Next

*New in 1.1.0.* The **Spectrum Next** → `NextZXOS` row emulates
the ZX Spectrum Next. It needs a QSPI (butter) PSRAM module of 2 MB or more (the
row is hidden otherwise), and switching to the Next and back reboots the board.
The Next ROMs and system come from the SD card — **what to put on it and where to
get it**, the keys, running `.nex` files and the limitations are on a page of
their own: [EN-Spectrum-Next](EN-Spectrum-Next).

*Since 1.1.4* an **Options → Board** submenu sits under the row
(`KS1 (Issue 2)` / `KS2 (Issue 4)` / `KS3 (Issue 5)`) — the Next board revision, see
[EN-Spectrum-Next](EN-Spectrum-Next#board-ks1--ks2--ks3).

## SAM Coupé

*New in 1.1.1.* The **SAM Coupé** row emulates the MGT SAM Coupé;
the option sets the memory: `256K`, `512K`, or `512K` plus 1, 2 or 4 MB external.
ROM 3.0 is built into the firmware; it needs a QSPI (butter) PSRAM module of 1 MB
or more and a VGA/HDMI build. Disks (`.mgt`, `.sad`, `.dsk`) go in *Devices → SAM
drives*, and Enter on an image in the F5 browser switches the machine and types
`BOOT` by itself. Disks, tape, keys and peripherals are covered on a page of their
own: [EN-SAM-Coupe](EN-SAM-Coupe).

## Leningrad

*New in 1.1.2.* The **Leningrad** row holds two Leningrad 48K clones:
`Leningrad-1 (48K)` and `Leningrad-2 (48K)`. Both run the stock Sinclair 48K ROM, and
everything that sets them apart from the original machine is taken from their
schematics: a 224 T × 312-line frame like the 48K, but **no contention** (the clones
have no ULA to hold the CPU up) and **no floating bus**, each board's own interrupt
position (on the Leningrad-1 — at the start of the bottom border), /WAIT alignment and
port decoding. The Leningrad-1 reproduces its well-known shift-register glitch — some
characters and lines drawn distorted, as on the real board. Neither has snow.

Programs with T-state-exact border effects written for the original 48K look different
on a Leningrad — just as they do on a real clone.

## Quorum

*New in 1.1.2.* The **Quorum** row is the [Quorum](https://speccy.info/Quorum) family:

| Option | What it is |
|---|---|
| `Quorum 64 (CP/M)` | the Quorum 64 with its original ROM (CP/M); **Alt+F10** (NMI) runs the ROM's disk loader |
| `Quorum 64 (TR-DOS)` | the Quorum 64 with the TR-DOS ROM |
| `Quorum 128` | the Quorum 128: CP/M from floppies (`.cpm`, `.fdi`), TR-DOS, 128K |
| `Quorum 128+ (AY)` | the same with an AY |
| `Quorum 256 (AY)` | the V4.2 ROM; needs PSRAM or an SD card |
| `Navigator 256 (AY)` | the Navigator 256 (NOVA, 1998, SpeccyP's ROM set), from 1.1.3; needs PSRAM or an SD card — see below |
| `Quorum 1024 (AY)` | ROM-MENU V5.0; needs PSRAM or an SD card |

Emulated: port `#00` (shadow RAM over the ROM, the system ROM, write protect, the
TR-DOS ROM), the WD1793 on `#80`-`#83`/`#85`, the extended keyboard on `#7E` (keys the
Spectrum matrix lacks), up to 1 MB via `#7FFD`, and the Gluk clock with CMOS and NVRAM —
turned on by *Devices → CMOS + NVRAM*. The Betadisk is built in on the Quorum.

* **esxDOS is forced off on the Quorum, the Navigator 256 and the Hobbit** *(from 1.1.4)*,
  and there is no *Devices → esxDOS* row there: the Quorum disk board
  owns port `#E3`, the bottom memory window belongs to the shadow ROM and the NMI to the
  machine's own ROM. With esxDOS on, the Quorum booted to a black screen and the
  Navigator never booted esxDOS.
* With the **ZXM-MoonSound** on, `#7E` reads on a Quorum go to the extended keyboard;
  `#7F` reads and all writes stay the card's *(from 1.1.4)*. Before,
  ROM-MENU read the OPL status as pressed keys and F11 → ROM-MENU landed in the BASIC-48
  menu.

* The Quorum 64 and 128 have a raster of their own — 312 lines; on the Quorum 1024
  bit D2 of port `#00` switches it to the Pentagon raster on the fly (ROM-MENU picks it).
* On the Quorum 64 **F11** is a warm reset by the ROM (RAM is kept); hold Caps Shift
  for a cold one.
* The Quorum 128 and up cannot have their timings recovered from the schematic (they
  live inside the ULA-M), so they use the Pentagon timings — as UnrealSpeccy and ZXMAK2 do.

The **Navigator 256** is a Quorum-style machine on a Pentagon 128 base: the
`NAVIGATOR` v5.08 service ROM behind port `#00`, TR-DOS 6.04T on the stock Beta Disk
ports, 256 KB via bit D7 of `#7FFD` and the D5 lock. It has no shadow RAM, no
`#80`-`#85` disk board and no `#7E` keyboard; no *Murmuzavr mode* row either.

## Hobbit

*New in 1.1.3.* The **Hobbit** row is the InterCompex PK Hobbit: a 48K
with a shadow ROM, a service system (SYSTEM PAGE on **Alt+F10**), LOGO or FORTH, WD1793
disks and CP/M on a second screen. `Hobbit (LOGO)` and `Hobbit (FORTH)` are in every
image, `Hobbit (TR-DOS 5.03)` only in the 16 MB ones. The keyboard, CP/M and the files
to download are on a page of their own: [EN-Hobbit](EN-Hobbit).

## Enterprise

*New in 1.1.2.* The **Enterprise** row — `64` (EXOS 2.0) and `128`
(EXOS 2.1). It needs a VGA/HDMI build, no PSRAM, and the ROMs are built into the
firmware. EXDOS disks go in *Devices → Enterprise drives*, and Enter on a `.com` /
`.128` / `.bas` / tape / image in the F5 browser switches the machine and types `LOAD`
by itself. Starting programs, disks, tape and keys are covered on a page of their own:
[EN-Enterprise](EN-Enterprise).

## Camputers Lynx

*New in 1.1.8.* The **Camputers Lynx** row — `48K`, `96K` and `128K`: Lynx BASIC,
`.tap` tapes, and on the 96K / 128K `.ldf` disks with Lynx DOS and CP/M 2.2
(*Devices → Lynx drives*). It is in every image and needs no PSRAM; the ROMs are built
into the firmware. *Options* under the row holds *CAS dashes (48K/96K)* and *CRT aspect*.
Keys, tapes, disks and joysticks are on a page of their own: [EN-Lynx](EN-Lynx).

## Spec256 games

*New in 1.1.8.* Not a row of its own: a Spec256 game (`.256`, `.ezx`, or a `.SNA` with its
`.GFX`) opened from the F5 browser starts on a 48K or 128K in 256 colours. 16 MB images
with butter PSRAM only. See [EN-Spec256](EN-Spec256).

## eLeMeNt ZX

*New in 1.1.4.* The **eLeMeNt ZX** row — the FPGA Spectrum with HGFX
graphics, URAM, FastDMA, SoundDMA and SID; the row's options are the board's eight
personalities. It needs a VGA/HDMI build and at least 4 MB of butter PSRAM. The board's
own settings (**SetUp**) open by **holding F11 for longer than 1.5 seconds** (a short press
is a plain reset) or via **Alt+F11 → SetUp (firmware)**; **Win+F11** is the EXTRA
button. SetUp, esxDOS, the graphics and links to documentation and software are on a page
of their own: [EN-eLeMeNt-ZX](EN-eLeMeNt-ZX).

## Pico-Scwong

A built-in game (squash/pong, a tribute to andykarpov's Skvosh console) that runs
on the RP2350 itself: no ROM, no SD card. Solo squash, pong against the computer
with three difficulty levels, options for field/paddle/ball colours and sizes, and
a CPU-vs-CPU attract mode after ten idle seconds (both paddles there aim with a
skill-dependent error, so a rally eventually ends instead of going on forever).

Second entrance: hold **S** during the boot-time R/M probe window.

---

## Links

- [zxbyte.org](https://zxbyte.org/) — the site about the Byte computer (Russian): [FAQ](https://zxbyte.org/byte_faq.htm), [the board](https://zxbyte.org/byte_mainboard.htm), [ROM and the compat mode](https://zxbyte.org/byte_rom.htm), [the manufacturer](https://zxbyte.org/bpo_svt_manufacturer_of_computer_byte.htm)
- [Byte sound](https://zxbyte.org/byte_sound_output.htm) — the KR580VI53 synthesizer and how the ROM mutes it
- [Byte port map](https://zxbyte.org/ports_map_of_computer_byte.htm) — the synthesizer ports, `#1F`, `#FE`
- [Byte ROM test](https://zxbyte.org/test.htm) — the built-in memory test and how to start it
- [Byte 128K upgrade](https://zxbyte.org/byte_128k.htm) — the modification the Byte 128K romset corresponds to
- [Byte software](https://zxbyte.org/byte_software_download.htm) — programs and games from the Byte tapes
- [Profi](https://speccy.info/Profi) — the machine described: memory, ports, the 512×240 mode, CP/M
- [Profi on Habr](https://habr.com/ru/articles/836836/) — an overview article about the machine (Russian)
- [andykarpov/karabas-pro](https://github.com/andykarpov/karabas-pro) — the FPGA recreation of Profi: schematics, firmware, user manual, ROM sets
- [t.me/Profi1024](https://t.me/Profi1024) — the Profi and Karabas-Pro Telegram chat
- [TheLink](https://www.pouet.net/prod.php?which=53778) — a Pentagon 1024SL + NeoGS + TSFM demo
- [Scorpion GMX software](https://drive.google.com/drive/folders/19-O-MY2XkgRUmUUZ98xZ83juCuaBe32I) — a Google Drive folder of programs and images for GMX
- [ZX Spectrum +3e](https://worldofspectrum.org/zxplus3e/) — Garry Lancaster's +3e ROMs, the IDE interfaces and the IDEDOS specification
- [+3DOS](https://sinclair.wiki.zxnet.co.uk/wiki/%2B3DOS) — the +3 disk operating system: disk format, API
- [IDEDOS](https://sinclair.wiki.zxnet.co.uk/wiki/IDEDOS) — hard-disk partitioning for the +3e
- [spectrum3.es](https://spectrum3.es/) — +3 software: `.dsk` conversions and `.hdf` compilations for the +3e; also a Web Archives source (see [EN-Web-Archives](EN-Web-Archives))
- [octocom.speccy.org](https://octocom.speccy.org/) — the +3e/IDEDOS site: Garry Lancaster's ROMs (the `sm8` and `div` builds), tools, documentation
- [prods.tslabs.info](https://prods.tslabs.info/) — the TS-Conf / ZX Evolution software and demo catalog (`.spg`)
- [ZX Evolution (TS-Conf)](https://speccy.info/ZX_Evolution) — the board and its configurations
- [Timex 2068 Cartridges](https://k1.spdns.de/Vintage/Sinclair/Software/Timex%202068%20Cartridges/) — a `.dck` cartridge archive for the TC2068/TS2068
- [Timex Computer World](https://loadzx.com/tcw-archive/?eeFolder=TIMEX-COMPUTER-WORLD) — the Timex software archive on loadzx.com
- [ZX Spectrum 16K/48K](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_16K/48K) — the original machine in detail (Sinclair Wiki)
- [ZX Spectrum 128](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_128) — the 128K model: paging, AY, the second ROM
- [Memory paging](https://sinclair.wiki.zxnet.co.uk/wiki/Memory_paging) — how `#7FFD` and the other latches page memory, model by model
- [Contended memory](https://sinclair.wiki.zxnet.co.uk/wiki/Contended_memory) — ULA contention, the thing the Pentagon does without
- [ZX Evolution at nedopc.com](http://nedopc.com/zxevo/zxevo_eng.php) — the board's page: description, schematics, firmware
- [The pentevo repository](http://svn.zxevo.ru/listing.php?repname=pentevo) — sources of the ZX-Evo FPGA configurations (BaseConf, ScorpEvo), ROMs and docs
- [EVO Reset Service manual](http://svn.zxevo.ru/filedetails.php?repname=pentevo&path=%2Fdocs%2F%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5%20%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81-%D0%BF%D1%80%D0%BE%D1%88%D0%B8%D0%B2%D0%BA%D0%B8%20%27%27EVO%20Reset%20Service%27%27.pdf) — the BaseConf service firmware (PDF, in Russian)
- [t.me/zxevo](https://t.me/zxevo) — the ZX Evolution Telegram chat
- [Dune II for ZX-Evo](https://github.com/lordamot/retro-game-zxevo-dune) — the game ported to BaseConf
- [Zuma Deluxe VDAC2](https://github.com/andrewinsidelazarev/Zuna-Deluxe-VDAC2-FT812) and [R-Type Arcade VDAC2](https://github.com/andrewinsidelazarev/R-Type-Arcade-VDAC2-FT812) — TS-Conf games for the VDAC2 (FT812) video board
- [atmturbo.nedopc.com](http://atmturbo.nedopc.com/) — the ATM-Turbo site: machines, BIOS, software (also in [EN-Web-Archives](EN-Web-Archives))
- [t.me/Quorum1024](https://t.me/Quorum1024) — the Quorum Telegram chat
- [PK Hobbit](EN-Hobbit) — the machine's page: keyboard, CP/M, files; chat [t.me/pkhobbit](https://t.me/pkhobbit)
- [eLeMeNt ZX](EN-eLeMeNt-ZX) — the machine's page: SetUp (long F11), esxDOS, links to the documentation ([Programmer's Reference](https://element.zxfiles.net/prog/eLeMeNt%20ZX%20-%20Programmer's%20Reference.pdf), [INFO](https://element.zxfiles.net/DOCS/INFO.HTM)), [Download](https://sites.google.com/view/elementzx/download) and software ([zxfiles.net](https://zxfiles.net/zxmb03.php))

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
