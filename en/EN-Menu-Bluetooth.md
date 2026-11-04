# Bluetooth

← [EN-Menu](EN-Menu)

*From 1.1.2 (in development).* This menu exists only in the firmware for the
**W modules** — the Pimoroni Pico Plus 2 W (`*p2w`) and the Waveshare RP2350B-Plus-W
(`*p2ws`): Bluetooth runs on the same on-chip CYW43439 radio as WiFi (see
[EN-Network](EN-Network#on-chip-wifi-w-modules)). WiFi and Bluetooth work at the same
time; at boot Bluetooth starts once WiFi has joined the access point.

| Row | What it is |
|---|---|
| **Audio** › | speakers and headphones: the machine's sound goes to them over A2DP |
| **Input** › | keyboards, mice and gamepads — Bluetooth Classic and BLE |

## Device lists

*Audio* and *Input* work the same way: a level listing the **added** devices (the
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

## Audio

While a speaker is connected the emulator's sound goes to it (`Playing through
Bluetooth.`). The speaker that was playing **reconnects by itself** after F12 and
after a machine switch. Bluetooth audio always lags a little — for games where
reaction matters the board's own output is the better choice.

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
