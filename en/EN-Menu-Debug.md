# Debug

← [EN-Menu](EN-Menu)

| Row | Values | Applied |
|---|---|---|
| **Debugger** | action | — |
| **Input poke** | action | — |
| **Debug log** | `Yes` / `No` | persist only |
| **PSRAM** | `Yes` / `No` | reboot |
| **Paper** | `Yes` / `No` | live |
| **Temp offset** | `-60 C` … `+75 C` | persist only |

Breakpoints, jump-to and [NMI](https://sinclair.wiki.zxnet.co.uk/wiki/Non_Maskable_Interrupt) are deliberately not menu rows: they live **inside
the debugger** (F7 / F8 / Alt+F9 there), where they act on a visible code cursor
instead of a blind address prompt.

## Debugger

The enhanced debugger: up to 20 breakpoints, a memory editor, port read/write
breakpoints. Hot key: **Alt+F5**.

## Input poke

Enter a poke (address/value) for the running game. Hot key: **Alt+F9**.

## Debug log

Firmware logging, including to `debug.log` in the config directory. Useful when
chasing a hang: a `--- BOOT (WATCHDOG) ---` header there tells you the board came
back through a watchdog reboot.

## PSRAM

A session kill-switch for PSRAM — the firmware runs as if the board had no chip.
Useful for "how does it behave without PSRAM" checks.

The row is shown when the chip was **physically probed**, not by usable size:
otherwise, once used, the setting would disappear with no way back short of a
reflash. The chip is still initialised at boot — that is what keeps the switch
reversible. Reboot-class: page placement, the Buffer pools, GS memory and the
Profi layout are all decided once at start.

## Paper

A border-timing debugging aid. `No` means the paper area is not rendered and the
border state machine paints straight through it, per T-state: you see the border
colour that "runs under" the screen on the raster, multicolour effects included.

Known cosmetic gaps while paper is off: the OSD stats rows inside the screen area
are not drawn, and an OSD box in the paper area is only erased by the next border
repaint.

## Temp offset

Per-chip calibration for the temperature sensor, in whole °C, added to the
reading at display time. The silicon is uncalibrated and the spread is real: one
unit can read 55–60 °C low with a verified-good reference voltage.

Readings live in *Help → Chip info* (see [EN-Menu-Help](EN-Menu-Help)).

---

## Links

- [Z80](https://sinclair.wiki.zxnet.co.uk/wiki/Z80) — the CPU itself
- [Z80 Programming](https://sinclair.wiki.zxnet.co.uk/wiki/Z80_Programming) — instruction timings and the undocumented behaviour
- [Contended memory](https://sinclair.wiki.zxnet.co.uk/wiki/Contended_memory) — where the T-states go while the ULA reads the screen
- [Floating bus](https://sinclair.wiki.zxnet.co.uk/wiki/Floating_bus) — the value an unattached port returns, per model

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
