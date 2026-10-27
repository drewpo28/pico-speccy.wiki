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

**YMF278B (OPL4)** VGMs (1.1.1, in development) play on both halves of the chip —
FM and the 24 sample channels. They need the YRW801 ROM: built into the `-16MB`
firmware, read from the card on the 4 MB one (`/pico-speccy/roms/yrw801.rom`, see
[EN-Menu-Audio](EN-Menu-Audio#zxm-moonsound-opl4)). Arcade rips that carry their own
sample ROM inside the file play that one.

## Playlist

The playlist is every playable file of a folder **and its subfolders** (up to 8
levels), sorted by path. It loads in the background while the picked track is
already playing. Modes:

* **Auto** — play the next track when one ends (on by default);
* **Shuffle** — random order; "previous" walks back through a short history;
* **Repeat** — replay the current track. With `Forever` loops a looping track
  never ends, so Repeat has nothing to do: its legend row is dimmed then.

The playlist, volume and modes last until a reboot: coming back to the player
returns to the same folder and track, but nothing of this is written to the settings (only the loop count and fade time are, see below).

The screen shows the track name and format, time, volume and per-channel meters.

## Loops and fade

Since 1.0.10 a song with a loop point (VGM/VGZ, PT2/PT3, STC/STP/SQT, E-Tracker,
PSC/PT1/ASC/FTC/FLS/GTR/FXM/PSM/VTX, MOD/S3M/XM/IT, TFD/TFC/TFE) plays its looped
part N times and then, as it starts once more, fades out over the fade time, like VGMPlay. N and the fade
length are *Audio → Pico-Zx-Player → Loop count / Fade time* (default 2 and 5 s,
see [EN-Menu-Audio](EN-Menu-Audio#pico-zx-player)); the **L** and **F** keys cycle
them right here, applied live to the playing track (a fade already running
finishes), and they are saved when the player closes. The header shows the
current pair as `L2 F5` (`L*` = forever). The shown length is the first pass + the
further passes + the fade (no length with forever). Songs without a loop point
(`.ay`, MIDI, MP3, a VGM without a loop) play once.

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
| **L** | loop count: 1 2 3 4 5 8 forever |
| **F** | fade time: off 1 2 3 5 8 10 s |
| **F5** / **Tab** | file browser (the music keeps playing); **F** is no longer an alias since 1.0.10 |
| **F1** | show / hide the legend |
| **Esc** | close the player |

## Network

Tracks play straight from **FTP** and **Web Archives**: the player downloads the
track and plays it, and the server folder becomes the playlist. **F5** there goes
back to the catalog. See [EN-Network](EN-Network) and [EN-Web-Archives](EN-Web-Archives).
