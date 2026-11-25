# ZX Spectrum Next

← [Menu-Machine](Menu-Machine)

**Новое в 1.1.0.** Эмуляция
[ZX Spectrum Next](https://www.specnext.com/): процессор Z80N, регистры NextReg,
MMU с 8-КБ страницами и до 1,75 МБ ОЗУ, загрузка NextZXOS с SD-карты (напрямую или
через штатную цепочку TBBLUE.FW с меню конфигурации и «личностями» 48K / 128K /
+3 / Pentagon), DivMMC с настоящей SD-картой, Multiface, часы DS1307 и Browser
NextZXOS.

* **Видео**: ULA / ULANext / ULA+ / LoRes / Timex hi-res, Layer 2 256x192,
  320x256 и 640x256x4, тайлмап (40 и 80 колонок), 128 спрайтов и копер; экраны
  шириной 640 показываются в полном разрешении.
* **Звук**: TurboSound Next (три AY с панорамой) и порты DAC.
* **Прочее**: zxnDMA, контроллер прерываний с таймерами CTC, клавиатура и
  джойстики Next, мышь Kempston с колесом, UART для ZiFi.
* **Файлы**: `.nex`, `.snx` и `.bas` (NextBASIC) запускаются из браузера **F5**,
  снимок `.pss` сохраняет весь Next целиком.

Без SD-карты с файлами NextZXOS машина почти бесполезна — **сначала подготовьте
карту** по разделу ниже.

## Что нужно от платы

* **RP2350** с модулем **QSPI (butter) PSRAM от 2 МБ** и сборкой VGA/HDMI. Без
  такой PSRAM строки *Spectrum Next* в меню нет, а `.nex` / `.pss` для Next
  отвечают `Spectrum Next needs 2MB+ PSRAM`.
* Процессор Next работает без ограничения частоты — до 28 МГц, если программа их
  включает; на 504 МГц 28 МГц идут в полную скорость.
  Отдельной строки *CPU cap* у Next нет.
* Next работает на 50 или 60 Гц — как выберет NextZXOS. Если включена V-Sync, а
  видеорежим не совпадает, появится подсказка
  `Next runs 60 Hz: pick a 60 Hz video mode` (или 50 Hz).

### Плата: KS1 / KS2 / KS3

*Новое в 1.1.4 (в разработке).* *Machine → Spectrum Next → Options → Board* —
какую ревизию платы Next видят NextZXOS и программы. Смена перезагружает плату.

| Вариант | Что меняется |
|---|---|
| `KS1 (Issue 2)` | по умолчанию — как было раньше |
| `KS2 (Issue 4)` | другой идентификатор платы; появляются XADC (температура — с датчика RP2350) и DNA ПЛИС |
| `KS3 (Issue 5)` | как KS2, плюс 4 МБ ОЗУ режима конфигурации вместо 2 МБ — на это берётся ещё 2 МБ butter PSRAM; если её не хватает, верхние 2 МБ не подключаются |

Обычным программам и NextZXOS разница не нужна; `KS3` пригодится, например, для
заводского теста `KS3TEST.NEX`, который проверяет все 4 МБ.

## Что положить на SD-карту

Эмулятор не содержит ни ПЗУ, ни системы Next — всё берётся с карты. Проще всего
скопировать на карту **официальный дистрибутив System/Next целиком**: эмулятор
понимает его раскладку как есть.

### Что скачать

| Что | Откуда | Примечание |
|---|---|---|
| **Дистрибутив System/Next** (рекомендуется) | [specnext.com/latestdistro](https://www.specnext.com/latestdistro/) — на октябрь 2026 это **24.11** (NextZXOS 2.09): [sn-complete-24.11.zip](https://www.specnext.com/distro/24.11/sn-complete-24.11.zip) (~56 МБ) или облегчённый [sn-lite-24.11.zip](https://www.specnext.com/distro/24.11/sn-lite-24.11.zip) | архив **распаковывается в корень** карты |
| или свежий срез из git | [gitlab.com/thesmog358/tbblue](https://gitlab.com/thesmog358/tbblue/-/tree/master) — [tbblue-master.zip](https://gitlab.com/thesmog358/tbblue/-/archive/master/tbblue-master.zip) | то же дерево, что в дистрибутиве, плюс исходники (`src/` не нужен) |
| **esxDOS** *(для «личностей» 48K / 128K / Pentagon)* | [esxdos089.zip](http://www.esxdos.org/files/esxdos089.zip) | файл `ESXMMC.BIN` и папки `BIN`, `SYS`, `TMP`, см. ниже |

> `sn-emulator-24.11.zip` — готовый образ на 1 ГБ для эмуляторов на ПК. Здесь он
> не нужен: эмулятор работает с настоящей картой, а не с образом.

### Что из дистрибутива используется

| В корне карты | Нужно? | Что это |
|---|---|---|
| `TBBLUE.FW` | **да**, для меню и «личностей» | прошивка-загрузчик Next: экран загрузки, меню конфигурации, выбор машины. **Должен лежать в корне** |
| `machines/next/` | **да** | ПЗУ: `enNextZX.rom` (64 КБ, NextZXOS), `enNxtmmc.rom` (8 КБ, DivMMC-часть NextZXOS), `enNextMF.rom` (Multiface), ПЗУ «личностей» (`48.rom`, `128.rom`, `plus3.rom`, `tc2048.rom` …), `keymap.bin`, `menu.def`; сюда же TBBLUE.FW пишет `config.ini` |
| `nextzxos/` | **да** | сама NextZXOS: Browser, NextBASIC, `tapload.bas` и т. д. |
| `dot/` | **да** | dot-команды NextZXOS; среди них `NEXLOAD` — им запускаются `.nex` |
| `sys/` | **да** | системные файлы (`RTC.SYS`, `env.cfg` …) |
| `tmp/` | **да** | временные файлы; эмулятор кладёт сюда и `/tmp/next/` для запусков из браузера и Web-каталога |
| `apps/`, `demos/`, `games/`, `home/`, `docs/`, `extras/` | по желанию | программы, демо и игры, документация |
| `TBBLUE.TBU` | нет | обновление ядра ПЛИС реальной платы — эмулятору не нужно |
| `src/` (только в git-срезе) | нет | исходники |

Отсутствие разных файлов проявляется так:

| Нет файла | Что будет |
|---|---|
| `TBBLUE.FW` в корне | NextZXOS грузится **напрямую** из `enNextZX.rom`, без экрана загрузки и меню «личностей» |
| `enNextZX.rom` / `enNxtmmc.rom` | NextZXOS не запустится; остаётся встроенное ПЗУ 128K — хватит только для `.nex` / `.sna` |
| `enNextMF.rom` | нет Multiface (Alt+F10 в NextZXOS), Browser NextZXOS не запускает снимки |
| `dot/NEXLOAD` | `NextZXOS /dot/NEXLOAD is missing` при запуске `.nex` |
| `nextzxos/tapload.bas` | `NextZXOS /nextzxos/tapload.bas is missing` при запуске ленты из Web-каталога |
| `machines/next/esxmmc.bin` | «личности» 48K / 128K / +2 / TC2048 / Pentagon стартуют без esxDOS |
| `DivmmcROM = YES` в меню конфигурации TBBLUE.FW | то же самое — DivMMC в «личностях» выключен, esxDOS не грузится, см. [ниже](#esxdos-для-личностей-48k--128k--pentagon) |

ПЗУ эмулятор ищет сначала в `/roms/next/`, потом в `/machines/next/`, так что
минимальной карте для прямой загрузки хватит
`/machines/next/enNextZX.rom` + `enNxtmmc.rom` (+ `enNextMF.rom`) и папок
`nextzxos/`, `dot/`, `sys/`, `tmp/`.

### esxDOS для «личностей» 48K / 128K / Pentagon

Сама NextZXOS esxDOS не использует, но «личности» из меню TBBLUE.FW, у которых в
`menu.def` не указана своя DivMMC-ПЗУ (ZX Spectrum 48K, 128k, +2, 48K Gosh
Wonderful, Looking Glass, Timex TC2048, Pentagon 128K), включают DivMMC с ПЗУ
**`esxmmc.bin`**. В дистрибутиве его **нет**:

1. Из [esxdos089.zip](http://www.esxdos.org/files/esxdos089.zip) скопируйте
   `ESXMMC.BIN` в **`/machines/next/esxmmc.bin`**.
2. Оттуда же скопируйте в корень карты `BIN`, `SYS`, `TMP` — это системные файлы,
   которые грузит esxDOS (подробно — [esxDOS](esxDOS)). С файлами дистрибутива
   Next они не пересекаются: в `/SYS` спокойно уживаются `ESXDOS.SYS` и `RTC.SYS`.
3. **Включите DivMMC в меню конфигурации TBBLUE.FW.** На экране загрузки нажмите
   **Space**, в разделе *Options (not used by NextZXOS)* переведите **`DivmmcROM`**
   в `YES` (курсоры — выбор, **Space** — переключить, **Enter** — сохранить).
   По умолчанию стоит `NO` (`divmmc=0` в `/machines/next/config.ini`), и
   «личности» стартуют без esxDOS, даже если `esxmmc.bin` и папки на месте.
   `Divmmc HW` должно остаться `YES`.

![Меню конфигурации TBBLUE.FW: DivmmcROM = YES](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/next/tbblue-divmmcrom.png)

В такой «личности» **Alt+F10** — кнопка Drive DivMMC, открывается NMI-браузер
esxDOS (или [LFN Browser](esxDOS#lfn-browser) — работа проверена на железе в
«личности» Pentagon).

### По шагам

1. Отформатируйте карту в **FAT32** (FAT16 тоже читается; **exFAT — нет**). В
   Windows карты от 32 ГБ форматируются командой `format X: /FS:FAT32`.
2. Распакуйте `sn-complete-24.11.zip` (или `sn-lite`) **в корень** карты. Должно
   получиться `/TBBLUE.FW`, `/machines/next/enNextZX.rom`, `/nextzxos/`,
   `/dot/NEXLOAD`, `/sys/`, `/tmp/` — без промежуточной папки с именем архива.
3. *(Необязательно)* добавьте esxDOS для «личностей», как описано выше.
4. Вставьте карту и выберите *Machine → Spectrum Next* → `NextZXOS`. Переход на
   Next и обратно всегда идёт через перезагрузку платы.
5. Встроенный загрузчик ПЛИС запускает `TBBLUE.FW`: экран загрузки, затем
   выбранная по умолчанию «личность» — обычно *ZX Spectrum Next (standard)* —
   и NextZXOS с меню Browser / NextBASIC.

На экране загрузки TBBLUE.FW:

| Клавиша | Что делает |
|---|---|
| **Space** | меню конфигурации: выбор «личности» и её настроек; выбор сохраняется в `/machines/next/config.ini` |
| **N** + **X** (держать) | сбросить `config.ini` к умолчаниям |
| **C**, **U** | дополнительные ядра ПЛИС и обновление прошивки — на реальной плате; эмулятору не нужны |

Можно и так: карта, на которой уже лежат игры и esxDOS для других машин, —
дистрибутив Next кладётся рядом. Его папки (`machines`, `nextzxos`, `dot`, `sys`,
`tmp`, `apps`, `demos`, `games`, `home`) с файлами эмулятора не конфликтуют.

### Карта и фрагментация

Next всегда работает с **настоящей SD-картой** через DivMMC (режим `DivSD`
включается сам; образы `.mmc` для Next не используются). Некоторые игры читают
свои файлы с карты потоком и отказываются работать с фрагментированным файлом —
такие файлы можно «собрать» скриптом `tools/defrag.sh`, см.
[esxDOS](esxDOS#дефрагментация-карты). Дефрагментатор Windows не используйте:
он переносит корень FAT32, и [LFN Browser](esxDOS#корень-карты-показывает-tbufile-dir-или-мусор)
перестаёт видеть карту.

Пути к файлам NextZXOS получает в формате 8.3; файл в каталоге, чьё имя длиннее
12 символов или содержит пробелы, даёт `Cannot resolve Next file path on SD card`.

## Запуск программ

| Что | Как | Нужно |
|---|---|---|
| `.nex` | **F5** / файловый браузер, Enter | при запущенной NextZXOS идёт через `/dot/NEXLOAD`, иначе — встроенный загрузчик. С другой машины эмулятор сам перезагрузится в Next |
| `.snx`, `.bas` (NextBASIC) | **F5**, Enter | запущенная NextZXOS (`SNX needs running NextZXOS with raw SD access`); токенизатор `.bas` — NextZXOS 2.01+ |
| `.pss` | **F5** или быстрые слоты (F3 / F4) | весь Next сохраняется и восстанавливается; старые слоты `.sna` на Next не грузятся |
| Игры из Web-каталога | *Web Archives* → **ZX Spectrum Next (itch.io)** | WiFi и запущенная NextZXOS; архив распаковывается в `/tmp/next/<id>/` и запускается через NextZXOS, уже распакованная игра запускается без повторной загрузки. См. [Web-Archives](Web-Archives) |

Ошибки запуска: `NextZXOS is not running (TBBLUE.FW on the SD card?)` — машина
ещё не дошла до NextZXOS или её нет на карте; `NextZXOS <тип> launch failed
(error N)` — ошибка самой NextZXOS.

## Клавиатура и горячие клавиши

| Клавиши | Что делают на Next |
|---|---|
| **Alt+~** | переключить раскладку Next (`Next keyboard ON` / `OFF`). Включена: левый Alt = EXTEND, правый Alt = GRAPH, Tab = TRUE VIDEO, `\` = INV VIDEO. Выключена: Tab = EXTEND |
| Esc, \`, Backspace, Caps Lock | BREAK, EDIT, DELETE, CAPS LOCK — в обоих режимах |
| **Alt+F10** | в NextZXOS — NMI Multiface (DivMMC NMI NextZXOS выключает сама, отсюда тост `DivMMC NMI disabled`); в «личностях» с esxDOS — кнопка Drive DivMMC |
| **F11** | сброс: NextZXOS перезапускается без экрана TBBLUE.FW; полный сброс снова проходит через TBBLUE.FW |

Остальные клавиши — как везде, см. [Hot-keys](Hot-keys).

## Ограничения

* Цвета RGB333 сводятся к ближайшему из ~200 цветов, доступных выводу.
* Контенция памяти моделируется только на 3,5 МГц с таймингами 48K/128K/+3.
* Пока не эмулируются: относительные (unified) спрайты, горизонтальный WAIT
  копера, UART Next (кроме моста ZiFi), предделитель zxnDMA.
* Дополнительные ядра ПЛИС (меню **C**) и обновление `TBBLUE.TBU` недоступны:
  *Select Core → Flash* проходит вхолостую с уведомлением
  `Flashing FPGA cores is not supported`, запуск ядра —
  `FPGA core N: not supported`;
  «личности» ZX80 / ZX81 из `menu.def` могут не работать.

## Ссылки

- [specnext.com — latest distro](https://www.specnext.com/latestdistro/) — дистрибутив System/Next
- [gitlab.com/thesmog358/tbblue](https://gitlab.com/thesmog358/tbblue/-/tree/master) — дерево дистрибутива в git
- [wiki.specnext.dev](https://wiki.specnext.dev/Main_Page) и [FAQ](https://wiki.specnext.dev/FAQ) — документация по Next, в том числе требования к карте
- [NextBench](https://zxnext.uk/nextbench/) — оконная оболочка и файловый менеджер для Next (`NextBench.nex`; архив распаковывается в корень карты)
- [zxnext.uk/docs](https://zxnext.uk/docs/) — документация NextBuild Studio (разработка под Next)
- [esxDOS](esxDOS) — esxDOS и LFN Browser
- [t.me/specnext](https://t.me/specnext) — Telegram-чат о ZX Spectrum Next
