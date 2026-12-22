# Hot keys

← [EN-Menu](EN-Menu)

The live bindings are always shown by the firmware itself: *Help → Hot keys*
(that page is built from the current settings, not from this table). Rebinding is
in *Interface → Remap hot keys*, see [EN-Menu-Interface](EN-Menu-Interface).

## Remappable

| Keys | Action |
|---|---|
| **F1** | Main menu *(fixed, cannot be rebound)* |
| **F2** | Load a snapshot file (`.SNA`, `.Z80`, `.PSS`, `.RZX`, `.P`, `.SPG`) |
| **F3** | Open the snapshot slot list, Enter = load |
| **F4** | The same list, Enter = save |
| **F5** | Open file (file browser) |
| **F6** | Play / Stop tape |
| **F7** | Tape browser |
| **F8** | CPU / tape stats |
| **F9** | Volume down |
| **F10** | Volume up |
| **F11** | Hard machine reset; on the [eLeMeNt ZX](EN-eLeMeNt-ZX) holding it for longer than 1.5 s enters SetUp |
| **F12** | Reboot the RP2350 |
| **`** (tilde) | Max speed toggle |
| **Pause** | Pause |
| **Alt+F1** | Hardware info *(fixed)* |
| **Alt+F2** | Z80 turbo mode |
| **Alt+F3** | Quick Load snapshot |
| **Alt+F4** | Quick Save snapshot |
| **Alt+F5** | Debugger |
| **Alt+F7** | [Fast menu](#fast-menu-altf7) — quick access to the common sections (1.0.9) |
| **Alt+F8** | LED indicators toggle |
| **Alt+F9** | Input poke |
| **Alt+F10** | NMI (the "magic button"); with *Devices → Multiface 128* on, its red button (1.1.8, see [EN-Menu-Devices](EN-Menu-Devices#multiface-128)) |
| **Alt+F11** | Reset to… (choose what to reset into; on the eLeMeNt ZX — `SetUp (firmware)`) |
| **Alt+F12** | Power-cycle the machine without rebooting the RP2350 (since 1.1.5; in 1.1.4 — USB firmware update mode) |
| **Ctrl+F12** | USB firmware update mode (since 1.1.5) |
| **Alt+PgUp** | Gigascreen toggle |

These are the **defaults** (F6 in the remap list restores exactly these). Alt and
Ctrl may be combined; a taken combination is refused until the old one is
cleared.

The **eLeMeNt ZX** (since 1.1.4) uses F11 as the board's RESET
button: a short press resets, **holding it for longer than 1.5 seconds enters SetUp**
(the board settings). **Win+F11** is the EXTRA button. See
[EN-eLeMeNt-ZX](EN-eLeMeNt-ZX#setup--the-board-settings).

1.0.9 drops **Alt+F6** (the insert-disk dialog — disks are mounted from
*Devices* and the **F5** file browser) and **Alt+Ctrl+Home / Alt+Ctrl+End** (the
video mode is picked in *Video*). If saved settings still hold those
combinations, the firmware clears them, so the keys are free for other actions.

## Fast menu (Alt+F7)

A small popup over the running machine. A row is picked by its **digit** (main
row or keypad) or with the cursor and Enter; Esc closes the popup.

| Digit | Row | Opens |
|---|---|---|
| **0** | Machines | the *Machine* menu |
| **1** | Config profiles | the config profile list (*Options → Config profiles*) |
| **2** | Joystick profiles | the joystick profile list (*Joystick → Profile*, see [EN-Menu-Joystick](EN-Menu-Joystick#profile)) |
| **3** | Devices | the *Devices* menu |
| **4** | Video | the *Video* menu |
| **5** | Audio | the *Audio* menu |
| **6** | CPU speed | a second popup: `3.5 MHz`, `7 MHz`, `14 MHz`, `28 MHz` |

Rows 0–5 open the full menu right at that place; Esc there returns to the
machine. **CPU speed** applies at once, without the menu: an asterisk marks the
current clock, and Esc goes back to the Fast menu. It is the same clock that
**Alt+F2** cycles. A row that is unavailable right now (profiles without an SD
card, say) is drawn dim and cannot be picked, but the row numbers never move.

## Not remappable

| Keys | Action |
|---|---|
| **PrtScr** | BMP screen capture to SD (`/pico-speccy/screenshots`) |
| **ScrollLock** / **Ctrl+J** | Keyboard joystick game mode (toggle): the keys of the overlays in *Joystick → Preferences* become pad controls, announced in the border (see [EN-Menu-Joystick](EN-Menu-Joystick#game-mode-keyboard-joystick)). **Ctrl+J** is for keyboards without ScrollLock. On ZX Evolution **BaseConf** ScrollLock switches the raster instead, as on the real board (see [EN-Menu-Machine](EN-Menu-Machine#baseconf)) |

On **Profi/Karabas** plain **PrtScr** toggles the XT keyboard (which is the only
way to reach that setting — it has no menu row), so screen capture moves to
**Alt+PrtScr** there, and the XT toggle is also available as **Alt+~**.

On the **Spectrum Next** **Alt+~** toggles the Next layout (`Next keyboard ON` /
`OFF`): left Alt = EXTEND, right Alt = GRAPH, Tab = TRUE VIDEO, `\` = INV VIDEO;
**Alt+F10** there is the Multiface NMI or the DivMMC Drive button, depending on the
personality. See [EN-Spectrum-Next](EN-Spectrum-Next#keyboard-and-hot-keys).

On the **PK Hobbit** (from 1.1.3) **Alt+~** cycles the Hobbit key
mode (Backspace and arrows / plus F1-F8 and Ins-PgDn / plain 48K combos), and
**Alt+F10** opens the SYSTEM PAGE shadow menu. See [EN-Hobbit](EN-Hobbit#keyboard).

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

On the **SAM Coupé** (from 1.1.1) the same rule covers the SAM's
**F0-F9** (the PC's numeric keypad and F1-F10): `ON` / `OFF` / `AUTO`, and in
`AUTO` the keys go to the guest while a program reads the F-key row itself. The
border shows `F-keys: ON` / `OFF` / `AUTO`. See
[EN-SAM-Coupe](EN-SAM-Coupe#keyboard-and-mouse).

On the **Enterprise** (from 1.1.2) the machine's **F1-F8** — the
PC's F1-F8 — are shared the same way. See [EN-Enterprise](EN-Enterprise#keyboard-and-joysticks).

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
| Esc, F1 | Close the menu (edits are committed). During a network operation (catalog listing, connect, download, upload) — ask `Cancel the network operation?` and stop it; a partly downloaded file is deleted |
| F2 | Drive list, IDE, esxDOS and Z-Controller — write protect; file browser — refresh the listing |
| F3 | Snapshot slots and config profiles — load; file browser — incremental name search |
| F4 | Snapshot slots and config profiles — save |
| F6 | Rename (snapshot slots, profiles), "all defaults" (hot key remapping); config-folder browser — rename a file |
| F7 | Config-folder browser — new folder |
| F8 | Eject (drives, and the tape in the tape browser), remove (slots, profiles, files), clear a binding |
| F9 | IDE — edit CHS or the SD card window, esxDOS and Z-Controller — the card window; file browser — create a blank image |
| A letter or digit | Jump to the next row starting with it — in the menu and in the browser alike |

On a music file in the file browser **Enter** / **F2** open it in
[Pico-Zx-Player](EN-Pico-Zx-Player); the player has keys of its own — see its page.

---

## Links

_Empty for now — documentation and software for this section go here._

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
