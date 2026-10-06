# Change History

← [EN-Menu](EN-Menu)

Release notes for every published version, newest first. Binaries are attached to
each [release](https://github.com/drewpo28/pico-speccy/releases).

| Version | Date | |
|---|---|---|
| [1.0.9](#v109) | in development | ZX Evolution, PSS, RZX, joystick profiles |
| [1.0.8](#v108) | 30 Sep 2026 | ATM-Turbo, KAY, Pico-Zx-Player |
| [1.0.7](#v107) | 24 Sep 2026 | HSTX, VGA PWM, input fixes |
| [1.0.6](#v106) | 21 Sep 2026 | |
| [1.0.5](#v105) | 8 Sep 2026 | |
| [1.0.4](#v104) | 3 Sep 2026 | |
| [1.0.3](#v103) | 31 Aug 2026 | |
| [1.0.2](#v102) | 14 Aug 2026 | |
| [1.0.1](#v101) | 5 Aug 2026 | |
| [1.0.0](#v100) | 30 Jul 2026 | first release |

---

## v1.0.9

**in development** · changes on `main` after the `v1.0.8` release, through commit [`b849279`](https://github.com/drewpo28/pico-speccy/commit/b8492790).
No release carries them yet — the 1.0.8 firmware does not include them.

- ***Machine → TS-Conf* is now *ZX Evolution*** — it holds three of the board's configurations: `BaseConf`, `TSConf: TS-BIOS`, `TSConf: TS-BIOS + Mr Gluk` and `ScorpEvo`. The TS-Conf settings moved to *TS-Conf options*. See [EN-Menu-Machine](EN-Menu-Machine#zx-evolution).
- **Added ZX Evolution BaseConf** — the ATM-compatible configuration with the EVO Reset Service firmware (boot menu, SD-card browser, floppy emulator, NMI menu): ports `#BF`/`#BE`/`#BD`/`#EFF7`, the 4096-colour palette, text modes, 3.5/7/14 MHz, Z-Controller, NEMO IDE, the Gluk clock, the AVR keyboard controller. *BaseConf options → Raster* (`Pentagon`, `60 Hz`, `48K`, `128K`) and Scroll Lock as on the board. *Reset to…*: EVO Reset Service / TR-DOS / 128K / 48K. Dune II for ZX-Evo, GOB2 and [NedoOS](EN-NedoOS#zx-evolution-baseconf) run.
- **Added ScorpEvo** — the Scorpion configuration for ZX-Evo: ZS-1024 Turbo+ with ProfROM 4.44s for the Evo, the Pentagon raster, the built-in Gluk clock, the Z-Controller switched on by itself.
- **Added the VDAC2 (FT812) video board for TS-Conf — beta** — *TS-Conf options → VDAC2 (FT812)*, `VDAC2 smooth`, `VDAC2 adaptive palette`: display lists, bitmaps, the coprocessor, zlib inflate and the MJPEG player (`.avi` video in Wild Commander). Needs ~1.2 MB of PSRAM on top of TS-Conf's 4 MB; slow even at 504 MHz. See [EN-Menu-Machine](EN-Menu-Machine#vdac2-ft812--beta).
- **Added the PSS snapshot format** — quick slots are saved as `.pss`: the whole machine state, settings, mounted media, General Sound / NeoGS, DivMMC, Murmuzavr memory and the joystick profile — on every machine but ALF. A load compares the settings and asks whether to apply them. **F5** in the slot list or the browser exports a `.pss` to `.szx` / `.z80` / `.sna`; **F1** in the browser describes `.pss` and `.szx`. See [EN-PSS](EN-PSS).
- **Added RZX playback** — `.rzx` (zipped too) opens through F2, F5 and Web Archives; embedded `.sna` / `.z80` snapshot, compressed blocks, several snapshots. A time counter in the border, *Snapshots → Stop RZX playback* and *RZX loop*, desync hints. A new **RZX Archive** source in Web Archives. Recording and SZX snapshots inside RZX are not supported yet. See [EN-RZX](EN-RZX).
- **Added joystick profiles** — *Joystick → Profile*: up to 16 named "type + map" sets in `joystick.cfg`; the *Joystick type* and *Keyboard mapping* rows are replaced by the mapping page inside a profile. The profile is stored in a `.pss` snapshot and offered for saving on load. See [EN-Menu-Joystick](EN-Menu-Joystick#profile).
- **Added the Fast menu (Alt+F7)** — a popup picked by digit: Machines, Config profiles, Joystick profiles, Devices, Video, Audio and CPU speed. **Alt+F6** (insert disk) and **Alt+Ctrl+Home/End** (video mode) are gone. See [EN-Hot-keys](EN-Hot-keys#fast-menu-altf7).
- **Quick slot names** — an empty slot suggests the name of the last file started (snapshot, tape, disk, cartridge, HDD image).
- **F1 in the browser opens text files** — `.txt`, `.nfo`, `.diz`, `.ini`, `.md`, `.asm` and anything that looks like text; the UTF-8 / CP866 / CP1251 encoding is detected automatically.
- **Added *Interface → LED indicators → Solid background*** — the indicators on their own panel, readable in modes without a border (DS80, GMX, TS-Conf). See [EN-Menu-Interface](EN-Menu-Interface#led-indicators).
- **TR-DOS 5.04T** — a new option in *Devices → Betadisk → TR-DOS ROM* and the default: it sits in flash with no overlay and takes no PSRAM.
- **ScrollLock** ("cursor as joystick") now announces the toggle in the border.
- **Faster DivMMC SD reads** — multi-block reads with read-ahead; fixed a hang during multi-block reads.
- **Fixed General Sound / NeoGS** — replies to get-and-set commands are no longer lost (Dune II, ZP4).
- **Fixed ZiFi's ZX UNO UART status bits.**

---

## v1.0.8

**30 September 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.8)

- **Added Pico-Zx-Player** — a built-in music player (*Menu → Pico-Zx-Player*, or F2 on a music file in the browser) for boards with QSPI PSRAM, playing MP3, VGM/VGZ, MIDI, PT3/PT2/STC/STP/SQT, PSC/PT1/ASC/FTC/FLS/GTR/FXM/PSM/VTX, `.ay`, TFC/TFD/TFE/TFM, E-Tracker/SAM and MOD/S3M/XM/IT, with playlists, shuffle, repeat, seeking, folder navigation, volume/mute and track lengths for AY formats. See [EN-Pico-Zx-Player](EN-Pico-Zx-Player).
- **Added Remote playback in Pico-Zx-Player** — music files picked from the Web catalog or an FTP server play straight away as a remote playlist, and large local folders are scanned incrementally.
- **Added ATM-Turbo machines** — ATM-Turbo 1 (1 MB), ATM-Turbo 2 (BIOS 1.06.02), ATM-Turbo 2+ (BIOS 1.07.13 and xBIOS 1.37) and ATM-Turbo 3 v8.0 (4 MB, BIOS 1.07.13EC and xBIOS 1.37 with the MSD888 test ROM), with EGA/hires/text video modes, the 16-colour palette, 7 MHz turbo, ATM IDE, Z-Controller SD, General Sound and CP/M. See [EN-Menu-Machine](EN-Menu-Machine#atm-turbo).
- **Added ATM "Reset to" options** — Alt+F11 on ATM boots straight into the BIOS, CP/M, TR-DOS (with auto-run of the disk's boot file), 128K or 48K BASIC, and on ATM-Turbo 3 into its hardware test ROM.
- **Added Nemo KAY and ZXM-Phoenix machines** — KAY-256 Turbo, KAY-1024 and KAY-1024 v2010-v2018 under *Machine → Kay*, and the 2 MB ZXM-Phoenix under *Machine → Other*, with their own ROM sets, memory paging and turbo line. See [EN-Menu-Machine](EN-Menu-Machine#nemo-kay-and-zxm-phoenix).
- **Added Hide border video mode** — *Video → Render border* = `No` scales the Spectrum paper area to fill the screen, with evenly sized pixels on HDMI and VGA and all overlays still readable. See [EN-Menu-Video](EN-Menu-Video#render-border).
- **Added VGA PWM phase setting** — *Video → VGA → PWM phase* lets a monitor that samples one point per pixel show the correct normal/bright colours in PWM colour mode. See [EN-Menu-Video](EN-Menu-Video#vga).
- **Fixed TFM Music Maker files** — tracks exported from TFM Music Maker with its player attached now load and play.
- **Fixed NES pad and WiFi on Murmulator 2 with RP2350B-Plus-W** — the NES gamepad works again and WiFi networks are found when an I2S DAC is detected.
- **Fixed Remembered tape with the real tape input** — a previously mounted tape image is no longer reloaded at boot while the real cassette player input is enabled.

---

## v1.0.7

**24 September 2026** · [source and tag](https://github.com/drewpo28/pico-speccy/tree/v1.0.7)

- **Added HSTX firmware images** for Olimex PICO-PC, Murmulator 2.0 and Murmulator 2.0 with Waveshare RP2350B-Plus-W (`PICO_PC`, `MURM2`, `MURM2_W`). The `…-VGA-HDMI-HSTX-….uf2` images use the RP2350 serializer and hardware TMDS encoder for HDMI; plain images retain PIO. HDMI video DMA traffic is reduced to one third, with 240 palette slots for TS-Conf 256c.
- **Added per-pixel PWM colour on VGA** — *Video → VGA → Colour*: `PWM (per pixel)` or `Dither (2x2 block)`, applied after reboot. PWM defaults to on and removes the spatial dither pattern; run Auto Adjust on the monitor after switching. See [EN-Menu-Video](EN-Menu-Video) for details and memory costs.
- **Updated video-mode selection** — HSTX labels show its own divider or cycles per pixel. The 90/75 Hz modes require 378 MHz; on HSTX builds they are HDMI-only. Hardware TMDS hides *Capture card compatibility*; VGA PWM hides *Colour depth* and *Interface → VGA colors*.
- **Added Video diagnostics** — *Help → Speed test → Video*: DMA traffic, SRAM copy throughput with the display running, HDMI interrupt timing and HDMI audio statistics. See [EN-Menu-Help](EN-Menu-Help).
- **Fixed USB keyboard auto-repeat** — composite HID devices and wireless receivers no longer allow stale replies to release held keys; fixed the timer failure after about 72 minutes of uptime. Unplugging a keyboard releases its keys, and reconnecting resets device verification.
- **Fixed hangs during reboot and machine changes** on boards with QSPI PSRAM and NeoGS by parking the second core before releasing PSRAM.
- **Fixed the UART console** — output from the two cores no longer interleaves or repeats; moving the PS/2 keyboard to alternate pins no longer disconnects UART TX at cold boot.

---

## v1.0.6

**21 Sep 2026** · pre-release · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.6)

This section includes work from the 1.0.6 cycle previously documented here after
the first build was published; it is also included in 1.0.7.

- **Added the TS-Conf (ZX Evolution) machine** — the TS-Labs configuration with 4 MB of RAM: the `16c`, `256c`, `TEXT` 80×30 and `NOGFX` video modes, the CRAM palette, the TSU tile/sprite unit, the DMA controller (BLT with transparency and saturating addition included), FRAME/LINE/DMA interrupts, a DRAM model with memory contention and 14 MHz wait states, `.spg` program loading with MegaLZ and Hrust1 depacking, and the ZX-Evo AVR keyboard controller behind the Gluk ports. Two ROM sets — with the 128 service ROM and with Mr Gluk — and its own *Reset to…* list with TS-BIOS Setup and SD boot (`boot.$c`). Needs a module with at least 1 MB of QSPI PSRAM.
- **Added the Timex TC2048 and TC2068 machines** — a new `Timex` family in the Machine menu: the SCLD in place of Sinclair's ULA, and on the TC2068 its own HOME ROM, an EX-ROM, the eight-slot `#F4` memory map, an AY and a cartridge port. **`.dck`** cartridges are inserted from *Machine → Cartridge (DOCK)*, open from the file browser and from Web Archives, survive a reboot and are not ejected by a machine reset. `.z80` snapshots with hardware modes 14, 15 and 128 load onto the right machine.
- **Added the `+3 DivIDE` romset** — the same +3e ROM built for a divIDE card (ports `#A3`…`#BF`, a 16-bit bus): it reads the **full-sector** IDEDOS images that Workbench and the other 16-bit disk editions ship. *Devices → IDE / HDD* gained a `DivIDE` scheme.
- **Added named config profiles** — *Options → Config profiles*: 40 slots, each a full copy of the configuration including the mounted tape, disks and IDE images. Enter/F3 loads, F4 saves, F6 renames, F8 removes. They replace the old *Reset → Save my settings / Load my settings*, the `default.nvs` file and the **Hold M** boot key.
- **Added a Snapshots section** — one item instead of the `Save snapshot` / `Load snapshot` pair, holding the file loader (`Load from file`, the same path F2 takes) and a list of 40 quick slots. What Enter does depends on which key opened the list, and the footer always says so.
- **Added the 90 and 75 Hz video modes** — `640x480 @90`, `640x480 @75`, `720x480 @90`, `720x576 @75`: the same geometries at a 37.8 MHz pixel clock. They exist only at a CPU clock of 378 MHz (elsewhere they are not listed) and force V-Sync off. Every mode in the list now also shows the PIO divider it would run at.
- **Added the Video → VGA submenu** — its `Colour depth` row chooses how arbitrary guest palettes (above all the TS-Conf CRAM) are rendered: a 2197-colour dither, or the solid 64 colours of the DAC grid. The standard 16 ZX colours always stay solid.
- **Added Video → HDMI → Capture card compatibility** — snaps every colour channel to the nearest TMDS level that encodes as a single symbol, so USB grabbers stop splitting solid fills into alternating stripes.
- **Added Devices → Mouse sensitivity** — an `x1/8` … `x4` multiplier on the Kempston mouse counts. The fractional part is no longer lost either: slow movement used to be dropped asymmetrically, which made the pointer creep left and up.
- **Added the Kempston mouse wheel on every machine** — the standard `#FADF` layout (right/left/middle button plus a 4-bit wheel counter), while an untouched mouse still answers exactly `0xFF` like a two-button one. The wheel only arrives from mice whose HID descriptor could be parsed; what happened is on the *Help → HID devices* page.
- **Added the Interface → Menu sound row** — the menu click volume: `Off`, `Low`, `Normal` (the default), `Loud`.
- **Added the Network → Sync at boot row** — whether to sync the clock over SNTP at boot. With it off a boot costs two AT commands, which matters when what sits on that UART is not an ESP.
- **Added the Debug → Config folders row** — the card's two firmware folders (`/.config/pico-speccy` and `/pico-speccy`) open in the ordinary browser for renaming, deleting and creating folders; `/.config` is otherwise invisible there, because the browser skips dot-names. Text files (settings, `.tsv`, logs, certificates) open in a built-in viewer.
- **Added first-letter jump inside the menu** — a letter or digit moves the cursor to the next row starting with it, cycling on repeat. Only the file browser had this before.
- **Added tape eject** — **F8** in the tape browser (F7) takes the tape out, so it does not come back at the next boot.
- **Added storage hotplug** — an SD card or USB drive inserted, pulled or swapped while running is noticed by itself, with a toast that says which of those happened; after a card swap nothing mounted from the old card is reopened. A card inserted into a session that booted without one offers a reboot so its settings can be applied.
- **Added the Didaktik Gama 89 machine** — *Machine → Didaktik*, ROM set `48K (Gama 89)`. The Czechoslovak clone: an ordinary 48K with the same frame, the same ULA and the same ports, but its own ROM — the Czech character set plus a Centronics printer driver the factory wrote into the ROM's unused tail (data on `#1F`, busy on `#5F`). The printer is not emulated, so `LPRINT` and `LLIST` simply print nothing — and do not hang the machine; fast tape load and the automatic `LOAD ""` work as on any 48K.
- **Added tape wear** — *Devices → Tape → Tape wear (for fun)*: `Off` (the default), `Light`, `Medium`, `Heavy`. The firmware plays a stretched, creased, oxide-shedding cassette: speed wander you can hear on the speaker, lurches where a pulse stretches one and a half to three times and a 0 bit reads as a 1, and dropouts where the tape lifts off the head and there is no edge at all. The outcome is the familiar `R Tape loading error`. Rewinding re-rolls the damage, so "try once more" really does help sometimes. See [EN-Menu-Devices](EN-Menu-Devices).
- **Added TR-DOS 6.11e** — *Devices → Betadisk → TR-DOS ROM*: BetaDisk 128 v6.11e beside 5.03, 5.04TM, 5.05D and `Custom`. It is a different generation of TR-DOS, not a patch release.
- **Added TS-Conf virtual floppies (VDOS)** — the `FDDVirt` register marks drives virtual and opens the controller ports outside TR-DOS; an access to them swaps RAM page `#FF` into the window in place of the TR-DOS ROM, and the guest's own handler serves the images. This is what the TRD/SCL mounters under Wild Commander and tools such as TRDUMP run on.
- **Added the SMUC card on TS-Conf** — the *Devices → IDE / HDD → SMUC* scheme works on a ZX-Evo too, with its ports open: that machine has no SYSEN and enters TR-DOS only through the `#3Dxx` trap, so the card answers code running from RAM as well. Here the **IDE / HDD row alone** fits it rather than *CMOS + NVRAM*: on a ZX-Evo that row is the machine's own clock (the AVR keyboard controller), not the card's.
- **Added PS/2 keys for the guest on TS-Conf** — a program that reads the AVR scancode log (the `#F0` window, type 2) is thereby saying that F1-F10, Ins/Del, Home/End and PgUp/PgDn are its keys rather than the menu's, and the firmware stops intercepting them; when such a program exits, the keys return to the menu by themselves. The manual toggle is **PrtScr** or **Alt+~**, which cycles three states: `ON` (the keys go to the guest), `OFF` (the menu keeps them) and `AUTO` (the firmware decides — the resting state); a manual pick lasts only until the machine is reset. F11/F12 stay with the firmware. Every change is announced in the top border, and the live state is in *Help → Hardware info*.
- **Updated the Scorpion ROM to v2.95.**
- **Updated the Scorpion ProfROM** — the `ZS-1024 + ProfROM` romset now carries the MOA Shadow Service Monitor **v4.44s** (built for the ZS-1024 `#1FFD` paging) instead of 4.01: the shell gained an `H. HDD boot` entry, a third device `sd0` beside master/slave, FAT32, a Z-Controller row, mounting onto `A:`/`B:`/`C:`/`D:` and onto tape, and loading of `.spg`, `.sna` and Hobeta files. Its ROM disk is its own: Fatall 0.25, Proteus 2.20, TestScorpion, ZX-Word, Test INT, RC v1.96. On the first boot the monitor complains once about the CMOS checksum and rewrites it for itself — that is expected.
- **Updated the Scorpion GMX ROM** — "GMX Boot Rom 1.3 V5.00" is replaced by **ProfROM GMX v5.44**: the TMgmx V2.00 loader, an RRL fast-boot set in plane 3 and ProfROM 5.44s in planes 4-7 with its own ROM disk.
- **Improved the Scorpion Turbo+ speed switch** — on every revision but the Yellow PCB the guest switches between 3.5 and 7 MHz itself, as on the real board (it is a port read, not a write). So the Shadow monitor's `Computer speed` entry finally does something.
- **Machines with a clock of their own now own it** — on TS-Conf (`ZCLK`) and Scorpion GMX (`#7EFD`) a guest write to the clock register takes effect immediately, and **Alt+F2** / **Menu+F11** became a manual override that lasts until the machine's next write. Every clock change, yours or the guest's, is announced in the top border once the value has settled.
- **The GM.DLS flash region became dynamic** — it is no longer pinned to a fixed address: it starts where the firmware ends and runs to the end of flash. On a 16 MB board the bank now gets ~14 MB instead of 1.6. The flip side: **a bank installed in flash does not survive a firmware update** — the boundary moves with the code, so the bank is re-installed from the card. When it does not fit, the boot says so with a `GM.DLS bank not installed` line carrying both numbers: what it needs and what there is.
- **Improved the TS-Conf TSU** — tiles and sprites are composited over the 80×30 text mode as well as over the graphics modes, so things like the desktop clock in Wild Commander are finally visible.
- **Improved the TS-Conf DMA** — the IDE device (`ctrl 03/0B`) is implemented: the controller moves sectors of the ZX-Evo's on-board disk as whole 16-bit words, bypassing the CPU.
- **Improved MIDI bank handling** — the *Bank storage* row is gone: the firmware decides where the bank lives. On a board without QSPI PSRAM a large bank now fits by spending the ROMs that board cannot use anyway (the Scorpion GMX boot ROM and the TS-BIOS pages) — about +385 KB of ceiling. They are only spent when a bank actually needs the room, and after that the `GMX` and `TS-Conf` rows disappear from the Machine menu until the next reflash.
- **Improved the Machine menu** — machines are grouped by family (`Spectrum`, `Timex`, `Pentagon`), the specific model is the option inside the row, and the menu subheader names both halves: `Machine: Pentagon (128K+Gluk)`.
- **Improved Timex hi-res** — 512×192 is rendered natively, 512 real pixels across, instead of the old OR-merge of the two screens into 256.
- **Improved Gigascreen** — it is suspended by the video **mode** rather than by the machine, so it works in the ordinary ZX mode on Profi, Karabas and TS-Conf and only steps aside in the wide modes, and switching machines no longer destroys the user's setting.
- **TS-Conf RAM is now a fixed 4 MB** — the *Machine → Options → RAM* row is gone along with the 1 and 2 MB options: 4 MB is what every real ZX-Evo has. The `TS[4MB]` tag in the menu subheader went with it. The machine's pages live in QSPI (butter) PSRAM, and if its free arena cannot hold all 4 MB the machine starts with an incomplete strip and says so at boot (`TS-Conf: not enough PSRAM for 4 MB - RAM incomplete`), with a warning in the menu when you switch to it. For the same reason **NeoGS is capped at 2 MB on TS-Conf**: the machine's RAM and the card's sample RAM share one chip.
- **Improved free memory** — in the heaviest session there is (720x576 + TS-Conf + NeoGS + HDMI audio) about 18 KB more free heap, and the largest contiguous block grew from 9 to 24 KB — with nothing switched off. It adds up from smaller TS-Conf and GS overlay windows, a smaller Z80 core (the duplicated DD/FD, DD CB and ED IN/OUT (C) branches folded together, the cold half moved to flash), a compact HDMI audio queue, shared synthesis tables for OPL3 and OPLL, and dropping the NeoGS prefetch cache on boards with butter PSRAM, where it is not needed.
- **YM2413 and SN76489 are unavailable on TS-Conf** — the only VGM player on that machine (Wild Commander's VGMPLAY.WMF) drives OPL3, AY and SAA, so both rows in *Audio → VGM chips* are greyed out here. Switching from TS-Conf to another machine turns the whole VGM family off — except for a chip you enabled after picking the machine.
- **Renamed the card's user folder** — user data moved from `/spec` to `/pico-speccy` (`screenshots/`, `snapshots/`). The old folder is **not** migrated: it is left untouched and you move its files by hand.
- **Fixed the clicks in the audio when the menu is opened** — while the menu is up the mixer froze the last sample, and that sample is unipolar, i.e. DC: every hole in the audio stream turned into a click. A one-pole DC blocker now sits on the mixed output.
- **Fixed the TS-Conf palette on VGA** — the standard 16 colours are rounded to the nearest DAC level instead of being truncated downwards (white looked grey), and the arbitrary `16c`/`256c` palettes are dithered, so dark shades stopped collapsing to black.
- **Fixed TS-Conf's SD boot (`boot.$c`)** — the machine now starts in linear paging mode with no DOS signal, as the hardware does; the BIOS ROM used to vanish from under its relocated code, and the one path that calls back into the ROM — the SD booter — gave a black screen.
- **Fixed the TS-Conf line counter** — it now counts the cropped picture lines too, so raster effects in demos land where they were meant to.
- **Fixed the mouse button that stuck in Workbench +3e** — the idle `#FADF` byte is `0xFF` again, exactly as on a real two-button Kempston mouse, and a machine reset (F11) re-centres the wheel counter.
- **Fixed memory clearing for pointer-backed pages** — the descriptor cleanup zeroed the wrong region, which broke NeoGS.
- **Fixed writing to the SD card from the guest** — after a block was stored the card kept answering "data accepted" for ever, so a driver waiting for the busy phase to END hung: saving settings from a program (Wild Commander's `wc.ini`, for one) froze the machine and the file was gone afterwards. The response is now given once, followed by a busy phase and then ready, like a real card.
- **Fixed the clock on TS-Conf** — the ZX-Evo's AVR knows only the 24-hour format, while an adopted CMOS image could come from a Scorpion where 12-hour was set: the clock read `90:25` instead of `22:25`. The mode register is now forced to what the real AVR does.
- **Fixed the menu palette over packed-pair modes** — in Profi DS80, Scorpion GMX 640×200 and the TS-Conf text mode the menu replaced all 16 of the guest's colours and did not always hand them back: the program kept running in the interface colours, and only a second trip through the menu cured it. A palette-wide change (the CRT filter, dithering, the theme) no longer shreds the pair tables either.
- **Fixed writing a custom ROM to flash while overclocked** — the image picked in *Replace ZX rom* was written at the running clock, and the flash timing was left at its boot values after every block, which is why a custom ROM "did not always take" at 378 and 504 MHz. The write now runs in a 252 MHz window and the timing is re-applied after each block.
- **Fixed the NeoGS boot under Wild Commander** — resetting the card through port `#33` tore down the host handshake: GS Player did not find the card, and TheLink hung waiting for the D7 flag. The reset now keeps the interface registers the way the real card does, the card's firmware boots at speed while the guest is polling it, and the players see the card. The MP3 decoder has its memory back as well — its arena is allocated whole.
- **Fixed the Classic GS work RAM** — the card's `#4000`-`#7FFF` window is the upper half of RAM page 1, so after `OUT (0),1` the same 16 KB must also show at `#C000`; here they were different bytes. Thanks to @billgilbert7000.
- **Fixed the music tempo in the VGM player on TS-Conf** — the player drops the clock from 14 to 7 MHz and back around every chip register write, and a ZCLK change did not rescale the frame's T-state counter: the frame ended early, the player's interrupts came a frame late, the music played slowly and the F8 stats box flickered between 7 and 14 MHz. Every timestamp is now rescaled with the clock, and the beam stays where it is, as it does on a real ZX-Evo.
- **Fixed a torn frame on TS-Conf at 720x576** — a palette re-index that landed in the middle of a frame re-posted its lines with the old Y counter: about one frame in eight tore in the TMNT menu.
- **Fixed switching machines from the menu** — that is a power cycle, not a reset, so guest RAM is now filled with the same power-on garbage the board starts with. Firmware that keeps state in RAM across resets (the ProfROM/GMX monitor keeps its settings in page `#78`) no longer starts on someone else's data. **F11** still leaves RAM alone, like the reset button on a real machine.

## v1.0.5

**8 September 2026** · pre-release · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.5)

- **Added ZX Spectrum +3 machine** — a +3 romset on the 128K machine with the four v4.0 ROMs, #1FFD paging and all-RAM modes, +2A/+3 contention, a sector-level uPD765A controller and CPCEMU/Extended .dsk images in drives A:/B: with read, write and FORMAT; .dsk files mount from the browser (with automatic switch to the +3 and auto-boot from the Loader menu), persist across reboots, load/save in .z80/.sna snapshots, and Devices gains the +3 drive rows.
- **Added ZX Spectrum +3e (IDEDOS)** — Garry Lancaster's +3e v1.4 ROM as a second +3 romset with its 8-bit IDE interface, so IDEDOS .hdf images (half-sector HDF included) mount as hard disks, CAT TAB lists their partitions and games launch from them.
- **Added Scorpion ProfROM romset** — "ZS-1024 + ProfROM" boots the Scorpion PROF-ROM 4.xx.015 firmware (HDD boot / Monitor / Navigator menu, partition manager) with its plane switching, on top of the Yellow/Green/1024/GMX variants.
- **Added SMUC hard-disk controller for Scorpion** — the Scorpion HDD/NVRAM/RTC card is fitted by Devices → "CMOS + NVRAM" and takes a disk through IDE/HDD → SMUC: its 24LC16 NVRAM and MC146818 clock stay live with or without a disk attached, so the ProfROM and GMX firmware detect the card, keep their settings, partition a disk and mount/format TR-DOS pseudo-disks on it; Hardware Info shows which half of the card is in use.
- **Added Murmulator + Waveshare RP2350B-Plus-W boards** — new m1p2w / m2p2w firmware images for Murmulator 1.x and 2.0 carriers with the Waveshare RP2350B-Plus-W module (16 MB flash, QSPI PSRAM pads, on-chip radio).
- **Added on-chip WiFi (CYW43)** — Network → Transport → "On-chip WiFi (CYW43)" runs the TCP/IP stack on the RP2350 over the module's CYW43439 radio, so WiFi scan/connect, SNTP time sync, the Web Archives catalog, FTP server/client, HTTPS and SSH work without an ESP-01 module.
- **Added HDMI clock drive setting** — Video → HDMI → Clock drive picks Normal (12 mA, fast edge) or Soft (8 mA, slow edge) live, replacing the old build-time option, and the HDMI dithering row moved into the same submenu.
- **Added Debug → UART console** — the serial debug log is now a runtime setting on every board instead of a separate firmware build; it yields its pins to ZiFi when they collide, logs the early boot on warm reboots, and keeps each line whole when both cores log at once.
- **Added Tape → Real sound input** — load from a real tape or audio source through the board's audio input pin, with the tape player stopping automatically while a real signal is loading.
- **Added first-letter navigation in the file browser** — typing a letter jumps to the next entry starting with it.
- **Added authentic power-on screen garbage** — a cold boot shows the real DRAM wake-up checkerboard pattern until the ROM clears it; F11 keeps RAM like a real reset button.
- **Improved free SRAM** — the FM synthesis cores run from flash again (about 9 KB more free heap) and the WD1793 track buffers move into QSPI PSRAM where available (up to 25 KB), with no audible or visible difference.
- **Improved IDE hard disks** — large images seek without walking the FAT, a read past the end of the disk reports an error like a real drive (so software sizes the disk correctly), device select re-derives the status register, and a machine reset resets the controller instead of leaving a half-finished transfer.
- **Improved CMOS and NVRAM per machine** — the Devices option is now called "CMOS + NVRAM" and each romset keeps its own clock chip image, so switching between Gluk, ProfROM and GMX no longer produces "CMOS checksum error" and Mr Gluk sees its CMOS again.
- **Improved MIDI bank size** — a wavetable bank larger than the 1.69 MB flash partition now installs and plays when *Audio → MIDI → Bank storage* is `PSRAM`, where the arena is megabytes wide, so sets such as the ~2.0 MB `DLSbyXG` are usable; a bank that still does not fit says so instead of vanishing from the picker, and switching storage to `Flash` with an oversized bank selected is refused rather than silently dropping it.
- **Improved SAA1099 sound** — the CMS chips place each square-wave edge inside the output sample instead of snapping it to the 31250 Hz grid, which removes about 10 dB of jitter noise and puts the SAA on a par with the AY at every pitch.
- **Fixed phantom IDE controllers** — an IDE/HDD scheme selected with no image mounted no longer presents an empty controller to the guest, on NEMO, PROFI, SMUC and the +3e alike.
- **Fixed Mr Gluk day of week** — the emulated MC146818 reports the datasheet's Sunday-first weekday, so the Gluk clock no longer shows the wrong day.
- **Fixed Scorpion GMX menu entry** — the GMX romset is offered only on modules that actually have QSPI PSRAM, instead of being listed and then reverted after it is picked.
- **Fixed Scorpion port #FF floating bus** — IN #FF returns the attribute byte under the beam the way a real Scorpion does, so the Scorpion port-FF hardware test passes and floating-bus software works.
- **Fixed Pentagon interrupt pulse length** — the INT pulse is 32 T (was 36), so interrupt handlers returning within that window no longer take a second interrupt and cycle-exact border demos stay aligned.
- **Fixed hang on Hard RP2350 reset on Murmulator 1 + Pico 2** — the reboot now restores the boot clock and core voltage before the watchdog fires, handing the bootrom the same state a RUN reset would.
- **Fixed external MIDI on the Pico DV Demo Base** — `MIDI_TX` moved from GPIO 21, an odd pin where the hardware UART is RX only, to GPIO 20, so `AY` and `ShamaZX` output finally reach an external synth on that board (pin 20 is shared with the WAV input and the Debug UART console — one at a time).
- **Fixed USB keyboard auto-repeat** — a key is let go on a device's own report, or on the keyboard's polled state only once that keyboard has proven it answers from live state, so keyboards that always reply "nothing held" no longer kill auto-repeat in the 128 menu and the esxDOS browser; Hardware Info gained a `USB kbd rsync` row for diagnosing it without a serial log.
- **Fixed refresh rate after a machine switch** — the 50 Hz video modes differ per machine, and on HDMI with V-Sync the display kept the previous machine's refresh (Pentagon 48.83 Hz vs 128K 50.02 Hz) until a full power cycle; the new timing now reaches the driver on every machine reset.

---

## v1.0.4

**3 September 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.4)

- **Added Scorpion ZS-256 machine** — a new Machine entry with the v2.94 ROM (BASIC-128/48, service monitor, on-board TR-DOS), 256K RAM via port #1FFD, the "magic button" NMI into the service monitor, .z80/.sna snapshot support and a Reset-to menu (Service monitor / TR-DOS / 128K / 48K).
- **Added Scorpion PCB variants** — pick between ZS-256 Turbo (Yellow PCB, 312-line frame with even-M1 alignment), ZS-256 Turbo+ (Green PCB, 316-line frame) and ZS-1024 Turbo+ (1 MB RAM) in the Scorpion machine radio and the preferred-ROM list.
- **Added Scorpion GMX** — the GMX firmware romset with 2 MB RAM, ProfROM planes and the 640x200x16 graphics mode; the boot ROM ships in flash on every board and requires a Pico 2 module with QSPI PSRAM (the pick falls back to the Yellow PCB otherwise). F11 performs a full cold boot so the firmware's memory test and 128 menu always come up.
- **Added VGM sound cards for the DivMMC VGM Player plugin** — YMF262 (OPL3) on #C4-#C7, YM2413 (OPLL) on #C0/#C1, a 2x SAA1099 (CMS) pair on the #FF family and 2x SN76489 on #C3/#C2 with a selectable master clock (3.58/2/4 MHz), plus the plugin's #F0/#F1 TurboSound FM chip selects; all grouped in a new Audio → VGM chips submenu with an "All" master toggle. Turning esxDOS off disables the VGM chips automatically.
- **Added VGMRips catalog playback** — the Web Archives catalog lists vgmrips.net packs and downloaded .vgz tracks are unpacked in place to .vgm, ready for the plugin.
- **Added live WiFi and SNTP log** — connecting to WiFi shows the SSID list in the left pane and the live, scrollable ESP AT dialog (password masked) in the right pane; Sync time shows its exchange the same way.
- **Added CPU frequency toast** — switching turbo now shows the selected clock (3.5/7/14/28 MHz) in the top-border notification.
- **Improved FM synthesis performance** — the OPL3/OPN/OPLL cores keep their tables on the heap instead of flash and their hot code in RAM, with envelope skipping and half-rate OPL3 synthesis below 450 MHz, so dense scores (Doom II rips, PC-88 YM2203 rips) play without frame drops or clicks at 378 MHz.
- **Improved FM mixer levels** — an enabled but idle OPL3 no longer adds a constant offset that crushed AY/beeper and TSFM music, and every FM chip now runs through a DC blocker so a stopped track leaves no residual level or pop.
- **Improved LED indicators** — the music-note glyph lights during OPL3/OPLL/SN76489 playback and the SAA glyph appears when the CMS pair is enabled.
- **Improved screenshots in 640-pixel modes** — BMP capture of Profi DS80 and Scorpion GMX screens now decodes the packed framebuffer correctly and writes a full-resolution image.
- **Fixed GS audio dropouts on late frames** — a frame overrun no longer punches a hole in General Sound output, which was chronic with GMX or other heavy machines at 7 MHz.
- **Fixed hang on Hard RP2350 reset on some Pico 2 boards** — flash timing is now valid on both sides of every system-clock switch, so a warm reboot no longer needs a power cycle.
- **Fixed FTP server failing to start a second time** — session buffers no longer leak and are all released when the server stops.
- **Fixed catalog folder downloads** — downloading a whole catalog directory with a real pack name (colons, long titles, FAT-illegal characters) no longer fails before the first byte.
- **Fixed FTP uploads with stock ESP-AT firmware** — both dialects of the +CIPRECVDATA header are accepted, so passive-mode pulls no longer arrive as garbage.

---

## v1.0.3

**31 August 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.3)

- **Added Pico-Scwong** — a built-in native squash/pong game that runs on the RP2350 itself with no emulated machine and no SD card: last row of the Machine menu or hold S in the boot-time factory-reset window, with Solo squash, Pong vs CPU (three difficulty levels), an options page for field/paddle/ball colours and sizes, and a CPU-vs-CPU attract mode that starts after ten idle seconds.
- **Added Interface menu** — UI preferences (theme, menu look, hot keys, LED indicators) moved out of Options into their own top-level menu, leaving Options for machine preferences.
- **Added Interface > Theme** — pick between the Slate scheme and the classic ZX Spectrum menu colours; the new theme applies instantly to the open menu.
- **Added VGA menu palette and corner style** — Interface now offers a solid on-grid VGA palette (no Bayer texture in the menu) and rounded or square window corners, both applied live.
- **Added Debug > Paper** — turn off paper rendering so the border state machine paints straight through the middle rows, showing what the raster carries under the screen; a border-timing debugging aid.
- **Improved hotkey notifications** — Gigascreen, max speed, LED, tape flashload and write-protect messages now appear as a non-blocking toast in the top border instead of a box that froze the machine for the duration.
- **Improved HDMI colour fidelity** — the menu palette is snapped to values that survive USB HDMI capture cards, which used to split every solid colour into two alternating colours; game colours now follow the active theme so nothing is drawn black on black.
- **Improved download progress** — chunked HTTPS downloads without a content length now show meaningful progress instead of a stalled bar.
- **Fixed silent beeper and tape audio at 14/28 MHz turbo** — selecting the higher turbo speeds no longer mutes beeper and tape sound.
- **Fixed keyboard repeating '7' on some USB keyboards** — the stuck-key resync now has to prove the keyboard answers the standard boot report before its replies are trusted, so holding a key no longer types garbage.
- **Fixed letter 'a' swapping in text fields** — with "WASD as Kempston" enabled, typing letters in the WiFi password box, the debugger address field or browser search works correctly again, and a space no longer confirms the field half-typed.
- **Fixed spurious border repaints on beeper writes** — every beeper bit change used to trigger a full border repaint with no visual effect.
- **Fixed the Byte built-in memory test** — genuine ROM dumps plus the DD71 additional-ROM switch, correct BCD timer counting for the melody phase, fully decoded output ports, and keys held through reset are preserved, so the test (Ы+В+А held through F11) now runs to completion.

---

## v1.0.2

**14 August 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.2)

- **Added NeoGS sound card emulation** — the modern General Sound successor with its own SD card interface, selectable 512K/2M/4M card RAM, an optional clock override and a working firmware boot.
- **Added NeoGS MP3 playback** — MP3 streams sent to the card are really decoded and mixed with its sample channels, with players correctly reporting bitrate, sample rate and play time.
- **Added MP3 tone controls** — the card's bass/treble and differential-output settings now affect the sound instead of being ignored.
- **Added NeoGS ZX-DMA transfers** — bulk block moves between ZX memory and card RAM, in both directions, as used by demos such as TheLink.
- **Fixed NeoGS software compatibility** — Neo Player Light (including track switching), Z-Player 4, Z-Player 5, FH1, COMTR4GS, Neo8Tracker and TheLink now start, load and play instead of hanging or falling silent.
- **Improved NeoGS startup** — the card is detected immediately after power-on and after a machine reset, without the long wait it used to need.
- **Improved NeoGS MP3 playback** — the decoder now takes its memory only when a track actually starts, keeps its working state in fast RAM and gives it back when idle or on reset, removing the stuttering at 720x576.
- **Added TurboSound FM** — two YM2203 FM chips alongside the AY pair, giving six FM channels for TFM music, selectable in the Audio menu.
- **Added Pentagon 1024SL software turbo control (#EFF7 bit 4)** — programs now switch the CPU between 3.5 MHz and the turbo clock themselves, exactly like on real hardware; fixes the multicolor stripes TheLink showed in turbo mode.
- **Added persistent CPU turbo selection** — the speed chosen with the turbo hotkey is saved and restored on the next boot.
- **Improved Pentagon 16col video mode** — software can enable it via #EFF7 on Pentagon 1024 directly, without turning on the "16 colours" menu option first.
- **Improved NeoGS demo pacing** — effects that wait for the card (TheLink's tunnel) no longer drop frames or drag the music tempo; the card now gets the same response window as on real hardware.
- **Fixed HDMI output on Murmulator 1** — HDMI no longer collides with the SPI PSRAM for PIO resources, so boards that showed no picture at all since v1.0.1 output video again.
- **Improved HDMI picture quality** — each doubled pixel is now sent as a DC-balanced character pair, removing coloured streaks and edge columns on strict monitors.
- **Fixed HDMI sound and picture dropouts** — audio no longer breaks up when General Sound/NeoGS or Gigascreen is enabled, and clock regeneration now uses the values strict HDMI displays expect.
- **Fixed 720x576 and 720x480 boot failures** — the framebuffer is claimed first at startup and a new video mode is checked against free memory before it is applied, so a mode that does not fit reverts with a message instead of hanging on every boot.
- **Added Gigascreen auto-yield** — enabling a feature that needs more memory now switches Gigascreen off automatically and says so, instead of silently refusing to apply.
- **Added boot notices** — features that fail to start during boot (General Sound, Gigascreen, video mode) now report the reason on screen instead of failing silently.
- **Added PCM5122 audio board support on ZERO2** — the DAC is detected at boot and the PS/2 keyboard moves to its alternate pins automatically, so both work together.
- **Fixed PS/2 keyboard going dead** — the keyboard now attaches only between key frames and resynchronises itself after a bad frame, fixing the unresponsive keyboard after F12 or an occasional cold boot.
- **Fixed Timex video mode on Profi/Karabas** — Timex is excluded on these machines, where its port collided with the real-time clock and hung Karabas ROMain at boot.
- **Fixed launching several files in a row from the Web catalog** — a mounted image is no longer deleted while still open, which used to make the second launch start the previous file and corrupt the catalog listing.
- **Fixed garbage file names in the browser** — a short read of the file index now gives empty rows instead of random text, and oversized SCL images are clamped safely.
- **Fixed the corner FDD lamp leaving a grey square** — the lamp draws only while the drive is active and lets the border repaint itself when idle.
- **Improved SD activity indicator** — it also lights up for NeoGS card SD access, and the General Sound indicator now reacts to real sound rather than staying lit.
- **Improved free memory** — reclaimed several kilobytes of RAM from the video palette, USB serial buffers and ZIP extraction, leaving more headroom for large machine configurations.
- **Improved ZERO2 firmware builds** — PIO-USB support ships as a separate firmware image, and the on-screen firmware name matches the running build.
- **Added on-chip temperature readout** — Hardware Info now shows the RP2350 die temperature from the internal sensor.
- **Added temperature sensor calibration** — a per-chip offset in the Debug menu adjusts the on-chip temperature reading and is remembered across reboots.
- **Fixed ZERO2 temperature readings** — the HDMI monitor's signal lines no longer leak into the internal sensor, which used to read tens of degrees too low depending on the boot.

---

## v1.0.1

**5 August 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.1)

- **Added CRT filter** — new Video menu option with 7 levels (Off, Soft, Medium, Strong, Grille soft/med/hard) applying gamma correction, phosphor tint, black lift and a vertical aperture-grille mask on VGA and HDMI output.
- **Added dual USB host on RP2350-PiZero** — the second USB Type-C port (J2) now works as an extra USB host via PIO-USB, so two USB devices (e.g. keyboard + gamepad) can be connected without a hub.
- **Improved default settings** — fresh installs now start with Covox (#FB), TR-DOS fast mode, TR-DOS 5.04T BIOS, FDD activity LED, Z-Controller, Gigascreen Auto, ULA+ and Timex video enabled out of the box.
- **Improved OSD menus** — left/right navigation wraps around at list edges, dialogs keep a consistent height, and the "Additional hardware" menu is now called "Devices".
- **Improved overclock stability** — default core regulator voltage raised to 1.50 V.
- **Improved HDMI stability** — TMDS channel levels are kept inside a safe range and the clock pair is driven more gently, so marginal HDMI links stay locked.
- **Improved tape auto-start** — RAM-based custom loaders (Bleepload and similar) are no longer stopped mid-pilot, so they lock on and load automatically.
- **Fixed menu navigation** — Left/Backspace at the top level no longer closes the menu, and the "Back" hint is shown only where it actually applies.
- **Fixed Internet catalog browsing** — multi-release directories with spaces, parentheses or Cyrillic in their names now open instead of failing.

---

## v1.0.0

**30 July 2026** · first release · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.0)

- **Improved MIDI** — the procedural Software synth mode was removed; the DLS wavetable bank can now be pinned to the flash partition instead of being reloaded from SD every boot, and Memory Info reports where the bank actually landed.
- **Added GM System On** — the MIDI synth resets to its power-on state when a General MIDI System On message is received.
- **Added automatic karabas_boot.$c** — the FATALL file manager is written to the SD card root by itself when a Karabas romset is used, so ROMain's "Loading boot from SD" works without copying files by hand; an existing file is never overwritten.
- **Improved menu header** — settings that still need to be applied are now marked as pending in the header.
- **Fixed joystick defaults** — the second joystick no longer defaults to cursor-key emulation.
- **Fixed OSD info page close** — closing the LED legend or ZX keyboard help page with Left no longer also backs out of the enclosing menu level; leftover key events from the same press are discarded instead of leaking into the menu.

---

## Links

_Empty for now — documentation and software for this section go here._

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
