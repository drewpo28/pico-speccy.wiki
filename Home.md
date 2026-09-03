# pico-speccy

Эмулятор компьютеров семейства ZX Spectrum для плат на RP2350 (Murmulator,
Pico PC, Pico DV, RP2350-PiZero).
Исходники и прошивки — [drewpo28/pico-speccy](https://github.com/drewpo28/pico-speccy),
готовые сборки — на странице [Releases](https://github.com/drewpo28/pico-speccy/releases).

*A ZX Spectrum family emulator for RP2350 boards. English pages are prefixed
`EN-`; start with [EN-Menu](EN-Menu).*

## История изменений

Что изменилось по версиям: [Change-History](Change-History) · [EN-Change-History](EN-Change-History) *(English)*

## Документация

| | Русский | English |
|---|---|---|
| Меню настроек: экран, навигация, как применяются настройки | [Menu](Menu) | [EN-Menu](EN-Menu) |
| Горячие клавиши | [Hot-keys](Hot-keys) | [EN-Hot-keys](EN-Hot-keys) |
| Сеть: ESP-01S, распайка, пины по платам, FTP/SFTP, Web Archives | [Network](Network) | [EN-Network](EN-Network) |
| MIDI: внешний вывод и банк GM.DLS | [MIDI](MIDI) | [EN-MIDI](EN-MIDI) |

### Разделы меню

| Раздел | Русский | English |
|---|---|---|
| Machine — машины и ROM | [Menu-Machine](Menu-Machine) | [EN-Menu-Machine](EN-Menu-Machine) |
| Save / Load snapshot | [Menu-Snapshots](Menu-Snapshots) | [EN-Menu-Snapshots](EN-Menu-Snapshots) |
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
