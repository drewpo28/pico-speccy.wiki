# eLeMeNt ZX

← [Menu-Machine](Menu-Machine)

*С 1.1.4.* **eLeMeNt ZX** — современный Спектрум на ПЛИС (плата
Alchitry с настоящим Z80) от LMN128. Классическая часть — Pentagon 1024, DivSD с
esxDOS, ULA+, Timex, TurboSound FM, SAA1099, Z80 DMA, Z-Controller; поверх неё —
собственная периферия за ZXi-портами: графика **HGFX**, расширенная память URAM,
FastDMA, SoundDMA, SID. Вся расширенная периферия по умолчанию выключена, программа
включает её сама — поэтому обычный софт Спектрума идёт как на Pentagon.

## Что нужно

* сборка **VGA/HDMI** на RP2350, образ **16 МБ** (в образах 4 МБ eLeMeNt ZX нет, см. [Firmware](Firmware));
* модуль с **QSPI (butter) PSRAM от 4 МБ** — без неё строки *eLeMeNt ZX* в меню нет;
  для платы **AA-SRAM** (ещё 4 МБ URAM) — PSRAM от 8 МБ;
* **SD-карта** с esxDOS (`/SYS`, `/BIN`) — софт eLeMeNt запускается из esxDOS, см.
  [esxDOS](esxDOS).

## Выбор машины

*Machine → eLeMeNt ZX* — одна машина с восемью «личностями» платы (регистр
`e_zxi_000`, пункт *Machine* в SetUp):

| Вариант | Что это |
|---|---|
| `ZX Spectrum 48` | 48K |
| `ZX Spectrum 128/+2` | 128K |
| `ZX Spectrum +2A` | +2A |
| `Pentagon 128` / `512` / `1024` / `4096` | Pentagon с соответствующим объёмом памяти |
| `Didaktik Gama 80` | Didaktik Gama |

Подзаголовок меню показывает запущенную личность. Личность можно сменить и из самого
SetUp — меню и SetUp всегда показывают одно и то же.

## SetUp — настройки платы

У настоящей платы есть своя прошивка настроек **SetUp**: личность, скорость CPU,
режим DivSD / esxDOS, звук, видео и т. д. В эмуляторе она открывается так же, как на
железе:

* **держать F11 дольше 1,5 секунды** — это «длинное нажатие» кнопки RESET платы.
  Отпущенная раньше F11 — обычный сброс;
* или **Alt+F11 → SetUp (firmware)**.

Настройки SetUp и настройки эмулятора следуют друг за другом в обе стороны: что
поменяли в SetUp, видно в меню, и наоборот. Выход из SetUp перезапускает машину, как
на плате. С 1.1.5 этот перезапуск (Shift+R / Shift+L или личность,
выбранная в меню) — «выключение питания» машины без перезагрузки RP2350, если только
сохранённая настройка её не требует; а **F11, нажатая внутри SetUp**, выходит из него
так же, как Shift+R, — раньше сохранённое в SetUp не применялось.

**Ничего прошивать и скачивать не нужно.** SetUp платы и её esxDOS (сборка MB03+SD)
**встроены в прошивку pico-speccy** и при первом запуске машины сами записываются во
FlashRAM (SetUp — в блок 7, esxDOS — в блок 4 областей ROM). Флешеры с сайта платы
(`FlashSetup.tap` / `FlashSetUp_V2.tap`, `ElCoreUp.tap`) для эмулятора не нужны — разве
что захочется поставить более новую версию SetUp, чем встроенная (20260406). Ядро ПЛИС
(`ElCoreUp.tap`) эмулятору не нужно вообще.

Образ FlashRAM (четыре области ROM) лежит на SD-карте в
`/pico-speccy/roms/element/flash.bin`, энергонезависимая FRAM (настройки SetUp,
счётчики) — в `/pico-speccy/roms/element/fram.bin`. Если файлов нет, они создаются
сами.

## Клавиши

