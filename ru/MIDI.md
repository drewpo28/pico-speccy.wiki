# MIDI

← [Menu](Menu)

Три режима в *Audio → MIDI* (см. [Menu-Audio](Menu-Audio)):

| Режим | Что делает |
|---|---|
| `AY` | вывод MIDI наружу через порт AY (bit-bang) на аппаратный UART |
| `ShamaZX` | схема ShamaZX, тоже внешний вывод |
| `DLS Wavetable` | встроенный wavetable-синтезатор: играет настоящий банк [General MIDI](https://ru.wikipedia.org/wiki/General_MIDI) прямо на плате |

## Внешний вывод: вывод TX по платам

Режимы `AY` и `ShamaZX` шлют стандартный [MIDI](https://ru.wikipedia.org/wiki/MIDI) (31250 бод) на аппаратный UART.
Вывод задаётся при сборке через `MIDI_TX_PIN` в `CMakeLists.txt`:

| Плата | Вывод |
|---|---|
| Murmulator 1.x + Pico 2 | GPIO 22 |
| Murmulator 2.0 | GPIO 22 |
| Waveshare RP2350-PiZero | GPIO 22 |
| Olimex RP2040-PICO-PC | GPIO 26 |
| Pimoroni Pico DV Demo Base | GPIO 21 |

Если этот вывод занят линией ZiFi (*Network → Transport*), MIDI при загрузке
выключается сам — приоритет у сети. На Murmulator вывод 22 к тому же делится с
входом WAV: одновременно работает что-то одно.

## DLS Wavetable: свой банк General MIDI

Режиму нужен упакованный файл `gm_bank.bin` на SD-карте. **В поставку он не
входит** — банк готовится самостоятельно, на компьютере, входящими в проект
скриптами на чистом Python (без зависимостей). Упаковывать нужно на рабочей
частоте эмулятора, 31250 Гц:

```sh
# банк DLS (например, Microsoft gm.dls)
python3 tools/dls_pack.py gm.dls gm_bank.bin 31250

# набор патчей GUS / freepats
python3 tools/gus_pack.py timidity.cfg gm_bank.bin 31250
```

Получившийся `gm_bank.bin` (~1.6 МБ, 8 бит µ-law) кладётся на карту как
`/gm_bank.bin` или `/.config/pico-speccy/gm_bank.bin`, после чего выбирается
*Audio → MIDI → DLS Wavetable*.

* Обновить банк: положить новый файл на карту и выбрать режим заново,
  подтвердив переустановку.
* Если на карте несколько банков, появится выбор набора инструментов
  (*Audio → MIDI → Bank set*).
* Нужна плата с **flash не менее 4 МБ**.

> Файл Microsoft `gm.dls` защищён авторским правом и **распространению не
> подлежит** — упакуйте собственную копию для личного использования либо
> возьмите свободный набор [freepats](https://freepats.zenvoid.org/).

## Где хранится банк

*Audio → MIDI → Bank storage* — только на платах с QSPI (butter) PSRAM, на
остальных единственный дом банка — раздел flash, и строка не показывается.

| Значение | Поведение |
|---|---|
| `PSRAM` | банк перечитывается с SD при каждой загрузке; смена банка применяется сразу, без перезагрузки |
| `Flash` | банк переживает перезагрузку и отсутствие карты, но пишется только на раннем этапе загрузки — переход на `Flash` стоит одной перезагрузки |

Куда банк лёг в действительности, видно в *Help → Memory info*.

## Прочее

Синтезатор сбрасывается в исходное состояние по сообщению **General MIDI
System On**.

---

## Ссылки

- [embedded-midi-synth](https://github.com/xrip/embedded-midi-synth) — движок wavetable и исходные инструменты конвертации банков (спасибо [@xrip](https://github.com/xrip))
- [freepats](https://freepats.zenvoid.org/) — свободный набор патчей GUS
- [Menu-Audio](Menu-Audio) — строки меню Audio, включая MIDI

<!-- Добавляйте сюда ссылки по этому разделу. Формат строки:
     - [Название](URL) — коротко, что это.
     Порядок: сначала документация и описания железа, потом софт и образы. -->
