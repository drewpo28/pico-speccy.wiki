# Snapshots

← [EN-Menu](EN-Menu)

One root item instead of the old `Save snapshot` / `Load snapshot` pair, holding
two rows: the snapshot **file** loader and the list of **quick slots**. Needs an
SD card (or a USB drive), otherwise the item is not shown.

| Row | What it does |
|---|---|
| **Load from file** | the file browser over `.SNA`, `.Z80`, `.P`, `.SPG` — the same path **F2** takes |
| **Quick slots** | 40 named slots; the list opens right in the value pane |

Collapsed, the **Quick slots** row shows the slot the quick keys act on:
`#07 Elite`.

## Verbs in the slot list

| Key | Action |
|---|---|
| **Enter** | whichever verb you arrived with (see below) |
| **F3** | load the slot |
| **F4** | save into the slot |
| **F6** | rename |
| **F8** | remove |

What Enter means is written in the footer, and it is re-stated every time the list
opens: arrive with **F4** and Enter saves, arrive with **F3** or from the menu and
it loads. That is deliberate: a slot load asks nothing and replaces the running
machine, so "F4, pick a slot, Enter" must not throw the session away.

Saving into an occupied slot asks "Slot is not empty. Overwrite?" (defaulting to
yes — you already said which slot you were writing to). An empty slot offers a
name first, taken from the mounted tape or disk.

## Hot keys

| Keys | Action |
|---|---|
| **F3** | open the slot list to load |
| **F4** | open the slot list to save |
| **Alt+F3** | Quick Load — no dialog, from the current slot |
| **Alt+F4** | Quick Save — no dialog, into the current slot |
| **F2** | load a snapshot file |

## Formats

* **Saving** goes to the internal named slots.
* **Loading** takes both slots and files: `.SNA` and `.Z80` (v3 included, with the
  [Pentagon](https://en.wikipedia.org/wiki/Pentagon_%28computer%29)/[Scorpion](https://en.wikipedia.org/wiki/Scorpion_ZS-256) machine fields), `.P` for the [ZX81+](https://en.wikipedia.org/wiki/ZX81), and `.SPG` for TS-Conf.
* A `.Z80` with hardware mode 7 (Spectrum +3) or 13 (+2A) switches the machine to
  the `+3` romset by itself; port `#1FFD` comes from the v3 header. A running
  `+3 IDEDOS` or `+3 DivIDE` keeps its own ROM.
* A `.Z80` with hardware mode 14 switches to the **Timex TC2048**; modes 15 and
  128 switch to the **TC2068** (a TS2068 snapshot then runs at 50 Hz, and the
  firmware says so).
* `.SPG` switches the machine to **TS-Conf**: it is not a state snapshot but a
  program format, unpacked straight into the RAM pages.
* Tape is saved separately, as a `.TAP` on the card. Disks (TR-DOS, MB-02+, the
  +3's `.dsk`, IDE images) are not part of a snapshot — they are remembered
  separately and survive a reboot.

What is deliberately **not** in a snapshot: the FM chips' state ([TSFM](https://speccy.info/TurboSound_FM), OPL3,
OPLL), [GMX](https://speccy.info/GMX) and [NeoGS](https://speccy.info/NeoGS).

If a snapshot does not suit the current machine you get "Cannot load the
snapshot".

Slot files live in `/pico-speccy/snapshots` on the card, and **the slot name lives
inside the file**, so renaming moves nothing in the filesystem.

---

## Links

_Empty for now — documentation and software for this section go here._

<!-- Add links for this section here. Line format:
     - [Title](URL) — short note on what it is.
     Order: documentation and hardware descriptions first, then software and images. -->
