# Help

← [EN-Menu](EN-Menu)

A read-only branch: help pages and diagnostics. **F1** opens the menu, **Alt+F1**
jumps straight to the hardware information.

Any page closes with **Enter**, **Esc**, **F1** or **←**.

| Row | What it shows |
|---|---|
| **Hot keys** | the current hot key bindings — see [EN-Hot-keys](EN-Hot-keys) |
| **Remap hot keys** | how remapping works (the editing itself is in [EN-Menu-Interface](EN-Menu-Interface)) |
| **ZX keyboard** | a full-screen bitmap of the [Spectrum keyboard](https://sinclair.wiki.zxnet.co.uk/wiki/Keyboard) as a reference |
| **About** | version, authors, components used |
| **Chip info** | chip model, cores, frequency, VREG voltage, die temperature (live, 1 Hz) |
| **Board info** | flash, PSRAM, SDK version, the SD card, the audio path, the keyboard pins; with a USB keyboard attached a `USB kbd rsync` row reports its state-resync counters (`live=0` with `unpr` climbing means a keyboard that always answers "nothing held" — the auto-repeat killer) |
| **Memory info** | live SRAM/PSRAM/flash occupancy and the Buffer tier pools |
| **Emulator info** | the current configuration: machine, video, sound, input, storage (IDE scheme, +3 drives, the CMOS + NVRAM clock, UART console state, the `SNTP at boot` line); on a Scorpion a separate `SMUC card` row says which half of the card is in use |
| **HID devices** | attached USB/PS-2 devices; for a mouse, a `wheel rpt id=/len=/proto=` line with the parsed wheel layout, or `wheel: none (boot mouse)` |
| **Speed test** › | benchmarks, see below |

## Speed test

A menu level rather than a popup. `All tests` comes first so it is the easiest to
reach.

| Row | What it measures |
|---|---|
| **All tests** | everything in sequence |
| **CPU MIPS** | core throughput |
| **SRAM R/W** | internal memory read/write |
| **PSRAM** | PSRAM throughput |
| **SD card** | card throughput |
| **USB drive** | USB stick throughput |
| **Network** | the network (in builds with the network client) |

The SD/USB test **writes** to the medium — it is the one non-read-only page in
this branch, and it lives here because it explains the same numbers Memory info
and Board info do.

## About the die temperature

The RP2350 sensor is uncalibrated and the spread between individual chips is real.
The per-chip offset is set in *Debug → Chip temp offset* (see
[EN-Menu-Debug](EN-Menu-Debug)) and is added to the reading at display time.

---

## Links

- [Keyboard](https://sinclair.wiki.zxnet.co.uk/wiki/Keyboard) — the ZX key matrix, the reference behind the *ZX keyboard* page

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
