# Firmware: which .uf2 to flash (4 MB and 16 MB)

← [Home](Home)

Prebuilt firmware is on the
[Releases](https://github.com/drewpo28/pico-speccy/releases) page. A file name is
built like this:

```
<board>-speccy-<output>[-4MB|-16MB]-<version>.uf2
```

* **board** — carrier + module: `m1p2`, `m2p2`, `PCp2`, `DVp2`, `z0p2`, `PC2p2` (since 1.1.4), and with
  the WiFi modules `…p2w` (Raspberry Pi Pico 2 W / Pimoroni Pico Plus 2 W) and `…p2ws` (Waveshare
  RP2350B-Plus-W); `UVp2` / `UVp2w` are universal images for several boards (since
  1.1.6, see [below](#universal-images-uvp2--uvp2w));
* **output** — `VGA-HDMI`, `VGA-HDMI-HSTX`, `TV-SOFT`, `ILI9341`, `ST7789`,
  `VGA-HDMI-PIOUSB` (video outputs: [EN-Menu-Video](EN-Menu-Video));
* **`-16MB`** — the image for a module with **16 MB of flash** (from **1.1.1**;
  1.1.0 and older had one image per board); since 1.1.6 the release marks the 4 MB
  image `-4MB`, before it had no mark.

**What the release holds.** Since 1.1.6 the release page carries only the
universal VGA/HDMI images — [`UVp2` and `UVp2w`](#universal-images-uvp2--uvp2w),
4 and 16 MB each — and TFT/TV for Murmulator 1.x / 2.0 (`m1p2` / `m2p2` `-ILI9341-`,
`-ST7789-`, `-TV-SOFT-`). The per-board images from the tables below (`PCp2`, `DVp2`,
`z0p2`, `PC2p2`, `…p2w`, `…p2ws`, `-HSTX`, `-PIOUSB`) are no longer released — they come
only from source (the build options are in the
[README](https://github.com/drewpo28/pico-speccy#readme)) or on request. The last
per-board images published are in the 1.1.5 release.

![Which image to flash: 4 MB, 16 MB, W module](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/firmware/flash-4mb-16mb-en.svg)

## Two flash types

Every board without WiFi ships in two variants:

| Module | Flash | Image |
|---|---|---|
| Raspberry Pi Pico 2, Waveshare RP2350-PiZero | 4 MB | plain: `UVp2-speccy-VGA-HDMI-4MB-<ver>.uf2` |
| Pimoroni Pico Plus 2 | 16 MB | `-16MB`: `UVp2-speccy-VGA-HDMI-16MB-<ver>.uf2` |
| Raspberry Pi Pico 2 W (since 1.1.4) | 4 MB | plain: `UVp2w-speccy-VGA-HDMI-4MB-<ver>.uf2` |
| Pimoroni Pico Plus 2 W | 16 MB | `-16MB`: `UVp2w-speccy-VGA-HDMI-16MB-<ver>.uf2` |
| Waveshare RP2350B-Plus-W | 16 MB | `-16MB` **only**: `UVp2w-speccy-VGA-HDMI-16MB-<ver>.uf2` |

(Releases before 1.1.6: the same with the board's name instead of `UVp2`, e.g.
`DVp2-speccy-VGA-HDMI-16MB-<ver>.uf2`; the plain image had no `-4MB`.)

* A **`-16MB` image does not fit a 4 MB module** — do not flash it there.
* The plain (4 MB) image runs on a 16 MB module, but without the extras of the
  `-16MB` one (below) — take `-16MB`.
* Since 1.1.4 `*p2w` also comes as a 4 MB image, for a plain Raspberry Pi Pico 2 W
  (not supported before 1.1.4). `*p2w` and `*p2ws` are **not interchangeable** — the
  two modules wire the radio, audio and LED to different pins (see
  [EN-Network](EN-Network)).

*Help → Board info* shows how much flash the module has (see
[EN-Menu-Help](EN-Menu-Help)).

### Only in the -16MB image

| | 4 MB | 16 MB |
|---|---|---|
| YRW801 ROM (2 MB) for the [ZXM-MoonSound](EN-Menu-Audio#zxm-moonsound-opl4) | from the SD card: `/pico-speccy/roms/yrw801.rom` | built into flash |
| GM.DLS bank for [DLS Wavetable](EN-MIDI) | from the SD card only (`gm_bank.bin`) | built in, the `Built-in GM.DLS` row, works with no card; your own bank from the card still works |
| Flash region for your own GM.DLS bank | ≈ 1.7 MB | ≈ 14 MB |
| [PK Hobbit](EN-Hobbit): the `Hobbit (TR-DOS 5.03)` romset | no | yes |
| [eLeMeNt ZX](EN-eLeMeNt-ZX) (since 1.1.4) | no | yes |
| Scorpion `ZS-1024 + ProfROM` and ZX Evolution `ScorpEvo` (since 1.1.8) | no | yes |
| [Spec256](EN-Spec256) games (since 1.1.8) | no | yes |

Everything else — machines, video, sound — is the same in both images. The
[Camputers Lynx](EN-Lynx) (since 1.1.8) is in both.

## Per board

| Board (carrier + module) | Chip | Images |
|---|---|---|
| Murmulator 1.x + Pi Pico 2 | RP2350A | `m1p2-speccy-VGA-HDMI-<ver>.uf2`, `-TV-SOFT-`, `-ILI9341-`, `-ST7789-` |
| Murmulator 2.0 + Pi Pico 2 | RP2350A | `m2p2-speccy-VGA-HDMI-<ver>.uf2`, `-VGA-HDMI-HSTX-`, `-TV-SOFT-`, `-ILI9341-`, `-ST7789-` |
| Olimex RP2040-PICO-PC + Pi Pico 2 | RP2350A | `PCp2-speccy-VGA-HDMI-<ver>.uf2`, `-VGA-HDMI-HSTX-` |
| Pimoroni Pico DV Demo Base + Pi Pico 2 / Pico Plus 2 | RP2350A / RP2350B | `DVp2-speccy-VGA-HDMI-<ver>.uf2` |
| Waveshare RP2350-PiZero | RP2350B | `z0p2-speccy-VGA-HDMI-<ver>.uf2`, `-VGA-HDMI-PIOUSB-` |
| Olimex RP2350pc (since 1.1.4) | RP2350B, 16 MB flash, 8 MB PSRAM | `PC2p2-speccy-VGA-HDMI-HSTX-16MB-<ver>.uf2` **only** |
| Murmulator 1.x / 2.0, Pico DV, PICO-PC + Pimoroni Pico Plus 2 W | RP2350B + CYW43439 | `m1p2w-` / `m2p2w-` / `DVp2w-` / `PCp2w-speccy-VGA-HDMI-16MB-<ver>.uf2` (`m2p2w` and `PCp2w` also `-VGA-HDMI-HSTX-16MB-`) |
| the same + Waveshare RP2350B-Plus-W | RP2350B + CYW43439 | `m1p2ws-` / `m2p2ws-` / `DVp2ws-` / `PCp2ws-speccy-VGA-HDMI-16MB-<ver>.uf2` (`m2p2ws` and `PCp2ws` also `-VGA-HDMI-HSTX-16MB-`) |

On the boards without WiFi every image in the table has a twin with `-16MB`
before the version. (In 1.1.2 `z0p2` had only the `-16MB` image; from 1.1.3 there is a
4 MB one again.)

The exception is the **Olimex RP2350pc** (`PC2p2`): the flash is on the board itself
(16 MB) and its HDMI is wired so that only HSTX can drive it, so it has a single
image — `-VGA-HDMI-HSTX-16MB-`; there is no VGA. Audio is the ES8311 codec (I2S) or
PWM on GP26/27, ZiFi sits on the UEXT1 or UEXT2 connector. The build is ported from
[Nicolae Muntean's fork](https://github.com/nicolaebizi/OLIMEXRP2350PC-speccy-1.1.3):
the fork's author checked it on hardware, this build has not been checked on
hardware yet.

## Universal images UVp2 / UVp2w

*Since 1.1.6.* One firmware for several boards — the board is found
at boot, so there is no file to pick per carrier:

| Image | Boards | Files |
|---|---|---|
| `UVp2` | Murmulator 1.x / 2.0, Olimex PICO-PC, Pico DV, Waveshare RP2350-PiZero, Olimex RP2350pc — with a module **without** WiFi | `UVp2-speccy-VGA-HDMI-<ver>.uf2`, `-16MB-` |
| `UVp2w` | Murmulator 1.x / 2.0, Olimex PICO-PC, Pico DV — with a Pico 2 W, Pico Plus 2 W or Waveshare RP2350B-Plus-W module | `UVp2w-speccy-VGA-HDMI-<ver>.uf2`, `-16MB-` |

* **How the board is found.** On every cold boot the firmware probes for the SD card
  on each board's pins — the one that answers is the board, and it is remembered.
  Without a card the last board found is used, and before there was one, Murmulator 2.0
  (there may be no picture: insert a card at least for the first start). In `UVp2w` the
  module (Pico 2 W or Waveshare) is found by its radio chip's reply.
* **To pick by hand** — *Options → Board* (see [EN-Menu-Options](EN-Menu-Options#board)):
  the chosen board is written into the firmware and no longer probed.
* **HDMI and VGA** run on HSTX on Murmulator 2.0 and PICO-PC, on PIO elsewhere. The
  TV and TFT builds are not among the universal ones — they stay separate files.
* **The second USB on the Waveshare RP2350-PiZero** (PIO-USB, port J2) — since 1.1.7
  in the 16 MB `UVp2`; the 4 MB `UVp2` and `UVp2w` do not have it (for those there is
  the separate `z0p2-…-PIOUSB` image, from source or on request).
* **Settings are shared with the board's own image**: the settings folder is named
  after the board (`m2p2`, `DVp2`, …), so switching between the per-board and the
  universal image keeps your profiles.
* *Help → Hardware info* shows the board in use in its *Firmware* line.

Tested on hardware: Murmulator 1.x, Murmulator 2.0 (HDMI on HSTX), Pico DV and the
Waveshare module detection; PICO-PC, PiZero, RP2350pc, VGA on HSTX and WiFi/audio in
`UVp2w` are not tested yet.

## Flashing

1. Hold **BOOTSEL** on the module and plug it into the computer over USB — an
   `RP2350` drive appears.
2. Copy the `.uf2` onto it. The module reboots by itself.

The settings (`storage.nvs`) and the SD card files survive a reflash. A GM.DLS
bank written to flash is reinstalled from the card after a firmware update (see
[EN-MIDI](EN-MIDI#where-the-bank-lives)).

---

## Links

- [Releases](https://github.com/drewpo28/pico-speccy/releases) — prebuilt firmware
- [Project README](https://github.com/drewpo28/pico-speccy#readme) — build options, including `-DFLASH_16MB=ON`
- [Pimoroni Pico Plus 2](https://shop.pimoroni.com/products/pimoroni-pico-plus-2) — RP2350B module with 16 MB flash and 8 MB PSRAM
- [EN-Change-History](EN-Change-History#v111) — when the 4 MB / 16 MB split arrived

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
