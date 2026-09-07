# Joystick

← [EN-Menu](EN-Menu)

| Row | Values |
|---|---|
| **Joystick type** | `Cursor`, `Kempston`, `Sinclair 1`, `Sinclair 2`, `Fuller` |
| **Keyboard mapping** | key assignment dialog |
| **Preferences** › | submenu, see below |

## Joystick type

Which joystick interface the emulated machine sees: the cursor keys,
[Kempston](https://sinclair.wiki.zxnet.co.uk/wiki/Kempston_Joystick_Interface) on port `$1F`,
the [Sinclair 1 / Sinclair 2](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Interface_2) keyboard rows
of the ZX Interface 2, or [Fuller](https://sinclair.wiki.zxnet.co.uk/wiki/Fuller) on port `$7F`.

Two real joysticks (up to 8 buttons), USB gamepads (XInput — Xbox 360/One,
DualShock 4, DualSense, and generic HID gamepads with auto-detected report
descriptors and analog triggers) and NES pads are supported.

The type also has a hot key — on Karabas it is **Menu+J**.

## Keyboard mapping

A dialog that maps ZX keyboard keys onto joystick directions and buttons — useful
for games that support none of the standard interfaces.

## Preferences

| Row | Values | What it does |
|---|---|---|
| **Cursor as joy** | `Yes` / `No` | the cursor keys act as a joystick. Toggled live by **ScrollLock** |
| **Joy to cursor** | `Yes` / `No` | the reverse: the joystick emits cursor keypresses |
| **TAB as Fire 1** | `Yes` / `No` | TAB as the first button |
| **R.Enter as Space** | `Yes` / `No` | the keypad Enter as Space |
| **WASD as Kempston** | `Yes` / `No` | WASD as a Kempston joystick |
| **Second joystick** | `DPAD #1`, `DPAD #2`, `NUMPAD` | what counts as the second joystick |
| **Kempston port** | `0x1F`, `0x37`, `0x5F` | the Kempston port |

### About WASD as Kempston

The option emits **joystick events only**, never menu-navigation keys. That is
deliberate: in the new UI letters are letters (text fields, search, first-letter
jump), and previously, with the option on, typing "ma" into a password field came
out as "am" — the `a` moved the cursor left first. Arrows and gamepads of course
still navigate the menu.

### About the Kempston port

Port `0x1F` (the standard one) overlaps other decodes on some machines: on
[Scorpion](https://en.wikipedia.org/wiki/Scorpion_ZS-256) it is open to the FDC under SYSEN/DOSEN, and on [Byte](https://speccy.info/%D0%91%D0%B0%D0%B9%D1%82) `#1F`/`#9F` toggles
the ROM test. If [Kempston](https://sinclair.wiki.zxnet.co.uk/wiki/Kempston_Joystick_Interface) gets in the way, try `0x37` or `0x5F`.

---

## Links

- [Kempston Joystick Interface](https://sinclair.wiki.zxnet.co.uk/wiki/Kempston_Joystick_Interface) — port `$1F` and its bit layout
- [ZX Interface 2](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Interface_2) — the key mapping behind `Sinclair 1` and `Sinclair 2`
- [Fuller](https://sinclair.wiki.zxnet.co.uk/wiki/Fuller) — the Fuller Box joystick on port `$7F`, bits active low

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
