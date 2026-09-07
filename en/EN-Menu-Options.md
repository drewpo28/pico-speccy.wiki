# Options

← [EN-Menu](EN-Menu)

Machine and firmware preferences. Everything about the look of the UI, hot keys
and indication moved to [EN-Menu-Interface](EN-Menu-Interface).

| Row | Values | Applied |
|---|---|---|
| **Overclock** › | submenu | reboot |
| **Preferred machine** | `Spectrum 48K` … `Scorpion`, `Last used` | persist only |
| **Preferred rom** › | submenu | persist only |
| **ALU timing** | `Early`, `Late` | live |
| **48K Issue 2** | `Yes` / `No` | persist only |
| **Frameskip** | `Off`, `1000`, `2000`, `3000` | persist only |
| **Replace ZX rom** › | submenu (needs SD) | immediate (flash write) |
| **Update firmware** | action | reboots into USB mode |

## Overclock

> ⚠ Overclocking can stop the board from booting.

| Row | Values |
|---|---|
| **CPU frequency** | `252 MHz`, `378 MHz`, `504 MHz` |
| **Core voltage** | `1.15 V` … `1.80 V` (11 steps) |
| **Flash frequency** | `33`, `66`, `84`, `100`, `133`, `166 MHz` |
| **PSRAM frequency** | `66`, `84`, `100`, `133`, `166 MHz` |

All four values are read **once at start**, so changes need a reboot.

Rules of thumb: 504 MHz is what the emulated GS-Z80 needs to sustain 24 MHz; at
378 MHz it is worth clocking NeoGS down instead (see
[EN-Menu-Audio](EN-Menu-Audio)). Higher flash and PSRAM frequencies raise the risk
that the board will not come up; the way back is *Reset → Reset to defaults*, or
a factory reset by holding **R** at power-on.

## Preferred machine / Preferred rom

What a cold boot loads. `Last used` defers to whatever was running last, and it
is also the fallback when a stored pick is unavailable.

**Preferred rom** is its own level: a default ROM per machine (48K, 128K,
Pentagon 128/512/1024, Scorpion). The 128K list includes `+3` and `+3 (IDEDOS)`,
the Scorpion list `ZS-1024 + ProfROM`.

## ALU timing, 48K Issue 2, Frameskip

* **ALU timing** — `Early` / `Late`: when the [ULA](https://sinclair.wiki.zxnet.co.uk/wiki/The_Spectrum_ULA) samples attributes; it matters
  for multicolour effects written for a particular revision.
* **48K Issue 2** — the [keyboard-port](https://sinclair.wiki.zxnet.co.uk/wiki/Keyboard) behaviour of early 48K machines (Issue 2 vs
  Issue 3); some old games read bits 5/6 differently.
* **Frameskip** — throttling in microseconds, to give the firmware time on
  tight configurations.

## Replace ZX rom

Flashes custom ROMs from the SD card into dedicated slots. One row per slot:

| Row | Slot |
|---|---|
| **Custom 48K** | ROM for *Machine → Spectrum 48K → Custom* |
| **Custom 128K** | ROM for *Spectrum 128K → Custom* |
| **Custom Pentagon** | ROM for *Pentagon → Custom* |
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
