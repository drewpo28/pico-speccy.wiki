# Disk images: esxDOS and IDE/HDD

← [EN-Menu](EN-Menu) · [EN-Menu-Devices](EN-Menu-Devices)

What the files mounted in *Devices → esxDOS* and *Devices → IDE / HDD* actually
are, which formats the emulator understands, what it can create on its own, and
how to build or edit such images on a PC.

## At a glance: what each interface takes

| Interface | Images | Where it mounts |
|---|---|---|
| **esxDOS → DivMMC** | `.mmc` — a sector-level card image (FAT16/FAT32) | *Devices → esxDOS → Disks hd0 / hd1*, slot hd0 |
| **esxDOS → DivIDE** | `.hdf` (RS-IDE), **Fixed** `.vhd`, raw `.hdd` / `.img` (FAT inside) | same rows, hd0 (master) and hd1 (slave) |
| **esxDOS → DivSD** | no image — the guest sees the **real SD card** | — |
| **IDE / HDD** | `.hdf` (RS-IDE, half-sector images included), raw `.hdd` / `.img`, **Fixed** `.vhd`, `.iso` (ATAPI CD-ROM) | *Devices → IDE / HDD → Images*, hd0 / hd1 |
| Betadisk | `TRD`, `UDI`, `FDI` (read and write), `SCL` and `TD0` (read-only; the first write to an `.scl` creates a `.trd` beside it and carries on there) | *Devices → Betadisk → Drives A-D* |
| MB-02+ | `MBD` | *Devices → MB-02+ → Drives 1-4* |
| +3DOS | `.dsk` (CPCEMU and Extended) | *Devices → +3DOS* |

One rule throughout: the emulator serves an image **sector by sector** and never
parses the filesystem inside it — the only thing it reads is the header that
identifies the format and the geometry. Whatever FAT, MBR or IDEDOS partitioning
lives inside is the guest system's business.

An image is opened read/write; a read-only file is picked up read-only, which
the log (*Debug → UART console*) reports as `opened read-only`.

---

## esxDOS: DivMMC, DivIDE, DivSD

### What goes inside the image

