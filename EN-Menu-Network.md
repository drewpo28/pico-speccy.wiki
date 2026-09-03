# Network

← [EN-Menu](EN-Menu)

This branch talks to an **ESP-01S** module running stock Espressif AT firmware
(no reflash needed). Wiring, per-board pin choices, the FTP/SFTP client and Web
Archives have their own page: [EN-Network](EN-Network).

| Row | Values | Notes |
|---|---|---|
| **WiFi** | action; the row shows the state | greyed when there is no path to the ESP |
| ↳ **Transport** | `Off`, `USB (CH340)`, `GPIO x/y` … | the list is per board |
| ↳ **Baud rate** | `115200`, `230400`, `460800`, `921600` | |
| **Time zone** | `UTC-12` … `UTC+14` | |
| **Sync time (SNTP)** | action | greyed while WiFi is off |
| **FTP server** | action | greyed while WiFi is off |
| **HTTP test (curl)** | action | greyed while WiFi is off |
| **ZiFi NIC** | `Yes` / `No` | greyed while WiFi is off |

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

## Transport

How the firmware reaches the ESP:

* **`Off`** — no UART is claimed at all, only the FIFO interface works;
* **`USB (CH340)`** — the module is attached through a USB serial dongle
  (CH340 / CP210x / FTDI);
* **`GPIO x/y`** — a specific pin pair of this board. The list is built per board
  and each entry notes what it displaces (e.g. "off: NESPAD").

If the chosen pair shares pins with another peripheral, ZiFi has priority: the
displaced peripheral simply does not initialise at boot — which is why such a
pick asks for a reboot. Releasing works only the other way round, through a
reboot ("Freed pins: peripheral returns after reboot").

## Baud rate

The link speed. The subtlety: **the live NIC and host-side sessions use different
ceilings**. The link idles at a safe rate and FTP/HTTPS/SSH sessions boost it to
the configured one. For the live NIC (with the Z80 running) the ceiling is
230400 — above that the receive handler starves.

## Time zone and Sync time (SNTP)

The offset from UTC in hours (the stored value is the offset itself). **Sync
time** sets the built-in MC146818 clock over SNTP; the module dialog is shown in
the same scrollable log as the WiFi connect.

The clock is what *Devices → RTC + NVRAM* needs (see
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

---

## Links

- [EN-Network](EN-Network) — the full networking page: ESP-01S wiring, per-board pins, FTP/SFTP, Web Archives

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
