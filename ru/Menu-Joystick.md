# Joystick

← [Menu](Menu)

| Строка | Значения |
|---|---|
| **Joystick type** | `Cursor`, `Kempston`, `Sinclair 1`, `Sinclair 2`, `Fuller` |
| **Keyboard mapping** | диалог назначения клавиш |
| **Preferences** › | подменю, см. ниже |

## Joystick type

Какой [интерфейс джойстика](https://speccy.info/%D0%94%D0%B6%D0%BE%D0%B9%D1%81%D1%82%D0%B8%D0%BA) видит эмулируемая машина. Поддерживаются два реальных
джойстика (до 8 кнопок), USB-геймпады (XInput — Xbox 360/One, DualShock 4,
DualSense, а также обычные HID-геймпады с автоопределением дескриптора и
аналоговыми триггерами) и NES-пады.

Тип можно переключать и горячей клавишей — на Karabas это **Menu+J**.

## Keyboard mapping

Диалог назначения клавиш ZX-клавиатуры на кнопки джойстика (полезно для игр,
которые не поддерживают ни один из стандартных интерфейсов).

## Preferences

| Строка | Значения | Что делает |
|---|---|---|
| **Cursor as joy** | `Yes` / `No` | курсорные клавиши работают как джойстик. Переключается «на живую» клавишей **ScrollLock** |
| **Joy to cursor** | `Yes` / `No` | обратное: джойстик выдаёт нажатия курсорных клавиш |
| **TAB as Fire 1** | `Yes` / `No` | TAB как первая кнопка |
| **R.Enter as Space** | `Yes` / `No` | правый Enter (на цифровом блоке) как Space |
| **WASD as Kempston** | `Yes` / `No` | WASD как Kempston-джойстик |
| **Second joystick** | `DPAD #1`, `DPAD #2`, `NUMPAD` | что считать вторым джойстиком |
| **Kempston port** | `0x1F`, `0x37`, `0x5F` | порт Kempston |

### Про WASD as Kempston

Опция выдаёт **только** события джойстика, а не «нажатия клавиш меню». Это
сделано намеренно: в новом интерфейсе буквы — это буквы (поля ввода, поиск,
прыжок по первой букве), и раньше при включённой опции ввод «ma» в поле пароля
превращался в «am» — `a` сначала двигала курсор влево. Стрелки и геймпад
навигацию по меню, разумеется, сохраняют.

### Про Kempston port

Порт `0x1F` (стандартный) пересекается с чужими декодами на некоторых машинах:
на [Scorpion](https://speccy.info/Scorpion) он открыт под SYSEN/DOSEN контроллером дисковода, а на [Byte](https://speccy.info/%D0%91%D0%B0%D0%B9%D1%82) по
`#1F`/`#9F` переключается ROM-тест. Если [Kempston](https://speccy.info/Kempston_Joystick_Interface) мешает, попробуйте `0x37`
или `0x5F`.

---

## Ссылки

- [Джойстик](https://speccy.info/%D0%94%D0%B6%D0%BE%D0%B9%D1%81%D1%82%D0%B8%D0%BA) — интерфейсы джойстиков ZX Spectrum (SpeccyWiki)
- [Kempston Joystick Interface](https://speccy.info/Kempston_Joystick_Interface) — самый распространённый интерфейс
- [Sinclair joystick](https://speccy.info/Sinclair_joystick) — джойстики `Sinclair 1` / `Sinclair 2`
- [ZX Interface 2](https://speccy.info/ZX_Interface_2) — устройство, через которое они подключались

<!-- Добавляйте сюда ссылки по этому разделу. Формат строки:
     - [Название](URL) — коротко, что это.
     Порядок: сначала документация и описания железа, потом софт и образы. -->
