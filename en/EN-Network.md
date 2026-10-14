# Networking (ZiFi / ESP-01S / on-chip WiFi)

← [EN-Menu](EN-Menu)

Networking on RP2350 boards comes from an **ESP-01S** (ESP8266) module on the
UART. It runs the **stock Espressif AT firmware** — no reflashing needed.
Boards fitted with a W module (**Pimoroni Pico Plus 2 W** or **Waveshare
RP2350B-Plus-W**) need no ESP at all — they have an
[on-chip radio](#on-chip-wifi-w-modules).

The settings live in the **Network** menu and are described row by row on
[EN-Menu-Network](EN-Menu-Network). This page is about the hardware side and
what the link gives you. The online catalogs have their own page:
[EN-Web-Archives](EN-Web-Archives).

## Wiring: four wires

| ESP-01S | Board |
|---|---|
| `TX` | `RX` of the chosen pair |
| `RX` | `TX` of the chosen pair |
| `GND` | `GND` |
| `3V3` | `3V3` |

TX and RX **cross over**. `EN`, `RST`, `GPIO0` and `GPIO2` are left
unconnected. Power is 3.3 V only — the module is not 5 V tolerant.

## Pins per board

The pin pair is chosen in the menu (*Network → Transport*) and the list is built
per board. The first entry in each row is the default; the brackets say what
that choice displaces.

| Board | Default | Other options |
|---|---|---|
| Pimoroni Pico DV Demo Base | **GPIO 0/1** (the dedicated ZiFi header) | 20/21 (turns off WAV + MIDI) |
| Murmulator 2.0 | **GPIO 20/21** (turns off NESPAD) | 0/1; 22/23 (MIDI/WAV); 26/27 (NESPAD); 38/39 |
| Olimex RP2040-PICO-PC | **GPIO 20/21** (turns off NESPAD) | 2/3 (the QWST1 connector); 10/11 |
| Waveshare RP2350-PiZero | **GPIO 24/25** | 28/29; 8/9; 0/1; 20/21 (turns off the PCM5122 DAC); 22/23 (turns off MIDI) |
| Murmulator 1.x + Pico 2 | **GPIO 16/17** (turns off NESPAD) | 14/15 (NESPAD); 26/27 (turns off audio) |
| Murmulator 1.x + Pico Plus 2 W (`m1p2w`) | **on-chip WiFi** | 16/17 (NESPAD); 14/15 (NESPAD); 26/27 (turns off audio) |
| Murmulator 2.0 + Pico Plus 2 W (`m2p2w`) | **on-chip WiFi** | 20/21 (NESPAD); 0/1; 26/27 (NESPAD); 38/39 |
| Murmulator 1.x + RP2350B-Plus-W (`m1p2ws`) | **on-chip WiFi** | 16/17 (NESPAD); 14/15 (NESPAD); 40/41 (turns off audio) |
| Murmulator 2.0 + RP2350B-Plus-W (`m2p2ws`) | **on-chip WiFi** | 0/1; 20/21 (NESPAD); 22/23 (MIDI/WAV) |
| Pico DV Demo Base + a W module (`DVp2w`, `DVp2ws`) | **on-chip WiFi** | 0/1 (the ZiFi header); 20/21 (turns off WAV + MIDI) |
| Olimex PICO-PC + a W module (`PCp2w`, `PCp2ws`) | **on-chip WiFi** | 20/21 (NESPAD); 2/3 (the QWST1 connector); 10/11 |

The 38/39 pair on Murmulator 2.0 exists only on RP2350B silicon — on QFN-60
packages the firmware filters it out of the list by itself. On the RP2350B-Plus-W
it is not offered at all: GPIO38/39 belong to the radio there, and the header
positions of GP26/27 carry GPIO40/41 on that module. `m2p2w` has no 22/23 pair:
GP23 is the radio's power-on pin (WL_REG_ON) on the Pico Plus 2 W.

On a conflict ZiFi always wins: the displaced peripheral simply does not
initialise at boot, which is why picking such a pair asks for a reboot. Getting
the peripheral back means picking another pair or `Off` — through a reboot as
well.

## Instead of GPIO: a USB dongle

The ESP-01S can be attached through a **CH340 / CP210x / FTDI USB serial
dongle** rather than the board's pins. Then *Network → Transport* is set to
`USB (CH340)` and no board pin is claimed at all. Main after 1.0.7 fixes
false GPIO UART reservations with this transport: NES gamepads, MIDI, WAV
and audio output no longer yield to the configured ZiFi TX/RX pair.

## On-chip WiFi (W modules)

The same carriers — Murmulator 1.x, Murmulator 2.0, Pimoroni Pico DV Demo Base and
Olimex RP2040-PICO-PC — also take a module with a **CYW43439** radio (WiFi and
Bluetooth) in place of the Pico 2. Each of the two supported modules has its own
images (VGA/HDMI only so far; Murmulator 2.0 and PICO-PC also get
`…-VGA-HDMI-HSTX-…`):

| Module | Images | On the module |
|---|---|---|
| **Pimoroni Pico Plus 2 W** | `m1p2w`, `m2p2w`, `DVp2w`, `PCp2w` | RP2350B, radio on GP23/24/25/29 (the Pico 2 W layout), 16 MB flash, 8 MB PSRAM on GPIO47 |
| **Waveshare RP2350B-Plus-W** | `m1p2ws`, `m2p2ws`, `DVp2ws`, `PCp2ws` | RP2350B, Raspberry Pi Radio Module 2 on GPIO36–39, 16 MB flash, PSRAM pads on GPIO47 |

**`*p2w` and `*p2ws` images are not interchangeable**: the two modules wire the
radio, audio and LED to different pins. Up to and including 1.0.9 the `m1p2w` /
`m2p2w` names were Waveshare builds — for that module take `*p2ws` now. A plain
Raspberry Pi Pico 2 W has the same pins but only 4 MB of flash, which the `*p2w`
images do not fit.

* On the Pico Plus 2 W every carrier pin stays where it is with a plain Pico 2;
  the LED sits on the radio and the GP29 AY clock output is dropped. The
  RP2350B-Plus-W moves some pins (audio or the gamepad data pins to GPIO40–42,
  the LED to GPIO23).
* *Network → Transport* defaults to **`On-chip WiFi (CYW43)`**: the TCP/IP stack
  (lwIP) runs on the RP2350 itself and the firmware's ZiFi facades simply switch
  over to it. WiFi scan and connect, autoconnect, SNTP, Web Archives, the FTP
  server and the FTP/SFTP client, HTTPS and SSH all work — exactly as over an ESP,
  live log in the right pane included.
* **ZiFi NIC works through an ESP8266 emulator.** Guest programs (MRF and the
  like) talk ESP AT commands themselves, so the firmware answers them in place of
  an ESP — in the ESP8266 AT 1.7 dialect — and runs their connections over lwIP.
  The port windows are the same: the ZIFI-API FIFO, 16550 and ZX UNO. Tested with
  MRF (the zxwifi, EVO and ZX-UNO drivers). Limits: TCP only, up to 5 links; UDP,
  SSL, server mode and `AT+CWLAP` answer `ERROR`. The WiFi network is chosen in
  the menu, not by the guest: `AT+CWJAP` reports the firmware's current network
  without rejoining, and `AT+CWQAP` drops nothing. *Baud rate* here is the pace
  the guest is fed at (the same 230400 ceiling as the live NIC). Hardware Info
  shows `ZiFi NIC : On (AT emu, mux N, K links)`.
* No ESP pins are claimed with on-chip WiFi, so the NESPAD and audio stay where
  they are.
* **The radio is brought up once per session.** If it does not answer (most
  often: an image for the other module), the firmware leaves it alone until the
  next reboot, and WiFi actions log `WiFi: radio does not answer (wrong firmware
  image for this module?)`. On `*p2ws` the radio LED blinks at boot — after the
  picture is up — and a radio that does not answer shows the boot notice
  `WiFi radio not found: wrong W image?`.
* **PSRAM.** The Pico Plus 2 W already carries 8 MB of PSRAM on GPIO47. The
  RP2350B-Plus-W has U1 pads for an SOP-8 **APS6404L-3SQR-SN** (8 MB, 3.3 V) on
  the QSPI bus with CS = GPIO47. The chip is detected by itself
  (`+PSRAM on GP47: 8 MB (QSPI)` in Hardware Info) and counts as "butter" PSRAM —
  like Pico DV and RP2350-PiZero — so GS/NeoGS, Gigascreen and GMX become
  available. Without it the RP2350B-Plus-W behaves as a board with no PSRAM: on
  `m1p2ws` the Murmulator 1 carrier's own PIO PSRAM is not used.
* HDMI at **378 MHz** may lose sync on the RP2350B-Plus-W (its 3.3 V regulator
  is a linear one); **252 MHz** is clean. If the picture drops, try
  *Options → Overclock → 252 MHz* and/or *Video → HDMI → Clock drive*.

## Link speed

The rate is picked in *Network → Baud rate*: 115200, 230400, 460800, 921600.
Two different ceilings apply:

* **the live NIC** (while the Z80 is running) — no higher than **230400**;
  above that the receive handler starves;
* **host sessions** (FTP, HTTPS, SSH/SFTP) — up to the configured rate. The
  link idles at a safe speed and boosts only for the duration of a session.

## What the link gives you

| Feature | Where |
|---|---|
| **ZiFi NIC** — a network interface for ZX Spectrum software (a 16550 UART window on `#EF`), works with the **MRF** terminal and drivers | *Network → ZiFi NIC* |
| **WiFi** — scan, connect, autoconnect, with the live AT dialog in a log pane | *Network → WiFi* |
| **SNTP time sync** into the RTC | *Network → Sync time* |
| **FTP server** — share the SD card over the LAN (anonymous, active mode) | *Network → FTP server* |
| **HTTP test (curl)** — fetch an arbitrary URL and show the result; a TLS-over-ESP diagnostic | *Network → HTTP test* |

## Files over the network: the F5 browser

Once WiFi is configured, the file browser (**F5**) offers a location chooser in
the same "Open File" window:

* **Local (SD)** — the SD card.
* **Remote (FTP/SFTP)** — saved connections: an optional alias and start path,
  the password may be stored, entry is masked (**TAB** reveals), and for SFTP
  the host key is trusted on first use. Browse, download, upload, recursive
  copy and delete.
* **Web Archives** — online ZX catalogs (Virtual TR-DOS, Spectrum Computing,
  World of Spectrum, ZX-Art, Spectrum 4 Ever, Spectrum 3 (+3 DSK), ALF, TOSEC,
  VGMRips) over HTTPS. What is there and how the catalog is built is on
  [EN-Web-Archives](EN-Web-Archives).
* **Add Remote** — store a new FTP/SFTP connection.

In any of them: **Enter** quick-starts a file (download to RAM and run or
mount), **F5** saves it into a chosen SD folder, `..` or Backspace goes up, and
**Esc** closes.

The SSH/SFTP crypto (curve25519, AES-CTR, HMAC-SHA256) and the TLS for the
catalogs run on the RP2350 itself through mbedTLS — the ESP module is a plain
transport (and with on-chip WiFi the transport is lwIP on the same RP2350).

---

## Links

- [MRF](https://zxart.ee/eng/software/prikladnoe-po/mrf/tabs:releases/) — terminal and drivers for the ZiFi NIC
- [EN-Menu-Network](EN-Menu-Network) — the Network menu row by row
- [EN-Web-Archives](EN-Web-Archives) — the online catalogs: contents and how they are built
- [Pimoroni Pico Plus 2 W](https://shop.pimoroni.com/products/pimoroni-pico-plus-2-w) — a CYW43439 radio module with 8 MB PSRAM (`m1p2w` / `m2p2w` / `DVp2w` / `PCp2w` images)
- [Waveshare RP2350B-Plus-W](https://www.waveshare.com/wiki/RP2350B-Plus-W) — a CYW43439 radio module (`m1p2ws` / `m2p2ws` / `DVp2ws` / `PCp2ws` images)

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
