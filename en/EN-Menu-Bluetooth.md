# Bluetooth

← [EN-Menu](EN-Menu)

*From 1.1.2.* This menu exists only in the firmware for the
**W modules** — the Pimoroni Pico Plus 2 W (`*p2w`) and the Waveshare RP2350B-Plus-W
(`*p2ws`): Bluetooth runs on the same on-chip CYW43439 radio as WiFi (see
[EN-Network](EN-Network#on-chip-wifi-w-modules)). WiFi and Bluetooth work at the same
time; at boot Bluetooth starts once WiFi has joined the access point.

| Row | What it is |
|---|---|
| **Audio out** › | speakers and headphones: the machine's sound goes to them over A2DP (called *Audio* before 1.1.4) |
| **Input** › | keyboards, mice and gamepads — Bluetooth Classic and BLE |
| **Tape in** › | *since 1.1.4 (in development)* — phones: a tape's sound from the phone feeds the tape input, see [below](#tape-in) |

## Device lists

*Audio out* and *Input* work the same way: a level listing the **added** devices (the
most recently used first) with an **Add new...** row at the end. Each list remembers
up to **8** devices, kept in the settings folder in `bt_audio.txt` and `bt_input.txt`.

| Key | Action |
|---|---|
| Enter on a device | connect / disconnect |
| F8 on a device | forget the device |
| Enter on **Add new...** | search for new devices |

The right pane shows the selected device and refreshes once a second: its MAC
address, type (Classic or LE), state, kind (keyboard, mouse, gamepad — from its HID
descriptor), the battery level of a BLE device, the maker, model and firmware
version, and for a playing speaker the codec and bitpool of the stream.

## Add new...

The search takes about 12 seconds, and devices show up in the right pane as they are
found (`searching...` in the title, then `N found`). Devices already added are tagged
`added`. Enter on a device pairs and connects it; **F5** once the search is over
searches again, **Esc** goes back.

* Put the device **into pairing mode** before the search.
* *Audio* lists audio devices only; if none turned up, any Classic device is shown —
  some speakers report a generic class.
* Pairing a keyboard may ask you to type a code on it — you get a minute for that.
  **Esc** cancels the wait for a connection.

## Audio out

While a speaker is connected the emulator's sound goes to it (`Playing through
Bluetooth.`). The speaker that was playing **reconnects by itself** after F12 and
after a machine switch. Bluetooth audio always lags a little — for games where
reaction matters the board's own output is the better choice.

## Tape in

*Since 1.1.4 (in development).* The board becomes a **Bluetooth speaker (A2DP sink)**
for a phone: the phone plays a tape's sound (a WAV / MP3 of a `.tap`) and the emulator
feeds it to the tape input live — like a real cassette deck, with no file on the SD card.

1. *Bluetooth → Tape in → Pair new...*: the board shows up on the phone as the speaker
   `Pico-Speccy` while that page is open. Pair from the phone.
2. Type `LOAD ""` on the machine and start the tape recording on the phone.

The *Tape in* list remembers the phones that played before (`bt_tape.txt` in the
settings folder). Enter on a phone listens and calls it, on the connected one
disconnects, F8 forgets it. While the board waits for a phone, *Stop listening* heads
the list. Listening runs in the background: Esc closes the menu and the board keeps
listening. The right pane shows the codec, bitpool, level, blocks and lost packets; the
**F8** window the phone, a block counter, the time and the level.

The same is on the *Devices → Tape → Bluetooth (phone)* row (`off` / `listening` /
`calling` / `playing` and the phone's name): Enter calls the last phone or opens
pairing, Enter again stops. A Bluetooth speaker that was playing is dropped: the radio
has one A2DP link.

## Input

Every added input device reconnects by itself, one at a time. A keyboard works like
a USB keyboard, a mouse like a USB mouse (Kempston, see
[EN-Menu-Devices](EN-Menu-Devices#mouse)), a gamepad like a USB gamepad
([EN-Menu-Joystick](EN-Menu-Joystick)). Mice with legacy pairing are supported.

---

## Links

- [EN-Network](EN-Network) — the on-chip WiFi of the W modules: the same boards and the same radio
- [EN-Firmware](EN-Firmware) — which image to flash on a W module

<!-- Add links for this section here. Line format:
     - [Title](URL) — what it is, briefly.
     Order: documentation and hardware descriptions first, then software and images. -->
