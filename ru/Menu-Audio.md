# Audio

← [Menu](Menu)

С 1.1.8 строки стоят под четырьмя заголовками: *Output*, *AY / FM*, *Sound cards* и
*DAC / MIDI*.

| Строка | Значения | Когда применяется |
|---|---|---|
| ***Output*** | | |
| **Audio driver** | `Auto`, `PWM`, `I2S`, `AY 595`, `HDMI`, `PCM5122` | перезагрузка |
| **Volume boost** | `+0` … `+64` | только сохранение |
| ***AY / FM*** | | |
| **AY-3-8912** | `Yes` / `No` | сразу |
| **AY stereo mode** | `ABC`, `ACB`, `BAC`, `CBA`, `Mono` | сразу |
| **TurboSound** | `Off`, `On` | требует памяти |
| **TurboSound FM** | `Yes` / `No` | требует памяти |
| ***Sound cards*** | | |
| **General Sound** | `Off`, `General Sound`, `NeoGS` | перезагрузка |
| ↳ Clock | `12` … `24 MHz` (только классический GS) | сразу |
| ↳ RAM | `512 KB`, `2 MB`, `4 MB` | перезагрузка |
| **MoonSound (OPL4)** | `Yes` / `No` | перезагрузка |
| **PI-CARD MUSICA** | `Yes` / `No` | перезагрузка |
| **SAA1099** | `Yes` / `No` | требует памяти |
| **VGM chips** › | подменю | требует памяти |
| ***DAC / MIDI*** | | |
| **Covox port** | `Off`, `#FB`, `#DD` | требует памяти |
| **SounDrive** | `Auto (Profi only)`, `On`, `Off` | требует памяти |
| **MIDI** | `Off`, `AY`, `ShamaZX`, `DLS Wavetable` | сразу |
| ↳ Bank set | список банков | сразу |

Общая громкость — строка **Volume** в корне меню (диапазон −16…0) или клавиши
**F9 / F10**.

## Audio driver

Куда выводится звук. Список зависит от платы: `HDMI` есть только в сборках
VGA/HDMI, `PCM5122` — только там, где разведён этот I2S-ЦАП (платы Waveshare
PiZero). `Auto` выбирает лучший доступный вариант, `AY 595` — вывод через
сдвиговый регистр 595 (только Murmulator 1.x и 2.0). Читается один раз при старте.

**Звук по HDMI — только при `HDMI`.** `Auto` выводит звук на аналоговый выход
(PCM5122 / I2S-ЦАП / ШИМ) и на HDMI-дисплее тоже. В 1.1.5 Auto в сборках VGA/HDMI
назывался `Auto (DAC or PWM, and HDMI)` и на HDMI-дисплее играл и по HDMI, и на
аналоговый выход сразу; с 1.1.6 это откачено: DVI-монитор с
включёнными пакетами звука гаснет, а плата не может отличить DVI от HDMI.

С 1.1.5 HDMI-звук отправляет пакеты частоты (ACR) и во время картинки, а не только
в гашении: некоторые телевизоры на режимах 720×576 теряли звук на миллисекунды.

## AY и TurboSound

