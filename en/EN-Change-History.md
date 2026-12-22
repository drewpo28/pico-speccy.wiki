# Change History

← [EN-Menu](EN-Menu)

Release notes for every published version, newest first. Binaries are attached to
each [release](https://github.com/drewpo28/pico-speccy/releases).

| Version | Date | |
|---|---|---|
| [1.1.8](#v118) | in development | Camputers Lynx, Spec256 games, ZX Interface 1 + Microdrives, Multiface 128, menu from any pad |
| [1.1.7](#v117) | 19 Dec 2026 | Clash fix, Remaster / De-dither / TV soft, grouped Video menu, 222/240 colours on PIO HDMI, crash recovery |
| [1.1.6](#v116) | 13 Dec 2026 | UVp2 / UVp2w universal images, keyboard joystick game mode, Del factory reset, Auto audio on HDMI rolled back |
| [1.1.5](#v115) | 3 Dec 2026 | Joystick Setup mode, Alt+F12 power cycle, fast settings restart, Opus on 128K + QuickDOS, DS80 at the Karabas-Pro clock |
| [1.1.4](#v114) | 27 Nov 2026 | eLeMeNt ZX, Plus D, Opus Discovery, esxDOS 0.9.0, Bluetooth tape in, Frame skip, Olimex RP2350pc, DS80 palette per row |
| [1.1.3](#v113) | 18 Nov 2026 | PK Hobbit, Navigator 256, CP/M images, faster Next |
| [1.1.2](#v112) | 5 Nov 2026 | Enterprise 64/128, Quorum, Leningrad, Bluetooth |
| [1.1.1](#v111) | 27 Oct 2026 | SAM Coupé, MoonSound, PI-CARD MUSICA, 4/16 MB images |
| [1.1.0](#v110) | 21 Oct 2026 | ZX Spectrum Next, Interface 2, CSW |
| [1.0.10](#v1010) | 16 Oct 2026 | big video modes, 540 MHz, Pico Plus 2 W |
| [1.0.9](#v109) | 9 Oct 2026 | ZX Evolution, PSS, RZX, joystick profiles |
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

## v1.1.8

**in development** · changes on `main` after the `v1.1.7` release, through commit [`6a88ee9`](https://github.com/drewpo28/pico-speccy/commit/6a88ee95).
No release carries them yet — the 1.1.7 firmware does not include them.

- **Added Camputers Lynx 48K / 96K / 128K** — *Machine → Camputers Lynx*: Lynx BASIC, the keyboard by position, the 6-bit DAC and both joystick sockets; `.tap` tapes with fast load, SAVE and autostart from F5; `.ldf` disks with Lynx DOS and CP/M 2.2 in two drives (*Devices → Lynx drives*); *Options → CAS dashes* and *CRT aspect*. In every image, 4 MB included. See [EN-Lynx](EN-Lynx).
- **Added Spec256 games** — ZX games recoloured by hand in 256 colours, with background pictures by scene and the coloured ROM font: `.256` (MiSTer and Karabas Go), `.ezx` (EmuZWin) and the original `NAME.SNA` + `NAME.GFX` sets open from F5; F1 describes them; `.pss` snapshots keep the colours. 16 MB images with butter PSRAM. See [EN-Spec256](EN-Spec256).
- **Added ZX Interface 1 with eight Microdrives** — *Devices → ZX Interface 1* on the 48K / 128K / grey +2 (ROM edition 2): `.mdr` cartridges, FORMAT / SAVE / LOAD / CAT / MOVE, write protect, *New cartridge*; F5 on an `.mdr` switches the interface on, F1 lists the cartridge's files. Also in the 4 MB images. See [EN-Menu-Devices](EN-Menu-Devices#zx-interface-1-and-microdrives).
- **Added Multiface 128** — *Devices → Multiface 128* on the 48K / 128K / +2 (ROM 87.2): **Alt+F10** is its red button; it works over the Opus Discovery and the Plus D (with the Plus D on, the key asks which button is meant). See [EN-Menu-Devices](EN-Menu-Devices#multiface-128).
- **The Interface 2 cartridge moved to Devices** — the *Machine → Interface 2 cartridge* row is now *Devices → ZX Interface 2*. A cartridge holds the ROM line as on the real one: the Interface 1, Opus, Plus D and MB-02+ ROMs no longer page in over it (JetPac hung with the Interface 1 on). See [EN-Menu-Machine](EN-Menu-Machine#interface-2-cartridge).
- **Devices and Audio menus in groups** — *Disk interfaces*, *SD / HDD*, *Cartridge / Interface*, *Other*; *Output*, *AY / FM*, *Sound cards*, *DAC / MIDI*. The rows are now called *TurboSound FM* and *MoonSound (OPL4)*. See [EN-Menu-Devices](EN-Menu-Devices), [EN-Menu-Audio](EN-Menu-Audio).
- **Tape SAVE to `/saved.tap`** — every saved block is appended to `/saved.tap` on the SD card; before, each block overwrote a file called `none`, so only the last one survived.
- **Pads open the menu** — **Select + Start** on any pad (USB, XInput, Bluetooth) opens and closes the menu, **B** goes back a level in it; before, only the NES pad had a way in. A Bluetooth DS4-style "Wireless Controller" no longer leaves Alt + Win held. See [EN-Menu-Joystick](EN-Menu-Joystick).
- **Overclock shows the real flash and PSRAM clock** — the *Flash frequency* / *PSRAM frequency* rows show the SCK each limit gives at the chosen CPU clock (at 504 MHz "100" was 84 MHz), limits with the same SCK are one row; **Alt+F1** and *Chip Info* show the running SCK. See [EN-Menu-Options](EN-Menu-Options#overclock).
- **DS80 row palette in the big modes** — the Karabas-Pro Palette Test works in the x2 / x3 / x4 modes on HSTX, VGA and PIO HDMI, not only at x1.
- **No doubled strokes in hi-res text in the big modes** — DS80, GMX, ATM, TS-Conf text and Timex hi-res showed every glyph stroke twice in the x3 / x4 modes on VGA and the x3 modes on HSTX HDMI.
- **Scorpion ProfROM and ScorpEvo only in the 16 MB images** — they make room for the Lynx and the Interface 1 in the 4 MB ones; a stored ProfROM pick boots the ZS-1024 there with a notice. See [EN-Firmware](EN-Firmware#only-in-the--16mb-image).
- **Fixed** — Opus / Plus D switched on from the menu kept their disks; `..` in the F5 browser after a launch lands on the folder it left; `.z80` v2/v3 snapshots and the `.rzx` files with one inside load on the PC build again.

---

## v1.1.7

**19 Dec 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.1.7)

- **Added Clash fix** — *Video → Picture → Clash fix* keeps sprites in their own colour instead of the attribute of the cell they cross, while the scenery under them keeps its colours (masked sprites, solid bodies over scenery and sprites the game never colours included). See [EN-Menu-Video](EN-Menu-Video#clash-fix).
- **Added Remaster, De-dither and TV soft** — *Video → Picture → Remaster = Tones* adds five light/shade tones per ZX colour, *De-dither* turns two-colour checkerboards into their mean, and *TV soft* blends a pixel with a different-coloured left neighbour; the three combine freely, and the PC version adds Scale2x. See [EN-Menu-Video](EN-Menu-Video#remaster-de-dither-tv-soft).
- **Improved Video menu** — settings are grouped under headings (*Rendering*, *Picture*, *Display effects*, *Extended modes*) with every value visible without opening a submenu. See [EN-Menu-Video](EN-Menu-Video).
- **Improved HDMI palette** — the PIO HDMI output now offers 240 free palette slots for TS-Conf 256c and 222 for eLeMeNt HGFX, the same as HSTX. See [EN-eLeMeNt-ZX](EN-eLeMeNt-ZX).
- **Improved eLeMeNt HAM8** — HAM pictures have truer colours, finer dither and one palette refresh per picture.
- **Fixed Profi DS80 row palette** — the per-row palette (Palette Test) now works with Scanlines on, comes back after Scanlines is turned off without a reset, and the borders no longer flicker in stripes when the volume keys are pressed.
- **Improved .pss snapshot loading** — settings that differ from the current ones are applied live where possible, with a reboot only for boot-level settings such as video mode, overclock or esxDOS. See [EN-PSS](EN-PSS#loading).
- **Added crash recovery** — after a crash or hard fault the board logs it to the UART console, reboots at once and shows a "Restarted after a crash" notice; *Debug → Crash test* / *Panic test* try it. See [EN-Menu-Debug](EN-Menu-Debug#crash-test-and-panic-test).
- **Fixed audio clicks** — a short silence and click in the music about every 10 seconds, with V-Sync off, is gone on all machines.
- **Fixed Scorpion timing** — the Yellow board's even-M1 timing now applies everywhere, so border effects no longer drift, and Green boards use the correct 32 T interrupt length.
- **Added Waveshare PiZero second USB port to the UVp2 16 MB image** — the PIO-USB host now comes with the universal image too, uses half the memory and works more reliably with hubs and slow devices. See [EN-Firmware](EN-Firmware#universal-images-uvp2--uvp2w).
- **Fixed UVp2 on some Murmulator 1.x boards** — boards with the PSRAM chip-select on GP19 no longer die at boot before the LED lights.
- **Improved eLeMeNt demo smoothness** — demos that change many memory blocks per frame (WOWDEMO) run steadier, and the onboard FRAM is no longer written to the SD card every minute during a demo.
- **Fixed eLeMeNt F8 idle reading** — the F8 statistics box now shows the average idle time instead of a value that jumped between frames.

---

## v1.1.6

**13 Dec 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.1.6)

From this release on the VGA/HDMI firmware ships only as the universal `UVp2` and `UVp2w` images (4 and 16 MB); TFT and TV stay separate for Murmulator 1.x / 2.0 (`m1p2` / `m2p2` `-ILI9341-`, `-ST7789-`, `-TV-SOFT-`). The per-board images (`PCp2`, `DVp2`, `z0p2`, `PC2p2`, `…p2w`, `-HSTX`) come only from source or on request. See [EN-Firmware](EN-Firmware).

- **Added universal firmware UVp2** — one image for MURM1, MURM2, PICO_PC, PICO_DV, PiZero 2 and the Olimex RP2350pc: the board is detected at boot from the SD card wiring and can be changed in *Options → Board*. See [EN-Firmware](EN-Firmware#universal-images-uvp2--uvp2w), [EN-Menu-Options](EN-Menu-Options#board).
- **Added universal firmware UVp2w** — one image for MURM1, MURM2, PICO_PC and PICO_DV with a Pico 2 W / Pico Plus 2 W or a Waveshare RP2350B-Plus-W module; the module is detected at boot.
- **Added HSTX HDMI and VGA in the universal image** — MURM2 and PICO_PC get the HSTX video output in the same firmware.
- **Added keyboard joystick game mode** — Scroll Lock or Ctrl+J turns the arrows + Ctrl, WASD + K/L, the numpad and Tab into a joystick that goes through the pad profile; out of game mode the keyboard stays a keyboard. See [EN-Menu-Joystick](EN-Menu-Joystick#game-mode-keyboard-joystick).
- **Improved menu in game mode** — W/A/S/D move through the menu, L is Enter and K is Esc while the keyboard joystick is on.
- **Fixed stuck keys** — a mapped key no longer stays pressed after Scroll Lock or the menu is toggled while it is held, and a PS/2 keyboard no longer repeats a key forever after an input overflow.
- **Improved factory reset** — holding R or Del at power-on wipes the settings and reboots without a confirmation dialog, also with a USB keyboard that was already pressed at power-on. See [EN-Menu-Reset](EN-Menu-Reset#factory-reset-without-the-menu).
- **Fixed video mode rollback** — a video mode that crashes or hangs before the confirm dialog is reverted on the next boot instead of a black screen on every boot. See [EN-Menu-Video](EN-Menu-Video#mode).
- **Improved eLeMeNt HGFX colours** — pictures with more colours than palette slots keep their main colours correctly, and HSTX HDMI offers 222 palette slots instead of 168. See [EN-eLeMeNt-ZX](EN-eLeMeNt-ZX).
- **Fixed HDMI palette checkerboard** — the ULA+ dither option is removed; it showed checkerboards in eLeMeNt HGFX and Gigascreen modes. See [EN-Menu-Video](EN-Menu-Video#ula).
- **Improved HDMI audio** — *Audio → Driver* = `Auto` plays the analog output only again; select the `HDMI` driver for sound over HDMI. See [EN-Menu-Audio](EN-Menu-Audio#audio-driver).
- **Fixed TurboSound FM in snapshots** — `.pss` files save and restore the YM2203 FM registers, so FM music plays with the right instruments after loading. See [EN-PSS](EN-PSS).
- **Improved TurboSound FM speed** — FM synthesis needs about 40% less CPU, with identical output.
- **Improved General Sound timing** — programs that poll the GS status port heavily (TheLink) run at full speed.

---

## v1.1.5

**3 Dec 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.1.5)

- **Added Fast settings restart** — changing settings that need a restart no longer does a full board reboot: clocks, video and PSRAM stay up, the "Hold R / Hold S" window is skipped, and the picture comes back right away on HDMI.
- **Added Machine power cycle (Alt+F12)** — restarts the emulated machine from power-on without rebooting the board; F12 is still the full reboot and USB boot moves to **Ctrl+F12** (saved hotkeys are migrated). See [EN-Menu-Reset](EN-Menu-Reset).
- **Added Joystick Setup mode** — shows what each pad control does in the game, and holding a control for one second lets you assign it a key, another control's job or a joystick action, saved as a named `PadSetup` profile. See [EN-Menu-Joystick](EN-Menu-Joystick#setup-mode).
- **Added Opus Discovery ROM choice and 128K** — Opus Discovery now works on 128K and grey +2 machines, with a choice between ROM 2.22 and QuickDOS 2.31. See [EN-Plus-D-Opus](EN-Plus-D-Opus#opus-discovery).
- **Added HDMI audio session totals in Speed Test** — the Speed Test shows HDMI audio counters for the whole session, so rare dropouts during play can be seen.
- **Improved Auto audio output on HDMI** — Auto now plays sound through HDMI and the analog output (DAC or PWM) at the same time. *Rolled back in 1.1.6*, see [EN-Menu-Audio](EN-Menu-Audio#audio-driver).
- **Fixed HDMI audio dropouts on some TVs at 720x576** — audio clock packets are now also sent during the visible picture, as real HDMI sources do.
- **Fixed Kempston Start/Select buttons** — Select now drives `#1F` bit 6 and Start/Select mappings from NES, USB and Bluetooth pads reach the game. See [EN-Menu-Joystick](EN-Menu-Joystick#kempston-bits).
- **Improved Profi DS80 accuracy** — DS80 mode runs at the Karabas-Pro clock (3.0 MHz CPU, 1.5 MHz AY, correct frame length), with a corrected border position and linear palette levels. See [EN-Menu-Machine](EN-Menu-Machine#ds80--512240).
- **Fixed Profi DS80 picture with HDMI audio** — no more stray dots or stripes on colourful pictures and slide shows, and the F8 stats box is no longer torn.
- **Fixed Profi FDD boot and CP/M with MoonSound** — the stock Profi ROM boots `.pro` disks from FDD again, and the CP/M loader no longer hangs with MoonSound enabled.
- **Fixed Pentagon 128 EAR bit** — reading port `#FE` now returns bit 6 as a real Pentagon 128 does, fixing port test programs.
- **Improved TS-Conf speed in busy-wait loops** — programs that wait for an interrupt without HALT run at full speed (pixeldemo 35 → 50 FPS).
- **Fixed NeoGS on TS-Conf** — demos that reset the General Sound card themselves (borntro12) get their music, and TS-Conf speed returns to normal right after a GS title.
- **Improved Spectrum Next memory** — about 19 KB more free memory on the Next, and Beta Disk / Z-Controller are switched off there so a previous machine's setting no longer stays active.
- **Improved eLeMeNt ZX performance** — NETHER plays without late frames and HAM palette pictures (PF2026) render faster.
- **Fixed eLeMeNt SetUp restart** — settings saved in the SetUp are now applied when leaving it with RESET (F11). See [EN-eLeMeNt-ZX](EN-eLeMeNt-ZX).
- **Fixed Player STP modules** — STP modules with absolute pointers (e.g. "Voxon - Shockk") now play correctly.
- **Improved Butter PSRAM detection** — the PSRAM chip-select pin is now detected automatically, including GPIO0 on boards that allow it.
- **Fixed F8 idle time** — the F8 stats show the same idle value with and without V-Sync.

---

## v1.1.4

**27 Nov 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.1.4)

- **Added eLeMeNt ZX** — the FPGA Spectrum with its ZXi registers and eight personalities (48, 128/+2, +2A, Pentagon 128-4096, Gama 80), URAM/AA-SRAM, LCU, FastDMA and Z80 DMA, HGFX/HRC/HRXC/KeyLayer/Radastan/HAM8 graphics, SoundDMA, SID, TurboSound FM, SAA, CPU speed modes, RTC, FlashRAM/FRAM with the board's own SetUp installed in all four Areas (Alt+F11 or F11 held), the EXTRA button (Win+F11), divSD with esxDOS and divSD + MB02+ (4 MB and 16 MB images, needs butter PSRAM). See [EN-eLeMeNt-ZX](EN-eLeMeNt-ZX).
- **Added MGT Plus D and Opus Discovery** — G+DOS and Opus disk interfaces on the 48K/128K/+2; F5 changes the disk without autorun and keeps the running machine, a disk launch turns other disk interfaces off. See [EN-Plus-D-Opus](EN-Plus-D-Opus).
- **Added Bluetooth on W boards** — A2DP audio out to speakers/headphones, tape in from a phone (play the tape audio on the phone and the guest loads it live), Classic and BLE keyboards, mice and gamepads, with device lists showing live details. See [EN-Menu-Bluetooth](EN-Menu-Bluetooth#tape-in).
- **Added Raspberry Pi Pico 2 W images** — 4 MB images for the stock Pico 2 W, including Enterprise, ProfROM/ScorpEvo and esxDOS 0.8.9. See [EN-Firmware](EN-Firmware).
- **Added Olimex RP2350pc board (PC2p2)** — HDMI HSTX images for the Olimex RP2350pc, 16 MB. See [EN-Firmware](EN-Firmware#per-board).
- **Added HDMI HSTX images for Murmulator 2.0** — HSTX builds for MURM2 boards.
- **Added Karabas DS80 palette per row** — Profi/Karabas DS80 programs change the palette per row (Karabas Palette Test) on HDMI, VGA and HSTX, with a Karabas raster option, ROMain 2.A1, and border effects lined up with the paper in both Timed and Black edges modes. See [EN-Menu-Machine](EN-Menu-Machine#ds80--512240).
- **Added Spectrum Next board profile** — KS1/KS2/KS3 board choice; FPGA core flashing reports "not supported" instead of misbehaving. See [EN-Spectrum-Next](EN-Spectrum-Next#board-ks1--ks2--ks3).
- **Added esxDOS 0.9.0** — new default esxDOS with 0.8.9 kept under Devices → esxDOS → ROM version, plus esxDOS on the TC2068. See [EN-esxDOS](EN-esxDOS).
- **Added Z-Controller beside esxDOS** — Z-Controller and esxDOS run on one machine as two cards (whole card, partition, window or image), with F2 write protect and F9 window edit; IDE raw SD windows and a virtual MBR for windows starting on a partition. See [EN-Menu-Devices](EN-Menu-Devices#z-controller).
- **Added other SD partitions in the F5 browser** — the card's other partitions appear as the SD2: volume.
- **Added Frame skip** — Video → Frame skip draws fewer frames when the renderer is late so sound and game speed hold; late frames are caught up on every machine. See [EN-Menu-Video](EN-Menu-Video#frame-skip).
- **Added TFT backlight brightness** — Video → TFT panel → Brightness on ILI9341/ST7789 builds. See [EN-Menu-Video](EN-Menu-Video#tft-panel).
- **Added SD card high speed** — the PIO SD path runs up to ~47 MHz after a CRC self-test, falling back to default speed if the card fails it. See [EN-Menu-Options](EN-Menu-Options#overclock).
- **Added colour LED indicator icons** — colour icons, corner SD and HDD/CD icons (blue read, red write) lit only when a sector really moves. See [EN-Menu-Interface](EN-Menu-Interface#led-indicators).
- **Added generic USB gamepads** — pads are decoded from their report descriptor. See [EN-Menu-Joystick](EN-Menu-Joystick).
- **Improved GM.DLS banks** — a bank picked from the SD loads straight into PSRAM with no reflash and no reboot; 16 MB images keep the built-in bank. See [EN-Menu-Audio](EN-Menu-Audio).
- **Improved 4 MB images** — the PK Hobbit V2.9 romset, the faster GS Z80 and (on ZERO2 PIO-USB) a separate 48K custom ROM are back on 4 MB modules.
- **Improved Devices and Machine menus** — Devices shows only the staged machine's interfaces one level per interface; the Machine menu opens on the running machine with a scroll bar, and the Profi/Karabas Options row sits under the active machine only.
- **Improved eLeMeNt ZX performance** — PF2026, PLANETOS, HAMCOLOR, NETHER and other demos now run at or near 50 FPS.
- **Improved Spectrum Next performance** — faster Z80 loop and raster path for heavy titles like Fluid. See [EN-Spectrum-Next](EN-Spectrum-Next).
- **Improved General Sound / NeoGS performance** — faster GS Z80 for smoother module playback.
- **Improved free memory** — several KB of SRAM freed, giving more heap on every board, especially W boards with Bluetooth.
- **Improved Pico-Zx-Player** — loop and fade settings live on the player page instead of a separate Audio menu entry. See [EN-Pico-Zx-Player](EN-Pico-Zx-Player).
- **Improved Test joystick** — the D-pad and A/B light up on Sinclair and Cursor mappings too.
- **Fixed Gigascreen colours after palette changes** — Gigascreen blends stay correct after the Video menu changes the palette.
- **Fixed USB devices behind a hub** — devices that stall early requests behind a hub now enumerate.
- **Fixed Karabas PQDOS** — clock and FDC access work correctly.
- **Fixed TS-Conf VDAC2 boot panic** — no more out-of-memory panic at boot with a short PSRAM budget.
- **Fixed HDMI x4 packed-pair modes** — pixels show in the correct L L R R order.
- **Fixed W boards with WiFi off** — the radio is powered down after the boot LED blink.
- **Fixed esxDOS on Profi, Quorum, Navigator and Hobbit** — esxDOS is forced off on machines where its ports and ROM window conflict. See [EN-Menu-Machine](EN-Menu-Machine#quorum).

---

## v1.1.3

**18 Nov 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.1.3)

- **Added PK Hobbit** — new 48K machine with LOGO 4.4, FORTH and V2.9/TR-DOS romsets, CP/M from a raw .cpm image, SYSTEM PAGE (Alt+F10), MAGIC option, Rus/Lat-aware punctuation and Shift combinations (V2.9 on 16 MB images only). See [EN-Hobbit](EN-Hobbit).
- **Added Navigator 256** — NOVA 1998 Quorum-style machine on a Pentagon 128 base with the NAVIGATOR 5.08 service ROM and TR-DOS 6.04T. See [EN-Menu-Machine](EN-Menu-Machine#quorum).
- **Added raw CP/M floppy images** — mount headerless .atm .kdi .odi .od2 .qdi .fdd .xdi .sco images (ATM-Turbo, Korvet/Byte, Orion, Quorum, Vector-06C, Scorpion CP/M); ATM boots straight into CP/M. See [EN-Menu-Devices](EN-Menu-Devices#betadisk).
- **Added Browser menu row** — the F5 file manager is now reachable from the main menu, before Snapshots. See [EN-Menu](EN-Menu).
- **Added Switch Pro protocol Bluetooth pads** — 8BitDo Ultimate 2C BT and Switch-compatible pads now send input instead of staying silent. See [EN-Menu-Bluetooth](EN-Menu-Bluetooth).
- **Added SNES pad extra buttons** — X, Y, L and R on a SNES pad now reach the joystick test and the pad mapping. See [EN-Menu-Joystick](EN-Menu-Joystick).
- **Improved Spectrum Next performance** — faster Z80 loop, cheaper AY writes, sprite/tilemap/Layer 2 rendering shortcuts and smarter hot-page caching make heavy titles like Fluid run noticeably smoother. See [EN-Spectrum-Next](EN-Spectrum-Next).
- **Fixed Bluetooth pairing at 504 MHz** — pairing a mouse or keyboard no longer hangs the board at 504 MHz.
- **Fixed +3 contention timing** — +2A/+3 no longer contends I/O and no-MREQ cycles, and +3 port I/O takes the full 4 T, so border/timing tests draw correctly.
- **Fixed running without SD card and PSRAM** — machine switching works, settings are kept in RAM, and boot shows "No SD card - settings are not saved".
- **Fixed F5 browser crash on low memory** — opening the browser no longer panics with Spectrum Next, NeoGS and WiFi all active.
- **Improved machine switching** — switching machines resets the CPU turbo to the native clock.

---

## v1.1.2

**5 Nov 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.1.2)

- **Added Enterprise 64/128** — new machine with EXOS, Dave sound, joysticks, EXDOS disk drives (FAT12 images), FILE: device, .com/.bas/.128 launch from F5 and the Web catalog, .pss snapshots, warm Soft reset and cold Hard reset.
- **Added Enterprise tape** — EPTE, ep128emu .tap and WAV tapes with Dave remote control and fast load, plus tape SAVE to a new tape file.
- **Added Quorum 64 / 128 / 128+ / 256 / 1024** — new machine family with its own ROMs, shadow RAM, disk controller, Gluk clock and ROM-MENU V5.0 on the Quorum 1024.
- **Added Leningrad-1 and Leningrad-2** — 48K clones with their own timings, ports and the Leningrad-1 shift-register glitch.
- **Added PC version** — the emulator now runs on Linux and Windows (SDL2) with a folder as the SD card, gamepads, networking, CRT filter and scanlines.
- **Added Bluetooth on W modules** — audio speakers/headphones and BLE/classic input devices, with device lists, live details and battery level.
- **Added two SD cards and SD2: partitions** — esxDOS and Z-Controller each get their own medium (card, partition, window or image), and other card partitions show up as SD2: in the file browser.
- **Added raw SD card for IDE slots** — an IDE drive can use the whole card, an MBR partition or a manual window instead of an image file.
- **Added GZIP-wrapped images** — .gz files open directly in the file browser.
- **Added Key repeat delay setting** — keyboard auto-repeat now follows PC typematic timing with a selectable delay.
- **Improved USB gamepads** — generic pads are decoded from their report descriptor, so many more controllers work (e.g. Logitech Precision, GameSir G3w).
- **Improved Bluetooth audio** — fixed stream collapse, start-up race with WiFi and underruns while the guest is busy.
- **Improved menu** — Machine opens on the running machine, long lists get a scroll bar, and Devices shows only the selected machine's devices.
- **Improved NeoGS speed** — the card's hot memory pages are cached in SRAM, fixing distorted sound in demanding demos such as TheLink.
- **Improved memory use** — ZX pages 4/6 stay in fast SRAM when there is enough free memory.
- **Fixed Quorum snapshots** — .pss files now keep the Quorum memory state and resume correctly.
- **Fixed Murmuzavr mode on Quorum** — the option is no longer offered on Quorum 128/256/1024.
- **Fixed Profi IDE and esxDOS** — the PROFI IDE scheme follows the machine and esxDOS no longer breaks the Profi.
- **Fixed LED indicators on SAM Coupe and Enterprise** — the indicator strip no longer blinks or disappears.

---

## v1.1.1

**27 Oct 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.1.1)

- **Added MGT SAM Coupé** — new machine (256K–4 MB) with ROM 3.0, line interrupts, all four screen modes incl. 512-px mode 3, memory contention, VL1772 drives with MGT/SAD/EDSK disks and auto-BOOT launch, fast tape load, SAM mouse, SAMVox/Paula sound, Atom Lite IDE, SAMBUS/Dallas clocks, MIDI OUT and .pss snapshots.
- **Added 16 MB firmware images** — every board now ships a 4 MB and a 16 MB build; the 16 MB images carry the YRW801 MoonSound ROM and a built-in GM.DLS bank that plays without an SD card.
- **Added ZXM-MoonSound (YMF278B / OPL4)** — FM plus 24-channel wavetable on #7E/#7F, synthesized on the second core; the 4 MB images read the YRW801 ROM from the SD card, and MoonService identifies the card's flash ROM.
- **Added PI-CARD MUSICA emulation** — AlexZor's esxDOS "Tracker player" plugin now plays MOD, S3M, XM, IT and MIDI files through the emulated card.
- **Added OPL4 VGM playback in Pico-Zx-Player** — YMF278B VGMs play, including arcade rips that carry their own sample ROM.
- **Fixed HDMI sync loss with the on-chip WiFi radio** — the CYW43 radio no longer starves the HDMI output, so the picture stays stable during network transfers.
- **Improved WiFi connection stability** — longer join timeout and DHCP grace period.
- **Fixed Spectrum Next multicolour** — attribute and bitmap rows are captured at the beam, so 8x1 multicolour effects and their scrollers (e.g. Shock) render correctly, while ordinary games keep their full speed.
- **Fixed tape loading** — tape signal polarity no longer depends on the border output, blocks longer than requested continue loading in real time, and a reset during a JJ animated-screen load no longer disables fast load.
- **Improved file browser text** — names with é are shown correctly.

---

## v1.1.0

**21 Oct 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.1.0)

- **Added ZX Spectrum Next** — new machine (*Machine → Spectrum Next*) with Z80N, the NextReg registers, 8K MMU, NextZXOS booted from the SD card directly or through the TBBLUE.FW boot chain with its BIOS personalities (48K / 128K / +3 / Pentagon), DivMMC on the real SD card, Multiface, the DS1307 clock and the NextZXOS Browser; needs a board with QSPI PSRAM of at least 2 MB. **What to put on the SD card**: [EN-Spectrum-Next](EN-Spectrum-Next#what-goes-on-the-sd-card).
- **Added Next video** — ULA / ULANext / ULA+ / LoRes / Timex hi-res, Layer 2 256x192, 320x256 and 640x256x4, the 40- and 80-column tilemap, 128 sprites and the copper, with 640-wide screens shown at full resolution and per-T-state border effects.
- **Added Next sound and hardware** — TurboSound Next (three AYs with panning), the DAC ports, the zxnDMA, the interrupt controller with CTC timers, contention and floating bus in the classic timings, and a selectable CPU cap up to 28 MHz.
- **Added Next file launching** — .nex, .snx and NextBASIC .bas files start straight from the F5 browser, and .pss snapshots save the whole Next machine.
- **Improved Next performance** — heavy titles (STNICCC, NXModPlayer, NextBench, Atic Atac Remake, 2048, Adventures in Videoland, Alien Neoplasma, GetOut and others) now run at or near a full 50 FPS, and games waiting for a key or joystick fire no longer slow the emulator.
- **Added itch.io Spectrum Next games to Web Archives** — a Next game is downloaded, unpacked with its folders and launched through NextZXOS. See [EN-Web-Archives](EN-Web-Archives).
- **Added CSW tapes** — .csw files (v1 RLE and v2 Z-RLE) load in real time from the F5 browser, with Play/Stop and tape wear.
- **Added ZX Interface 2 cartridges** — a .rom/.bin of up to 16 KB is plugged into a stock 48K and started, and F1 on such a file tells an IF2 cartridge from a 48K system ROM or an ALF cartridge. A set of 23 cartridges is in [EN-Menu-Machine](EN-Menu-Machine#interface-2-cartridge).
- **Added 630 MHz CPU clock and 1.90/2.00 V core voltage** — a new Overclock step that raises the voltage itself, with matching video timings on HSTX boards and VGA on HSTX at 540 and 630 MHz. 630 MHz and 1.90/2.00 V are not shown in the menu — `storage.nvs` only, see [EN-Menu-Options](EN-Menu-Options).
- **Added network cancel** — Esc during a listing, download or connect in the F5 browser asks whether to cancel it.
- **Added Z80 DMA chip choice** — outside the Next the DMA menu picks a Zilog Z80 DMA or a zxnDMA, each with its own block-length rule; enabling Z80 DMA now applies after a reboot instead of failing silently.
- **Added ZX Evolution BaseConf Pentagon 16-colour mode** — #EFF7 bit 0 now turns on the 16-colour screen (Still Alive and other players).
- **Improved debugger** — Z80N mnemonics, Alt+Space steps over only CALL/RST/DJNZ/block repeats, Shift+Enter runs to the cursor line, changed registers, flags and stack words are highlighted, and the layout grows with the 720-wide and big HDMI modes.
- **Improved SD card access** — Z-Controller and DivSD reads run in the background with smarter read-ahead and a faster INIR transfer, so loading no longer costs frames on TS-Conf, ATM, ZX-Evo and the Next, and NextZXOS file writes no longer drop the frame rate.
- **Improved WiFi on long host names** — host names longer than the ESP-AT limit are resolved on the RP2350, so such downloads no longer fail.
- **Fixed border alignment in 720x576 / 720x480** — border effects now line up with the paper on 48K/128K timings.
- **Fixed SD card read protocol** — data tokens now follow the card's real timing, which fixes TBBLUE.FW boot, Wild Commander video playback and Next titles that read the card directly.
- **Fixed crash enabling Z80 DMA on some memory layouts** — a heap allocation could overwrite resident DMA code and crash at the first DMA command.
- **Fixed UI pages in the big HDMI modes** — the joystick mapping page, the debugger, the ZX keyboard page and the About logo now fit the 800x600 and 1024x768 windows.
- **Fixed Next TurboSound after power-on** — the third AY now exists from a cold boot, so TurboSound music no longer comes out garbled until the first F11.
- **Fixed Next raster effects in titles that stream from the SD card** — a game reading the card inside an interrupt handler no longer loses its next line interrupt (Pogie's parallax background no longer jumps every half second).

---

## v1.0.10

**16 Oct 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.10)

- **Added big HDMI and VGA video modes** — 1024x768 (x4 at 540 MHz, x3), 800x600 (x3, x2), 1280x720 and 1440x576 / 1440x480 (16:9, 50 and 60 Hz) and a 16:9 720x576, each offered only at the CPU clocks that can drive it. See [EN-Menu-Video](EN-Menu-Video#800x600-1024x768-and-the-169-modes).
- **Added 540 MHz overclock** — a new CPU frequency step; PSRAM timing is now correct above 504 MHz, where it used to corrupt memory. See [EN-Menu-Options](EN-Menu-Options).
- **Improved menu, overlays and dialogs in the big modes** — the menu, joystick mapping, debugger, ZX keyboard page, About page, F8 stats, volume box, LED panel, FDD lamp, paused badge and notifications all fit the visible window in 1024x768 x4 and 800x600 x3.
- **Added Video > Screen position** — on Pentagon 128/512/1024 picks which 288 of the 304 visible lines are shown (even, middle or full top border), so effects drawn in the top border lines are no longer cut off. See [EN-Menu-Video](EN-Menu-Video#screen-position).
- **Added Video > Palette preview** — the palette options show their colours before one is picked.
- **Added option descriptions in the menu** — radio and Yes/No options show what each choice does, what it needs and what it turns off, and conflicting options switch each other off with a notice. See [EN-Menu](EN-Menu#the-description-block).
- **Added Pimoroni Pico Plus 2 W images** — `*p2w` firmware for the stock Pico 2 W layout on Murmulator 1/2, Pico DV and Olimex PICO-PC; the Waveshare RP2350B-Plus-W images are renamed `*p2ws`. See [EN-Network](EN-Network#on-chip-wifi-w-modules).
- **Added Olimex PICO-PC and Pico DV with the Waveshare RP2350B-Plus-W** — on-chip WiFi on two more carriers, HSTX video included on PICO-PC.
- **Added ZiFi network interface over on-chip WiFi** — on W boards guest programs that speak ESP8266 AT commands (MRF browser, NedoOS network tools) work through the built-in radio. See [EN-Menu-Network](EN-Menu-Network).
- **Fixed W boards with a radio that does not answer** — the screen comes up and a boot notice says so, instead of the radio retrying with the display dark.
- **Improved debugger** — Alt+Space steps over calls, RST and loops, Shift+Enter runs to the cursor line, changed registers, flags and stack words are highlighted after a step, and the 720-wide modes get more code lines, a wider memory view and a stack view. See [EN-Menu-Debug](EN-Menu-Debug#debugger).
- **Improved Kempston mouse** — Swap buttons has an Auto mode that decides from the first button pressed, and a Sensitivity setting was added. See [EN-Menu-Devices](EN-Menu-Devices#mouse).
- **Improved RZX playback** — recordings made with SPIN and Fuse replay without desync, esxDOS is switched off for the replay, and a recording that refers to an external snapshot finds it by name next to the .rzx or in the same zip. See [EN-RZX](EN-RZX).
- **Improved .pss snapshots** — disk controllers, tape playback, IDE, SD card interfaces and the TS-Conf VDAC2 (FT812) chip are saved and restored, and loading reports mounted media that is missing or has changed. See [EN-PSS](EN-PSS).
- **Fixed fast tape loading after a snapshot or a mid-load switch** — a tape already playing continues from the right block, and tapes with no fast-loadable blocks play in real time instead of stalling.
- **Added Pico-Zx-Player loop count and fade time** — every looping format (VGM, PT2/PT3, STC and other AY formats, MOD/S3M/XM/IT, TFD/TFC/TFE) plays the chosen number of loops and fades out; L and F change them while a track plays. See [EN-Pico-Zx-Player](EN-Pico-Zx-Player#loops-and-fade).
- **Improved Scorpion GMX, ATM-Turbo and TS-Conf rendering speed** — GMX lines are no longer drawn twice, EGA and text modes render faster, and TS-Conf can render lines on both cores.
- **Improved free memory** — on boards with QSPI PSRAM most ZX pages move to PSRAM and give their SRAM to the framebuffer, and Memory Info shows the guest RAM.
- **Fixed enabling Z80 DMA or MB-02+ from the menu** — the machine no longer crashes right after the switch.
- **Fixed reboot from a Web catalog launch** — a launch that needs a machine-layout reboot no longer crashes instead of rebooting.
- **Fixed ZERO2 UART console with MIDI and the PCM DAC** — the console, MIDI and the DAC no longer fight over the same pins.

---

## v1.0.9

**9 October 2026** · [release page](https://github.com/drewpo28/pico-speccy/releases/tag/v1.0.9)

- **Added ZX Evolution BaseConf** — new "BaseConf (EVO Reset Service)" machine under *Machine → ZX Evolution* with the full Evo ROM set, 3.5/7/14 MHz, the Magic (NMI) menu, ERS virtual floppies, EvoProfROM with NEMO IDE and Gluk CMOS, and an Alt+F11 menu for EVO Reset Service / TR-DOS / 128K / 48K. *Machine → TS-Conf* is now *ZX Evolution*; the TS-Conf settings moved to *TS-Conf options*. See [EN-Menu-Machine](EN-Menu-Machine#zx-evolution).
- **Added ZX Evolution raster selection** — BaseConf can run on the Pentagon, 60 Hz, 48K or 128K raster (with 48K/128K contention); pick it in *BaseConf options* or cycle it with Scroll Lock.
- **Added ScorpEvo** — the ZX-Evo Scorpion configuration (ZS-1024 Turbo+ with ProfROM 4.44s) as a new romset under *Machine → ZX Evolution*, on the Pentagon raster with its own Gluk clock.
- **Fixed ZX-Evo disk loading** — TR-DOS disks under EvoProfROM load about 10x faster, and virtual disks mounted on A:/B: no longer give "Disc error" or lose their mount after F11.
- **Fixed ZX-Evo EvoProfROM and Magic menu** — TR-DOS from the 128 menu no longer drops into the Shadow Monitor, the Magic menu returns correctly, "CMOS checksum error" is gone, fast tape load works in the ERS 48 BASIC, and the 80x25 one-page text mode renders.
- **Improved ATM and ZX-Evo speed** — EGA, 640x200 and text modes use the fast memory path and render line by line, taking Dune II from ~35 to ~49 FPS; ATM overlays are flattened into PSRAM so the machines run with a big GM.DLS bank installed.
- **Fixed ZX-Evo timing** — interrupts are taken in the right frame and early port handlers add their full I/O cycle, so cycle-exact border demos such as Across the Edge render straight.
- **Added .pss single-file snapshots** — quick slots save the machine state together with its settings, mounted disks, tape and joystick profile in one file, covering 48K/128K/+2/+3/Pentagon, Scorpion, Profi, ALF, General Sound/NeoGS, DivMMC and Murmuzavr RAM; `.pss` opens from F2, F5 and *Load from file*. See [EN-PSS](EN-PSS).
- **Added .pss conversion and snapshot info** — F5 in the browser converts a `.pss` to `.szx`, `.z80` or `.sna`, and F1 Info shows the machine, settings and mounted media of `.pss`, `.szx` and `.rzx` files.
- **Improved quick-slot names** — a new quick slot is named after the snapshot, tape or disk last started instead of a generic name.
- **Added RZX playback** — `.rzx` recordings play from every snapshot entry point, with a progress banner, a loop option, *Stop RZX playback* in the Snapshots menu, and a clear message naming the likely ROM/machine mismatch when a recording desyncs. See [EN-RZX](EN-RZX).
- **Improved RZX compatibility** — SPIN and Fuse recordings follow their own interrupt rule, Spectaculator recordings use its own interrupt timing and the original Z80's LD A,R interrupt quirk (Running Man, Toyota Celica and other +2A/+3 recordings now play to the end), +2A/+3 recordings use the correct 32 T interrupt, external and sibling snapshots are found beside the `.rzx` or inside its ZIP, and a recording that needs a machine switch resumes correctly.
- **Fixed .z80 snapshot loading** — compressed `.z80` snapshots whose memory block ends in a lone ED byte no longer load with later memory pages corrupted (this also fixed RZX recordings such as Snooker 3D and Stock Car Championship).
- **Added RZX Archive to the Web catalog** — about 4000 recordings from The RZX Archive can be browsed and launched directly. See [EN-Web-Archives](EN-Web-Archives).
- **Improved Web catalog quick start** — launching an entry already downloaded this session reuses the file instead of downloading it again.
- **Added joystick profiles** — named profiles in 16 slots hold the joystick type and the full pad map; use, edit, rename and delete them from *Joystick → Profile*, and snapshots offer to save a profile they carry. See [EN-Menu-Joystick](EN-Menu-Joystick#profile).
- **Fixed joystick keys typing into the menu** — pad buttons mapped to ZX keys and cursor-as-joystick no longer type characters or jump around in the file browser and text fields.
- **Added Fast Menu (Alt+F7)** — a popup for quickly switching machine, config profile, joystick profile, devices, video, audio and CPU speed; the Alt+F6 Disk menu and the Ctrl+Alt+Home/End video-mode hotkeys are retired. See [EN-Hot-keys](EN-Hot-keys#fast-menu-altf7).
- **Added Pentagon 16col fast rendering** — 16-colour mode renders line by line on the fast memory path and suspends Gigascreen while active, making 16col titles noticeably faster.
- **Added TS-Conf VDAC2 (FT812) video** — the VDAC2 board renders FT812 display lists (ZUMA, R-Type VDAC2) and plays MJPEG AVI video in Wild Commander's FTVIEW, with an adaptive palette and smooth scaling options. See [EN-Menu-Machine](EN-Menu-Machine#vdac2-ft812--beta).
- **Improved VDAC2 performance** — a pre-scaled bitmap cache, faster blitting and paced coprocessor work raise frame rates and remove frame-time spikes; the video player keeps colours right across scene cuts and no longer stalls on slow feeds.
- **Fixed TS-Conf palette glitches** — demos and video players that rewrite the whole palette every frame (TGV video, Ppal, Keftale, RUNNINGM) no longer flash "negative" frames, with V-Sync on or off.
- **Fixed TS-Conf SD streaming** — Wild Commander's DMA sector reader no longer hangs on multi-block reads, so TGV video and other DMA loaders start.
- **Changed default TR-DOS ROM to 5.04T** — it is now selectable and the default, saving PSRAM; existing selections are kept.
- **Added LED indicator panel** — an option to draw the indicators on a solid panel beside the stats box, readable in modes with a thin or missing border. See [EN-Menu-Interface](EN-Menu-Interface#led-indicators).
- **Improved notifications in Profi DS80** — top-border messages now appear in DS80 mode instead of a blocking box.
- **Fixed General Sound and NeoGS detection** — Dune II and similar probes find the card on both classic GS and NeoGS without breaking Z-Player, TheLink or FH1.
- **Fixed ZX-UNO UART status** — the `#C7` status register reports receive/transmit-busy in the hardware bit layout, so BridgeZX and other ZX-Uno network tools connect.
- **Improved WiFi/network memory use** — the ZiFi receive buffer is sized to what the link is doing, freeing heap when no transfer is running.
- **Improved text file viewer** — text-like files are recognised by content and displayed in CP866, CP1251 or UTF-8.
- **Fixed Windows builds** — the firmware now links when built on a Windows host.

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
