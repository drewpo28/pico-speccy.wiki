# pico-speccy

Эмулятор компьютеров семейства ZX Spectrum для плат на RP2350 (Murmulator 1.x
и 2.0, Olimex Pico PC, Pimoroni Pico DV — с Pico 2 / Pico Plus 2 или с WiFi-модулями
Pimoroni Pico Plus 2 W и Waveshare RP2350B-Plus-W; Waveshare RP2350-PiZero). Машины: Spectrum 48K/128K/+2/+3/+3e,
Pentagon 128/512/1024, Scorpion ZS-256/ZS-1024/GMX/ProfROM, ZX Evolution
(BaseConf, TS-Conf, ScorpEvo),
ATM-Turbo 1/2/2+/3, Nemo KAY 256/1024, ZXM-Phoenix, Timex TC2048/TC2068,
Didaktik Gama 89, Profi, Karabas-Pro, Byte, ALF TV Game, ZX Spectrum Next, SAM Coupé, Enterprise 64/128, Quorum,
Navigator 256, Ленинград-1/2, ПК «Хоббит».
Исходники и прошивки — [drewpo28/pico-speccy](https://github.com/drewpo28/pico-speccy),
готовые сборки — на странице [Releases](https://github.com/drewpo28/pico-speccy/releases).

*A ZX Spectrum family emulator for RP2350 boards. English pages are prefixed
`EN-`; start with [EN-Menu](EN-Menu).*

Документация сверена с `main` на 17 ноября 2026: последний релиз —
[1.1.2](Change-History#v112) (5 ноября: Enterprise 64/128 ([Enterprise](Enterprise)),
Quorum и Ленинград ([Menu-Machine](Menu-Machine)), Bluetooth на W-модулях
([Menu-Bluetooth](Menu-Bluetooth)), esxDOS и Z-Controller на одной машине и SD-карта как
IDE-диск ([Menu-Devices](Menu-Devices))), **1.1.3 в разработке**, коммит
[`9a4c1cf`](https://github.com/drewpo28/pico-speccy/commit/9a4c1cfaff5b552d33e905363711b5f5b1ba19a7).
Что нового после 1.1.2 — в [истории](Change-History#v113): **ПК «Хоббит»**
([Hobbit](Hobbit)), **Navigator 256** ([Menu-Machine](Menu-Machine#quorum)), «сырые»
образы дискет CP/M ([Menu-Devices](Menu-Devices#betadisk)), строка *Browser* в меню и
ускорение Spectrum Next.

Для **Olimex PICO-PC и Murmulator 2.0** (с Pico 2 и с W-модулями: `PCp2w`/`PCp2ws`,
`m2p2w`/`m2p2ws`) есть образы `…-VGA-HDMI-HSTX-….uf2`: HDMI и VGA используют HSTX RP2350.
Обычные `…-VGA-HDMI-….uf2` используют PIO. Различия настроек, PWM-цвет VGA и
ограничения режимов описаны в [Video](Menu-Video) / [EN-Video](EN-Menu-Video).

*Updated for main on 17 November 2026: the latest release is
[1.1.2](EN-Change-History#v112) (5 November: the Enterprise 64/128
([EN-Enterprise](EN-Enterprise)), the Quorum and Leningrad clones
([EN-Menu-Machine](EN-Menu-Machine)), Bluetooth on the W modules
([EN-Menu-Bluetooth](EN-Menu-Bluetooth)), esxDOS and the Z-Controller on one machine and
the SD card as an IDE disk ([EN-Menu-Devices](EN-Menu-Devices))), 1.1.3 is in development
(`9a4c1cf`); see [the changes since 1.1.2](EN-Change-History#v113): the **PK Hobbit**
([EN-Hobbit](EN-Hobbit)), the **Navigator 256**, raw CP/M floppy images, a *Browser*
menu row and a faster Spectrum Next.
HSTX images are available for PICO_PC, PICO_PC_W/_WS, MURM2 and MURM2_W/_WS; plain
VGA-HDMI images retain PIO.*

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
| Devices — лента, диски, IDE, часы | [Menu-Devices](Menu-Devices) | [EN-Menu-Devices](EN-Menu-Devices) |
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
