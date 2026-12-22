# Spec256 — games in 256 colours

← [EN-Menu-Machine](EN-Menu-Machine)

*From 1.1.8 (in development).* **Spec256** games are ordinary ZX Spectrum 48K / 128K
games whose graphics were **recoloured by hand in 256 colours**, often with a background
picture behind the play area and a coloured ROM font. The idea comes from the Spec256 PC
emulator: the game runs on the ordinary Z80, and eight more Z80s run the same instructions
on a coloured copy of the memory, one colour bit each. The game itself is not changed, so it
plays exactly like the original.

pico-speccy follows the format and rules of the MiSTer core
[SPEC256_MISTER](https://github.com/albconde/SPEC256_MISTER) and also opens the files of the
Karabas Go core and of EmuZWin. Spec256 is not a row in the *Machine* menu: you open the
game file, and the emulator switches to a 48K or 128K by itself.

## What you need

* a **16 MB image** (`-16MB`, see [EN-Firmware](EN-Firmware)): a 4 MB image says
  `Spec256 needs a 16 MB image`;
* a module with **QSPI (butter) PSRAM**: the colour planes take 384 KB for a 48K game,
  1 MB for a 128K one, plus 48 KB per background picture. Without it the game does not
  start in colour;
* **the games themselves**: they are not included, see [Where to get games](#where-to-get-games).

Most games run at full speed with the CPU at **378 MHz** or faster
([EN-Menu-Options](EN-Menu-Options#overclock)).

## Opening a game

**Enter in the F5 browser** on a game file. **F1** on it shows what is inside: the format,
the registers, the drawing settings, the backgrounds and their rules, the ROM font and the
read windows. The browser names such files `Spec256 game`.

| File | What it is |
|---|---|
| `.256` | a game prepared for the MiSTer core, or for Karabas Go (its files start with the `K256` magic; told apart by content) |
| `.ezx` | an EmuZWin state with the colours, the backgrounds and the ROM font inside |
| `NAME.SNA` + `NAME.GFX` | the original Spec256 set: the snapshot and its colours side by side, with `.GF0`…`.GF7`, `.GFA` / `.GFB`, `.CFG`, `.PAL` and the backgrounds `.B00`…`.B15`. Enter on the `.SNA` opens it in colour; no converter is needed |

* A set of files must be **unpacked** to the SD card as a whole folder, **with the original
  names**: the per-game fixes (scene rules, read windows) are looked up by the name, so a
  renamed `.SNA` loses them. From a `.zip` only one file is taken, which is enough for a
  `.256` or an `.ezx` but not for a set.
* A `.SNA` without a `.GFX` beside it opens as an ordinary snapshot. On a 4 MB image the
  `.SNA` of a set opens as an ordinary snapshot too.
* A game whose snapshot is a 48K one starts on a 48K; a 128K one on a 128K with the 48K
  BASIC ROM paged in.

## What you see

* **Colours**: the 222 palette slots are dealt out as colours first appear on screen; when
  they run out the nearest one is used (of 33 games tested only Cybernoid II ran out).
* **Backgrounds by scene**: a game may have up to 16 pictures and rules that read bytes of
  its memory once a frame and pick one of them, or none. Game Over 1 / 2 and Army Moves hide
  the picture in the menu and bring it back in play; That Sinking Feeling and Phantis change
  it by zone.
* **Coloured ROM font**: text printed by the ROM is coloured too (Jetpac's menu, Bruce Lee's
  score line).
* **While a game runs** Gigascreen is suspended and the Timex video modes and ULA+ are
  dropped, so they do not spoil the palette (Mad Mix 2 writes to the Timex port). They come
  back after the game. The *Picture* filters (Remaster, De-dither, TV soft) can be switched
  freely.
* With a borderless video mode, an overlay or the statistics line on screen, the game is
  drawn in its ordinary ZX colours.
* The NMI button, the Multiface 128 (`Multiface: not during RZX / .256`), breakpoints and DMA
  are not available while a game runs.

## Snapshots

A `.pss` snapshot ([EN-PSS](EN-PSS)) of a running Spec256 game **keeps the colours**: the
planes, their registers, the backgrounds, the ROM colours, the palette and the drawing
settings. The game's own file is not needed to load it. The snapshot grows by 0.4 MB (48K) or
1 MB (128K) plus 48 KB per background.

If the colours in the file are damaged, there is no memory for them, or the image is a 4 MB
one, the game loads in its ZX colours and a message says why. Exporting such a snapshot to
`.sna` / `.z80` / `.szx` drops the colours (`Spec256 colours` is listed among what is lost).

## Not done yet

* the RUL1 "master opcodes" (needed by Sabre Wulf only for the *Colours: Original* choice);
* the ZX-Poly modes and the RUL1 flags 2-5.

A game that asks for one of these still runs; the colours may be off in places.

## Where to get games

- [Spec256 / ZX256 games](https://t.me/tivi_char/14399) — a post in the tivi_char Telegram channel
- [mvvproject/Spec256-Games](https://github.com/mvvproject/Spec256-Games) — the game sets (`.SNA` + `.GFX` and the rest), open as they are
- [SPEC256_MISTER](https://github.com/albconde/SPEC256_MISTER/tree/main) — the MiSTer core: the `.256` format, the converter and the rules pico-speccy follows
- [karabas-go-tools: spec256](https://github.com/andykarpov/karabas-go-tools/tree/master/spec256) — the Karabas Go `.256` files and tools, and the `.ezx` (EmuZWin) layout
- [Игры под Spec256 (zx-pk.ru)](https://zx-pk.ru/threads/28471-igry-pod-spec256/page19.html) — the forum thread about Spec256 games (Russian)

<!-- Add links for this section here. One line each:
     - [Title](URL) — what it is, briefly. -->
