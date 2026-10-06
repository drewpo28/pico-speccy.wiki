# Web Archives — онлайн-каталоги

← [Menu](Menu) · [Network](Network)

**Web Archives** — источник в файловом браузере (**F5**), который показывает
онлайн-архивы ZX Spectrum как обычные папки: заходишь в каталог, выбираешь игру,
**Enter** — скачать в память и запустить (или смонтировать), **F5** — сохранить
на SD-карту в выбранную папку. Нужен настроенный WiFi (ESP-01S или встроенный
радиомодуль на RP2350B-Plus-W, см. [Network](Network)).

## Что внутри

Источники показываются в том порядке, в каком перечислены здесь. Что скачивается
и как запускается, зависит от источника:

| Источник в браузере | Сайт | Что там | Как приходит на плату |
|---|---|---|---|
| **Virtual TR-DOS** | [vtrd.in](https://vtrd.in/) | образы TR-DOS по алфавиту | готовые `.trd`, распакованы заранее (зеркало) |
| **Spectrum Computing** | [spectrumcomputing.co.uk](https://spectrumcomputing.co.uk/) | листинг из базы ZXDB; ленты и снимки | файлы с самого сайта |
| **World of Spectrum** | [worldofspectrum.net](https://worldofspectrum.net/) | тот же листинг ZXDB, файлы с зеркала WoS | файлы с самого сайта |
| **ZX-Art** | [zxart.ee](https://zxart.ee/) | игры и демосцена (JSON-экспорт сайта) | файлы с самого сайта |
| **Spectrum 4 Ever** | [spectrum4ever.org](https://spectrum4ever.org/) | релизы Full Tape Crack Pack, «сырые» `.tap`/`.tzx` | файлы с самого сайта |
| **Spectrum 3 (+3 DSK)** | [spectrum3.es](https://spectrum3.es/) | испанские конверсии для +3 в `.dsk` — классический архив A–Z и полка *Nueva Era*, слитые в один алфавит (`0-9`, `A`–`Z`); ≈3300 игр / ≈5560 дисков | `.dsk` с самого сайта; Enter монтирует в A:, переключает машину на +3 и сам выбирает Loader |
| **ALF cartridges** | [zxbyte.org](http://zxbyte.org/) | картриджи ALF TV Game | файлы с самого сайта |
| **TOSEC 2023 (archive.org)** | [archive.org](https://archive.org/details/zx_spectrum_tosec_set_september_2023) | наборы Demos и Games TOSEC как `<раздел>/<формат>/<буква>` | одиночные файлы вытягиваются прямо из zip-паков archive.org |
| **TS-Conf prods (tslabs.info)** | [prods.tslabs.info](https://prods.tslabs.info/) | демо, игры и примеры (*Examples*) для TS-Conf (ZX Evolution), в основном `.spg` | зеркало; `.spg` сам переключает машину на *ZX Evolution → TSConf* (см. [Menu-Machine](Menu-Machine#zx-evolution)) |
| **VGMRips music** | [vgmrips.net](https://vgmrips.net/) | паки музыки VGM по чипам (AY-3-8910, SAA1099, SN76489, YM2203, YM2413, YM3812, YMF262) как `<чип>/<пак>/<трек>` | `.vgz` с самого сайта, после скачивания распаковывается в `.vgm` на месте — готово для плагина VGM Player (см. [Menu-Audio](Menu-Audio)) |
| **ATM-Turbo (atmturbo.nedopc.com)** | [atmturbo.nedopc.com](http://atmturbo.nedopc.com/) | софт для ATM-Turbo 1/2/2+: полки `TR-DOS/`, `CP-M/`, `iS-DOS/` | зеркало (сайт работает только по HTTP); архивы `.zip` с образами `.trd`/`.scl`/`.fdi`, плата распаковывает их сама. Запускать на *Machine → ATM-Turbo* (см. [Menu-Machine](Menu-Machine#atm-turbo)) |
| **RZX Archive** | [rzxarchive.co.uk](https://www.rzxarchive.co.uk/) | ≈4000 записей прохождений игр по папкам `0-9`, `A`–`Z`; строка — `НАЗВАНИЕ .RZX  АВТОР  ЗАМЕТКА` | файлы с самого сайта; ≈860 из них — `.zip` с записью на каждый уровень. Enter запускает воспроизведение, см. [RZX](RZX) |
| **ZXTunes** | [zxtunes.com](https://zxtunes.com/) | музыка AY/YM по авторам: `<автор>/<трек>`, только форматы, которые умеет прошивка | файлы с самого сайта; Enter играет в [Pico-Zx-Player](Pico-Zx-Player) |

Имена с кириллицей, пробелами и скобками показываются как есть; при сохранении на
карту запрещённые в FAT символы (`\ / : * ? " < > |`) заменяются на `-`, так что
скачивание целой папки с «настоящим» именем пака не срывается.

## Как это работает

Плата ни один архив напрямую не «скребёт» — она читает **статический каталог**,
который собирается отдельно и лежит на GitHub Pages:
<https://drewpo28.github.io/pico-spec-catalog/>. Исходники —
[drewpo28/pico-spec-catalog](https://github.com/drewpo28/pico-spec-catalog).
Каталог общий для pico-spec и pico-speccy.

**Сборка — GitHub Action по расписанию** (`.github/workflows/catalog.yml`,
ежедневно в 04:17 UTC, плюс при каждом push в репозиторий и вручную через
*Run workflow*). Скрипт `gen_static.py` обходит каждый сайт своим адаптером
(`app/adapters/`) — HTML-парсинг, JSON API, дамп ZXDB — и рендерит дерево
текстовых листингов:

```
sites.tsv                 список источников: <id> <TAB> <название>
<site>/_root.tsv          корень источника
<site>/<slug>.tsv         листинг папки
<site>/files/<slug>/<fn>  зазеркаленные файлы (уже распакованные)
speedtest.bin             512 КБ для теста Help → Speed test → Network
```

Строка листинга — `D <TAB> имя <TAB> 0 <TAB> slug` для папки и
`F <TAB> имя <TAB> размер <TAB> URL` для файла. Четвёртая колонка — куда идти:
либо файл, зазеркаленный на Pages (vtrd.in отдаёт 403 всем, кроме браузера, и
упаковывает образы в zip — поэтому распаковка делается на сборке), либо прямая
ссылка на сам сайт (Spectrum Computing, ZX-Art, spectrum3.es, VGMRips — тогда
Pages хранит только листинги, а плату файл качает и распаковывает сама).
Зеркало ограничено квотой (`MAX_FILES`, по умолчанию 400 файлов за прогон).

Почему так, а не с платы:

* сайты без API и с антибот-фильтрами (vtrd.in, spectrum3.es за CDN Hostinger с
  JS-проверкой и лимитом по IP, vgmrips.net за Anubis) обходятся с IP GitHub
  и с браузерным User-Agent — плата к ним не ходит вовсе или ходит один раз за
  файлом;
* листинги отрендерены заранее, поэтому браузер на плате быстрый, а архивы не
  страдают от тысяч мелких запросов;
* новый источник добавляется **в каталог**, а не в прошивку — перепрошивать
  плату не нужно.

**Устойчивость.** Если источник лёг, сменил вёрстку или заблокировал сборщик,
экспортёр не публикует пустой листинг: он копирует поддерево этого сайта с уже
опубликованного Pages и собирает остальные. В браузере такой источник просто
остаётся вчерашним. Для spectrum3.es обход к тому же намеренно маленький и
медленный (кэш страниц между сборками через `actions/cache`, ~300 запросов за ночь
по одному в секунду) — после одного полного обхода CDN сайта заблокировал IP
раннера.

**На плате.** TLS для каталога и для скачивания считается на самом RP2350
(mbedTLS), модуль ESP — простой TCP-транспорт; на встроенном WiFi RP2350B-Plus-W
стек TCP/IP тоже свой. Сертификаты проверяются, если на карте лежит
`cacert.pem` в каталоге настроек (нужны корни ISRG для Let's Encrypt —
spectrum3.es отдаёт только ECDSA-цепочку); без файла соединение работает, но без
проверки, с предупреждением в лог. Листинги кэшируются на карте по источникам,
**F2** обновляет, курсор и последнее место запоминаются.

Адрес каталога можно переопределить ключом `catalog_host` в `wifi.cfg`
(каталог настроек на SD): полный `http(s)://…` — другое статическое дерево,
`host:port` — динамический сервер каталога (Docker из того же репозитория).
Пустой ключ — штатный GitHub Pages.

## Образы HDF со spectrum3.es для +3e

На сайте, помимо `.dsk`, выложены сборники игр для **+3e** в виде образов
IDEDOS `.hdf` (Ocean.hdf, US Gold.hdf и подобные). Они монтируются и работают
(машина `Spectrum → +3 IDEDOS`, см. [Menu-Machine](Menu-Machine)), но
при их проверке вскрылось, что **сами сборники полны ошибок авторов**, и каждая
показывается как голое «File not found» без имени файла:

* пункты меню-лончера ссылаются на программу, которой на диске нет
  (BRUCE LEE → `BRUCE`, а загрузчик называется `BRUCELEE`; CHASE HQ 2 →
  `CHASEQ2` вместо `CHASEHQ2`; NAVY SEALS → `NAVYSEA` вместо `NAVYSEA1`/`2`/`L`);
* загрузчики требуют файл, который никто не скопировал (у RAMBO — `lock48k.bin`);
  на US Gold.hdf 38 из 101 пунктов меню называют игры, которых на образе нет;
* каталог раздела **заполнен до отказа** (512/512 записей), и игры, создающие
  временный файл `temp.tmp`, падают;
* NARC записывает `A` в переменные текущего диска +3DOS и всегда идёт к пустому
  дисководу — ROM печатает «Unknown disk error». Это поведение самой игры.

Ничего из этого не относится к эмуляции: чтение образа сверялось побайтно по
трассе IDE. Проверить сборник заранее можно скриптом из репозитория прошивки:

```
python3 tools/idedos_audit.py Ocean.hdf
```

Он читает `.hdf`, сверяет каждый пункт меню и каждый `"имя.ext"` в загрузчиках со
справочником раздела и показывает заполненность каталога; образ не изменяет.

Технически все эти образы «полусекторные» (флаг 0 в заголовке HDF, 256 байт на
сектор — так пишет 8-битный интерфейс +3e); прошивка это учитывает.

---

## Ссылки

- [pico-spec-catalog](https://github.com/drewpo28/pico-spec-catalog) — репозиторий каталога: адаптеры источников, экспортёр, GitHub Action
- [Живой каталог](https://drewpo28.github.io/pico-spec-catalog/) — то, что читает плата (GitHub Pages)
- [spectrum3.es](https://spectrum3.es/) — конверсии для +3 и сборники HDF для +3e
- [IDEDOS](https://sinclair.wiki.zxnet.co.uk/wiki/IDEDOS) — разметка жёстких дисков +3e
- [vtrd.in](https://vtrd.in/) · [Spectrum Computing](https://spectrumcomputing.co.uk/) · [ZX-Art](https://zxart.ee/) · [spectrum4ever.org](https://spectrum4ever.org/) · [zxbyte.org](http://zxbyte.org/) · [TOSEC на archive.org](https://archive.org/details/zx_spectrum_tosec_set_september_2023) · [prods.tslabs.info](https://prods.tslabs.info/) · [vgmrips.net](https://vgmrips.net/) · [atmturbo.nedopc.com](http://atmturbo.nedopc.com/) · [RZX Archive](https://www.rzxarchive.co.uk/) · [zxtunes.com](https://zxtunes.com/) — сами архивы

<!-- Добавляйте сюда ссылки по этому разделу. Формат строки:
     - [Название](URL) — коротко, что это.
     Порядок: сначала документация и описания железа, потом софт и образы. -->
