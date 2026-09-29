# Pico-Zx-Player

← [EN-Menu](EN-Menu)

A built-in music player: the RP2350 plays the music itself while the emulation is
paused. It opens from the last row of the menu root — **Pico-Zx-Player** — or with
**Enter** / **F2** on a music file in the file browser (F5). **Esc** leaves it:
playback stops and the sound goes back to the emulator.

**Requirements: a module with QSPI (butter) PSRAM and a mounted SD card.** File
images and decoder state live in PSRAM; without it the row is not in the menu.

## Formats

| Group | Extensions |
|---|---|
| Compressed audio | MP3 |
| Chip logs | VGM / VGZ, `.ay` |
| AY trackers | PT3, PT2, STC, STP, SQT, ZXS, STP2, PSC, PT1, ASC, FTC, FLS, GTR, FXM, PSM, VTX |
| SAA1099 | E-Tracker (ETC) and SAM (SAA, COP, SNG) |
| TurboSound FM | TFC, TFD, TFE (TFM Music Maker exports included) |
| MIDI | MID, MIDI, KAR, RMI |
| Tracker modules | MOD, S3M, XM, IT |

## Playlist

The playlist is every playable file of a folder **and its subfolders** (up to 8
levels), sorted by path. It loads in the background while the picked track is
already playing. Modes:

* **Auto** — play the next track when one ends (on by default);
* **Shuffle** — random order; "previous" walks back through a short history;
* **Repeat** — replay the current track.

The playlist, volume and modes last until a reboot: coming back to the player
returns to the same folder and track, but nothing is written to the settings.

The screen shows the track name and format, time, volume and per-channel meters.

## Keys

The key legend is hidden by default — **F1** shows and hides it, and while it is
hidden an `F1 Help` hint sits in the bottom-right corner.

| Key | Action |
|---|---|
| **Space** / **Enter** / **P** | pause |
| **↑** / **↓** | previous / next track |
| **←** / **→** | seek 5 s back / forward |
| **PgUp** / **PgDn** | previous / next folder in the playlist |
| **Home** / **End** | first / last track |
| **F9** / **F10** (or **−** / **+**) | volume |
| **M** | mute |
| **S** | Shuffle |
| **A** | Auto |
| **R** | Repeat |
| **F5** / **Tab** / **F** | file browser (the music keeps playing) |
| **F1** | show / hide the legend |
| **Esc** | close the player |

## Network

Tracks play straight from **FTP** and **Web Archives**: the player downloads the
track and plays it, and the server folder becomes the playlist. **F5** there goes
back to the catalog. See [EN-Network](EN-Network) and [EN-Web-Archives](EN-Web-Archives).
