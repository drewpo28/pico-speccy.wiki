# Joystick

← [EN-Menu](EN-Menu)

| Row | Values |
|---|---|
| **Profile** | a list of 16 joystick profiles, opened right in the right pane |
| **Setup mode** | `On` / `Off` — set the pad up while the game runs, see [below](#setup-mode) (1.1.5) |
| **Preferences** › | submenu, see below |

Since 1.0.9 the **Joystick type** and **Keyboard mapping** rows are gone: the
joystick type and the button map make up a **profile**, and both are edited on
one page.

**The menu from a pad** (since 1.1.8): **Select + Start** together, in either order, on any
pad (USB, XInput, Bluetooth, NES/SNES) opens the menu, and closes it when it is open. In
the menu **B** is Esc: a level up, a dialog cancelled (not in the game, the debugger or
*Test joystick* on the [mapping page](#the-mapping-page), where B lights its own cell).

## Profile

A joystick profile is an **interface type** plus the **map of the pad's 14
controls**. They are kept together because the same map means different things on
different interfaces. There are up to **16** profiles, each with a slot number
(`#01`…`#16`) and a name of up to 23 characters; an empty slot shows only its
number. An SD card is needed: without one the row is hidden and the mapping page
changes only the live pad.

Collapsed, the row shows the live profile's name. An asterisk after it (`Elite*`)
means the live pad no longer matches the profile — say the type was cycled with a
hot key. `(unsaved)` means the live pad has no profile.

| Key | In the profile list |
|---|---|
| **Enter** | use the profile; on an empty slot, create a new one |
| **F4** | edit (the mapping page, see below) |
| **F6** | rename |
| **F8** | remove; the slot empties, the others keep their numbers |

A new profile always starts from the defaults — `Kempston` and its standard map —
never from the live pad. Its name is asked on the first save, and a name already
used by another profile is refused (`Name already in use`).

The chosen profile is remembered in the settings and survives a reboot. A shortcut
to the list is **Alt+F7 → 2** ([Fast menu](EN-Hot-keys#fast-menu-altf7)).

### The mapping page

The pad is drawn as it looks: the D-pad `Up` / `Down` / `Left` / `Right`, `Start`,
`Select`, buttons `A` `B` `C` `X` `Y` `Z`, `L2`, `R2`. The cursor walks the pad's
plan, not a list.

| Element | What it does |
|---|---|
| **Type** | the first field: the joystick interface — `Cursor`, [`Kempston`](https://sinclair.wiki.zxnet.co.uk/wiki/Kempston_Joystick_Interface), [`Sinclair 1`, `Sinclair 2`](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Interface_2), [`Fuller`](https://sinclair.wiki.zxnet.co.uk/wiki/Fuller). On a change the firmware offers the new type's default map; "no" keeps the current one |
| pad control + **Enter** | pick the ZX key or joystick direction for this control |
| pad control + **Del** | clear the assignment |
| **Save** | write the profile into its slot and make it live. A new profile asks for a name first; with no free slot you get `No free slot: 16 profiles at most` |
| **Load defaults** | the standard map of the chosen type (into the working copy only — it can still be backed out until Save) |
| **Test joystick** | the real pad's pressed controls light up on the plan. Leave with Esc or by holding **B** on the pad |

Esc with unsaved changes asks "Save the joystick mapping?". The test runs on the
working copy, and the previous pad is put back when you leave it.

Two real joysticks (up to 8 buttons), USB gamepads (XInput — Xbox 360/One,
DualShock 4, DualSense, and generic HID gamepads with auto-detected report
descriptors and analog triggers) and NES pads are supported. From 1.1.3 (in
development) a SNES pad on the Murmulator connector also has its **X / Y / L / R**
buttons — they reach the pad map and *Joystick → Test* like the USB pads' extra
buttons (X = Joy.X, the rest unassigned by default). On the W modules
gamepads also connect over Bluetooth — see [EN-Menu-Bluetooth](EN-Menu-Bluetooth).

From 1.1.2 a USB gamepad with no dedicated driver is decoded by its
HID report descriptor: the X/Y axes, the hat and the buttons are found when it is
plugged in; button 1 is Fire, 2 the second Fire, 3/4 X/Y, 5/6 L/R, 7/8 L2/R2,
9 Select, 10 Start. Such pads (the Logitech Precision with its 4-byte report, for
one) used to be dead or misread. Betop / ShanWan / GameSir G3w pads (`20BC:5500`)
report their buttons in Android order and are remapped to the usual one.

The type also has a hot key — on Karabas it is **Menu+J**. The profile stays as it
is, and the **Profile** row gains an asterisk.

### Kempston bits

The Kempston byte (`#1F`) is `Right Left Down Up Fire Fire2 Select Start`, bits 0…7.
Since 1.1.5 **Select** drives bit 6 — it used to be the pad's **X**,
whose default is now unassigned (a profile that still maps X to `Joy.X` makes it a
second Select). Start and Select go through their own map slots, so a pad's Select
mapped to Fire or Up now reaches the game from NES, USB and Bluetooth pads alike.

## Setup mode

*Since 1.1.5.* **Joystick → Setup mode → On** lets you set the pad up
while the game runs; it is never saved and is off after a reboot.

* **Every press** shows the control and what it does in the top border for 1.5 s:
  `A > Fire`, `Down > Q`. When the game does not read the port, the banner says so
  (`X > Down, game not reading #1F`) — the mapping is right, the game wants another
  interface.
* **Hold a pad control for 1 s** to give it a new job. The game pauses and the banner
  asks `Learn <control>: press a key or button`:
  * a **keyboard key** — the control now presses that key;
  * **another pad control** — the control copies its job (a control with no job is
    refused);
  * the **same control again** — steps through the joystick actions; the one shown
    2 s later stays.

  **Esc** or 10 s without a press leaves the control unchanged.
* The session starts from the **type's default map** (the live pad is put aside and
  comes back if nothing is learned); if the live profile is already a `PadSetup…`
  one, it continues that one.
* Changes are kept in memory. **Setup mode → Off** asks for a profile name
  (`PadSetup`, `PadSetup2`…) and only then writes `joystick.cfg`; Esc at that
  prompt drops the changes.
* Only real pad presses count: keys acting as a joystick and key
  auto-repeat neither start a hold nor act as a control.

### The `joystick.cfg` file

All profiles live in one text file, `/.config/pico-speccy/joystick.cfg` (next to
`wifi.cfg`), which can be edited on a PC. One line per slot:

```
# name <TAB> type <TAB> 14 assignments, comma-separated
Kempston pad	Kempston	DPAD_LEFT,DPAD_RIGHT,DPAD_UP,DPAD_DOWN,DPAD_START,DPAD_SELECT,DPAD_FIRE,DPAD_ALTFIRE,NONE,NONE,NONE,NONE,NONE,NONE
-
Q-A-O-P	Cursor	O,P,Q,A,NONE,NONE,SPACE,M,NONE,NONE,NONE,NONE,NONE,NONE
```

* The order of the 14 assignments: `Left`, `Right`, `Up`, `Down`, `Start`,
  `Select`, `A`, `B`, `C`, `X`, `Y`, `Z`, `L2`, `R2`.
* The type is a word (`Cursor`, `Kempston`, `Sinclair1`, `Sinclair2`, `Fuller`)
  and keys are names (`SPACE`, `RETURN`, `A`, `DPAD_FIRE`, `NONE`, …), not
  numbers, so the file survives firmware updates.
* A `-` line is an empty slot: the profiles below it keep their numbers.
* `#` starts a comment. An unknown key name reads as `NONE`, a malformed line is
  skipped, and when a name repeats the first line wins.

### The profile in a `.pss` snapshot

A [PSS](EN-PSS) snapshot records the live pad: the profile name, the type and the
map. When the snapshot is loaded:

* if `joystick.cfg` has a profile of that name, **that one** is used, not the copy
  in the snapshot — your later edits to the map for this game win;
* if there is no such profile, the snapshot's map is used for this session and the
  firmware asks "Save joystick profile "…"?" — "yes" writes it into the first free
  slot;
* if the pad had no profile when the snapshot was saved, the map is simply
  restored.

So the map travels with the game: save it into a quick slot, and on another board
the joystick comes along with the snapshot. The F5 browser shows a
`Joystick: <name> (<type>)` line for a `.pss`.

## Preferences

| Row | Values | What it does |
|---|---|---|
| **Keyboard joystick** | `Yes` / `No` | **game mode**: the keys of the overlays enabled below become pad controls. Toggled live by **ScrollLock** or **Ctrl+J**, remembered; off by default |
| ↳ **Arrows + Ctrl** | `Yes` / `No` | the cursor keys are the directions, left Ctrl fire, right Ctrl fire 2 (default off) |
| ↳ **WASD + K/L** | `Yes` / `No` | W/A/S/D are the directions, L fire, K fire 2 (default on) |
| ↳ **Numpad** | `Yes` / `No` | the numeric keypad is the directions (1, 3, 7, 9 diagonals), `+` / `.` fire, `0` fire 2 (default on) |
| ↳ **TAB as fire** | `Yes` / `No` | TAB is fire |
| **NES Joy to cursor** | `Yes` / `No` | the NES pad emits cursor keypresses (the NES/SNES connector only; USB and Bluetooth pads are not affected) |
| **R.Enter as Space** | `Yes` / `No` | the keypad Enter as Space |
| **Second joystick** | `DPAD #1`, `DPAD #2`, `NUMPAD` | what counts as the second joystick |
| **Kempston port** | `0x1F`, `0x37`, `0x5F` | the Kempston port |
| **Lynx socket** | `Left (7A)`, `Right (7B)` | Camputers Lynx only (1.1.8): the socket pad 1 goes to, pad 2 gets the other; see [EN-Lynx](EN-Lynx#joysticks) |

### Game mode (Keyboard joystick)

Since 1.1.6 the keyboard is either a keyboard or a joystick, never
both at once. The old *Cursor as joy*, *WASD as Kempston* and *TAB as Fire 1* rows are
gathered under **Keyboard joystick**: the four overlay rows are greyed while it is off.

* **Game mode on** (ScrollLock / Ctrl+J, announced in the border and by the Scroll Lock
  LED): a key of an enabled overlay is **only** a pad control. It goes through the
  joystick profile like a real pad: with *Down* = `8` in the profile, both the Down arrow
  and S give `8`. Its own meaning is gone — W is Up, not the letter `w`, the arrow does
  not give CS+5…8, Ctrl is fire, not Symbol Shift.
* **Game mode off**: the keyboard is just a keyboard and the profile does not touch it.
  Before, a profile with pad buttons on keys (Goblins on the ATM) made K, L, WASD and the
  numpad press those keys as well.
* **In the menu**, with game mode and the *WASD + K/L* overlay on, W/A/S/D walk the menu
  like the arrows, L is Enter and K is Esc (never in a text field or the debugger).
  Without game mode letters stay letters: search and first-letter jump work.
* Hot keys read the physical keys. With *Arrows + Ctrl* on, Ctrl is fire in game mode,
  so other Ctrl hot keys do not work there; **Ctrl+J** always does (fire gets pressed
  first).
* *Second joystick* = `NUMPAD` is a setting of its own: the numpad is then always
  joystick 2, whatever the game mode.
* The old *Cursor as joy* setting is not carried over — game mode is off after the
  update.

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
