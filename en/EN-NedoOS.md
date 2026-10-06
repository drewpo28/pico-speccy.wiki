# NedoOS on the ATM-Turbo and ZX Evolution

← [EN-Menu-Machine](EN-Menu-Machine#atm-turbo)

[NedoOS](http://nedoos.ru/) is a multitasking OS for the ATM-Turbo, ZX-Evo and
compatibles. It comes with its own file manager (`nv`), a command line (`cmd`),
and bundled games and demos. The emulator runs it on the ATM-Turbo 2+, the
ATM-Turbo 3 and ZX Evolution **BaseConf**, where it reaches **the board's own SD
card** through the Z-Controller as drive `M:`.

The distribution is on [nedoos.ru](http://nedoos.ru/):
<http://nedoos.ru/images/release.zip>.

**You need firmware 1.0.8** for the ATM-Turbo and **1.0.9** (in development, see
[EN-Change-History](EN-Change-History#v109)) for ZX Evolution BaseConf.

## Boot disks

The official NedoOS r2698 SD kernels do not run in the emulator, so this wiki
hosts two rebuilt disks. **They are unofficial builds.**

| File | Machine | What changed |
|---|---|---|
| [osatm2sd_pico-speccy.trd](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/osatm2sd_pico-speccy.trd) | `ATM-Turbo 2+ (BIOS 1.07.13)` or `ATM-Turbo 2+ (xBIOS 1.37)`, 1 MB | the ATM2 kernel with the Z-Controller SD driver turned on; the official ATM2 build compiles it out |
| [osatm3sd_pico-speccy.trd](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/osatm3sd_pico-speccy.trd) | `ATM-Turbo 3 (BIOS 1.07.13EC)` or `ATM-Turbo 3 (xBIOS 1.37)`, 4 MB | the official `osatm3sd` rebuilt without the Wiznet network driver and with the user-kernel template moved (details below) |

Each disk holds two files, a BASIC loader `boot` and the kernel `nedoos`:

```
10 CLEAR 24575: RANDOMIZE USR 15619: REM : LOAD "nedoos" CODE
20 RANDOMIZE USR 24576
```

The ATM2 kernel reaches the Z-Controller at ports `#57` / `#8057`. A real ATM2
has no such controller, so `osatm2sd` is only useful in the emulator.

## What goes on the SD card

NedoOS gets the **whole** SD card of the board, the same card that holds the
emulator's own files. There is no separate image for it.

1. Format the card as **FAT32**. NedoOS's FatFs handles FAT12/16/32 only, so it
   cannot read exFAT.
2. Unpack `release.zip` **into the root of the card**, so that you get
   `/bin/term.com` and not `/release/bin/term.com`. The root then holds `bin/`,
   `doc/`, `ini/`, `nedogame/`, `nedodemo/` and `downloads/`.
3. You can keep the `*.$C` kernel files from the archive: the kernel loads from
   the floppy anyway.

The stock `bin/autoexec.bat` starts `nv` in the `nedogame` folder.

## Emulator settings

1. **Machine → ATM-Turbo**: pick a 2+ option for `osatm2sd` or a 3 option for
   `osatm3sd`. The row only appears in VGA/HDMI builds on a module with at
   least 1 MB of QSPI (butter) PSRAM. The ATM-Turbo 3 needs 4 MB of PSRAM, and
   the board reboots the first time you switch to it.
2. **Devices → Z-Controller → `Yes`**.
3. **Devices → IDE / HDD**: no image is needed. Choosing an ATM-Turbo 2+/3 sets
   the scheme to `ATM` by itself, and with no image mounted the guest sees no
   controller.
4. Optionally, **Devices → CMOS + NVRAM → `Yes`** gives NedoOS a clock.

## Booting

1. Put the disk in drive **A** (*Devices → Betadisk → Drives A-D*, or the file
   browser on **F5**).
2. Press **Alt+F11 → `TR-DOS`**. TR-DOS types `RUN` by itself, and `boot` loads
   the kernel.
3. The kernel reports `Drive M mounted`, runs `autoexec.bat` and opens `nv`.

If only drives A–D get mounted, or you see `term.com not found`, check three
things: the Z-Controller is on, the card is FAT32, and `bin/` is in the root of
the card.

## ZX Evolution (BaseConf)

BaseConf needs no rebuilt disk: the distribution ships a ready ZX-Evo kernel,
`sd_boot.$C`, which loads from the SD card out of the EVO Reset Service firmware.

1. Prepare the card as above: FAT32, `release.zip` unpacked into the root,
   `sd_boot.$C` in the card's root.
2. **Machine → ZX Evolution → `BaseConf`**. The Z-Controller turns on by itself.
3. **Alt+F11 → `EVO Reset Service`** opens the ERS menu. Pick `sd_boot.$C` in its
   SD-card file browser.
4. The kernel mounts the card as `M:` and runs `autoexec.bat`.

The Evo kernel reads the keyboard from the AVR controller's scancode log rather
than from the ports, as on the real board — the emulator provides that log on
BaseConf too. Installing it on a real ZX-Evo is shown in the video
["Установка NedoOS и TASIS на ZX-Evo"](https://youtu.be/ROdLwQdU_-E) (in Russian).

## Notes

- **Memory.** On the ATM-Turbo 2+, NedoOS has 64 pages of 16 KB (1 MB); on the
  ATM-Turbo 3 it has 192. Golden Axe from `nedogame` needs 62 pages and does
  not fit in 1 MB, so run it on the ATM-Turbo 3.
- `mem` and `ps` in `cmd` list the free pages and the running tasks.
- **Why the ATM3 kernel is rebuilt.** In the official r2698 (`osatm3sd`, and
  also `atm3`, `atm3hd` and `pe26sd`) the user-kernel template sits at `#3A00`,
  on top of FatFs's path buffer. `term.com` then overwrites the `#0005` entry
  of every new program, and the system hangs after `Drive A–D mounted`. The bug
  is in NedoOS itself and should show up on a real ATM3 as well. The
  pico-speccy build moves the template to `#3100`.
- **Without SD.** The official `osatm2hd` / `osatm2hm` expect the system on `E:`,
  which is IDE: set *IDE / HDD → ATM* and mount a FAT `.hdf` / `.vhd` image with
  the distribution unpacked on it (see [EN-Disk-Images](EN-Disk-Images)).
  `osatm2.trd` keeps the whole system on the floppy.
- The `*esp` variants are built for their own ESP wiring and most likely will
  not work with the emulator's ZiFi. `sd_boot.$C` is the ZX-Evo BaseConf
  kernel, see above.

## Links

- [nedoos.ru](http://nedoos.ru/): the NedoOS site — distribution, articles, videos
- [EN-Menu-Machine → ZX Evolution](EN-Menu-Machine#baseconf): BaseConf and EVO Reset Service
- [EN-Menu-Machine → ATM-Turbo](EN-Menu-Machine#atm-turbo): machine options, Reset to…, CP/M
- [EN-Menu-Devices → Z-Controller](EN-Menu-Devices#z-controller)

---

[Русский](NedoOS)
