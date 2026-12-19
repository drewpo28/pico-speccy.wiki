# Debug

← [EN-Menu](EN-Menu)

| Row | Values | Applied |
|---|---|---|
| **Debugger** | action | — |
| **Input poke** | action | — |
| **UART console** | `Yes` / `No` | reboot |
| **Debug log** | `Yes` / `No` | persist only |
| **Config folders** | action (needs SD) | — |
| **PSRAM** | `Yes` / `No` | reboot |
| **Chip temp offset** | `-60 C` … `+75 C` | persist only |
| **Crash test** | action (since 1.1.7) | — |
| **Panic test** | action (since 1.1.7) | — |

The **Render paper** row moved to [EN-Menu-Video](EN-Menu-Video#render-paper).

Breakpoints, jump-to and [NMI](https://sinclair.wiki.zxnet.co.uk/wiki/Non_Maskable_Interrupt) are deliberately not menu rows: they live **inside
the debugger** (F7 / F8 / Alt+F9 there), where they act on a visible code cursor
instead of a blind address prompt.

## Debugger

The enhanced debugger: up to 20 breakpoints, a memory editor, port read/write
breakpoints. Hot key: **Alt+F5**.

**F1** inside the debugger lists its keys. Stepping:

| Key | Action |
|---|---|
| **Space** | step one instruction |
| **Alt+Space** | step over: `CALL`/`CALL cc`, `RST`, `HALT`, `DJNZ` and the block repeats (`LDIR`/`CPIR`/`INIR`/`OTIR` and the like) run until the next line; any other instruction is a plain step (before, `PUSH` and the like ran 64K steps under Alt+Space) |
| **Shift+Enter** | run to the line under the cursor, stopping **before** it; does nothing on the PC line. The stop checks the memory page in that window (and the ROM in window 0), so the same address in another bank does not trigger it |

After every step the right panel **marks what changed**: registers (per byte —
`LD A` marks `A`, not `F`), flags per bit, and stack words pushed or rewritten
since the last step. PC and R are not marked — they move on every step.

On the **720×480 / 720×576** modes the debugger uses the full width and height:
the right panel moves over, mnemonics get 21 columns, the memory view shows 12 hex /
26 ASCII bytes per row; on 576 lines the disassembly gets 20 lines and a `-Stack-`
block (SP and the words above it) appears between Regs and Flags. F2 (memory dump)
uses every row. 640×480 and DS80 keep the old layout.

## Input poke

Enter a poke (address/value) for the running game. Hot key: **Alt+F9**.

## Debug log

Firmware logging, including to `/.config/pico-speccy/debug.log`. Useful when
chasing a hang: a `--- BOOT (WATCHDOG) ---` header there tells you the board came
back through a watchdog reboot.

## Config folders

Opens the firmware's own two directories in the ordinary F5 browser, so a stale
log, an old version's settings tree or a screenshot can be renamed, deleted or
tidied up on the device:

| Folder | What is in it |
|---|---|
| `/.config/pico-speccy` | settings (per version and per board), profiles, `wifi.cfg`, `palette.nvs`, logs |
| `/pico-speccy` | `screenshots/` and `snapshots/` |

The row exists because **`/.config` is invisible to the normal browser**: it skips
every entry whose name starts with a dot. Inside, F6 (rename), F7 (new folder) and
F8 (delete) work; the browser will not go above the folder you chose.

**Enter on a text file opens a built-in viewer** — everything the firmware writes
under `/.config` is line-oriented text: `key=value` settings, `.tsv`, `.log`,
certificates. It scrolls both ways (←/→ pan 8 columns); **Esc** is the way out.

> Up to version 1.0.6 the user-data folder was called `/spec`. The rename does
> **not** migrate anything: an existing `/spec` folder is left untouched and you
> move the old screenshots and snapshots by hand if you want them.

## PSRAM

A session kill-switch for PSRAM — the firmware runs as if the board had no chip.
Useful for "how does it behave without PSRAM" checks.

The row is shown when the chip was **physically probed**, not by usable size:
otherwise, once used, the setting would disappear with no way back short of a
reflash. The chip is still initialised at boot — that is what keeps the switch
reversible. Reboot-class: page placement, the Buffer pools, GS memory and the
Profi layout are all decided once at start.

## Chip temp offset

Per-chip calibration for the temperature sensor, in whole °C, added to the
reading at display time. The silicon is uncalibrated and the spread is real: one
unit can read 55–60 °C low with a verified-good reference voltage.

Readings live in *Help → Chip info* (see [EN-Menu-Help](EN-Menu-Help)).

## UART console

The firmware's debug log over a serial port — **TX only, 115200 8N1**: everything
`Debug::log` writes and every `printf`. This used to need a separate build with a
`<BOARD>_DBG_UART` flag; now it is a menu row on every board. Read it with any
USB-UART dongle (the dongle's RX to the board pin, common ground).

| Board | Pin | What steps aside |
|---|---|---|
| Murmulator 1.x + Pico 2 | `GP0` (UART0) | GP0 is the PS/2 clock, so the keyboard moves to `GP16/17` and the NESPAD (same pins) does not initialise |
| Murmulator 2.0 | `GP0` (UART0) | — |
| Olimex PICO-PC | `GP0` (UART0, DBG1 header) | the PS/2 keyboard moves to `GP10/11` |
| Pico DV | `GP20` (UART1) | the WAV input (*Tape → Real sound input*) |
| RP2350-PiZero | `GP0` (UART0) | — |

Rules:

* **Reboot-class** — the displaced peripherals yield their pins only at boot.
* **ZiFi wins.** If the pair chosen in *Network → Transport* uses the same UART,
  the same pin, or the pair the keyboard moved onto, the console quietly steps
  aside at boot; the menu warns about it on exit ("UART console yields to ZiFi")
  and *Help → Emulator info* shows `Dbg UART TX: off (ZiFi)`.
* **The early boot is logged on a warm reboot** (F12, Hard RP2350 reset, a
  watchdog reboot): the setting is mirrored into a scratch register and the console
  starts at the first instruction of `main()` — chip reset, flash timing, PSRAM,
  video init. On a cold power-up the lines before the configuration is read are
  lost: "just press F12".
* An idle console costs nothing; an enabled one takes 4 KB of heap for its ring
  buffer and never blocks the emulation.

## Crash test and Panic test

*Since 1.1.7.* Checks the crash recovery. On a HardFault (SIGBUS) or a `panic()`
the firmware writes the crash log to the [UART console](#uart-console), reboots the
board at once and, after the restart, shows `Restarted after a crash (#N): …` for
5 seconds (N counts the crashes since power-on). Before, the board just hung.

* **Crash test** — a real fault (an undefined instruction);
* **Panic test** — the `panic()` path (as on running out of memory).

Both ask `Crash now? The board reboots` first.

---

## Links

- [Z80](https://sinclair.wiki.zxnet.co.uk/wiki/Z80) — the CPU itself
- [Z80 Programming](https://sinclair.wiki.zxnet.co.uk/wiki/Z80_Programming) — instruction timings and the undocumented behaviour
- [Contended memory](https://sinclair.wiki.zxnet.co.uk/wiki/Contended_memory) — where the T-states go while the ULA reads the screen
- [Floating bus](https://sinclair.wiki.zxnet.co.uk/wiki/Floating_bus) — the value an unattached port returns, per model

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
