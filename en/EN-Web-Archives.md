# Web Archives — online catalogs

← [EN-Menu](EN-Menu) · [EN-Network](EN-Network)

**Web Archives** is a location in the file browser (**F5**) that shows online ZX
Spectrum archives as ordinary folders: walk into a catalog, pick a game,
**Enter** downloads it to RAM and runs (or mounts) it, **F5** saves it into a
chosen folder on the SD card. Pressing **Enter** again on an entry already
downloaded in this session starts the copy that is already on the card, without
downloading it again (until the next reboot). It needs a configured WiFi link (an ESP-01S, or the
on-chip radio of a W module — Pimoroni Pico Plus 2 W or Waveshare
RP2350B-Plus-W, see [EN-Network](EN-Network)).

## What is in there

Sources appear in the order listed here. What you get and how it starts depends
on the source:

| Source in the browser | Site | Contents | How it reaches the board |
|---|---|---|---|
| **Virtual TR-DOS** | [vtrd.in](https://vtrd.in/) | TR-DOS images, A–Z | ready `.trd` files, unzipped in advance (mirrored) |
| **Spectrum Computing** | [spectrumcomputing.co.uk](https://spectrumcomputing.co.uk/) | listing from the ZXDB database; tapes and snapshots | files from the site itself |
| **World of Spectrum** | [worldofspectrum.net](https://worldofspectrum.net/) | the same ZXDB listing, files from the WoS mirror | files from the site itself |
| **ZX-Art** | [zxart.ee](https://zxart.ee/) | games and demoscene (the site's JSON export) | files from the site itself |
| **Spectrum 4 Ever** | [spectrum4ever.org](https://spectrum4ever.org/) | Full Tape Crack Pack releases, raw `.tap`/`.tzx` | files from the site itself |
| **Spectrum 3 (+3 DSK)** | [spectrum3.es](https://spectrum3.es/) | Spanish +3 conversions as `.dsk` — the classic A–Z archive and the *Nueva Era* shelf merged into one alphabet (`0-9`, `A`–`Z`); ≈3300 games / ≈5560 disks | `.dsk` from the site itself; Enter mounts it into A:, switches the machine to the +3 and picks Loader for you |
| **ALF cartridges** | [zxbyte.org](http://zxbyte.org/) | ALF TV Game cartridges | files from the site itself |
| **TOSEC 2023 (archive.org)** | [archive.org](https://archive.org/details/zx_spectrum_tosec_set_september_2023) | the TOSEC Demos and Games sets as `<section>/<format>/<letter>` | single files streamed straight out of the archive.org zip packs |
| **TS-Conf prods (tslabs.info)** | [prods.tslabs.info](https://prods.tslabs.info/) | TS-Conf (ZX Evolution) demos, games and *Examples*, mostly `.spg` | mirrored; a `.spg` switches the machine to *ZX Evolution → TSConf* by itself (see [EN-Menu-Machine](EN-Menu-Machine#zx-evolution)) |
| **VGMRips music** | [vgmrips.net](https://vgmrips.net/) | VGM music packs per chip (AY-3-8910, SAA1099, SN76489, YM2203, YM2413, YM3812, YMF262) as `<chip>/<pack>/<track>` | `.vgz` from the site itself, unpacked to `.vgm` in place after the download — ready for the VGM Player plugin (see [EN-Menu-Audio](EN-Menu-Audio)) |
| **ATM-Turbo (atmturbo.nedopc.com)** | [atmturbo.nedopc.com](http://atmturbo.nedopc.com/) | ATM-Turbo 1/2/2+ software: `TR-DOS/`, `CP-M/`, `iS-DOS/` shelves | mirrored (the site is HTTP-only); `.zip` bundles with `.trd`/`.scl`/`.fdi` images that the board unpacks itself. Run them on *Machine → ATM-Turbo* (see [EN-Menu-Machine](EN-Menu-Machine#atm-turbo)) |
| **RZX Archive** | [rzxarchive.co.uk](https://www.rzxarchive.co.uk/) | ≈4000 game walkthrough recordings in folders `0-9`, `A`–`Z`; a line reads `TITLE .RZX  SUBMITTER  NOTE` | files from the site itself; ≈860 are `.zip` bundles with one recording per level. Enter starts playback, see [EN-RZX](EN-RZX) |
| **ZXTunes** | [zxtunes.com](https://zxtunes.com/) | AY/YM music by author: `<author>/<track>`, only formats the firmware plays | files from the site itself; Enter plays it in [EN-Pico-Zx-Player](EN-Pico-Zx-Player) |
| **ZX Spectrum Next (itch.io)** | [ZX Spectrum Next DB](https://leonisx.itch.io/zx-spectrum-next-db) | ≈215 free Next games and demos from itch.io | the itch.io archive is unpacked to `/tmp/next/<id>/` with all its folders and started through NextZXOS; a game already unpacked starts without a new download. Needs the *Spectrum Next* machine with NextZXOS on the card, see [EN-Spectrum-Next](EN-Spectrum-Next) |

Names with Cyrillic, spaces and brackets are shown as they are; when saving to
the card the characters FAT forbids (`\ / : * ? " < > |`) become `-`, so
downloading a whole folder under its real pack name does not fail.

A network operation — fetching a listing, connecting, downloading — can be stopped:
**Esc** or **F1** asks `Cancel the network operation?` (Yes by default), then shows
`Cancelled`, and a partly downloaded file is deleted. The transfer window title
shows the file size.

## How it works

The board never scrapes an archive itself — it reads a **static catalog** that is
built elsewhere and hosted on GitHub Pages:
<https://drewpo28.github.io/pico-spec-catalog/>. Sources:
[drewpo28/pico-spec-catalog](https://github.com/drewpo28/pico-spec-catalog).
The catalog is shared between pico-spec and pico-speccy.

**The build is a scheduled GitHub Action** (`.github/workflows/catalog.yml`,
daily at 04:17 UTC, plus on every push to the repository and by hand through
*Run workflow*). The `gen_static.py` script walks each site with its own adapter
(`app/adapters/`) — HTML scraping, a JSON API, the ZXDB dump — and renders a tree
of plain-text listings:

```
sites.tsv                 the source list: <id> <TAB> <display name>
<site>/_root.tsv          root of a source
<site>/<slug>.tsv         listing of one folder
<site>/files/<slug>/<fn>  mirrored files (already unpacked)
speedtest.bin             512 KB for Help → Speed test → Network
```

A listing line is `D <TAB> name <TAB> 0 <TAB> slug` for a folder and
`F <TAB> name <TAB> size <TAB> URL` for a file. The fourth column says where to
go: either a file mirrored on Pages (vtrd.in answers 403 to anything but a
browser and packs images in zips, so the unpacking happens at build time) or a
direct link to the site itself (Spectrum Computing, ZX-Art, spectrum3.es,
VGMRips — Pages then holds only the listings and the board downloads and unpacks
the file by itself). Mirroring is capped per run (`MAX_FILES`, 400 by default).

Why it is done there and not on the board:

* sites without an API and behind anti-bot filters (vtrd.in; spectrum3.es behind
  a Hostinger CDN with a JavaScript challenge and per-IP rate limits;
  vgmrips.net behind Anubis) are crawled from GitHub's IP with a browser
  User-Agent — the board never visits them, or visits once per file;
* listings are pre-rendered, so the browser on the board is fast and the archives
  are not hammered with thousands of small requests;
* a new source is added **to the catalog**, not to the firmware — no reflash.

**Resilience.** If a source is down, changed its markup or blocked the crawler,
the exporter does not publish an empty listing: it copies that site's subtree
from the already published Pages deploy and builds the rest. In the browser that
source simply stays as it was yesterday. The spectrum3.es crawl is also
deliberately small and slow (page cache between builds via `actions/cache`,
~300 requests a night at one per second) — after one full crawl the site's CDN
blocked the runner's IP outright.

**On the board.** TLS for the catalog and for the downloads runs on the RP2350
itself (mbedTLS); the ESP module is a plain TCP transport, and on the
RP2350B-Plus-W's on-chip WiFi the TCP/IP stack is the board's own as well.
Certificates are verified when `cacert.pem` is present in the config directory on
the card (the ISRG roots for Let's Encrypt are needed — spectrum3.es serves an
ECDSA-only chain); without the file the connection still works, unverified, with
a warning in the log. Listings are cached on the card per source, **F2**
refreshes, and the cursor and last location are remembered.

The catalog address can be overridden with the `catalog_host` key in `wifi.cfg`
(the config directory on the SD card): a full `http(s)://…` selects another
static tree, `host:port` a dynamic catalog server (the Docker service from the
same repository). Leave it empty for the stock GitHub Pages catalog.

## HDF images from spectrum3.es for the +3e

Besides `.dsk` files the site also carries game compilations for the **+3e** as
IDEDOS `.hdf` images (Ocean.hdf, US Gold.hdf and the like). They mount and work
(machine `Spectrum → +3 IDEDOS`, see [EN-Menu-Machine](EN-Menu-Machine)),
but checking them showed that **the compilations themselves are full of authoring
errors**, and every one presents as a bare "File not found" with no file name:

* launcher menu entries name a program that is not on the disk (BRUCE LEE →
  `BRUCE`, the loader is `BRUCELEE`; CHASE HQ 2 → `CHASEQ2` vs `CHASEHQ2`;
  NAVY SEALS → `NAVYSEA` vs `NAVYSEA1`/`2`/`L`);
* loaders want a file nobody copied (RAMBO's `lock48k.bin`); on US Gold.hdf 38 of
  the 101 menu entries name games that are not on the image;
* the partition directory is **full** (512/512 entries), so games that create a
  `temp.tmp` scratch file fail;
* NARC writes `A` into +3DOS's current-drive variables and always talks to the
  empty floppy — the ROM prints "Unknown disk error". That is the game's own
  behaviour.

None of it is the emulation: the image reads were diffed byte for byte against an
IDE trace. A compilation can be checked in advance with a script from the firmware
repository:

```
python3 tools/idedos_audit.py Ocean.hdf
```

It reads the `.hdf`, cross-checks every menu entry and every `"name.ext"` literal
in the loaders against the partition directory and reports how full the directory
is; it never writes to the image.

Technically all these images are "half-sector" ones (flag bit 0 in the HDF header,
256 bytes per sector — what the +3e's 8-bit interface writes); the firmware
handles that.

---

## Links

- [pico-spec-catalog](https://github.com/drewpo28/pico-spec-catalog) — the catalog repository: source adapters, exporter, GitHub Action
- [Live catalog](https://drewpo28.github.io/pico-spec-catalog/) — what the board reads (GitHub Pages)
- [spectrum3.es](https://spectrum3.es/) — +3 conversions and HDF compilations for the +3e
- [IDEDOS](https://sinclair.wiki.zxnet.co.uk/wiki/IDEDOS) — the +3e hard-disk partitioning scheme
- [vtrd.in](https://vtrd.in/) · [Spectrum Computing](https://spectrumcomputing.co.uk/) · [ZX-Art](https://zxart.ee/) · [spectrum4ever.org](https://spectrum4ever.org/) · [zxbyte.org](http://zxbyte.org/) · [TOSEC on archive.org](https://archive.org/details/zx_spectrum_tosec_set_september_2023) · [prods.tslabs.info](https://prods.tslabs.info/) · [vgmrips.net](https://vgmrips.net/) · [atmturbo.nedopc.com](http://atmturbo.nedopc.com/) · [RZX Archive](https://www.rzxarchive.co.uk/) · [zxtunes.com](https://zxtunes.com/) — the archives themselves

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: hardware docs and descriptions first, then software and images. -->
