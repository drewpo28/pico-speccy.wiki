# Settings menu

**F1** opens the menu and stops the emulation completely: while it is open the
machine is frozen, which is what makes every change atomic.

Pages by section:

| Section | Page |
|---|---|
| Help | [EN-Menu-Help](EN-Menu-Help) |
| Machine | [EN-Menu-Machine](EN-Menu-Machine) |
| Snapshots | [EN-Menu-Snapshots](EN-Menu-Snapshots) |
| Devices | [EN-Menu-Devices](EN-Menu-Devices) |
| Video | [EN-Menu-Video](EN-Menu-Video) |
| Audio | [EN-Menu-Audio](EN-Menu-Audio) |
| Joystick | [EN-Menu-Joystick](EN-Menu-Joystick) |
| Options | [EN-Menu-Options](EN-Menu-Options) |
| Interface | [EN-Menu-Interface](EN-Menu-Interface) |
| Network | [EN-Menu-Network](EN-Menu-Network) |
| Debug | [EN-Menu-Debug](EN-Menu-Debug) |
| Reset | [EN-Menu-Reset](EN-Menu-Reset) |
| Pico-Zx-Player — the music player | [EN-Pico-Zx-Player](EN-Pico-Zx-Player) |
| Hot keys | [EN-Hot-keys](EN-Hot-keys) |
| Web Archives — online catalogs | [EN-Web-Archives](EN-Web-Archives) |
| Per-version change history | [EN-Change-History](EN-Change-History) |

## The screen

```
┌──────────────────────────────────────────────┐
│ ▌▌▌ Pico-Speccy        12:34         v1.x.x  │  header: rainbow, RTC clock, version
├──────────────────────────────────────────────┤
│ Settings › Audio            Machine: Pentagon│  breadcrumb + running machine
├───────────────────────┬──────────────────────┤
│ Audio driver      Auto│ Value / option list  │  left pane — rows,
│ AY-3-8912          Yes│ / verb hints         │  right pane — values and hints
│ …                     │                      │
└───────────────────────┴──────────────────────┘
```

* **The header turns red** as soon as there are uncommitted edits (`Settings` is
  highlighted, version and clock go brighter). Red means "there is something to
  apply".
* The subheader always shows **which machine** is running — the family and the ROM
  variant: `Machine: Pentagon (128K+Gluk)`. The `+ MZ[8MB]` (Murmuzavr mode) tag
  appears there too.
* A focused label too long for its column **scrolls by itself** (marquee after
  about a second of idle).

## Navigation

| Key | Action |
|---|---|
| ↑ / ↓ | Previous / next row |
| → | Enter the right pane (option list) or a submenu |
| ← | Back to the left pane / up one level |
| Enter | Open a submenu, run an action, pick an option |
| Esc | Close the menu (edits are committed) |
| F1 | Same as Esc — close the menu |
| PgUp / PgDn, Home / End | Fast scrolling in long lists |
| A letter or digit | Jump to the next row starting with it — in the menu (in whichever pane the cursor is in) and in the file browser alike. Pressing it again cycles through the matches |

Joystick and gamepad work as first-class input: D-pad = arrows, Fire = Enter.
The **Volume** row is deliberately at the bottom of the root menu, so it is
reachable by just holding "down"; only **Pico-Zx-Player** sits below it (on
boards with QSPI PSRAM, see [EN-Pico-Zx-Player](EN-Pico-Zx-Player)).

Rows come in three flavours:

* **normal** — the value is edited in the right pane;
* **greyed** — visible but inert: the setting belongs to a feature that is
  switched off. `Drives A-D` is greyed while `Betadisk = No`. This is deliberate —
  you can see the setting exists and what it depends on;
* **hidden** — not applicable to this board or machine at all (`TFT panel` only
  exists in TFT builds, `Pentagon 512K` only with PSRAM or an SD card present).

## How settings are applied

The menu **never writes Config while it is open**. Every edit lands in a staging
overlay; on exit one ordered commit persists once, applies the live hooks in
dependency order and asks at most one "reboot?" question.

| Class | What happens | Examples |
|---|---|---|
| Persist only | The value is read by code later, nothing to apply | `48K Issue 2`, `Frameskip`, `AY stereo mode` |
| Live | Applied on leaving the menu | `Betadisk`, `Palette`, `Profile` (joystick), `Volume` |
| Live with preview | Visible immediately, without leaving the menu | `Palette`, `Scanlines`, `CRT filter`, `Theme`, `Corners`, `Volume` |
| Needs memory | Rebuilds a subsystem (audio/video buffers) | `Gigascreen`, `TurboSound`, `Covox`, the VGM chips, `MB-02+` |
| Machine | Restarts the emulated machine | the `Machine` rows |
| Needs a reboot | Read once at firmware start | `Mode` (video mode), `Audio driver`, `Overclock`, `esxDOS`, `General Sound`, `Extra RAM`, `TFT panel`, `UART console` |

What follows from that:

* If at least one edit is reboot-class, leaving the menu asks once:
  **"Some changes need a reboot. Apply and reboot now?"**. Decline and the value
  is still saved — it takes effect at the next power-up.
* If a newly enabled feature **does not fit in memory**, the menu says so and
  offers a free-list; `Gigascreen` it can sacrifice on its own (it frees live and
  comes back with one key, Alt+PgUp), with a note in the status line.
* A video mode change is protected by a rollback record: a mode that comes up
  with a black screen is reverted automatically.
* Mutually exclusive combinations are resolved by the menu itself, with a note:
  Timex mode is not available on Profi, Murmuzavr is Pentagon-only, turning esxDOS
  off also disables the VGM chips (they exist for its player plugin), a Spectrum +3
  switches off Betadisk, MB-02+, Timex, esxDOS and Z-Controller, `+3 IDEDOS` sets
  the IDE scheme to `IDEDOS` and turns ZiFi NIC off, `+3 DivIDE` sets it to
  `DivIDE`, Timex video is forced on for the TC2048/TC2068, and the 90/75 Hz video
  modes need a 378 MHz CPU clock and force V-Sync off.

---

## Links

- [Releases](https://github.com/drewpo28/pico-speccy/releases) — firmware for every version
- [Project README](https://github.com/drewpo28/pico-speccy#readme) — feature list, building, wiring
- [EN-Network](EN-Network) — wiki page: ESP-01S and on-chip WiFi, per-board wiring, FTP/SFTP
- [EN-Web-Archives](EN-Web-Archives) — wiki page: the online catalogs and how they are built
- [EN-MIDI](EN-MIDI) — wiki page: the GM.DLS bank and its conversion
- [Sinclair Wiki](https://sinclair.wiki.zxnet.co.uk/wiki/Main_Page) — English-language ZX Spectrum wiki: hardware, ULA, file formats, ROMs; linked from the section pages

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
