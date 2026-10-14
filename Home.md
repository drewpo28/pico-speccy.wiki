# pico-speccy

Эмулятор компьютеров семейства ZX Spectrum для плат на RP2350 (Murmulator 1.x
и 2.0, Olimex Pico PC, Pimoroni Pico DV — с Pico 2 / Pico Plus 2 или с WiFi-модулями
Pimoroni Pico Plus 2 W и Waveshare RP2350B-Plus-W; Waveshare RP2350-PiZero). Машины: Spectrum 48K/128K/+2/+3/+3e,
Pentagon 128/512/1024, Scorpion ZS-256/ZS-1024/GMX/ProfROM, ZX Evolution
(BaseConf, TS-Conf, ScorpEvo),
ATM-Turbo 1/2/2+/3, Nemo KAY 256/1024, ZXM-Phoenix, Timex TC2048/TC2068,
Didaktik Gama 89, Profi, Karabas-Pro, Byte, ALF TV Game.
Исходники и прошивки — [drewpo28/pico-speccy](https://github.com/drewpo28/pico-speccy),
готовые сборки — на странице [Releases](https://github.com/drewpo28/pico-speccy/releases).

*A ZX Spectrum family emulator for RP2350 boards. English pages are prefixed
`EN-`; start with [EN-Menu](EN-Menu).*

Документация сверена с `main` на 14 октября 2026: **1.0.10 в разработке**, коммит
[`8283532`](https://github.com/drewpo28/pico-speccy/commit/82835326).
Изменения после релиза 1.0.9 описаны отдельно в [истории](Change-History#v1010):
большие видеорежимы (800x600, 1024x768, 16:9), CPU 540 МГц, *Screen position*,
образы для Pimoroni Pico Plus 2 W, Swap buttons для мыши, повторы и затухание в
[Pico-Zx-Player](Pico-Zx-Player).

Для **Olimex PICO-PC и Murmulator 2.0** (с Pico 2 и с W-модулями: `PCp2w`/`PCp2ws`,
`m2p2w`/`m2p2ws`) есть образы `…-VGA-HDMI-HSTX-….uf2`: HDMI и VGA используют HSTX RP2350.
Обычные `…-VGA-HDMI-….uf2` используют PIO. Различия настроек, PWM-цвет VGA и
ограничения режимов описаны в [Video](Menu-Video) / [EN-Video](EN-Menu-Video).

*Updated for main, 1.0.10 in development (`8283532`), 14 October 2026; see
[the changes since 1.0.9](EN-Change-History#v1010): big video modes (800x600,
1024x768, 16:9), a 540 MHz CPU clock, *Screen position*, Pimoroni Pico Plus 2 W
images, mouse Swap buttons, loops and fade in [Pico-Zx-Player](EN-Pico-Zx-Player).
HSTX images are available for PICO_PC, PICO_PC_W/_WS, MURM2 and MURM2_W/_WS; plain
VGA-HDMI images retain PIO.*

## История изменений

Что изменилось по версиям: [Change-History](Change-History) · [EN-Change-History](EN-Change-History) *(English)*

## Документация

| | Русский | English |
|---|---|---|
| Меню настроек: экран, навигация, как применяются настройки | [Menu](Menu) | [EN-Menu](EN-Menu) |
| Горячие клавиши | [Hot-keys](Hot-keys) | [EN-Hot-keys](EN-Hot-keys) |
| Сеть: ESP-01S или встроенный WiFi, распайка, пины по платам, FTP/SFTP | [Network](Network) | [EN-Network](EN-Network) |
| Web Archives: онлайн-каталоги, что внутри и как собираются | [Web-Archives](Web-Archives) | [EN-Web-Archives](EN-Web-Archives) |
| Образы дисков: форматы esxDOS и IDE/HDD, как их создавать и править | [Disk-Images](Disk-Images) | [EN-Disk-Images](EN-Disk-Images) |
| MIDI: внешний вывод и банк GM.DLS | [MIDI](MIDI) | [EN-MIDI](EN-MIDI) |
| Pico-Zx-Player: встроенный музыкальный плеер | [Pico-Zx-Player](Pico-Zx-Player) | [EN-Pico-Zx-Player](EN-Pico-Zx-Player) |
| NedoOS на ATM-Turbo и ZX Evolution: загрузочные дискеты, SD-карта, запуск | [NedoOS](NedoOS) | [EN-NedoOS](EN-NedoOS) |
| PSS: формат снимков pico-speccy, что сохраняется, конвертация | [PSS](PSS) | [EN-PSS](EN-PSS) |
| RZX: воспроизведение записей игр, RZX Archive | [RZX](RZX) | [EN-RZX](EN-RZX) |

### Разделы меню

| Раздел | Русский | English |
|---|---|---|
| Machine — машины и ROM | [Menu-Machine](Menu-Machine) | [EN-Menu-Machine](EN-Menu-Machine) |
| Snapshots — снимки и быстрые слоты | [Menu-Snapshots](Menu-Snapshots) | [EN-Menu-Snapshots](EN-Menu-Snapshots) |
| Devices — лента, диски, IDE, часы | [Menu-Devices](Menu-Devices) | [EN-Menu-Devices](EN-Menu-Devices) |
| Video | [Menu-Video](Menu-Video) | [EN-Menu-Video](EN-Menu-Video) |
| Audio | [Menu-Audio](Menu-Audio) | [EN-Menu-Audio](EN-Menu-Audio) |
| Joystick | [Menu-Joystick](Menu-Joystick) | [EN-Menu-Joystick](EN-Menu-Joystick) |
| Options | [Menu-Options](Menu-Options) | [EN-Menu-Options](EN-Menu-Options) |
| Interface | [Menu-Interface](Menu-Interface) | [EN-Menu-Interface](EN-Menu-Interface) |
| Network | [Menu-Network](Menu-Network) | [EN-Menu-Network](EN-Menu-Network) |
| Debug | [Menu-Debug](Menu-Debug) | [EN-Menu-Debug](EN-Menu-Debug) |
| Reset | [Menu-Reset](Menu-Reset) | [EN-Menu-Reset](EN-Menu-Reset) |
| Help — справка и диагностика | [Menu-Help](Menu-Help) | [EN-Menu-Help](EN-Menu-Help) |

## С чего начать

- Прошить плату: [Releases](https://github.com/drewpo28/pico-speccy/releases),
  файл `<плата>-speccy-*.uf2`.
- Открыть меню на плате — **F1**; что где лежит, описано в [Menu](Menu).
- Выбрать машину — [Menu-Machine](Menu-Machine); подключить дисковод или
  esxDOS — [Menu-Devices](Menu-Devices).
