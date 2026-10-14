# RZX — game recordings

← [EN-Snapshots](EN-Menu-Snapshots)

[RZX](https://worldofspectrum.net/RZXformat.html) is an "input recording" format:
a machine snapshot plus everything the program read from its ports (keyboard,
joystick, tape) frame by frame. On playback the emulator starts the snapshot and
feeds the recorded bytes instead of real input, so you see exactly the game the
author played. This is how game walkthroughs are shared, above all on
[RZX Archive](https://www.rzxarchive.co.uk/).

pico-speccy (1.0.9) can **play back** RZX. Recording is not available yet.

## Starting a recording

* **F2** (*Snapshots → Load from file*) or the **F5** file browser — a `.rzx` file
  or a `.zip` holding one. The browser labels it `Input recording`.
* **Web Archives → RZX Archive** — the rzxarchive.co.uk walkthrough catalog right
  on the board, see below.

On start the top border shows `RZX: playing` for a second and a half, then a time
counter `RZX 01:23 / 12:47` (minutes and seconds of the recording; with hours for
long ones). The time is counted in recording frames, not by the wall clock. Ordinary
notifications cover it for a while. Profi DS80 has no top border, so the counter is
not shown there.

While a recording plays, fast tape loading and the ROM traps are off: the program
must read the tape exactly as it did when recorded. **esxDOS** (DivMMC) is taken
off the bus for the whole replay — no recording was made with it, and its automap
would only break the replay; it comes back when playback stops. The *Devices →
esxDOS* setting itself is not changed.

## Snapshots menu

| Row | What it does |
|---|---|
| **Stop RZX playback** | shown only during playback; its value is `frame/total`. Stops the recording and leaves the machine running from that point: you play on from there |
| **RZX loop** | `Yes` / `No` (default `No`). Start the recording over when it ends. Takes effect at once, also on a recording already playing |

The loop works only when the file carries its own snapshot. A recording without
one simply stops at the end.

At the end of a recording (no loop) `RZX: playback finished` appears and the
machine keeps running — you can take over. A reset (**F11** or any other) stops
playback: `RZX: stopped (reset)`.

After a board reboot the recording does not resume by itself.

## What is supported

* RZX versions **0.12** and **0.13**, input and snapshot blocks — zlib-compressed
  ones too.
* The embedded snapshot is **`.sna`** or **`.z80`**.
* An **external snapshot** — the recording names a `.z80` / `.sna` file instead of
  carrying it. The name is looked up next to the `.rzx`, and when the `.rzx` came
  out of a `.zip`, inside that same `.zip` (the folders the recorder wrote into the
  name are ignored).
* A recording **with no snapshot at all** starts from a snapshot that sits next to
  it with a matching name: `into-the-eagles-nest-1.rzx` picks
  `into-the-eagles-nest.z80` from the same folder or the same `.zip` (the longest
  name that the recording's name starts with). The border shows
  `RZX: from <name>`. If there is none, playback starts from the current machine
  state.
* Interrupt timing follows the program that made the recording: files from **SPIN**
  and **Fuse** use their own rule (the interrupt is taken at the frame boundary
  when enabled), files from **Spectaculator** use its own interrupt timing, others
  use the machine's interrupt pulse (on +2A / +3 it is 32 T long). The NMOS Z80
  quirk of an interrupt taken right after `LD A,I` / `LD A,R` is reproduced too.
  Nothing to set — it is read from the file.
* Several snapshots in one recording: the next one loads at a frame boundary.
* Recordings are streamed: about 32 KB for the inflate window plus one frame of
  input, whatever the file size.

Not supported:

* **`.szx` snapshots inside RZX** — such recordings fail with
  `RZX: SZX snapshots are not supported`. RZX Archive has them, and the catalog
  lists them.
* **Recording** RZX.
* If a mid-recording snapshot needs a different memory layout, the board reboots
  and continues from that snapshot without playback.

Playback runs on the **current** machine, ROM set and settings — the firmware
switches nothing by itself (an embedded `.z80` snapshot picks the machine).

## Desync

If the program reads a port and the recording has no byte for that frame, or for
16 frames in a row recorded input stays unread, the recording has drifted from the
machine. Playback stops and the firmware shows `RZX: desync at frame N` with a
hint:

| Hint | What to do |
|---|---|
| `inside TR-DOS <version> - try another TR-DOS ROM (Devices > Beta 128)` | the recording was made with another TR-DOS version: pick another one |
| `The recording does not match this machine / ROM set (<ROM>)` | pick the machine the recording was made on (usually 48K or 128K) |

The box stays until a key is pressed (a minute at most); the machine keeps running.

Other errors: `RZX: not an RZX file`, `RZX: file is truncated`,
`RZX: file is corrupt`, `RZX: bad compressed data`, `RZX: not enough memory`,
`RZX: no input frames`, `RZX: bad external snapshot`,
`RZX: cannot load the snapshot`, `RZX: cannot restart` (a loop failed).

## Recording info (F1 in the F5 browser)

**F1** on a `.rzx` in the **F5** browser shows, without starting it:

```
game.rzx  48 KB  RZX 0.13
Creator: Spectaculator
Frames: 38412 (12:48)
Snapshot: Z80, Spectrum 48K (zlib)
```

Instead of the snapshot line you may see `Snapshot: SZX …` (that recording will
not start), `Snapshot: Z80 (external file)` or `No snapshot (needs one loaded
first)`. A damaged file shows `Bad RZX: <error>`, the recording playing now shows
`(playing now)`.

The same **F1** now also opens text files (`.txt`, `.nfo`, `.diz`, `.ini`, `.md`,
`.asm` and so on, plus any file that looks like text): the encoding — UTF-8, CP866
or CP1251 — is detected automatically and shown on the path bar.

## RZX Archive in Web Archives

*F5 → Web Archives → RZX Archive* — about 4000 recordings from
[rzxarchive.co.uk](https://www.rzxarchive.co.uk/) in folders `0-9`, `A`…`Z`. A
catalog line reads `TITLE .RZX  SUBMITTER  NOTE`. About 860 entries are `.zip`
bundles (one recording per game level): the board unpacks the bundle and shows its
contents. More about the catalogs in [EN-Web-Archives](EN-Web-Archives).

## Links

- [RZX format](https://worldofspectrum.net/RZXformat.html) — the format specification (World of Spectrum)
- [RZX Archive](https://www.rzxarchive.co.uk/) — ZX Spectrum game walkthroughs in RZX
- [EN-PSS](EN-PSS) — pico-speccy's own snapshot format

---

[Русский](RZX)
