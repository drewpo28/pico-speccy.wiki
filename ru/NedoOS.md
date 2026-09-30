# NedoOS на ATM-Turbo

← [Menu-Machine](Menu-Machine#atm-turbo)

[NedoOS](http://nedoos.ru/) — многозадачная ОС для ATM-Turbo, ZX-Evo и
совместимых машин: свой файловый менеджер `nv`, командная строка `cmd`, игры и
демо из комплекта. В эмуляторе она работает на машинах ATM-Turbo 2+ и ATM-Turbo 3
и видит **SD-карту самой платы** через Z-Controller, то есть как диск `M:`.

> Сайт [nedoos.ru](http://nedoos.ru/) сейчас недоступен. Когда он вернётся,
> дистрибутив будет по старому адресу: <http://nedoos.ru/images/release.zip>.

**Нужна прошивка 1.0.8** (пока в разработке, см. [Change-History](Change-History#v108)):
машины ATM-Turbo, исправления Z-Controller на портах ATM и ATM-Turbo 3 появились
после 1.0.7.

## Загрузочные дискеты

Официальные ядра NedoOS r2698 для SD на эмуляторе не работают, поэтому здесь
лежат две пересобранные дискеты. **Это неофициальные сборки.**

| Файл | Машина | Что изменено |
|---|---|---|
| [osatm2sd_pico-speccy.trd](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/osatm2sd_pico-speccy.trd) | `ATM-Turbo 2+ (BIOS 1.07.13)` или `ATM-Turbo 2+ (xBIOS 1.37)`, 1 МБ | в ядре ATM2 включён драйвер SD для Z-Controller: в официальной сборке для ATM2 он вырезан |
| [osatm3sd_pico-speccy.trd](https://raw.githubusercontent.com/wiki/drewpo28/pico-speccy/files/osatm3sd_pico-speccy.trd) | `ATM-Turbo 3 (BIOS 1.07.13EC)` или `ATM-Turbo 3 (xBIOS 1.37)`, 4 МБ | официальное `osatm3sd`, собранное без сетевого драйвера Wiznet и с перенесённым шаблоном пользовательского ядра (подробности ниже) |

На каждой дискете два файла: бейсик-загрузчик `boot` и ядро `nedoos`:

```
10 CLEAR 24575: RANDOMIZE USR 15619: REM : LOAD "nedoos" CODE
20 RANDOMIZE USR 24576
```

Ядро ATM2 обращается к Z-Controller через порты `#57` / `#8057`. У настоящего
ATM2 такого контроллера нет, так что `osatm2sd` имеет смысл только в эмуляторе.

## Что записать на SD-карту

NedoOS получает **всю** SD-карту платы, ту же, на которой лежат файлы эмулятора.
Другого образа для неё нет.

1. Карта должна быть в **FAT32**. exFAT NedoOS не читает: её FatFs понимает только
   FAT12/16/32.
2. Распакуйте `release.zip` **в корень карты**, чтобы получилось `/bin/term.com`,
   а не `/release/bin/term.com`. В корне появятся папки `bin/`, `doc/`, `ini/`,
   `nedogame/`, `nedodemo/`, `downloads/`.
3. Файлы ядер `*.$C` из архива можно не удалять: ядро грузится с дискеты.

`bin/autoexec.bat` из дистрибутива запускает `nv` в папке `nedogame`.

## Настройки эмулятора

1. **Machine → ATM-Turbo**: вариант 2+ для `osatm2sd` или 3 для `osatm3sd`.
   Строка есть только в сборках VGA/HDMI на модуле с QSPI (butter) PSRAM от
   1 МБ. Для ATM-Turbo 3 нужно 4 МБ PSRAM, и при первом переключении на него
   плата перезагрузится.
2. **Devices → Z-Controller → `Yes`**.
3. **Devices → IDE / HDD**: образ не нужен. Если в схеме `ATM` (её ставит сам выбор
   ATM-Turbo 2+/3) не смонтирован ни один образ, гость контроллера не видит.
4. По желанию **Devices → CMOS + NVRAM → `Yes`**, чтобы в NedoOS шли часы.

## Запуск

1. Вставьте дискету в дисковод **A** (*Devices → Betadisk → Drives A-D* или
   файловый браузер, **F5**).
2. **Alt+F11 → `TR-DOS`**. TR-DOS сам наберёт `RUN`, и `boot` загрузит ядро.
3. Ядро сообщает `Drive M mounted`, выполняет `autoexec.bat` и открывает `nv`.

Если смонтировались только диски A–D или появилось `term.com not found`, проверьте
три вещи: Z-Controller включён, карта в FAT32, папка `bin/` лежит в корне карты.

## Особенности

- **Память.** ATM-Turbo 2+ даёт NedoOS 64 страницы по 16 КБ (1 МБ), ATM-Turbo 3 —
  192. Golden Axe из `nedogame` занимает 62 страницы и в 1 МБ не помещается, её
  запускайте на ATM-Turbo 3.
- Команды `mem` и `ps` в `cmd` показывают свободные страницы и задачи.
- **Почему пересобрано ATM3-ядро.** В официальном r2698 (`osatm3sd`, а также
  `atm3`, `atm3hd`, `pe26sd`) шаблон пользовательского ядра лежит по адресу
  `#3A00`, прямо на буфере пути FatFs. `term.com` затирает вход `#0005` у каждой
  новой программы, и система зависает после `Drive A–D mounted`. Ошибка в
  самой NedoOS, на настоящем ATM3 она тоже должна проявляться. В сборке для
  pico-speccy шаблон перенесён на `#3100`.
- **Без SD.** Официальные `osatm2hd` / `osatm2hm` ждут систему на `E:`, то есть
  на IDE: *IDE / HDD → ATM* и FAT-образ `.hdf` / `.vhd` с распакованным
  дистрибутивом (см. [Disk-Images](Disk-Images)). `osatm2.trd` держит всю систему
  на дискете.
- Варианты `*esp` рассчитаны на свою схему подключения ESP и с ZiFi эмулятора,
  скорее всего, не заработают. `sd_boot.$C` предназначен для ZX-Evo baseconf,
  которой в эмуляторе нет.

## Ссылки

- [nedoos.ru](http://nedoos.ru/) — сайт NedoOS (сейчас недоступен)
- [Menu-Machine → ATM-Turbo](Menu-Machine#atm-turbo) — варианты машины, Reset to…, CP/M
- [Menu-Devices → Z-Controller](Menu-Devices#z-controller)

---

[English](EN-NedoOS)
