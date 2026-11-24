# esxDOS: что положить на SD-карту

← [Menu-Devices](Menu-Devices#esxdos)

Что и откуда скопировать на карту, чтобы в эмуляторе заработал
[esxDOS](https://esxdos.org/index.html) — DOS для интерфейсов DivMMC / DivIDE:
dot-команды, NMI-браузер (**Alt+F10**), загрузка `.tap`, `.trd`, `.sna`, `.z80`
с карты. Режимы интерфейса описаны в [Menu-Devices](Menu-Devices#esxdos), форматы
образов — в [Disk-Images](Disk-Images#esxdos-divmmc-divide-divsd).

Для **ZX Spectrum Next** порядок другой — esxDOS там грузится из дистрибутива
NextZXOS, см. [Spectrum-Next](Spectrum-Next#что-положить-на-sd-карту).

## Что уже есть в прошивке

**ПЗУ esxDOS встроено в прошивку** — до 1.1.3 версия **0.8.9** (`v0.8.9-DivMMC` для
DivMMC и DivSD, `v0.8.9-DivIDE` для DivIDE). С 1.1.4 (в разработке) по умолчанию
**0.9.0**, а 0.8.9 выбирается в *Devices → esxDOS → ROM version* (см.
[Menu-Devices](Menu-Devices#rom-version)); на TC2068 — сборка 0.9.0 Hugo Pinto. Прошивать интерфейс, как на
реальном железе, не нужно, и файлы `ESXMMC.BIN` / `ESXIDE.BIN` / `*.TAP` из
архива эмулятору не нужны. С карты берутся только **системные файлы**: ядро
`ESXDOS.SYS`, NMI-браузер, драйверы и dot-команды.

Без них ПЗУ стартует, но пишет `No SYSTEM` и не находит ни команд, ни браузера.
Используйте архив **той же версии, что и ПЗУ** — ПЗУ и `SYS` должны совпадать: для
0.8.9 — `esxdos089.zip` ниже, для 0.9.0 — архив 0.9.0 со страницы
[esxdos.org](https://esxdos.org/index.html).

## Что скачать

| Файл | Откуда | Что из него нужно |
|---|---|---|
| `esxdos089.zip` | [esxdos.org/files/esxdos089.zip](http://www.esxdos.org/files/esxdos089.zip) (страница [esxdos.org](https://esxdos.org/index.html)) | папки **`BIN`**, **`SYS`**, **`TMP`** |
| LFN Browser *(необязательно)* | [BROWSE_latest.zip](http://www.thefossilrecord.co.uk/wp-content/uploads/zx/BROWSE_latest.zip) (Bob Fossil) | папки `102/BIN` и `102/SYS`, см. [ниже](#lfn-browser) |
| исправленный `BROWSE.BIN` *(необязательно)* | [browser.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/LFN-browser/browser.zip) | файл `BROWSE.BIN`, см. [ниже](#корень-карты-показывает-tbufile-dir-или-мусор) |

Что лежит в `esxdos089.zip`:

| В архиве | Куда | Зачем |
|---|---|---|
| `BIN/` | **копировать** → `/BIN` | dot-команды: `.ls`, `.cd`, `.cp`, `.mv`, `.rm`, `.mkdir`, `.tar`, `.launcher`, `.snapload`, `.playpt3`, `.scl2trd`, `.te`, `.gsc` … |
| `SYS/` | **копировать** → `/SYS` | `ESXDOS.SYS` (ядро), `NMI.SYS` + `NMI_HELP.SCR` (NMI-браузер), `BETADISK.SYS` + `TRDOS54T.KO` + `TRDBOOT.BIN` (эмуляция TR-DOS для `.trd` / `.scl`), `*.KO`, `CONFIG/ESXDOS.CFG`, `CONFIG/TRDOS.CFG` |
| `TMP/` | **копировать** → `/TMP` (пустая) | временные файлы esxDOS и браузеров |
| `ESXMMC.BIN`, `ESXIDE.BIN`, `ESXMMC.TAP`, `ESXIDE.TAP`, `ESXMB03.TAP` | не нужны | прошивки ПЗУ для реального железа — в эмуляторе ПЗУ встроено |
| `DOCS/`, `README.TXT`, `ESX089.NFO` | не нужны | документация |

## Куда копировать

Зависит от режима в *Devices → esxDOS*:

| Режим | Где должны лежать `BIN`, `SYS`, `TMP` |
|---|---|
| `DivSD` | **в корне самой SD-карты** — гость видит всю карту посекторно |
| `DivMMC` | **внутри образа** `.mmc` — по умолчанию `/esxdos.mmc` в корне карты (слот hd0) |
| `DivIDE` | **внутри образа** `.hdf` / Fixed `.vhd` / `.hdd` / `.img` — по умолчанию `/esxdos.hdf` (hd0) |

Самый простой путь — **DivSD**: ничего не нужно собирать, папки копируются на
карту обычным проводником. Как сделать и наполнить образ для DivMMC / DivIDE
(`hdfmonkey`, `mtools`, `create_mmc.py`) — [Disk-Images](Disk-Images#создание-и-правка-на-компьютере).

> **Если прошивка загрузилась с USB-флешки**, DivSD видит **флешку**, а не
> SD-карту — тогда `BIN` / `SYS` / `TMP` кладут на флешку.

С 1.1.2 DivSD (и `hd0` у DivIDE) можно отдать не всю карту, а **один её
раздел** или окно в секторах — *Devices → esxDOS → Disks hd0 / hd1*, Enter на строке
`SD card`. Тогда `BIN` / `SYS` / `TMP` кладут в корень этого раздела. Остальные разделы
карты прошивка показывает как том `SD2:`. Подробно — [Menu-Devices](Menu-Devices#disks-hd0--hd1).

## По шагам (DivSD)

1. Отформатируйте карту в **FAT32** (FAT16 тоже подойдёт; esxDOS понимает обе).
   Карта может быть той же, на которой лежат игры и файлы эмулятора — esxDOS
   и прошивка друг другу не мешают.
2. Скачайте `esxdos089.zip` и скопируйте из него `BIN`, `SYS` и `TMP` в корень
   карты.
3. Вставьте карту, откройте меню (**F1**) → *Devices → esxDOS → Interface* = `DivSD`.
   Настройка применяется при старте — согласитесь на перезагрузку.
4. При сбросе машины esxDOS показывает заставку с версией и найденной картой и
   выходит в BASIC. Проверка: `.ls` в BASIC выводит каталог, **Alt+F10**
   открывает NMI-браузер.

Получится такое дерево:

```text
/BIN/            dot-команды esxDOS (+ BROWSE, BROWSE.BIN, BRWSCFG… от LFN Browser)
/BIN/BPLUGINS/   плагины LFN Browser (и VGM-плеер)
/SYS/            ESXDOS.SYS, NMI.SYS, BETADISK.SYS, CONFIG/ESXDOS.CFG…
/TMP/            временные файлы
/esxdos.mmc      только для режима DivMMC
/esxdos.hdf      только для режима DivIDE
```

Если после замены `SYS` esxDOS ведёт себя странно, официальный README советует
сброс с зажатым **Space** — esxDOS переинициализируется.

Пока в 48K вставлен картридж [Interface 2](Menu-Machine#interface-2-cartridge),
esxDOS снимается с шины (его автомап попадал бы в векторы картриджа) и
возвращается после извлечения.

## LFN Browser

[LFN Browser](http://www.thefossilrecord.co.uk/) от Bob Fossil заменяет штатный
NMI-браузер: длинные имена, сортировка, предпросмотр, плагины для `.pt3`,
`.scr`, `.trd` и других. Работа на эмуляторе проверена на железе (v1.02).

**Установка.** Из `BROWSE_latest.zip` скопируйте **в корень карты**
содержимое папки `102`:

| Из архива | Куда | Что это |
|---|---|---|
| `102/BIN/*` (`BROWSE`, `BROWSE.BIN`, `BRWSCFG`, `BRWSFONT`, `PLUGCFG`, `NMIINIT`, `BPLUGINS/`) | `/BIN` | браузер, dot-команда `.browse`, настройщик `.brwscfg`, плагины |
| `102/SYS/NMI.SYS` | `/SYS` (поверх штатного) | чтобы браузер открывался по **Alt+F10**; не копируйте, если хотите оставить штатный NMI-браузер и запускать `.browse` из BASIC |

Ставится именно в **`/BIN`** (и `NMI.SYS` в `/SYS`), а не в `/BIN/SYS`. Папку
`No_MMC_Memory` не трогайте — эмулируемый DivMMC имеет свои 128 КБ памяти, ей
нужна обычная версия.

### Браузер сразу выходит или рамка чёрная

Браузер не знает, с какого устройства читать: настроек `/BIN/browse.cfg` ещё
нет или в них не тот номер устройства. Исправляется настройщиком:

1. В BASIC наберите **`.brwscfg`** и нажмите Enter.
2. Курсором влево/вправо перейдите в категорию **Advanced**.
3. Включите **Auto detect device** (Enter — выбрать, Enter — подтвердить).
4. Нажмите **S** — настройки сохранятся в `/BIN/browse.cfg`.

После этого `.browse` и **Alt+F10** открывают браузер. *Auto detect device*
переопределяет *Device Number* и нужен, чтобы ходить по нескольким дискам
(`GOTO hd1`).

### Корень карты показывает `TBUFILE <DIR>` или мусор

Это **ошибка самого LFN Browser v1.02**, а не эмулятора: на FAT32 он считает
корнем каталога кластер 2 (первый сектор данных) и не читает поле BPB, где
записан настоящий кластер корня. Обычно корень и правда в кластере 2, но после
**дефрагментатора** или **chkdsk** он может переехать — и браузер разбирает как
каталог чужой файл (у автора на карте Next в кластере 2 лежал `TBBLUE.FW`, отсюда
«`TBUFILE <DIR>`»). Сам esxDOS читает BPB правильно, поэтому `.ls` при этом
работает.

**Исправление** — пропатченный `BROWSE.BIN` (7981 байт вместо 7941):

1. Скачайте [browser.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/LFN-browser/browser.zip).
2. Скопируйте `BROWSE.BIN` из него **поверх `/BIN/BROWSE.BIN`** на карте.
   И `.browse`, и NMI-вариант грузят этот файл.

Патч бинарный (исходников браузера нет): для FAT32 корень берётся из BPB, путь
FAT16 не изменился. В архиве также лежат оригинал `BROWSE_orig_v1.02.BIN` и
`README.txt` с разбором адресов патча.

### Дефрагментация карты

Не «дефрагментируйте» карту средствами Windows — это и переносит корень. Если
нужно сделать **отдельные файлы** непрерывными (большие `.hdf`, игры Next,
которые читают файл с карты потоком и отказываются работать с фрагментированным),
в репозитории есть скрипт [`tools/defrag.sh`](https://github.com/drewpo28/pico-speccy/blob/main/tools/defrag.sh)
для Linux:

```sh
tools/defrag.sh /media/sd/games/next/ATICATAC.NEX /media/sd/esxdos.hdf
```

Он копирует каждый файл во временный, сверяет копию (`cmp`), удаляет оригинал и
записывает файл обратно одним куском; `filefrag` показывает число фрагментов до и
после. Корень он не трогает. Нужен `filefrag` (пакет e2fsprogs).

## Что ещё положить для esxDOS

* **PLAYMID** — dot-команда для MIDI-файлов: файл
  [PLAYMID](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PLAYMID)
  в `/BIN`, см. [MIDI](MIDI).
* **Плагин VGM-плеера** для NMI-браузера — в `/BIN/BPLUGINS`, см.
  [Menu-Audio](Menu-Audio) («VGM chips»).
* **Tracker player** (AlexZor) — плагин NMI-браузера для MOD / S3M / XM / IT / MID
  через карту PI-CARD MUSICA: пять файлов из
  [Tracker-player-0.2.zip](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/PICARD-MUSICA/Tracker-player-0.2.zip) в `/BIN/BPLUGINS`, плюс *Audio → PI-CARD MUSICA*
  (с 1.1.1). См. [Menu-Audio](Menu-Audio#pi-card-musica).

## Ссылки

- [esxdos.org](https://esxdos.org/index.html) — дистрибутивы esxDOS
- [The Fossil Record](http://www.thefossilrecord.co.uk/) — LFN Browser (Bob Fossil)
- [Disk-Images](Disk-Images) — образы MMC / HDF и как их наполнять
- [Menu-Devices](Menu-Devices#esxdos) — режимы DivMMC / DivIDE / DivSD
- [Плагины esxDOS для PI-CARD MUSICA](https://t.me/pentadiv/1/4290) — Telegram, PentaDiv
