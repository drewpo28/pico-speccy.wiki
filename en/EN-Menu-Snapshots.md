# Snapshots

← [EN-Menu](EN-Menu)

One root item instead of the old `Save snapshot` / `Load snapshot` pair, holding
the snapshot **file** loader, the [RZX](EN-RZX) playback controls and the list of
**quick slots**. Needs an SD card (or a USB drive), otherwise the item is not
shown.

| Row | What it does |
|---|---|
| **Load from file** | the file browser over `.SNA`, `.Z80`, `.PSS`, `.RZX`, `.P`, `.SPG` — the same path **F2** takes |
| **Stop RZX playback** | shown only while an RZX recording plays: stop it and play on yourself, see [EN-RZX](EN-RZX) |
| **RZX loop** | `Yes` / `No` — restart an RZX recording when it ends |
| **Quick slots** | 40 named slots; the list opens right in the value pane |

Collapsed, the **Quick slots** row shows the slot the quick keys act on:
`#07 Elite`.

## Verbs in the slot list

| Key | Action |
|---|---|
| **Enter** | whichever verb you arrived with (see below) |
| **F3** | load the slot |
| **F4** | save into the slot |
| **F5** | export the slot to `.szx` / `.z80` / `.sna`, see [EN-PSS → Conversion](EN-PSS#conversion) |
| **F6** | rename |
| **F8** | remove |

What Enter means is written in the footer, and it is re-stated every time the list
opens: arrive with **F4** and Enter saves, arrive with **F3** or from the menu and
it loads. That is deliberate: a slot load asks nothing and replaces the running
machine, so "F4, pick a slot, Enter" must not throw the session away.

Saving into an occupied slot asks "Slot is not empty. Overwrite?" (defaulting to
yes — you already said which slot you were writing to). An empty slot offers a
name first: the last file you **started** — a snapshot, tape, disk, cartridge or
HDD image; if nothing was started this session, the tape name, then the disk in
drive A.

## Hot keys

| Keys | Action |
|---|---|
| **F3** | open the slot list to load |
| **F4** | open the slot list to save |
| **Alt+F3** | Quick Load — no dialog, from the current slot |
| **Alt+F4** | Quick Save — no dialog, into the current slot |
| **F2** | load a snapshot file |

## Formats

* **Saving** goes to the quick slots, since 1.0.9 in the [PSS](EN-PSS) format
  (`persistN.pss`): the whole machine state, the settings, mounted disks and tape,
  the General Sound / NeoGS card, DivMMC, the joystick profile. PSS works on every
  machine but ALF TV Game, whose slots are still written the old way (`.sna` +
  `.esp`). Old-format slots still load.
* **Loading** takes slots and files: `.PSS`, `.SNA` and `.Z80` (v3 included, with the
  [Pentagon](https://en.wikipedia.org/wiki/Pentagon_%28computer%29)/[Scorpion](https://en.wikipedia.org/wiki/Scorpion_ZS-256) machine fields), `.RZX` (an input recording, see [EN-RZX](EN-RZX)),
  `.P` for the [ZX81+](https://en.wikipedia.org/wiki/ZX81), and `.SPG` for TS-Conf.
  `.szx` is only described (**F1** in the browser), not loaded yet.
* **Export** — a `.pss` converts to `.szx`, `.z80` or `.sna` (**F5** in the slot
  list or in the browser), see [EN-PSS](EN-PSS#conversion).
* A `.Z80` with hardware mode 7 (Spectrum +3) or 13 (+2A) switches the machine to
  the `+3` romset by itself; port `#1FFD` comes from the v3 header. A running
  `+3 IDEDOS` or `+3 DivIDE` keeps its own ROM.
* A `.Z80` with hardware mode 14 switches to the **Timex TC2048**; modes 15 and
  128 switch to the **TC2068** (a TS2068 snapshot then runs at 50 Hz, and the
  firmware says so).
* `.SPG` switches the machine to **TS-Conf**: it is not a state snapshot but a
  program format, unpacked straight into the RAM pages.
* Tape is saved separately, as a `.TAP` on the card.

Not even a `.pss` holds the tape position, the disk controller registers, or the
FT812 (VDAC2) and Z-Controller state; the full list is in
[EN-PSS](EN-PSS#what-is-inside). `.sna` / `.z80` (load-only) cannot describe any
machine beyond Pentagon 1024 and Scorpion ZS-256 at all.

If a snapshot does not suit the current machine you get "Cannot load the
snapshot".

Slot files live in `/pico-speccy/snapshots` on the card, and **the slot name lives
inside the file**, so renaming moves nothing in the filesystem.

---

## Links

- [EN-PSS](EN-PSS) — the pico-speccy snapshot format: what is saved, conversion, file layout
- [EN-RZX](EN-RZX) — playing back game recordings
- [RZX format](https://worldofspectrum.net/RZXformat.html) — the RZX specification (World of Spectrum)
- [RZX Archive](https://www.rzxarchive.co.uk/) — ZX Spectrum game walkthroughs in RZX

<!-- Add links for this section here. Line format:
     - [Title](URL) — short note on what it is.
     Order: documentation and hardware descriptions first, then software and images. -->
