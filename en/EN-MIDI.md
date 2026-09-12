# MIDI

← [EN-Menu](EN-Menu)

Three modes in *Audio → MIDI* (see [EN-Menu-Audio](EN-Menu-Audio)):

| Mode | What it does |
|---|---|
| `AY` | MIDI out through the AY port (bit-bang) to the hardware UART |
| `ShamaZX` | the ShamaZX scheme, also an external output |
| `DLS Wavetable` | the built-in wavetable synth: plays a real [General MIDI](https://en.wikipedia.org/wiki/General_MIDI) bank on the board itself |

## External output: the TX pin per board

`AY` and `ShamaZX` send standard [MIDI](https://en.wikipedia.org/wiki/MIDI) (31250 baud) to the hardware UART. The pin
is set at build time through `MIDI_TX_PIN` in `CMakeLists.txt`:

| Board | Pin |
|---|---|
| Murmulator 1.x + Pico 2 | GPIO 22 |
| Murmulator 2.0 | GPIO 22 |
| Waveshare RP2350-PiZero | GPIO 22 |
| Olimex RP2040-PICO-PC | GPIO 26 |
| Pimoroni Pico DV Demo Base | GPIO 20 |

If that pin is claimed by the ZiFi link (*Network → Transport*), MIDI switches
itself off at boot — the network has priority. On Murmulator boards pin 22 is
also shared with the WAV input: one or the other, not both. On the Pico DV pin 20
is shared by MIDI, the WAV input and the *Debug → UART console* — again one at a
time.

> Before 1.0.5 the Pico DV used GPIO 21. That is an odd pin, where the hardware
> UART can only be RX, so external MIDI never worked on that board.

## DLS Wavetable: bring your own General MIDI bank

This mode needs a packed `gm_bank.bin` on the SD card. **It is not included** —
you prepare the bank yourself on a PC with the bundled pure-Python tools (no
dependencies). Pack it at the emulator's own rate, 31250 Hz:

```sh
# a DLS bank (e.g. Microsoft gm.dls)
python3 tools/dls_pack.py gm.dls gm_bank.bin 31250

# a GUS / freepats patch set
python3 tools/gus_pack.py timidity.cfg gm_bank.bin 31250
```

Copy the resulting `gm_bank.bin` (~1.6 MB, 8-bit µ-law) to `/gm_bank.bin` or
`/.config/pico-speccy/gm_bank.bin` on the card, then select
*Audio → MIDI → DLS Wavetable*.

* To update the bank: drop a new file on the card and re-select the mode,
  confirming the reinstall prompt.
* With more than one bank on the card an instrument-set picker appears
  (*Audio → MIDI → Bank set*).
* Requires a board with **at least 4 MB of flash**.

> Microsoft's `gm.dls` is copyrighted and **not redistributable** — pack your own
> copy for personal use, or use the freely licensed
> [freepats](https://freepats.zenvoid.org/) GUS set.

## Where the bank lives

*Audio → MIDI → Bank storage* — offered only on boards with QSPI (butter) PSRAM;
elsewhere the flash partition is the bank's only home and the row is hidden.

| Value | Behaviour |
|---|---|
| `PSRAM` | the bank is reloaded from SD at every boot, and a bank swap applies live, with no reboot |
| `Flash` | the bank survives reboots and a missing card, but is written only in early boot — so moving to `Flash` costs one reboot |

Where the bank actually landed is reported in *Help → Memory info*.

### How big a bank can be

The flash partition is 1.69 MB (0x1B0000) and that is the hard ceiling for
`Flash` storage. With `PSRAM` the bank is placed in the butter arena instead,
which is megabytes wide — roughly 6.9 MB with General Sound off, about 2.8 MB
with a 4 MB NeoGS — so large sets such as the ~2.0 MB `DLSbyXG` bank are usable.

* A bank the board cannot place is written to the card but hidden from the
  picker, with a *Bank too big to install* message that names both sizes.
* Switching *Bank storage* to `Flash` while an oversized bank is selected is
  refused and the row reverts — the bank would otherwise be silently dropped.

## Also

The synth resets to its power-on state on a **General MIDI System On** message.

---

## Links

- [embedded-midi-synth](https://github.com/xrip/embedded-midi-synth) — the wavetable engine and the original bank conversion tools (thanks to [@xrip](https://github.com/xrip))
- [freepats](https://freepats.zenvoid.org/) — a freely licensed GUS patch set
- [EN-Menu-Audio](EN-Menu-Audio) — the Audio menu rows, MIDI included

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
