# Interface

← [EN-Menu](EN-Menu)

Everything about the firmware's own UI: menu look, hot keys, indication. These
rows used to live in Options, mixed in with machine preferences.

| Row | Values | Applied |
|---|---|---|
| **Theme** | `Slate`, `ZX Spectrum` | live, visible on the spot |
| ↳ **VGA colors** | `Solid 2:2:2`, `Dithered` | live, visible on the spot |
| **Corners** | `Rounded`, `Square` | live, visible on the spot |
| **Menu sound** | `Off`, `Low`, `Normal`, `Loud` | live |
| **Key repeat delay** | `250 ms`, `500 ms`, `750 ms`, `1000 ms` | live |
| **Remap hot keys** | action list | live |
| **LED indicators** | `Yes` / `No` | live |
| ↳ **Icons** | `Classic`, `Colour` | live |
| ↳ **Solid background** | `Yes` / `No` | live |
| ↳ **LED legend** | reference page | — |
| ↳ **Board LED on SD access** | `Yes` / `No` | live |
| ↳ **SD / HDD / CD icon** | `Yes` / `No` (default `Yes`) | live |

All three look settings apply **instantly, without leaving the menu**: the
framebuffer stores palette indices, so re-installing the palette recolours the
open menu, and the corner switch simply redraws the chrome.

## Theme

| Theme | What it is |
|---|---|
| `Slate` | the cool neutral dark scheme (default) |
| `ZX Spectrum` | the classic pico-spec menu colours: black ink on white paper, a bright cyan selection band |

Worth knowing: `ZX Spectrum` is a **light** scheme, so its colour roles are
inverted (the "bright ink" role becomes black). Every channel of that theme sits
on the {00,AA,FF} grid — which is exactly the VGA DAC grid — so on VGA it is
always solid and the *VGA colors* setting does not apply (the row greys out).

## VGA colors

With *Video → VGA → Colour → PWM (per pixel)* selected, this row is hidden.
Select `Dither (2x2 block)` to use it.

The row is shown **only while the VGA output is live** (on HDMI the menu is
always drawn at full colour depth) and is active only with the `Slate` theme.

| Variant | What it is |
|---|---|
| `Solid 2:2:2` | the palette snapped to the VGA DAC grid: solid fills with no dither texture, but coarser colours |
| `Dithered` | the full-depth scheme through a Bayer dither |

## Corners

Rounded or square window and dialog corners.

## Menu sound

How loud the menu's own click is. It is played on top of the machine's audio at
full scale, so it gets its own attenuation rather than following the emulator
volume: `Loud` is what the firmware always did, `Normal` (the default) is half
that, `Low` a quarter, `Off` skips the click.

## Key repeat delay

*From 1.1.2.* A held key in the firmware's menu, file browser and
dialogs repeats like a PC keyboard: after the delay set here (`500 ms` by default)
it repeats about 30 times a second. Repeats never pile up: a new one is not added
while the last is unread, so the cursor stops the moment the key is released. It
used to be a 600-750 ms delay and about 7 repeats a second.

The emulated machine is not affected: the ZX does its own auto-repeat in ROM.

## Remap hot keys

Hot key rebinding. In the list:

| Key | Action |
|---|---|
| Enter | assign a new key to this action |
| F6 | restore all default bindings |
| F8 | clear the selected binding |
| Esc | leave and keep the changes |

While assigning, press the combination to bind, or **Esc** to cancel.

Rules:

* greyed rows are fixed and cannot be rebound (**F1** always opens the menu,
  **Alt+F1** the hardware info);
* **Alt** and **Ctrl** may be combined with a key;
* a combination already used by another action is rejected — clear that one
  first;
* a cleared action stays available from the menu, it just has no shortcut.

The full list of actions and defaults: [EN-Hot-keys](EN-Hot-keys).

## LED indicators

An on-screen overlay of hardware state: FDD activity, SD card, IDE/HDD, MIDI TX,
tape, network (ZiFi TX/RX), sound chips and so on. Also toggled by **Alt+F8**.

* **Solid background** (1.0.9) — the indicators are drawn on a panel of their own
  next to the F8 stats box instead of bare over the border, so they stay readable
  in modes with a thin border or none (Profi DS80, GMX 640×200, TS-Conf,
  *Render border* = `No`). Available while the indicators are on.
* **LED legend** — what the glyphs mean. Always available, including while the
  indicators are off: it is reference material, as useful before you turn them on
  as after.
* **Board LED on SD access** — blink the board's own LED on card access.
* **Icons** (*since 1.1.4, in development*) — the glyph style: `Classic` is the old
  one-colour set, `Colour` the colour icons (body in the state colour, an accent per
  icon). Available while the indicators are on.
* **SD / HDD / CD icon** (*since 1.1.4, in development*) — the SD card and IDE drive
  (HDD or CD) icons in the top-right corner of the screen: blue read, red write.
  DivIDE (esxDOS in IDE mode) lights them as well.

Since 1.1.4 the SD and IDE icons light only when **a sector really moves**, not on
any port access: SD means the guest's SD interfaces only (esxDOS / DivMMC,
Z-Controller); +3 / SAM / Enterprise floppy images show on the FDD indicator.

---

## Links

_Empty for now — documentation and software for this section go here._

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