* **AY-3-8912** — сам [чип AY](https://speccy.info/AY-3-8910). На 128K/Pentagon он нужен всегда; пункт имеет смысл
  прежде всего для 48K.
* **AY stereo mode** — панорама каналов: `ABC`, `ACB`, `BAC`, `CBA` или моно.
  Буквы задают порядок каналов слева направо; `CBA` зеркалит `ABC`.
  `BAC` и `CBA` добавлены в main после 1.0.7.
* **TurboSound** — [второй AY](https://speccy.info/Turbo_Sound) (два чипа, выбор через `#FFFD`).
* **TurboSound FM** (с 1.0.10 по 1.1.7 строка называлась *TurboSound FM(2xYM2203)*) — [плата TSFM](https://speccy.info/TurboSound_FM): **два [YM2203](https://ru.wikipedia.org/wiki/Yamaha_YM2203)**, то есть две пары «AY + FM».
  Выбор чипа и режима идёт через псевдорегистры NedoPC `%11111frc` (`#F8`…`#FF`),
  плюс `#F0`/`#F1` — схема выбора, которую использует VGM-плагин.

  Важно: **на реальной плате FM-выход по включении заглушён**, и обычный
  TurboSound-софт (пишущий только `#FF`/`#FE`) его не расшёвывает — это не
  ошибка эмуляции. Без включённой опции демо, рассчитанные на TSFM, зависают
  так же, как на настоящей машине без карты.

## SAA1099

Одиночный [чип SAA1099](https://speccy.info/Philips_SAA_1099) (порт `#FF`, как на Karabas). Если одновременно включена
пара **CMS**, порты `#FF` забирает она — по одной карте за раз, как на реальном
железе.

## VGM chips

Чипы, которые нужны только плагину **VGM-плеера** для NMI-браузера esxDOS
(см. [Menu-Devices](Menu-Devices)). Вынесены в отдельное подменю, чтобы не
мешаться со «спектрумовскими» строками.

| Строка | Чип | Порты |
|---|---|---|
| **All** | включить/выключить всё семейство сразу | — |
| **YMF262 (OPL3)** | [YMF262](https://ru.wikipedia.org/wiki/Yamaha_YMF262) | `#C4`/`#C5` (набор 1), `#C6`/`#C7` (набор 2) |
| **YM2413 (OPLL)** | [YM2413](https://ru.wikipedia.org/wiki/Yamaha_YM2413) (SMS-FM / MSX-MUSIC) | адрес `#C0`, данные `#C1` |
| **2x SAA1099 (CMS)** | CMS / Game Blaster, 2×SAA1099 @ 7.159 МГц | чип 1 — `#00FF`/`#01FF`, чип 2 — `#02FF`/`#03FF` |
| **2x SN76489** | пара SN76489 (Sega-аркады) | `#C3` (чип 1, алиас `#C9`), `#C2` (чип 2) |
| ↳ **Clock** | тактовая частота пары SN | `3.58 MHz`, `2 MHz`, `4 MHz` |

`All` читается как `Yes` только если включены **все** чипы; отдельные строки
согласуются с ним автоматически.

Про тактовую частоту SN: все известные аркадные рипы с двумя чипами идут на
2 МГц (Sega System 1/2) или 4 МГц (Super Locomotive), а не на «стандартных»
3.579545 МГц от SMS. Плагин передаёт «сырые» записи в регистры и не может
пересчитать частоту вверх, поэтому выбор оставлен здесь.

Выключение esxDOS автоматически гасит все эти чипы (включёнными и недостижимыми
они только заняли бы память, ~27 КБ на все). Включить любой из них при
выключенном esxDOS можно, и это не отменяется.

**На TS-Conf** плагина esxDOS нет, зато есть свой плеер — `VGMPLAY.WMF` из
Wild Commander. Он гоняет только OPL3, AY и SAA, поэтому строки **YM2413 (OPLL)**
и **2x SN76489** здесь серые, а `All` их не трогает. Уход с TS-Conf на другую
машину выключает всё семейство VGM — кроме чипов, которые вы включили уже после
выбора машины.

### Плагин

Сами по себе чипы бесполезны — их гоняет плагин **VGM Player** для NMI-браузера
esxDOS.

| Версия | Репозиторий |
|---|---|
| 0.61 | [Alex-Zor/VGM-Plugin-for-DivMMC](https://github.com/Alex-Zor/VGM-Plugin-for-DivMMC) — оригинал |
| 0.63 | [drewpo28/VGM-Plugin-for-DivMMC](https://github.com/drewpo28/VGM-Plugin-for-DivMMC) — форк с дополнениями и фиксами, пул-реквест автору отправлен |

Собранный плагин лежит в папке
[`compiled`](https://github.com/drewpo28/VGM-Plugin-for-DivMMC/tree/main/compiled)
(файл `VGM`, он же — [здесь](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/VGM)). Его надо положить на SD-карту или в образ DivMMC/DivIDE в папку
`\BIN\BPLUGINS`, после чего `.vgm` играются прямо из NMI-браузера.

Что появилось поверх 0.61:

* **0.62** (azesmbog) — SAA1099 / 2×SAA1099, YM2413 и SN76489 / 2×SN76489, плюс
  новый заголовок плагина «PLUG». Именно эти чипы и добавлены в эмулятор.
* **0.63** — выход из плеера глушит **все** чипы, объявленные в `chips_mask`
  заголовка VGM, а не только показанный в строке «Chip:»: многочиповые файлы
  (Robocop — YM2203 + YM3812) больше не оставляют висящую ноту.
* **0.63** — выбор чипа YM2203 для FPGA-реализаций: команды `0x55`/`0xA5` сначала
  пишут канонический выбор в `#FFFD` (`$FB` — чип 1, `$FA` — чип 2, `f=0` снимает
  `FM_DIS`), и только потом «плагинные» `#F0`/`#F1` — так 2×YM2203 адресуются
  правильно и на FPGA, и на железе, знающем только `#F0`/`#F1`. Учтите: бит 0 в
  этих двух схемах означает противоположное.
* **0.63** — пересчёт тактовой для YM2203 и AY-3-8910. Аркадные рипы пишутся под
  свой клок (1943 — 1.5 МГц, Amstrad CPC — 1 МГц, Atari ST — 2 МГц, Vectrex —
  1.5 МГц) и на TSFM/ZX играли на 10–15 полутонов выше. Теперь, если клок в
  заголовке расходится с целевым больше чем на ~3 %, F-num/block и периоды
  SSG пересчитываются на лету. Родные рипы (TSFM 3.5/3.58 МГц,
  ZX/Pentagon/MSX 1.7734 МГц) идут как есть.

Мелодии: паки `.vgm` с [VGMRips](https://vgmrips.net/) — их можно тянуть прямо из
[Web Archives](Network), `.vgz` распаковывается при скачивании, — либо готовая
подборка [flash_pentadiv.rar](https://zxaaa.net/ARHIVE/flash_pentadiv.rar).

## ZXM-MoonSound (OPL4)

Строка называется *MoonSound (OPL4)* (до 1.1.8 — *ZXM-MoonSound (OPL4)*).

*С 1.1.1.* Эмуляция карты [ZXM-MoonSound](http://micklab.ru/My%20Soundcard/ZXMMoonSound.htm)
(Mick) на чипе [YMF278B (OPL4)](https://en.wikipedia.org/wiki/Yamaha_YMF278). Чип
состоит из двух половин:

![ZXM-MoonSound: FM-половина на #C4-#C7, волновая на #7E/#7F, ПЗУ YRW801 и 1 МБ ОЗУ сэмплов](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/audio/zxm-moonsound.svg)

| Половина | Порты | Что это |
|---|---|---|
| FM | `#C4`-`#C7` | тот же OPL3 (18 FM-каналов), что и строка *VGM chips → YMF262 (OPL3)*; включается вместе с картой |
| Wavetable | `#7E` / `#7F` (вне TR-DOS) | 24 канала сэмплов: ПЗУ **YRW801** (2 МБ, General MIDI-набор Yamaha) + 1 МБ ОЗУ сэмплов |

Обе половины синтезируются на втором ядре (core1) и подмешиваются к остальному
звуку машины.

**Что нужно:**

* модуль с **QSPI (butter) PSRAM** — в ней живут 1 МБ ОЗУ карты, а в 4 МБ-прошивке
  ещё и ПЗУ; без неё строки в меню нет;
* **ПЗУ YRW801**: в прошивке `-16MB` оно встроено, в обычной (4 МБ) его нужно
  положить на SD-карту как **`/pico-speccy/roms/yrw801.rom`** (дамп 2 097 152 байт).
  Какая у вас прошивка — см. [Firmware](Firmware).

Состояние карты показывает строка `MoonSound` в *Help → Emulator info*: `On (#C4-#C7, #7E/#7F)`,
`On, ROM from SD`, `No PSRAM` или `No yrw801.rom`.

На **Quorum** `#7E` — ещё и расширенная клавиатура: с 1.1.4 чтение `#7E`
там отдаётся клавиатуре, а чтение `#7F` и все записи остаются за картой — см.
[Menu-Machine](Menu-Machine#quorum).

Что запускать: **MoonService** (тест и прошивальщик карты — эмуляция отвечает на
автоопределение flash AM29F016, сама прошивка в ПЗУ не пишется), плеер **MWM** от
Mick (`moonsound_14.trd`), на TS-Conf — `VGMPLAY.WMF` из Wild Commander (VGM для
OPL4). Встроенный [Pico-Zx-Player](Pico-Zx-Player) тоже играет VGM для YMF278B.

## PI-CARD MUSICA

*С 1.1.1.* Эмуляция карты **PI-CARD** с прошивкой
[PI-MUSICA](https://github.com/demyanenko-d/PICARD-MUSICA) (HRDY): Спектрум не
декодирует музыку сам, а передаёт файл карте, и та играет его поверх звука машины.

![PI-CARD MUSICA: плагин передаёт файл по портам #63/#67, карта декодирует и подмешивает звук](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/audio/picard-musica.svg)

* Порты: `#63` — код команды, `#67` — кадры с аргументами и данными файла (с
  контрольной суммой).
* Форматы: **MOD, S3M, XM, IT** и **MID**. Декодируют их те же декодеры, что и во
  встроенном [Pico-Zx-Player](Pico-Zx-Player); звук идёт с общей громкостью вместе
  с ZX и General Sound.
* Нужен модуль с **QSPI (butter) PSRAM** (файл карты лежит в ней) — как и для
  Pico-Zx-Player. На Profi карты нет.
* Включение — *Audio → PI-CARD MUSICA* = `Yes`, применяется после перезагрузки.
  Состояние — строка `PI-CARD MUSICA` в *Help → Emulator info*.

### Плагин Tracker player

Карту «гоняет» плагин **Tracker player** (AlexZor) для NMI-браузера esxDOS:

1. Скачать [Tracker-player-0.2.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PICARD-MUSICA/Tracker-player-0.2.zip) (v0.2, 18 октября 2026) — в архиве
   файлы `IT`, `MID`, `MOD`, `S3M`, `XM` (по одному на расширение) и `readme.txt`.
2. Скопировать эти пять файлов на SD-карту (или в образ DivMMC/DivIDE) в
   **`/BIN/BPLUGINS`**.
3. Включить esxDOS ([Menu-Devices](Menu-Devices#esxdos)) и *Audio → PI-CARD MUSICA*,
   перезагрузиться.
4. Открыть NMI-браузер, выбрать файл `.mod` / `.s3m` / `.xm` / `.it` / `.mid` —
   плагин начинает играть. В v0.2 есть пауза, перемотка вперёд и полоса прогресса.

Плагин — альфа-версия. Обновления и плагины для других карт — в Telegram-канале
[PentaDiv](https://t.me/pentadiv/1/4290).

## Covox и SounDrive

* **Covox port** — 8-битный [ЦАП Covox](https://speccy.info/Covox) на порт `#FB` или `#DD`.
* **SounDrive** — 8-битный [стереоЦАП SounDrive](https://speccy.info/SounDrive): левый канал на `#0F`/`#1F`/`#3F`, правый на
  `#4F`/`#5F`, оба на `#FB`. Вариант `Auto` включает его только на Profi, где
  CP/M-игры действительно льют туда PCM.

Covox и SounDrive используют один общий буфер, поэтому при их изменении меню
пересобирает звуковые подсистемы целиком.

## MIDI

| Вариант | Что это |
|---|---|
| `Off` | выключено |
| `AY` | вывод MIDI через порт AY (bit-bang) на внешний UART |
| `ShamaZX` | схема ShamaZX |
| `DLS Wavetable` | встроенный wavetable-синтезатор, играющий настоящий банк [General MIDI](https://ru.wikipedia.org/wiki/General_MIDI) (`GM.DLS`) с SD-карты |

Строка ниже относится только к `DLS Wavetable`:

* **Bank set** — список банков и конвертация `.dls` прямо на устройстве
  (**Enter** — выбрать / установить).

**Где живёт банк, прошивка решает сама** — строки *Bank storage* больше нет. На
плате с QSPI (butter) PSRAM банк перечитывается с карты при каждом старте, и
потолок там измеряется мегабайтами; на плате без неё банк живёт во flash. Если
банк не помещается в штатный раздел flash (1,69 МБ) на плате **без** QSPI PSRAM,
прошивка отдаёт под него область, где лежат ПЗУ, которым эта плата всё равно не
может воспользоваться (загрузочный ROM Scorpion GMX и страницы TS-BIOS) — тогда
строки `Scorpion ... GMX` и `TS-Conf` из меню Machine исчезают до следующей
перепрошивки. Отдаётся она **только когда банк этого действительно требует**.
Банк, который не помещается и так, в списке не показывается (сообщение
*Bank too big to install*). Подробности — на странице [MIDI](MIDI).

## General Sound

| Вариант | Что это |
|---|---|
| `Off` | выключено |
| `General Sound` | «классический» [GS](https://speccy.info/General_Sound): собственный Z80 на core1, 2 МБ сэмплов, кольцевой буфер ЦАП, FIFO хост→GS для загрузчиков без хендшейка |
| `NeoGS` | [карта NedoPC](https://speccy.info/NeoGS) с её родной прошивкой 1.11: доступ к SD через собственные SPI-порты карты, декодирование MP3 в стиле VS1011 (Neo Player Light, Z-Player), передачи ZX-DMA |

Требуется PSRAM (пункт не показывается, если её нет). **NeoGS предлагается только
на платах с QSPI (butter) PSRAM**: её страницы 0 и 1 прошивка карты *исполняет*,
а это требует прямых указателей, которых SPI-PSRAM не даёт.

* **Clock** (только классический GS) — `12`, `13`, `14`, `20`, `24 MHz`. У NeoGS
  строки Clock с 1.0.10 нет: карта всегда работает в режиме Auto — частоту
  выбирает сама прошивка карты (CKSEL), как на настоящей карте. Принудительная
  частота, сохранённая старой сборкой, при загрузке сбрасывается в Auto.
* **RAM** (только NeoGS) — `512 KB` / `2 MB` / `4 MB`; прошивка 1.11 определяет
  размер сама. **На TS-Conf потолок — 2 МБ**: фиксированные 4 МБ ОЗУ машины и
  сэмплерная память карты живут на одном чипе butter PSRAM, и вдвоём по 4 МБ они
  туда не помещаются. Выбранные `4 MB` меню опускает само, с пометкой
  «NeoGS RAM: 2 MB max on TS-Conf», а сама эмуляция карты держит этот потолок в
  любом случае.

NeoGS, как и настоящая карта, **не сбрасывается по сбросу ZX** (сбрасываются
только FIFO хоста); полный сброс карты делает **F11**.

## Volume boost

Дополнительное усиление 0…64 для тихих конфигураций вывода.

## Pico-Zx-Player

Подменю *Audio → Pico-Zx-Player* (`Loop count`, `Fade time`) было с 1.0.10 по 1.1.3;
с 1.1.4 его нет. Число повторов зацикленной части и время затухания
меняются клавишами **L** и **F** прямо в плеере и сохраняются при его закрытии, см.
[Pico-Zx-Player](Pico-Zx-Player).

---

## Ссылки

- [Philips SAA1099](https://en.wikipedia.org/wiki/Philips_SAA1099) — описание чипа
- [TurboSound FM (NedoPC)](http://nedopc.com/TURBOSOUND/ts-fm.php) — руководство, схема, прошивка CPLD; сайт с самоподписанным сертификатом
- [NeoGS (зеркало tslabs)](https://github.com/tslabs/neogs) — исходники и документация карты NedoPC
- [VGM Player plugin](https://github.com/Alex-Zor/VGM-Plugin-for-DivMMC) — плагин, для которого существуют чипы VGM (оригинал, 0.61)
- [VGM Player plugin — форк](https://github.com/drewpo28/VGM-Plugin-for-DivMMC) — 0.63, дополнения и фиксы; собранный плагин в папке [compiled](https://github.com/drewpo28/VGM-Plugin-for-DivMMC/tree/main/compiled)
- [VGMRips](https://vgmrips.net/) — паки .vgm
- [flash_pentadiv.rar](https://zxaaa.net/ARHIVE/flash_pentadiv.rar) — готовая подборка мелодий .vgm
- [embedded-midi-synth](https://github.com/xrip/embedded-midi-synth) — движок wavetable и инструменты конвертации банков
- [PCM5122 Audio Board](https://www.waveshare.com/wiki/PCM5122-Audio-Board-A) — плата ЦАП, вариант Audio driver
- [MIDI](MIDI) — страница вики: банк GM.DLS и его конвертация
- [ZXM-MoonSound](http://micklab.ru/My%20Soundcard/ZXMMoonSound.htm) — карта Mick на YMF278B (OPL4): схема, прошивка, софт
- [Yamaha YMF278](https://en.wikipedia.org/wiki/Yamaha_YMF278) — описание чипа OPL4
- [PICARD-MUSICA](https://github.com/demyanenko-d/PICARD-MUSICA) — прошивка PI-MUSICA для PI-CARD (HRDY), [релизы](https://github.com/demyanenko-d/PICARD-MUSICA/releases)
- [Tracker-player-0.2.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PICARD-MUSICA/Tracker-player-0.2.zip) — плагин NMI-браузера esxDOS для PI-CARD MUSICA (AlexZor), в `/BIN/BPLUGINS`
- [Плагины esxDOS для PI-CARD MUSICA](https://t.me/pentadiv/1/4290) — Telegram, PentaDiv

<!-- Добавляйте сюда ссылки по этому разделу. Формат строки:
     - [Название](URL) — коротко, что это.
     Порядок: сначала документация и описания железа, потом софт и образы. -->
