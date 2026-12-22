# Прошивки: какой .uf2 выбрать (4 МБ и 16 МБ)

← [Home](Home)

Готовые прошивки лежат на странице
[Releases](https://github.com/drewpo28/pico-speccy/releases). Имя файла
собирается так:

```
<плата>-speccy-<вывод>[-4MB|-16MB]-<версия>.uf2
```

* **плата** — несущая плата + модуль: `m1p2`, `m2p2`, `PCp2`, `DVp2`, `z0p2`, `PC2p2` (с 1.1.4), а с
  WiFi-модулями — `…p2w` (Raspberry Pi Pico 2 W / Pimoroni Pico Plus 2 W) и `…p2ws` (Waveshare
  RP2350B-Plus-W); `UVp2` / `UVp2w` — универсальные прошивки для нескольких плат
  (с 1.1.6, см. [ниже](#универсальные-прошивки-uvp2--uvp2w));
* **вывод** — `VGA-HDMI`, `VGA-HDMI-HSTX`, `TV-SOFT`, `ILI9341`, `ST7789`,
  `VGA-HDMI-PIOUSB` (о выводе изображения — [Menu-Video](Menu-Video));
* **`-16MB`** — образ для модуля с **16 МБ flash** (с версии **1.1.1**;
  в 1.1.0 и раньше был один образ на плату); с 1.1.6 образ на 4 МБ в релизе
  помечен `-4MB`, раньше он шёл без пометки.

**Что лежит в релизе.** С 1.1.6 на странице релиза только универсальные
прошивки VGA/HDMI — [`UVp2` и `UVp2w`](#универсальные-прошивки-uvp2--uvp2w), по
4 и 16 МБ, — и TFT/ТВ для Murmulator 1.x / 2.0 (`m1p2` / `m2p2` `-ILI9341-`,
`-ST7789-`, `-TV-SOFT-`). Образы под отдельные платы из таблиц ниже (`PCp2`, `DVp2`,
`z0p2`, `PC2p2`, `…p2w`, `…p2ws`, `-HSTX`, `-PIOUSB`) в релиз больше не входят —
они бывают только из исходников (опции сборки — в
[README](https://github.com/drewpo28/pico-speccy#readme)) или по заказу. Последние
выложенные образы под отдельные платы — в релизе 1.1.5.

![Какой образ прошивать: 4 МБ, 16 МБ, W-модуль](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/firmware/flash-4mb-16mb-ru.svg)

## Два типа flash

Каждая плата без WiFi выходит в двух вариантах:

| Модуль | Flash | Какой образ |
|---|---|---|
| Raspberry Pi Pico 2, Waveshare RP2350-PiZero | 4 МБ | обычный: `UVp2-speccy-VGA-HDMI-4MB-<ver>.uf2` |
| Pimoroni Pico Plus 2 | 16 МБ | `-16MB`: `UVp2-speccy-VGA-HDMI-16MB-<ver>.uf2` |
| Raspberry Pi Pico 2 W (с 1.1.4) | 4 МБ | обычный: `UVp2w-speccy-VGA-HDMI-4MB-<ver>.uf2` |
| Pimoroni Pico Plus 2 W | 16 МБ | `-16MB`: `UVp2w-speccy-VGA-HDMI-16MB-<ver>.uf2` |
| Waveshare RP2350B-Plus-W | 16 МБ | **только** `-16MB`: `UVp2w-speccy-VGA-HDMI-16MB-<ver>.uf2` |

(В релизах до 1.1.6 — то же с именем платы вместо `UVp2`, например
`DVp2-speccy-VGA-HDMI-16MB-<ver>.uf2`; обычный образ шёл без `-4MB`.)

* Образ **`-16MB` в модуль на 4 МБ не помещается** — прошивать его туда нельзя.
* Обычный (4 МБ) образ на модуле с 16 МБ работает, но без того, что есть только
  в `-16MB` (см. ниже) — лучше брать `-16MB`.
* С 1.1.4 у `*p2w` есть и образ на 4 МБ — для обычного Raspberry Pi Pico 2 W
  (до 1.1.4 он не поддерживался). `*p2w` и `*p2ws` **не взаимозаменяемы** — радио, звук и
  светодиод у этих модулей на разных выводах (см. [Network](Network)).

Сколько flash на модуле, видно в *Help → Board info* (см. [Menu-Help](Menu-Help)).

### Что есть только в образе -16MB

| | 4 МБ | 16 МБ |
|---|---|---|
| ПЗУ YRW801 (2 МБ) для [ZXM-MoonSound](Menu-Audio#zxm-moonsound-opl4) | с SD-карты: `/pico-speccy/roms/yrw801.rom` | встроено во flash |
| Банк GM.DLS для [DLS Wavetable](MIDI) | только с SD-карты (`gm_bank.bin`) | встроенный, строка `Built-in GM.DLS`, работает без карты; свой банк с карты — по-прежнему можно |
| Раздел flash под свой банк GM.DLS | ≈ 1,7 МБ | ≈ 14 МБ |
| [ПК «Хоббит»](Hobbit): набор ПЗУ `Hobbit (TR-DOS 5.03)` | нет | есть |
| [eLeMeNt ZX](eLeMeNt-ZX) (с 1.1.4) | нет | есть |
| Scorpion `ZS-1024 + ProfROM` и ZX Evolution `ScorpEvo` (с 1.1.8) | нет | есть |
| Игры [Spec256](Spec256) (с 1.1.8) | нет | есть |

Всё остальное — машины, видео, звук — в обоих образах одинаково. [Camputers Lynx](Lynx)
(с 1.1.8) есть в обоих.

## Таблица по платам

| Плата (несущая + модуль) | Чип | Образы |
|---|---|---|
| Murmulator 1.x + Pi Pico 2 | RP2350A | `m1p2-speccy-VGA-HDMI-<ver>.uf2`, `-TV-SOFT-`, `-ILI9341-`, `-ST7789-` |
| Murmulator 2.0 + Pi Pico 2 | RP2350A | `m2p2-speccy-VGA-HDMI-<ver>.uf2`, `-VGA-HDMI-HSTX-`, `-TV-SOFT-`, `-ILI9341-`, `-ST7789-` |
| Olimex RP2040-PICO-PC + Pi Pico 2 | RP2350A | `PCp2-speccy-VGA-HDMI-<ver>.uf2`, `-VGA-HDMI-HSTX-` |
| Pimoroni Pico DV Demo Base + Pi Pico 2 / Pico Plus 2 | RP2350A / RP2350B | `DVp2-speccy-VGA-HDMI-<ver>.uf2` |
| Waveshare RP2350-PiZero | RP2350B | `z0p2-speccy-VGA-HDMI-<ver>.uf2`, `-VGA-HDMI-PIOUSB-` |
| Olimex RP2350pc (с 1.1.4) | RP2350B, 16 МБ flash, 8 МБ PSRAM | **только** `PC2p2-speccy-VGA-HDMI-HSTX-16MB-<ver>.uf2` |
| Murmulator 1.x / 2.0, Pico DV, PICO-PC + Pimoroni Pico Plus 2 W | RP2350B + CYW43439 | `m1p2w-` / `m2p2w-` / `DVp2w-` / `PCp2w-speccy-VGA-HDMI-16MB-<ver>.uf2` (у `m2p2w` и `PCp2w` ещё `-VGA-HDMI-HSTX-16MB-`) |
| те же + Waveshare RP2350B-Plus-W | RP2350B + CYW43439 | `m1p2ws-` / `m2p2ws-` / `DVp2ws-` / `PCp2ws-speccy-VGA-HDMI-16MB-<ver>.uf2` (у `m2p2ws` и `PCp2ws` ещё `-VGA-HDMI-HSTX-16MB-`) |

У плат без WiFi к каждому образу из таблицы есть пара с `-16MB` перед версией.
(В 1.1.2 у `z0p2` был только образ `-16MB`; с 1.1.3 снова есть и образ на 4 МБ.)

Исключение — **Olimex RP2350pc** (`PC2p2`): у этой платы flash на самой плате
(16 МБ), а HDMI разведён так, что работает только через HSTX, поэтому образ у неё
один — `-VGA-HDMI-HSTX-16MB-`; VGA нет. Звук — кодек ES8311 (I2S) или ШИМ на
GP26/27, ZiFi — на разъёме UEXT1 или UEXT2. Сборка перенесена из
[форка Nicolae Muntean](https://github.com/nicolaebizi/OLIMEXRP2350PC-speccy-1.1.3):
автор форка проверил его на железе, эту сборку на железе ещё не проверяли.

## Универсальные прошивки UVp2 / UVp2w

*С 1.1.6.* Одна прошивка на несколько плат — плата определяется при
загрузке, поэтому не нужно выбирать файл под свою несущую плату:

| Образ | Платы | Файлы |
|---|---|---|
| `UVp2` | Murmulator 1.x / 2.0, Olimex PICO-PC, Pico DV, Waveshare RP2350-PiZero, Olimex RP2350pc — с модулем **без** WiFi | `UVp2-speccy-VGA-HDMI-<ver>.uf2`, `-16MB-` |
| `UVp2w` | Murmulator 1.x / 2.0, Olimex PICO-PC, Pico DV — с модулем Pico 2 W, Pico Plus 2 W или Waveshare RP2350B-Plus-W | `UVp2w-speccy-VGA-HDMI-<ver>.uf2`, `-16MB-` |

* **Как определяется плата.** При каждом холодном старте прошивка опрашивает SD-карту
  на выводах каждой платы — какая ответила, та и плата; результат запоминается.
  Без карты берётся последняя найденная плата, а если её ещё не было — Murmulator 2.0
  (картинки может не быть: вставьте карту хотя бы на первый запуск). В `UVp2w` модуль
  (Pico 2 W или Waveshare) находится по ответу его радиочипа.
* **Выбрать вручную** — *Options → Board* (см. [Menu-Options](Menu-Options#board)):
  выбранная плата записывается в прошивку и больше не опрашивается.
* **HDMI и VGA** на Murmulator 2.0 и PICO-PC идут через HSTX, на остальных — через PIO.
  ТВ- и TFT-сборок среди универсальных нет — они остаются отдельными файлами.
* **Второй USB на Waveshare RP2350-PiZero** (PIO-USB, порт J2) — с 1.1.7 есть в
  `UVp2` на 16 МБ; в `UVp2` на 4 МБ и в `UVp2w` его нет (для них — отдельный образ
  `z0p2-…-PIOUSB` — из исходников или по заказу).
* **Настройки общие с обычной прошивкой** той же платы: каталог настроек называется
  по плате (`m2p2`, `DVp2`, …), так что переход между обычным и универсальным образом
  профили не теряет.
* Какая плата выбрана, видно в строке *Firmware* в *Help → Hardware info*.

На железе проверены Murmulator 1.x, Murmulator 2.0 (HDMI на HSTX), Pico DV и
определение модуля Waveshare; PICO-PC, PiZero, RP2350pc, VGA на HSTX и WiFi/звук в
`UVp2w` ещё не проверялись.

## Как прошить

1. Зажать **BOOTSEL** на модуле и подключить его к компьютеру по USB — появится
   диск `RP2350`.
2. Скопировать на него нужный `.uf2`. Модуль перезагрузится сам.

Настройки (`storage.nvs`) и файлы на SD-карте при перепрошивке не теряются. Банк
GM.DLS, записанный во flash, после обновления прошивки ставится с карты заново
(см. [MIDI](MIDI#где-хранится-банк)).

---

## Ссылки

- [Releases](https://github.com/drewpo28/pico-speccy/releases) — готовые прошивки
- [README проекта](https://github.com/drewpo28/pico-speccy#readme) — опции сборки, в том числе `-DFLASH_16MB=ON`
- [Pimoroni Pico Plus 2](https://shop.pimoroni.com/products/pimoroni-pico-plus-2) — модуль RP2350B с 16 МБ flash и 8 МБ PSRAM
- [Change-History](Change-History#v111) — когда появилось разделение на 4 МБ / 16 МБ

<!-- Добавляйте сюда ссылки по этому разделу. Формат строки:
     - [Название](URL) — коротко, что это.
     Порядок: сначала документация и описания железа, потом софт и образы. -->
