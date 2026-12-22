# pico-speccy

Эмулятор компьютеров семейства ZX Spectrum для плат на RP2350 (Murmulator 1.x
и 2.0, Olimex Pico PC, Pimoroni Pico DV — с Pico 2 / Pico Plus 2 или с WiFi-модулями
Pimoroni Pico Plus 2 W и Waveshare RP2350B-Plus-W; Waveshare RP2350-PiZero). Машины: Spectrum 48K/128K/+2/+3/+3e,
Pentagon 128/512/1024, Scorpion ZS-256/ZS-1024/GMX/ProfROM, ZX Evolution
(BaseConf, TS-Conf, ScorpEvo),
ATM-Turbo 1/2/2+/3, Nemo KAY 256/1024, ZXM-Phoenix, Timex TC2048/TC2068,
Didaktik Gama 89, Profi, Karabas-Pro, Byte, ALF TV Game, ZX Spectrum Next, SAM Coupé, Enterprise 64/128, eLeMeNt ZX, Quorum,
Navigator 256, Ленинград-1/2, ПК «Хоббит», Camputers Lynx 48K/96K/128K; игры Spec256 в 256 цветах.
Исходники и прошивки — [drewpo28/pico-speccy](https://github.com/drewpo28/pico-speccy),
готовые сборки — на странице [Releases](https://github.com/drewpo28/pico-speccy/releases).

*A ZX Spectrum family emulator for RP2350 boards. English pages are prefixed
`EN-`; start with [EN-Menu](EN-Menu).*

Документация сверена с `main` на 22 декабря 2026: последний релиз —
[1.1.7](Change-History#v117) (19 декабря: *Video → Picture → Clash fix* и фильтры
*Remaster* / *De-dither* / *TV soft* ([Menu-Video](Menu-Video#clash-fix)), меню Video
по группам, 222/240 цветов на HDMI через PIO, восстановление после сбоя
([Menu-Debug](Menu-Debug#crash-test-и-panic-test)), настройки из `.pss` без
перезагрузки), **1.1.8 в разработке**, коммит
[`6a88ee9`](https://github.com/drewpo28/pico-speccy/commit/6a88ee95). Что нового после
1.1.7 — в [истории](Change-History#v118): машина [Camputers Lynx](Lynx) 48K / 96K / 128K,
игры [Spec256](Spec256) в 256 цветах, ZX Interface 1 с Microdrive и Multiface 128
([Menu-Devices](Menu-Devices#zx-interface-1-и-microdrive)), меню с геймпада по
Select + Start.

На **Olimex PICO-PC и Murmulator 2.0** универсальные `UVp2` / `UVp2w` выводят HDMI и
VGA через HSTX RP2350, на остальных платах — через PIO. Отдельные
образы `…-VGA-HDMI-HSTX-…` и `…-VGA-HDMI-…` под конкретную плату — только из исходников
или по заказу. Различия настроек, PWM-цвет VGA и
ограничения режимов описаны в [Video](Menu-Video) / [EN-Video](EN-Menu-Video).

*Updated for main on 22 December 2026: the latest release is
[1.1.7](EN-Change-History#v117) (19 December: *Video → Picture → Clash fix* and the
*Remaster* / *De-dither* / *TV soft* filters ([EN-Menu-Video](EN-Menu-Video#clash-fix)),
the grouped Video menu, 222/240 colours on PIO HDMI, crash recovery
([EN-Menu-Debug](EN-Menu-Debug#crash-test-and-panic-test)), `.pss` settings applied
without a reboot), 1.1.8 is in development (`6a88ee9`); see
[the changes since 1.1.7](EN-Change-History#v118): the [Camputers Lynx](EN-Lynx)
48K / 96K / 128K, [Spec256](EN-Spec256) games in 256 colours, the ZX Interface 1 with
Microdrives and the Multiface 128
([EN-Menu-Devices](EN-Menu-Devices#zx-interface-1-and-microdrives)), the menu from a pad
by Select + Start.
On PICO_PC and MURM2 the universal images drive HDMI and VGA through HSTX, on the
other boards through PIO (the per-board `-HSTX` and plain PIO images come only
from source or on request).*

## История изменений

Что изменилось по версиям: [Change-History](Change-History) · [EN-Change-History](EN-Change-History) *(English)*

## Документация

| | Русский | English |
|---|---|---|
| Прошивки: какой .uf2 выбрать, 4 МБ и 16 МБ | [Firmware](Firmware) | [EN-Firmware](EN-Firmware) |
| Меню настроек: экран, навигация, как применяются настройки | [Menu](Menu) | [EN-Menu](EN-Menu) |
| Горячие клавиши | [Hot-keys](Hot-keys) | [EN-Hot-keys](EN-Hot-keys) |
| Сеть: ESP-01S или встроенный WiFi, распайка, пины по платам, FTP/SFTP | [Network](Network) | [EN-Network](EN-Network) |
| Web Archives: онлайн-каталоги, что внутри и как собираются | [Web-Archives](Web-Archives) | [EN-Web-Archives](EN-Web-Archives) |
| ZX Spectrum Next: что и откуда записать на SD-карту, запуск, клавиши | [Spectrum-Next](Spectrum-Next) | [EN-Spectrum-Next](EN-Spectrum-Next) |
| SAM Coupé: память, диски, лента, клавиши, периферия | [SAM-Coupe](SAM-Coupe) | [EN-SAM-Coupe](EN-SAM-Coupe) |
| Enterprise 64/128: EXOS, запуск программ, диски EXDOS, лента | [Enterprise](Enterprise) | [EN-Enterprise](EN-Enterprise) |
| Camputers Lynx 48K/96K/128K: клавиатура, ленты, диски и CP/M, джойстики | [Lynx](Lynx) | [EN-Lynx](EN-Lynx) |
| Spec256: игры в 256 цветах — форматы, что нужно, где взять | [Spec256](Spec256) | [EN-Spec256](EN-Spec256) |
| ПК «Хоббит»: наборы ПЗУ, клавиатура, CP/M, файлы | [Hobbit](Hobbit) | [EN-Hobbit](EN-Hobbit) |
| eLeMeNt ZX: личности, SetUp (долгое F11), HGFX, esxDOS, ссылки | [eLeMeNt-ZX](eLeMeNt-ZX) | [EN-eLeMeNt-ZX](EN-eLeMeNt-ZX) |
| esxDOS: что и откуда скопировать на SD-карту, LFN Browser | [esxDOS](esxDOS) | [EN-esxDOS](EN-esxDOS) |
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
| Devices — лента, диски, IDE, Interface 1, Multiface, часы | [Menu-Devices](Menu-Devices) | [EN-Menu-Devices](EN-Menu-Devices) |
| Video | [Menu-Video](Menu-Video) | [EN-Menu-Video](EN-Menu-Video) |
| Audio | [Menu-Audio](Menu-Audio) | [EN-Menu-Audio](EN-Menu-Audio) |
| Joystick | [Menu-Joystick](Menu-Joystick) | [EN-Menu-Joystick](EN-Menu-Joystick) |
| Options | [Menu-Options](Menu-Options) | [EN-Menu-Options](EN-Menu-Options) |
| Interface | [Menu-Interface](Menu-Interface) | [EN-Menu-Interface](EN-Menu-Interface) |
| Network | [Menu-Network](Menu-Network) | [EN-Menu-Network](EN-Menu-Network) |
| Bluetooth — колонки, клавиатуры, мыши, геймпады (W-модули) | [Menu-Bluetooth](Menu-Bluetooth) | [EN-Menu-Bluetooth](EN-Menu-Bluetooth) |
| Debug | [Menu-Debug](Menu-Debug) | [EN-Menu-Debug](EN-Menu-Debug) |
| Reset | [Menu-Reset](Menu-Reset) | [EN-Menu-Reset](EN-Menu-Reset) |
| Help — справка и диагностика | [Menu-Help](Menu-Help) | [EN-Menu-Help](EN-Menu-Help) |

## С чего начать

- Прошить плату: [Releases](https://github.com/drewpo28/pico-speccy/releases),
  файл `<плата>-speccy-*.uf2`; для модуля с 16 МБ flash — образ `-16MB`, см.
  [Firmware](Firmware).
- Открыть меню на плате — **F1**; что где лежит, описано в [Menu](Menu).
- Выбрать машину — [Menu-Machine](Menu-Machine); подключить дисковод или
  esxDOS — [Menu-Devices](Menu-Devices), файлы esxDOS на карте — [esxDOS](esxDOS).
- Запустить ZX Spectrum Next — сначала подготовить карту: [Spectrum-Next](Spectrum-Next).
