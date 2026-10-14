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
| **Memory info** | live SRAM/PSRAM/flash occupancy and the Buffer tier pools; the `Machine RAM` row reads `N of M KB` — how much the running machine can address (48 KB on a 48K, 128 KB on a Pentagon 128, 4096 KB on TS-Conf) out of the page strip sized for the biggest machine of its class (1 MB by default, which is why Pentagon 128 ↔ 1024 / Scorpion / ATM switch without a reboot) |
| **Emulator info** | the current configuration: machine, video, sound, input, storage (IDE scheme, +3 drives, the CMOS + NVRAM clock, UART console state, the `SNTP at boot` line); on a Scorpion a separate `SMUC card` row says which half of the card is in use |
| **HID devices** | attached USB/PS-2 devices; for a mouse, a `wheel rpt id=/len=/proto=` line with the parsed wheel layout, or `wheel: none (boot mouse)` |
| **Speed test** › | benchmarks, see below |

The `USB kbd rsync` line in *Board info* also includes `dm`: the number of
times an incorrect key release caused the firmware to stop trusting the
keyboard’s GET_REPORT replies.

## Speed test

A menu level rather than a popup. `All tests` comes first so it is the easiest to
reach.

| Row | What it measures |
|---|---|
| **All tests** | everything in sequence |
| **CPU MIPS** | core throughput |
| **SRAM R/W** | internal memory read/write |
| **Video** | video-path diagnostics (VGA/HDMI builds), see below |
| **PSRAM** | PSRAM throughput |
| **SD card** | card throughput |
| **USB drive** | USB stick throughput |
| **Network** | the network (in builds with the network client) |

The SD/USB test **writes** to the medium — it is the one non-read-only page in
this branch, and it lives here because it explains the same numbers Memory info
and Board info do.

## Video diagnostics

*Help → Speed test → Video* also runs as part of `All tests`. It reports video
DMA bytes per line and SRAM copy throughput while display DMA is active.
For HDMI it also shows the backend, maximum line-interrupt duration and gap,
and separate blank/active timings. With HDMI audio enabled it adds packet rate,
queue range, underrun/skip/duplicate counters, PCM timer rate and ACR N/CTS.
These counters describe transmitted data; they do not measure sound at the monitor.

Main after 1.0.7 adds `Mode`, `H total`, `V total` and `Rate`: mode number,
pixel clock, active area, sync/blanking intervals and calculated line/frame
rates. HDMI also reports measured frame rate, using the driver's current
timing state.

In 1.0.7 the VGA report still labels the backend `VGA PIO`, even on HSTX, and
its DMA figure does not account for PWM. VGA has no interrupt timing counters.
`Game PCM` / `Game GS` / `Game lvl` readings require a custom build with
`-DHDMI_LIVE_AUDIO_DIAG=ON` (off by default). `Game lvl` shows the minimum
and maximum left/right samples during the last in-game measurement window,
helping distinguish transmitted silence from an audio signal.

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