The interface emulation carries no esxDOS of its own — you need the distribution
from [esxdos.org](https://esxdos.org/index.html): the **`BIN`** and **`SYS`**
directories in the root, plus an empty **`TMP`** for temporary files. Without
them esxDOS boots but finds neither dot commands nor the NMI browser.

| Mode | Where `BIN` / `SYS` go |
|---|---|
| `DivMMC` | into the `.mmc` image (slot hd0) |
| `DivIDE` | into the `.hdf` / Fixed `.vhd` / `.hdd` / `.img` image (slot hd0) |
| `DivSD` | straight into the root of the real SD card |

### Default paths

With an empty slot the emulator tries `/esxdos.mmc` (DivMMC) or `/esxdos.hdf`
(DivIDE) in the card root. Your own file is picked in
*Devices → esxDOS → Disks hd0 / hd1*: **Enter** mounts, **F8** ejects.
In the file browser, **Enter** mounts an image in hd0; **F5** on the file opens
the slot picker. DivMMC uses `.mmc`; DivIDE accepts `.hdf`, Fixed `.vhd`,
`.hdd` and `.img`.

DivIDE VHD/HDD/IMG support was added to main after 1.0.7. For these three
extensions the browser uses DivIDE when selected, otherwise an enabled
IDE/HDD scheme. With neither interface available, it reports
`Enable DivIDE or IDE first`.

### Limits worth knowing

* **Filesystem** — FAT16 or FAT32; esxDOS reads and writes both (volumes over
  2 GB need FAT32). The emulator does not look at it at all.
* **DivMMC** reports the card as SDHC (sector addressing), so an ordinary card
  image works with or without a partition table, as long as esxDOS can read it.
* **DivIDE** takes only the data offset and the ATA IDENTIFY out of the HDF
  header. It does **not** support the half-sector flag — esxDOS wants a plain
  512-bytes-per-sector image (see the +3e note below).
* **Fixed VHD**: the footer is hidden from the guest; dynamic/differencing
  VHD and images with a missing footer signature or invalid data size are rejected. DivIDE raw
  images must use `.hdd` or `.img` and a size divisible by 512 bytes.
  A malformed HDF does not fall back to raw disk data.
* On **+3 IDEDOS (+3e)** and **+3 DivIDE**, `.hdf`, `.vhd`, `.hdd` and `.img`
  files opened from the browser go to the machine's own IDE interface:
  Enter mounts in hd0, F5 opens the slot picker.

---

## IDE / HDD: the formats the emulator understands

The format is detected from the file's content, not from its extension.

| Format | How it is detected | Geometry | Notes |
|---|---|---|---|
| **HDF** (RS-IDE) | `RS-IDE` + `0x1A` signature at the start | from the ATA IDENTIFY in the header | the half-sector flag (byte `0x08`, bit 0) is honoured: such an image stores 256 bytes per sector |
| **Fixed VHD** | `conectix` cookie in the trailing 512 bytes | from the VHD footer | **Fixed** (type 2) only; dynamic and differencing are refused with a log line |
| **Profi HiDD** | `rPfoHiDD` signature on cylinder 1 | from that header (H=16, S=16 or S=63) | recognised **under the PROFI scheme only**; under NEMO the same file is a plain raw disk |
| **ISO** | `CD001` at offset `0x8000` | not applicable | mounted as an **ATAPI CD-ROM**, 2048-byte blocks, read-only |
| **Raw** `.hdd` / `.img` | everything else | synthesised: H=16, S=63, C from the file size | no header, data from byte 0 |

**Geometry can be set by hand**: *Devices → IDE / HDD → Images*, **F9** on an
image row edits C/H/S for that slot (before 1.1.2 this was F2; F2 is now write
protect, as on the floppy drives). Zeroes mean auto-detect. This is the way out when the guest
expects one geometry and the file size implies another.

**Half sectors (+3e).** The +3e's 8-bit interface only ever sees the low byte of
each 16-bit word, so IDEDOS images built for it store 256 bytes per sector and
say so in the HDF header. The emulator expands them on read and folds them back
on write, so such an image mounts as-is. To check what is inside a collection,
`tools/idedos_audit.py` in the repository reads the image (never writing to it)
and lists menu entries that point at programs which are not there.

**Full-sector IDEDOS images (+3 DivIDE).** The `+3 DivIDE` romset has a 16-bit
bus, so it wants **plain** `.hdf` files — 512 bytes per sector, no half-sector
flag. IDEDOS disks are often released in two editions, 8-bit and 16-bit: the first
is for `+3 IDEDOS`, the second for `+3 DivIDE`. Mount the wrong edition and IDEDOS
sees garbage — that is the hardware being faithful, not an emulation bug.


**No image — straight off the SD card** (from 1.1.2, in development). An IDE slot,
DivIDE's `hd0` and the Z-Controller can be given the whole card, one of its
partitions or a sector window — see [EN-Menu-Devices](EN-Menu-Devices#the-sd-card-as-a-disk).
That way one card holds both the firmware's files and a partition the guest sees as
its own hard disk.

**Compressed images.** An image inside a ZIP opens from the F5 browser as is. From
1.1.2 (in development) **GZIP**-wrapped images work too — a `.gz`, or any file with
the gzip signature, is unpacked to a temporary file under its original name and
started or mounted like the file inside.

---

## Creating images inside the emulator

| What | Where | What you get |
|---|---|---|
| **An empty IDE disk** | *Devices → IDE / HDD → Create image* | slot (hd0/hd1) → size **10 / 32 / 64 / 128 MB** → name (the `.hdd` extension is added for you). The file is zero-filled, written into the slot and mounted straight away |
| **An empty TRD** | file browser (F5), **F9** | a blank TR-DOS image in the current directory |
| **An empty +3 disk** | from the machine's own BASIC: `FORMAT "a:"` | formats the mounted `.dsk` |

Note that **Create image gives you a raw, unpartitioned disk** — no partition
table, no filesystem. Partitioning and formatting are the guest's job:

| Scheme | What partitions it |
|---|---|
| `NEMO` | the guest system's own tools (Demeter and friends) |
| `PROFI` | the CP/M HiDD layout from the Profi SYS ROM or from ROMain (Doctor Max) |
| `SMUC` | the ProfROM/GMX service monitor: Shadow → Disk Utility → partition, then `Quick format` for the pseudo-disk (see [EN-Menu-Devices](EN-Menu-Devices)) |
| `IDEDOS` / `DivIDE` | the +3e ROM's own tools |

An image with a **FAT for esxDOS** cannot be made inside the emulator — that one
is built on a PC.

---

## Building and editing images on a PC

### The repository's own scripts (Linux, macOS, Windows — Python 3 needed)

[pico-speccy](https://github.com/drewpo28/pico-speccy) ships two generators.
Both lay down FAT16 with `/BIN`, `/SYS` and `/TMP`, sized 4 to 2048 MB
(64 by default):

```sh
python3 tools/create_mmc.py esxdos.mmc --size 128   # for DivMMC
python3 tools/create_hdf.py esxdos.hdf --size 128   # for DivIDE and IDE/HDD
```

The HDF comes out plain, 512 bytes per sector (the half-sector flag is not set),
so it suits esxDOS/DivIDE and the *IDE / HDD* schemes alike. Then put the esxDOS
archive's `BIN` and `SYS` into the image by any of the means below and copy the
file onto the SD card.

### hdfmonkey — the Swiss Army knife for HDF (Linux, macOS, Windows via MSYS2/WSL)

[hdfmonkey](https://github.com/gasman/hdfmonkey) creates an HDF, formats it as
FAT and moves files in and out without mounting anything:

```sh
hdfmonkey create esxdos.hdf 128M ESXDOS   # a new image with a FAT
hdfmonkey put  esxdos.hdf BIN /           # put the BIN directory in the root
hdfmonkey put  esxdos.hdf SYS /
hdfmonkey ls   esxdos.hdf /               # what is inside
hdfmonkey get  esxdos.hdf /SYS/CONFIG.SYS ./
hdfmonkey rm   esxdos.hdf /TMP/old.tap
hdfmonkey help                            # the full command list
```

Commands: `create`, `format`, `put`, `get`, `ls`, `mkdir`, `rm`, `clone`,
`rebuild`.

### mtools — editing an image without root (Linux, macOS)

For a `.mmc` (a bare FAT volume, no partition table):

```sh
mdir  -i esxdos.mmc ::/
mcopy -i esxdos.mmc -s BIN ::/
mcopy -i esxdos.mmc game.tap ::/GAMES/
```

In an `.hdf` the data sits behind the header, so pass the offset with `@@`
(128 bytes for images made by the script and by hdfmonkey):

```sh
mcopy -i esxdos.hdf@@128 -s BIN ::/
```

### Loop-mounting the image (Linux)

```sh
sudo mount -o loop,offset=0   esxdos.mmc /mnt/mmc   # bare FAT volume
sudo mount -o loop,offset=128 esxdos.hdf /mnt/hdf   # HDF: skip the header
```

If the image was dumped from a real card and carries a partition table, take the
partition offset from `fdisk -l image` (start × 512) or use `sudo losetup -P`.

### From scratch without the scripts (Linux)

```sh
dd if=/dev/zero of=esxdos.mmc bs=1M count=128
mkfs.vfat -F 16 -n ESXDOS esxdos.mmc
```

### VHD

Only **Fixed** VHD is accepted. Convert a dynamic one with qemu, for example:

```sh
qemu-img convert -O vpc -o subformat=fixed dynamic.vhd fixed.vhd
```

### Windows

| Tool | What it does |
|---|---|
| [**HDFMaker**](https://spectrumcomputing.co.uk/forums/viewtopic.php?t=2670) | a GUI that clicks together esxDOS and Next cards: builds the `.hdf` together with its content and bundles esxDOS versions, NMI.SYS and browsers. Needs administrator rights and must live exactly at `\HDFMaker\HDFMaker.EXE` in a drive root |
| [**esxDOS Explorer**](https://alanbell68.itch.io/esxdos-explorer) | a file explorer and toolkit for images: creates `HDF` and `IMG` virtual drives and edits their content. Since 1.65.0 the default format follows the platform (esxDOS → HDF, NextZXOS → IMG) |
| [**ZX-Next-Unite**](https://github.com/jclauzel/ZX-Next-Unite) | Windows/Linux/macOS, Python (`pipx install "zx-next-unite[full]"`): mounts HDF images, two-pane explorer, built-in GetIt / ZXDB / zxArt / itch.io browsers, WiFi sync (NextSync) and an HTTP bridge to the image |
| **OSFMount**, **ImDisk** | mount a `.mmc` (or `.img`) as a drive letter — then copy files in Explorer |
| **WSL** or **MSYS2** | give you hdfmonkey, mtools and the repository scripts unchanged |
| **Rufus**, **Win32DiskImager** | write a finished image onto a real SD card (for `DivSD` and for real hardware) |

---

## When an image will not read

* Turn on *Debug → UART console* (see [EN-Menu-Debug](EN-Menu-Debug)) — mounting
  logs a line such as
  `IDE hd0: HDF C=999 H=16 S=64 data@128 (half sectors, 8-bit)` or
  `IDE hd0: raw C=... lba=...`, which tells you exactly which format and
  geometry the emulator settled on.
* A scheme with no image mounted does not exist for the guest — the ports stay
  silent (see [EN-Menu-Devices](EN-Menu-Devices)).
* A badly fragmented image is best rewritten onto the card: the cluster map is
  built at mount time and is capped at 4096 fragments on boards without PSRAM.
* *Help → Emulator info* shows the current IDE scheme and, on a Scorpion, the
  state of the SMUC card.

---

## Links

- [esxDOS](https://esxdos.org/index.html) — the distribution with the `BIN` and `SYS` directories
- [hdfmonkey](https://github.com/gasman/hdfmonkey) — create and edit HDF images from the command line
- [HDFMaker](https://spectrumcomputing.co.uk/forums/viewtopic.php?t=2670) — GUI builder for esxDOS/Next cards (Windows)
- [esxDOS Explorer](https://alanbell68.itch.io/esxdos-explorer) — HDF/IMG image manager (Windows)
- [ZX-Next-Unite](https://github.com/jclauzel/ZX-Next-Unite) — HDF manager, NextSync and software catalogs (Windows/Linux/macOS)
- [HDF format](https://sinclair.wiki.zxnet.co.uk/wiki/HDF_format) — the RS-IDE header described
- [octocom.speccy.org](https://octocom.speccy.org/) — the +3e ROMs (`sm8` and `div` builds), IDEDOS tools and documentation
- [IDEDOS](https://sinclair.wiki.zxnet.co.uk/wiki/IDEDOS) — the partitioning scheme for Spectrum hard disks
- [TR-DOS filesystem](https://sinclair.wiki.zxnet.co.uk/wiki/TR-DOS_filesystem) — what is inside TRD/SCL

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly.
     Order: format documentation first, then tools. -->
