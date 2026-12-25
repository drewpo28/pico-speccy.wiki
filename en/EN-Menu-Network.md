# Network

← [EN-Menu](EN-Menu)

This branch talks to an **ESP-01S** module running stock Espressif AT firmware
(no reflash needed) — or, on boards with a W module — **Pimoroni Pico Plus 2 W**
(`*p2w` images) or **Waveshare RP2350B-Plus-W** (`*p2ws` images) — to the
module's own CYW43439 radio with no ESP at all.
Wiring, per-board pin choices and the FTP/SFTP client have their own page:
[EN-Network](EN-Network); the online catalogs are on [EN-Web-Archives](EN-Web-Archives).

| Row | Values | Notes |
|---|---|---|
| **WiFi** | action; the row shows the state | greyed when there is no path to the ESP |
| ↳ **Transport** | `Off`, `USB (CH340)`, `On-chip WiFi (CYW43)`, `GPIO x/y` … | the list is per board; `On-chip WiFi` only on W modules |
| ↳ **Baud rate** | `115200`, `230400`, `460800`, `921600` | with on-chip WiFi: the pace the guest is fed at |
| **Time zone** | `UTC-12` … `UTC+14` | |
| **Sync time (SNTP)** | action | greyed while WiFi is off |
| ↳ **Sync at boot** | `Yes` / `No` | always editable — it is a setting for the next boot |
| **FTP server** | action | greyed while WiFi is off |
| **HTTP test (curl)** | action | greyed while WiFi is off |
| **ZiFi NIC** | `Yes` / `No` | greyed when there is no path to the ESP |

The **FTP server** and **HTTP test (curl)** rows exist only in builds with the
network client; elsewhere they are simply absent.

The logic behind the greying: **the link is configured before it is brought up.**
So `Transport` and `Baud rate` stay editable always, while everything that needs
a live link greys out until WiFi is on — an affordance instead of a toast after
the fact.

## WiFi

One row for the whole thing. The row itself shows the current state
(`WiFi On <SSID> <IP>` or `WiFi Off`).

* **not connected** → an `AT+CWLAP` scan, pick a network, enter the password,
  connect; SSID and password are saved to `wifi.cfg` in the config directory;
* **connected** → shows SSID and IP, offers to disconnect.

The whole exchange with the module streams as a **live log in the menu's right
pane**: `> tx` for what was sent, `< rx` for what came back (the password is
masked at the source, echo included). The network list is drawn in the left pane
over the menu rows; only the password entry stays a modal box. When it is over the
log is scrollable: **↑/↓, PgUp/PgDn, Home/End**, leave with **Enter** or **Esc**.
Long lines wrap to the pane width.

## Sync at boot

Whether to sync the clock over SNTP **at boot**. This is the only thing the
firmware says to the module unasked after joining: `AT+CIPSNTPCFG` plus up to 15
time queries one second apart.

Turn it off if what sits on that UART is not an ESP — a boot then costs exactly
two AT commands (`CWMODE` and `CWJAP`) and nothing else. The row is deliberately
**not** greyed with WiFi off: it is a setting for the next boot, the same class as
Time zone. The current state is reported on the *Help → Emulator info* page as
`SNTP at boot`.

The manual **Sync time (SNTP)** action is untouched — it runs when you press it.

## Transport

How the firmware reaches the ESP:

* **`Off`** — no UART is claimed at all, only the FIFO interface works. The default
  (except in the W-module images);
* **`USB (CH340)`** — the module is attached through a USB serial dongle
  (CH340 / CP210x / FTDI);
* **`GPIO x/y`** — a specific pin pair of this board. The list is built per board
  and each entry notes what it displaces (e.g. "off: NESPAD").
* **`On-chip WiFi (CYW43)`** — only in the W-module images (`*p2w` — Pimoroni
  Pico Plus 2 W, `*p2ws` — Waveshare RP2350B-Plus-W), where it is the default.
  The module's own CYW43439 radio; the
  TCP/IP stack (lwIP) runs on the RP2350 and no board pin is claimed for an ESP —
  the NESPAD and audio stay in place. Details on [EN-Network](EN-Network).

If the chosen pair shares pins with another peripheral, ZiFi has priority: the
displaced peripheral simply does not initialise at boot — which is why such a
pick asks for a reboot. Releasing works only the other way round, through a
reboot ("Freed pins: peripheral returns after reboot").

While such a pair is selected the firmware reminds you at every start, for example
`ESP on GPIO 20/21: NESPAD off`, or `ESP GPIO 20/21 conflicts with NESPAD` with WiFi
and the ZiFi NIC off.

## Baud rate

The link speed. With on-chip WiFi there is no serial link, and the row sets the
pace at which the ESP emulator feeds the guest NIC (with the same 230400
ceiling); changing it does not drop the guest's open links.

The subtlety: **the live NIC and host-side sessions use different ceilings**. The link idles at a safe rate and FTP/HTTPS/SSH sessions boost it to
the configured one. For the live NIC (with the Z80 running) the ceiling is
230400 — above that the receive handler starves.

## Time zone and Sync time (SNTP)

The offset from UTC in hours (the stored value is the offset itself). **Sync
time** sets the built-in MC146818 clock over SNTP; the module dialog is shown in
the same scrollable log as the WiFi connect.

The clock is what *Devices → CMOS + NVRAM* needs (see
[EN-Menu-Devices](EN-Menu-Devices)) and it is shown in the menu header. When WiFi
is configured and enabled, the sync also runs automatically in the background a
few seconds after start — no OSD, and without disturbing audio or video.

## FTP server

Shares the SD card over the LAN (anonymous, active mode). All session memory is
allocated on entry and freed on exit — after one start/stop cycle
*Help → Memory info* should read the same as before.

## HTTP test (curl)

On-device TLS/HTTP diagnostics: scheme (`https`/`http`), host and path are
entered as separate fields, and the result shows the status code,
`Content-Length`, how much was received, free heap before and after, and the start
of the body. Nothing is written to the card.

## ZiFi NIC

The network interface **for ZX Spectrum software** (the MRF terminal, for
instance). It exposes three host interfaces over the one ESP link: the ZIFI-API
FIFO (`#00EF`…`#C7EF`), a 16550 UART window (`#F8EF`…`#FFEF`) and a ZX UNO window
(`#FC3B`/`#FD3B`). Most real software uses the 16550 window.

The row does not depend on WiFi being on: with WiFi off the guest gets a plain
UART that the firmware never writes to. Two special cases:

* **with on-chip WiFi (CYW43)** an ESP8266 AT emulator stands in for the ESP: the
  firmware answers the guest's AT commands itself and runs its TCP links over
  lwIP (TCP only, up to 5 links; UDP, SSL, server mode and `AT+CWLAP` give
  `ERROR`; the WiFi network is chosen in the menu, the guest cannot change it).
  Details on [EN-Network](EN-Network);
* **on the Spectrum `+3 IDEDOS` the NIC is switched off** — the +3e IDE interface
  sits on the same `#xxEF` ports. WiFi, the catalog and FTP keep working.

---

## Links

- [EN-Network](EN-Network) — the full networking page: ESP-01S wiring, per-board pins, FTP/SFTP, Web Archives

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