| Клавиша | На плате |
|---|---|
| **F11** | RESET: короткое нажатие — сброс |
| **F11, держать > 1,5 с** | RESET долго — вход в **SetUp** |
| **Alt+F11** | меню *Reset to…*: `SetUp (firmware)`, `Soft reset (warm)`, `Hard reset (cold)` |
| **Win+F11** | кнопка **EXTRA** («ZX + F11» в руководстве платы) |

## Диски и esxDOS

Своего дисковода у eLeMeNt нет: диски эмулирует esxDOS поверх SD (DivSD). В
*Devices → esxDOS* по умолчанию `DivSD` со **встроенным** esxDOS; SetUp может
переключить плату на её собственную сборку esxDOS «MB03+SD» из FlashRAM. Режим SetUp
**divSD + MB02+** даёт MB-02+ с BS-DOS рядом с esxDOS на общих 512 КБ. Z-Controller у
платы свой.

## Что эмулируется

* ZXi-регистры (`#7C3B/#7D3B`, `#783B/#793B`), регистры ZX-Uno на `#FC3B/#FD3B` (вместе с
  мостом ZiFi);
* **URAM** — 2 МБ, ещё 4 МБ с AA-SRAM; **LCU**, **FastDMA** и Z80 DMA, LIFO;
* графика **HGFX 1–7**, **HRC** (с Gigascreen), **HRXC**, KeyLayer, Radastan, **HAM8** —
  рисуется на втором ядре;
* звук: **SoundDMA** (8 каналов), **SID** на `#6C3B/#6D3B`, TurboSound FM, SAA1099, ЦАП
  (Covox / Soundrive);
* скорости CPU, часы **RTC72421**, FlashRAM с четырьмя областями ROM и FRAM, UART.

Чего нет или что неточно: исходников ядра ПЛИС нет, поэтому эталон — документация,
LnxSpectrum и сами программы. Режимы с 256 цветами показываются с ограниченной палитрой
(на кадр — столько цветов, сколько даёт видеовыход: 222 на HDMI через HSTX с 1.1.6
и через PIO с 1.1.7, раньше 168; когда цветов больше, свои слоты получают самые частые на
картинке, остальные берут ближайший цвет), HGFX 3 (512×384) — с пропуском
строк. Тяжёлые HGFX-демо (HAMCOLOR, PLANETOS, NETHER EARTH) держат 48,8 кадра/с; если
кадр не успевает, включите *Video → Frame skip* (см. [Menu-Video](Menu-Video)).

## Где взять софт

Программы для eLeMeNt лежат в `.TAR` или `.TAP` и запускаются из esxDOS (браузер F5,
NMI-браузер). Часть софта помечена `eZX` — работает только на eLeMeNt, не на MB03+
(Another World, видео HGFX-HAM, PF 2026, LnxView).

## Ссылки

- [eLeMeNt ZX — сайт платы](https://sites.google.com/view/elementzx/home?authuser=0) — новости и дневник автора (LMN128's Diary), ссылки на Telegram и Facebook
- [eLeMeNt ZX — Download](https://sites.google.com/view/elementzx/download) — пакет обновления для настоящей платы (`FlashSetup.tap`, `ElCoreUp.tap`) и программы; эмулятору пакет не нужен — SetUp и esxDOS уже встроены
- [Документация eLeMeNt ZX / MB03+](https://element.zxfiles.net/DOCS/INFO.HTM) — указатель: руководства, справочник программиста, утилиты esxDOS и WiFi, эмуляторы, схемы
- [eLeMeNt ZX — Programmer's Reference](https://element.zxfiles.net/prog/eLeMeNt%20ZX%20-%20Programmer's%20Reference.pdf) — справочник программиста (PDF): ZXi-регистры, HGFX, URAM, DMA, звук
- [ELMB-GFX.TXT](https://element.zxfiles.net/DOCS/ELZXMB/ELMB-GFX.TXT) — таблица графических режимов eLeMeNt ZX / MB03+: разрешение, цвета, размер и расширение файлов
- [ZX Files: софт для eLeMeNt / MB03+](https://zxfiles.net/zxmb03.php) — программы, игры, музыка, HGFX-демо и флешеры (обновление ядра, SetUp)
