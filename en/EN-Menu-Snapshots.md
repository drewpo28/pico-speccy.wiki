# Save snapshot / Load snapshot

← [EN-Menu](EN-Menu)

Two root-menu rows — saving and loading machine state in **named slots**. An SD
card (or a USB stick) is required, otherwise the rows are not shown.

## Verbs in the slot list

| Key | Save snapshot | Load snapshot |
|---|---|---|
| Enter | save into this slot | load |
| F6 | rename | rename |
| F8 | remove | remove |
| F4 | same as Enter | — |
| F3 | — | same as Enter |

The verb list is always visible in the right pane while the cursor is on a slot.

## Hot keys

| Keys | Action |
|---|---|
| **F3** | open the slot list to load |
| **F4** | open the slot list to save |
| **Alt+F3** | Quick Load |
| **Alt+F4** | Quick Save |
| **F2** | load a snapshot file: `.SNA` / `.Z80` / `.P` |

## Formats

* **Saving** goes to the internal named slots.
* **Loading** accepts both slots and [`.SNA`](https://sinclair.wiki.zxnet.co.uk/wiki/SNA_format) / [`.Z80`](https://sinclair.wiki.zxnet.co.uk/wiki/Z80_format) files (including v3 with the
  [Pentagon](https://en.wikipedia.org/wiki/Pentagon_%28computer%29)/[Scorpion](https://en.wikipedia.org/wiki/Scorpion_ZS-256) machine fields), plus `.P` for the [ZX81+](https://en.wikipedia.org/wiki/ZX81).
* Tape is separate: `.TAP` recording to the SD card.

Deliberately **not** part of a snapshot: FM chip state ([TSFM](https://speccy.info/TurboSound_FM), OPL3, OPLL), [GMX](https://speccy.info/GMX)
and [NeoGS](https://speccy.info/NeoGS).

If a snapshot does not suit the current machine, you get "Cannot load the
snapshot".

---

## Links

- [SNA format](https://sinclair.wiki.zxnet.co.uk/wiki/SNA_format) — the 48K/128K snapshot layout
- [Z80 format](https://sinclair.wiki.zxnet.co.uk/wiki/Z80_format) — all three versions of the .z80 snapshot, including the machine fields
- [TAP format](https://sinclair.wiki.zxnet.co.uk/wiki/TAP_format) — the tape container `.TAP` recording writes

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
