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

> **The `-16MB` firmware (from 1.1.1, in development) brings its own bank.** It is
> built into flash, plays from there and is the first row of the bank picker —
> `Built-in GM.DLS`; it is the default and needs no SD card. A bank picked from
> the card still loads into PSRAM. On 4 MB vs 16 MB: [EN-Firmware](EN-Firmware).

On the plain (4 MB) firmware this mode needs a packed `gm_bank.bin` on the SD card. **It is not included** —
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

**There is no setting for this any more** — the *Bank storage* row is gone and the
firmware decides:

| Board | Where the bank lives |
|---|---|
| with QSPI (butter) PSRAM | in the butter arena: reloaded from the card at every boot, and a bank swap applies live with no reboot |
| without it | in the flash partition: survives reboots and a missing card, written in early boot |
| `-16MB` firmware, the `Built-in GM.DLS` row | the built-in bank, read straight from flash, nothing is written |

Where the bank actually landed is reported in *Help → Memory info*.

### How big a bank can be

The flash region for the bank is **not pinned to a fixed address**: it starts
where the firmware ends and runs to the end of flash. On a 4 MB board that is
about 1.6-1.7 MB (the exact size depends on the build), on a 16 MB board about
14 MB. One consequence matters: **a bank installed in flash does not survive a
firmware update** — the boundary moves with the code, the header check fails and
the bank is installed again from the card.

The butter arena is megabytes
wide — roughly 6.9 MB with General Sound off, about 2.8 MB with a 4 MB NeoGS — so
on such a board large sets like the ~2.0 MB `DLSbyXG` bank are usable.

**On a board without QSPI PSRAM a large bank fits too, at the cost of ROMs that
board cannot use anyway.** The Scorpion GMX boot ROM and the two TS-BIOS pages take
about 378 KB of flash, and both machines need butter PSRAM: without it those bytes
are dead. The firmware hands them to the bank, which raises the ceiling to roughly
2.0-2.1 MB.

* They are given away **only when a bank actually needs the room** — an ordinary
  bank of up to 1.62 MB leaves the ROMs standing.
* After the trade the `Scorpion ZS-256 Turbo+ & GMX` and `TS-Conf` rows disappear
  from the Machine menu: the firmware stops offering them. Reflashing the board
  brings them back (the UF2 covers that range, and the bank re-provisions from the
  card by itself).
* In the boot log this shows as
  `MidiSynth: bank window @... (overlay intact|spending|traded|absent)` and
  `[FlashRoms] bank ... > ... partition - trading ...`; in *Help → Memory info* the
  extended window is labelled `DLS (flash+)`.

A bank that still does not fit is written to the card but hidden from the picker,
with a *Bank too big to install* message that names both sizes.

## Also

The synth resets to its power-on state on a **General MIDI System On** message.

---

## Links

- [embedded-midi-synth](https://github.com/xrip/embedded-midi-synth) — the wavetable engine and the original bank conversion tools (thanks to [@xrip](https://github.com/xrip))
- [freepats](https://freepats.zenvoid.org/) — a freely licensed GUS patch set
- [EN-Menu-Audio](EN-Menu-Audio) — the Audio menu rows, MIDI included
- [EN-Firmware](EN-Firmware) — the 4 MB and 16 MB firmware; the latter has a GM.DLS bank built in
- [zxmidip3_3byDrew.trd](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/zxmidip3_3byDrew.trd) — a MIDI player: a fork of [UzixLS/zx-midiplayer](https://github.com/UzixLS/zx-midiplayer) (v3byDrew) that plays MIDI files larger than 64 KB on the Pentagon 512/1024 and Profi 1024
- [PLAYMID](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PLAYMID) — the esxDOS dot command, MID type 0 and 1 (see [EN-Menu-Devices](EN-Menu-Devices))

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
