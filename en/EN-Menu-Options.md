# Options

← [EN-Menu](EN-Menu)

Machine and firmware preferences. Everything about the look of the UI, hot keys
and indication moved to [EN-Menu-Interface](EN-Menu-Interface).

| Row | Values | Applied |
|---|---|---|
| **Board** › | submenu, only in the universal `UVp2` / `UVp2w` images (since 1.1.6), see [Board](#board) | reboot |
| **Overclock** › | submenu | reboot |
| **Interface** › | submenu, see [EN-Menu-Interface](EN-Menu-Interface) | live |
| **Config profiles** | 40 slots (needs SD) | loading one reboots |
| **Preferred machine** | `Spectrum 48K` … `Scorpion`, `Last used` | persist only |
| **Preferred rom** › | submenu | persist only |
| **ALU timing** | `Early`, `Late` | live |
| **48K Issue 2** | `Yes` / `No` | persist only |
| **Replace ZX rom** › | submenu (needs SD) | immediate (flash write) |
| **Update firmware** | action | reboots into USB mode |

## Board

*Since 1.1.6.* Only in the universal `UVp2` / `UVp2w` images (see
[EN-Firmware](EN-Firmware#universal-images-uvp2--uvp2w)) — which board the firmware
drives. The pick is written into the firmware's own flash and takes effect after a
reboot.

| Entry | What it does |
|---|---|
| `Autodetect (SD card)` | the SD card tells the board on every cold boot (default) |
| `Murmulator 1.x`, `Murmulator 2.0`, `Olimex PICO-PC`, `Pimoroni Pico DV` | this board, no probing |
| `Waveshare RP2350-PiZero`, `Olimex RP2350pc` | `UVp2` only |
| `Module: autodetect (radio)`, `Module: Pico 2 W / Plus 2 W`, `Module: Waveshare B-Plus-W` | `UVp2w` only: which WiFi module sits on the board (found by probing its radio by default) |

The board and module in use are shown in the *Firmware* line of *Help → Hardware info*.

## Overclock

> ⚠ Overclocking can stop the board from booting.

| Row | Values |
|---|---|
| **CPU frequency** | `252 MHz`, `378 MHz`, `504 MHz`, `540 MHz` (`630 MHz` — through `storage.nvs` only, see below) |
| **Core voltage** | `1.15 V` … `1.80 V` (11 steps; `1.90 V` and `2.00 V` — through `storage.nvs` only) |
| **Flash frequency** | `33`, `66`, `84`, `100`, `133`, `166 MHz` |
| **PSRAM frequency** | `66`, `84`, `100`, `133`, `166 MHz` |
| **SD card high speed (CMD6)** | `Yes` / `No` (default `Yes`) |

The first four values are read **once at start**, so changes need a reboot.

Since 1.1.8 the **Flash frequency** and **PSRAM frequency** rows show the clock the chip
really gets (SCK). The stored value is a limit, and the RP2350 divides its system clock by
a whole number, so the SCK depends on the CPU clock picked above: at 504 MHz the `100`
limit gives 84 MHz, at 378 MHz the `84` limit gives 75.6 MHz. Limits that give the same
SCK are one row. **Alt+F1** and *Help → Chip Info* add the running SCK to the flash size
and the PSRAM line.

**SD card high speed (CMD6)** (*since 1.1.4*) applies live to the
mounted card: the PIO SD path switches to high speed (up to ~47 MHz), but only if
the card passes a CRC16 self-test — otherwise it stays at the default speed. `No` is
for a card that misbehaves in a way the test does not catch.

Rules of thumb: 504 MHz is what the emulated GS-Z80 needs to sustain 24 MHz; at
378 MHz it is worth clocking NeoGS down instead (see
[EN-Menu-Audio](EN-Menu-Audio)). **378 MHz is also the only clock at which the
90/75 Hz video modes exist** (see [EN-Menu-Video](EN-Menu-Video)): at any other
clock they are not listed at all. **TS-Conf** wants the opposite — `504 MHz`,
`Flash frequency` `166 MHz` and `Core voltage` from `1.60 V` upwards (per chip),
see [EN-Menu-Machine](EN-Menu-Machine).

`540 MHz` is new in 1.0.10 (VGA/HDMI builds). Picking it raises *Core voltage*
to `1.80 V` by itself — at lower voltages SRAM was corrupted under heavy TS-Conf
scenes; you may lower it again afterwards. On HDMI the standard video modes switch
to 27 MHz pixel-clock timings there, and `1024x768` runs at 59 Hz. Since 1.1.0
the HSTX VGA output takes 540 MHz as well — the old "540 MHz is
HDMI only on this board" refusal is gone. Which video modes exist at which clock
is listed in [EN-Menu-Video](EN-Menu-Video).

**630 MHz and the 1.90 / 2.00 V steps are not offered in the menu** (1.1.0, in
development): 630 MHz is **not proven on hardware** at any voltage — an experiment
at your own risk. The clock exists only in the PIO HDMI/VGA builds without
PIO-USB and is set by editing the settings file on the SD card,
`/.config/pico-speccy/<version>/<board>/storage.nvs` (`key=value` lines):

```ini
cpu_mhz=630
vreq_voltage=1_90
```

(`vreq_voltage=2_00` for 2.00 V.) Set **both lines**: editing the file does not
raise the voltage by itself the way picking a clock in the menu does. While such a value is in force the menu
row shows it ticked and you can step off it to a regular one — but once off, the
menu offers no way back to it. If the board will not start at 630 MHz, do a
factory reset by holding **R** at power-on.

Higher flash and PSRAM frequencies raise the risk
that the board will not come up; the way back is *Reset → Reset to defaults*, or
a factory reset by holding **R** at power-on.

## Config profiles

40 named slots, each holding a complete set of settings. The row's value pane **is**
the slot list, so picking a profile is one keypress from here.

| Key | Action |
|---|---|
| **Enter**, **F3** | load the profile (after a confirmation) and reboot |
| **F4** | save the current settings into the slot |
| **F6** | rename |
| **F8** | remove |

What to know:

* **A profile is a full copy of the configuration**, not a set of preferences: the
  mounted tape, disks and IDE images and the browser paths are all in it. It is
  "put me back where I was".
* **Loading one always reboots the board**: most of the configuration is read once
  at start. Staged menu edits are discarded.
* **Saving records the APPLIED settings.** With uncommitted edits pending the menu
  warns first: "Unapplied changes are NOT saved. Save the applied settings?"
* Slots live in `/.config/pico-speccy/<board>/profiles/` — **per board, but not per
  firmware version**: a profile survives an update, while carrying one across board
  families could drag in a configuration that does not fit.
* The profile name lives **inside the file**, so renaming moves nothing in the
  filesystem and names have no charset rules.
* A profile written by an older firmware is safe to read: missing keys fall back to
  the compiled-in defaults, unknown ones are ignored.

Profiles replace the old *Reset → Save my settings / Load my settings* and the
`default.nvs` file. The consequence, accepted deliberately: settings are stored
**per firmware version**, so after an update the firmware comes up on factory
defaults and you load a profile once. The **Hold M** boot key ("revert to my
Default") is gone with `default.nvs`; **Hold R** (factory reset; since 1.1.6 also **Hold Del**, with no confirmation)
and **Hold S** (the built-in game) remain.

## Preferred machine / Preferred rom

What a cold boot loads. `Last used` defers to whatever was running last, and it
is also the fallback when a stored pick is unavailable.

**Preferred rom** is its own level: a default ROM per machine (48K, 128K,
Pentagon 128/512/1024, Scorpion). The 48K list includes `TC2048`, `TC2068` and `48K (Gama 89)`,
the 128K list `+3`, `+3 IDEDOS` and `+3 DivIDE`, the Scorpion list
`ZS-1024 + ProfROM`.

## ALU timing, 48K Issue 2

* **ALU timing** — `Early` / `Late`: when the [ULA](https://sinclair.wiki.zxnet.co.uk/wiki/The_Spectrum_ULA) samples attributes; it matters
  for multicolour effects written for a particular revision.
* **48K Issue 2** — the [keyboard-port](https://sinclair.wiki.zxnet.co.uk/wiki/Keyboard) behaviour of early 48K machines (Issue 2 vs
  Issue 3); some old games read bits 5/6 differently.
The *Frameskip* row was removed in 1.1.4 — *Video → Frame skip* replaces it, see
[EN-Menu-Video](EN-Menu-Video#frame-skip).

## Replace ZX rom

Flashes custom ROMs from the SD card into dedicated slots. One row per slot:

| Row | Slot |
|---|---|
| **Custom 48K** | ROM for *Machine → Spectrum → Custom 48K* |
| **Custom 128K** | ROM for *Machine → Spectrum → Custom 128K*, and for *Pentagon → Custom* |
| **Custom Pentagon** | writes the same image as "Custom 128K" |
| **Custom ALF** | the ALF TV GAME machine ROM |
| **ALF cartridge** | an ALF cartridge (up to 1 MB) |
| **TR-DOS** | ROM for *Devices → Betadisk → TR-DOS ROM → Custom* |
| **Pentagon bank #0** | Pentagon bank 0 |
| **Pentagon bank #1** | Pentagon bank 1 |

The action runs immediately and writes to flash; the file is picked through the
"Select ROM file" window.

## Update firmware

Reboots the board into USB firmware update mode (BOOTSEL). After confirming
"Reboot into USB firmware update mode?" the board appears as a drive to copy a
`.uf2` onto.

---

## Links

- [ROM images](https://sinclair.wiki.zxnet.co.uk/wiki/ROM_images) — ROMs for the machines and peripherals, with checksums
- [The Spectrum ULA](https://sinclair.wiki.zxnet.co.uk/wiki/The_Spectrum_ULA) — the chip behind `ALU timing`
- [Keyboard](https://sinclair.wiki.zxnet.co.uk/wiki/Keyboard) — the key matrix and the Issue 2 / Issue 3 difference

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
