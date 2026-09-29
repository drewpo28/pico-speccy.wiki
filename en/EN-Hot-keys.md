# Hot keys

← [EN-Menu](EN-Menu)

The live bindings are always shown by the firmware itself: *Help → Hot keys*
(that page is built from the current settings, not from this table). Rebinding is
in *Interface → Remap hot keys*, see [EN-Menu-Interface](EN-Menu-Interface).

## Remappable

| Keys | Action |
|---|---|
| **F1** | Main menu *(fixed, cannot be rebound)* |
| **F2** | Load a snapshot file (`.SNA`, `.Z80`, `.P`, `.SPG`) |
| **F3** | Open the snapshot slot list, Enter = load |
| **F4** | The same list, Enter = save |
| **F5** | Open file (file browser) |
| **F6** | Play / Stop tape |
| **F7** | Tape browser |
| **F8** | CPU / tape stats |
| **F9** | Volume down |
| **F10** | Volume up |
| **F11** | Hard machine reset |
| **F12** | Reboot the RP2350 |
| **`** (tilde) | Max speed toggle |
| **Pause** | Pause |
| **Alt+F1** | Hardware info *(fixed)* |
| **Alt+F2** | Z80 turbo mode |
| **Alt+F3** | Quick Load snapshot |
| **Alt+F4** | Quick Save snapshot |
| **Alt+F5** | Debugger |
| **Alt+F6** | Insert disk |
| **Alt+F8** | LED indicators toggle |
| **Alt+F9** | Input poke |
| **Alt+F10** | NMI (the "magic button") |
| **Alt+F11** | Reset to… (choose what to reset into) |
| **Alt+F12** | USB firmware update mode |
| **Alt+PgUp** | Gigascreen toggle |
| **Alt+Ctrl+Home** | HDMI/VGA 60 Hz video mode |
| **Alt+Ctrl+End** | HDMI/VGA 50 Hz video mode |

These are the **defaults** (F6 in the remap list restores exactly these). Alt and
Ctrl may be combined; a taken combination is refused until the old one is
cleared.

## Not remappable

| Keys | Action |
|---|---|
| **PrtScr** | BMP screen capture to SD (`/pico-speccy/screenshots`) |
| **ScrollLock** | Cursor keys as joystick (toggle) |

On **Profi/Karabas** plain **PrtScr** toggles the XT keyboard (which is the only
way to reach that setting — it has no menu row), so screen capture moves to
**Alt+PrtScr** there, and the XT toggle is also available as **Alt+~**.

On **TS-Conf** the same two keys toggle something else: who gets **F1-F10**,
Ins/Del, Home/End and PgUp/PgDn — the menu or the guest. Usually there is nothing
to decide: a program that reads the AVR scancode log (which is how a ZX-Evo
keyboard works) is thereby saying those keys are its own, and the firmware stops
intercepting them by itself; a couple of seconds after such a program exits they
go back to the menu. That is the `AUTO` state, which is also the resting one;
each press cycles three positions:

| State | Who gets the keys |
|---|---|
| `ON` | the guest — the firmware does not intercept them at all |
| `OFF` | the menu — even while a program is reading the scancode log |
| `AUTO` | the firmware decides, from the scancode log (the default) |

A manual pick lasts only until the machine is reset: a reset is a new program, so
the state goes back to `AUTO`. **F11** and **F12** stay with the firmware either
way, and screen capture is on **Alt+PrtScr**. Every change is announced in the top
border, and the live state is in *Help → Hardware info*.

## Karabas-Pro: Menu (Win) key combos

Available on the Profi/Karabas machine only, and also not remappable.

| Keys | Action |
|---|---|
| **Menu+F1…F4** | Select ROMSET 0-3 |
| **Menu+F5** | Turbo FDC |
| **Menu+F7** | AY stereo mode: ABC → ACB → Mono → BAC → CBA (main after 1.0.7) |
| **Menu+F11** | CPU speed |
| **Menu+F12** | NMI |
| **Menu+Tab** | Swap drives A/B |
| **Menu+J** | Joystick type |
| **Menu+Esc** | Main menu |

## About turbo and max speed

* **Alt+F2** cycles the emulated Z80 speed: 3.5 / 7 / 14 / 28 MHz, remembered
  across reboots.
* **Machines whose clock is a register of their own drive it themselves**:
  TS-Conf (`ZCLK`), Scorpion GMX (`#7EFD`), Scorpion Turbo+ (a port read) and
  Profi/Karabas (`#028B`). A guest write takes effect at once, and **Alt+F2**
  there is a manual override that lasts until the machine writes the register
  again. On [Pentagon](https://en.wikipedia.org/wiki/Pentagon_%28computer%29) 1024SL port `#EFF7` still only works while the user has
  turbo enabled.
* **`** (tilde) is "max speed": the firmware stops pacing frames to real time.
  Handy on long loads.

Both keys show a short notification in the top border without stopping the
machine. A clock change made by the machine itself is announced the same way,
once the value has settled, so a program that keeps nudging the clock does not
make the line flicker.

## In menus and dialogs

| Key | Action |
|---|---|
| ↑ ↓ | Move between rows |
| → | Into the right pane / into a submenu |
| ← | Back to the left pane / up one level |
| Enter | Select / run |
| Esc, F1 | Close the menu (edits are committed) |
| F2 | Drive list — write protect; IDE — edit CHS; file browser — refresh the listing |
| F3 | Snapshot slots and config profiles — load; file browser — incremental name search |
| F4 | Snapshot slots and config profiles — save |
| F6 | Rename (snapshot slots, profiles), "all defaults" (hot key remapping); config-folder browser — rename a file |
| F7 | Config-folder browser — new folder |
| F8 | Eject (drives, and the tape in the tape browser), remove (slots, profiles, files), clear a binding |
| A letter or digit | Jump to the next row starting with it — in the menu and in the browser alike |

On a music file in the file browser **Enter** / **F2** open it in
[Pico-Zx-Player](EN-Pico-Zx-Player); the player has keys of its own — see its page.

---

## Links

_Empty for now — documentation and software for this section go here._

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
