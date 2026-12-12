# Reset

← [EN-Menu](EN-Menu)

Actions only — they take effect immediately by definition, and three of them
reboot.

| Row | What it does |
|---|---|
| **Soft reset (warm)** | a warm reset of the emulated machine |
| **Hard reset (cold)** | a full machine reset (like a power cycle; on the Enterprise an EXOS cold start) |
| **Hard RP2350 reset** | reboots the board itself (through the watchdog) |
| **MurmulatorOS** | remove MurmulatorOS and reboot (the row exists only when MOS is found) |
| **Reset to defaults** | reset all settings and reboot |

Each destructive action asks first: "Reboot the board?", "Reset all settings and
reboot?", "Remove MurmulatorOS and reboot?".

The old **Save my settings / Load my settings** rows are gone from here: named
config profiles replaced them — *Options → Config profiles*, 40 slots instead of
one "my" configuration (see [EN-Menu-Options](EN-Menu-Options)).

## Hot keys

| Keys | Action |
|---|---|
| **F11** | reset (the machine's reset button) |
| **F12** | reboot the RP2350 |
| **Alt+F11** | Reset to… (a chooser: TR-DOS, 128K, 48K, service monitor, `+3` / `48 BASIC` on the +3, their own lists on TS-Conf, KAY and ATM-Turbo — depends on the machine; on the Quorum `ROM-MENU` / `TR-DOS` / `128K` / `48K`, on the Quorum 64 `TR-DOS` / `48K`; on the Enterprise and with DivMMC: Soft reset (warm) / Hard reset (cold)) |
| **Alt+F10** | NMI (the "[magic button](https://en.wikipedia.org/wiki/Multiface)") |
| **Alt+F12** | power-cycle the machine without rebooting the RP2350 (since 1.1.5) |
| **Ctrl+F12** | reboot into USB firmware update mode (before 1.1.5 — **Alt+F12**) |

## What F11 resets, and what it keeps

**F11** behaves like the reset button of a real machine: RAM is
**kept**. The power-on screen garbage — the real DRAM wake-up checkerboard
(КР565РУ5/4164) that the ROM then clears — appears only on a cold start, i.e.
power-on or a board reboot (F12, *Hard RP2350 reset*).

**Switching machines from the menu is a power cycle, not a reset**, so guest RAM
is filled with the same power-on garbage there. Otherwise firmware that keeps its
state in RAM across resets (the ProfROM/GMX service monitor keeps its settings in
page `#78`) would start on the previous machine's data.

**Hard RP2350 reset** / **F12** now return the clock and core voltage to their boot
values before rebooting — otherwise the bootrom did not come up on some
Murmulator 1 + Pico 2 boards and the board needed a power cycle.

**Alt+F12** *(since 1.1.5)* power-cycles the machine without
rebooting the RP2350: RAM gets the power-on garbage, the ROMs are bound again, esxDOS,
the Next and the Enterprise start cold, while the clock, core voltage, PSRAM, video, USB
and network keep running. When the machine needs another memory layout it is a full
reboot, as F12. USB firmware update mode moved to **Ctrl+F12**; saved settings with the
old Alt+F12 are moved over by themselves.

**Settings reboots** *(since 1.1.5)* — a machine switch to another
memory layout, a config profile, a `.pss` / `.nex` and so on — are now warm: unless the
video mode or overclock changed, the RP2350 restarts without ramping the voltage, PLLs
and PSRAM again and without the "Hold R / Hold S" window, which now belongs to power-on
and F12 only.

## Machine-specific notes

* **Spectrum +3**: *Reset to…* offers `+3` (the 128 menu with `Loader`) and
  `48 BASIC`. The disk in A: stays mounted across the reset; pick `Loader` in the
  menu to boot it.
* **Scorpion**: *Reset to…* offers the service monitor and [TR-DOS](https://en.wikipedia.org/wiki/TR-DOS). Entering
  TR-DOS with a disk mounted can pause for up to ~3 s — that is the drive motor
  spin-down, exactly as on real hardware and in ZXMAK2.
* **Profi / Karabas**: *Reset to…* offers `Service ROM`, [TR-DOS](https://en.wikipedia.org/wiki/TR-DOS), `128K` and `48K`.
  The Karabas ROM set is not changed by it — that is a separate pick, from the menu
  row or with **Menu+F1…F4** (see [EN-Menu-Machine](EN-Menu-Machine)).
* **TS-Conf**: *Reset to…* offers `TS-BIOS Setup`, `Boot from SD (boot.$c)` and
  direct boots of a ROM page (`TR-DOS`, `128K` / `Mr Gluk`, `48K`) — the list
  depends on the ROM set, see [EN-Menu-Machine](EN-Menu-Machine). Only the first
  entry goes through Setup; the rest are cold boots of that page, applying the same
  NVRAM cells the BIOS's own reset does (the ZX palette included).
* **KAY / ZXM-Phoenix**: *Reset to…* offers `Service`, `TR-DOS`, `128K` and
  `48K`. The KAY256 Turbo and the ZXM-Phoenix ship no service ROM, so they have
  no `Service` entry. See [EN-Menu-Machine](EN-Menu-Machine#nemo-kay-and-zxm-phoenix).
* **ATM-Turbo**: *Reset to…* offers `BIOS`, `CP/M`, `TR-DOS`, `128K` and `48K`,
  plus `ATM3 test` on the ATM-Turbo 3. `CP/M` goes through the BIOS with its boot
  menu answered for you; the other entries start that ROM directly, skipping the
  menu. See [EN-Menu-Machine](EN-Menu-Machine#atm-turbo).
* **NeoGS**: a ZX reset does not reset it (nor does it on the [real card](https://speccy.info/NeoGS)) — only
  the host FIFOs are flushed. **F11** resets the card fully.
* **Byte**: the built-in ROM memory test is started by holding **Ы+В+А** (S+D+F)
  through **F11** with COBMECT mode off. F12 will not do: a USB keyboard cannot
  finish enumeration before the ROM samples the matrix.

## Factory reset without the menu

Hold **R** or **Del** while powering the board up — all settings are wiped and
replaced with the defaults. An on-screen prompt guides the hold window; it works
with both PS/2 and USB keyboards, also with a key held before the keyboard came up.

Since 1.1.6 (in development) the reset asks **no confirmation**: it is there for when
the screen does not work, and a dialog nobody can see only got in the way. The board
reboots at once; a key still held does not reset it a second time. Before, only **R**
worked, and with a confirmation.

Holding **S** in the same window starts the built-in game (see
[EN-Menu-Machine](EN-Menu-Machine)).

There is no third combination any more: **Hold M** ("revert to my Default") went
with the `default.nvs` file it pointed at, replaced by config profiles
(*Options → Config profiles*). A factory reset is now simply deleting the settings
file of the current version.

---

## Links

- [Multiface](https://sinclair.wiki.zxnet.co.uk/wiki/Multiface) — the "magic button" interfaces: One, 128 and 3
- [Non-Maskable Interrupt](https://sinclair.wiki.zxnet.co.uk/wiki/Non_Maskable_Interrupt) — what the NMI hot key does to the Z80

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
