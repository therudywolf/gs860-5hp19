<p align="center">
  <img src="assets/readme/cover.png" width="720" alt="GS8.60 · Transmission · GS8.60.0 / GS8.60.4 · ZF 5HP19">
</p>

<h1 align="center">GS8.60.0 / GS8.60.4 · ZF 5HP19</h1>

<p align="center">
  <b>Reverse engineering, TunerPro definitions and checking tools<br>for the Bosch GS8.60.0 and GS8.60.4 transmission control units</b><br>
  <i>Реверс, XDF и проверялки для блоков АКПП Bosch GS8.60.0 и GS8.60.4 (ZF 5HP19)</i>
</p>

<p align="center">
  <a href="https://github.com/therudywolf/gs860-5hp19/releases/latest"><img src="https://img.shields.io/github/v/release/therudywolf/gs860-5hp19?label=release&color=0066B1" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/ECU-Bosch%20GS8.60.0%20%2F%20GS8.60.4-0066B1" alt="ECU">
  <img src="https://img.shields.io/badge/gearbox-ZF%205HP19%20%2F%20A5S%20325Z-1f6feb" alt="Gearbox">
  <img src="https://img.shields.io/badge/XDF%2019D0-849%20tables%20%2B%2072%20constants-2ea44f" alt="XDF 19D0">
  <img src="https://img.shields.io/badge/XDF%2020C0-1069%20tables%20%2B%20710%20constants-2ea44f" alt="XDF 20C0">
  <a href="https://github.com/therudywolf/gs860-5hp19/actions/workflows/tests.yml"><img src="https://github.com/therudywolf/gs860-5hp19/actions/workflows/tests.yml/badge.svg" alt="tests"></a>
  <img src="https://img.shields.io/badge/docs-EN%20%7C%20RU-brightgreen" alt="Docs">
  <img src="https://img.shields.io/badge/licence-PolyForm%20Noncommercial%201.0.0-blue" alt="Licence: PolyForm Noncommercial 1.0.0">
  <a href="https://boosty.to/therudywolf"><img src="https://img.shields.io/badge/support-Boosty-f15f2c" alt="Support on Boosty"></a>
</p>

<p align="center">
  by <b><a href="https://rudywolf.ru">rudywolf</a></b> | <a href="https://github.com/therudywolf">github.com/therudywolf</a> | <a href="https://boosty.to/therudywolf"><b>support on Boosty</b></a> | <a href="https://t.me/rudy_wolf">Telegram</a> | <a href="mailto:itsrudywolf@gmail.com">itsrudywolf@gmail.com</a>
</p>

<p align="center">
  <a href="#english"><b>English</b></a> | <a href="#русский"><b>Русский</b></a>
</p>

---

<a name="english"></a>

## English

The **Bosch GS8.60.0** and **GS8.60.4** (ZF 5HP19 / A5S 325Z) are the transmission control units of many BMW E39, E46, E38, E53, Z3 and Z4. There was no public description of what is inside them, and people tuned the gearbox by pouring factory Alpina files into their own dump and hoping. That works until it doesn't.

This repository is the missing description: what each table does **in code**, which ones are safe, which ones are not, and how to check your own edit before it goes into the car. Everything comes from disassembling the firmware (capstone m68k), diffing factory calibrations of BMW and Alpina, and DS2 logs from running cars. No Bosch or ZF documentation was used.

### What's new

- **09.12.2026.** Catalogs: in 19D0, 810 more entries are proven by code (897 of 921, was 87), each with what it does, units, factory values and the proof chain; 142 tables of the shift records are now laid out as the code reads them. In 20C0 the last 36 shape-only entries are described (33 proven, 3 by structure), in Russian and English. The XDF files are rebuilt.
- **04.11.2026.** Clean start: the repository was recreated as one commit. It holds the reverse engineering of the GS8.60.0 / GS8.60.4 firmware, the TunerPro definitions (XDF) generated from the catalogs, the checking tools and the documents in English and Russian.

All changes, with dates: [CHANGELOG](CHANGELOG.md).

### What is covered

| | |
|---|---|
| **GS8.60.0, program 19x0** (256 KB) | Addresses fully, roles almost fully. Verified on two factory dumps, BMW `19C0 KA20` (E39 2.5) and Alpina B3 3.3 `19D0 620P`, with byte-identical code: **one XDF fits both**. `catalog/gs8600_19d0.json`: 921 entries, 849 tables + 72 constants, every object the scanner finds (nine of them turned out to be arrays or threshold lists and are described from code); 897 roles proven by code, 1 by structure (who reads it and with what inputs is proven, the role is not), 4 carried over from XDF v2.1, 18 shape only, 1 hypothesis. 142 tables of the shift records are laid out the way the code reads them: the count word in front is not data, values and axes are 16-bit where the code reads words, arrays have no axis. |
| **GS8.60.4, program 20C0** (512 KB) | `catalog/gs8604_20c0.json`: 1779 entries, 1069 tables + 710 constants, **1776 roles proven by the 20C0 code**, 3 by structure (who reads them and with what inputs is proven, the role is not), no shape-only entries left. Image map and checksums, the 16 shift matrices with their roles, TCC lock-up (upper level, 1st gear, lower-level gate), AGS and gate, warm-up and kick-down, protections, the record fields of the shift automaton traced to the pressure channels and the CAN frame. Russian and English XDF. |
| **Not covered** | Other GS8.60.4 software builds (BMW `15C0` is mapped for comparison only; BMW `22C0` has its own matrix and constant addresses, document 12 §11), the engine ECU: the factory maps are on the [MS4X wiki](https://www.ms4x.net), a C167 disassembler, assembler and image checker in [MS4X](https://github.com/therudywolf/MS4X). |

### What is not here

Patches and calibrations for these ECUs. This repository gives the reverse of the factory programs, the XDF definitions and the tools to read and check images. If you want a build for your car, see [Custom work](#custom-work).

Also not here, ever: firmware dumps, VINs, unit serials, logs with routes.

The engine side lives in [MS4X](https://github.com/therudywolf/MS4X).

### Quick start

```bash
python3 tools/egs_tables.py info my_dump.bin               # software, code hash, labels, the three checksums
python3 tools/egs_tables.py shift my_dump.bin --turbine    # the 16 shift matrices in turbine rpm
python3 tools/gs860_crc.py  check my_image.bin              # the three checksums of an image
python3 tools/egs_tables.py verify-shift my_image.bin --spark 6400 --cut 6300 --stock my_dump.bin
python3 tools/egs_tables.py diff my_dump.bin my_image.bin  # what changed, table by table
```

The XDF files open in TunerPro: `xdf/GS8600_19D0_Full256K.xdf` for a 256 KB dump, `xdf/GS8600_19x0_Partial32K.xdf` for a 32 KB partial, `xdf/GS8604_20C0_Full512K.xdf` (Russian) and `xdf/GS8604_20C0_Full512K_EN.xdf` (English) for a 512 KB GS8.60.4 dump. **Read [document 07](docs/en/07-reading-and-flashing.md) before you flash anything.**

**Download:** the [latest release](https://github.com/therudywolf/gs860-5hp19/releases/latest): the XDF files, the tools and the documents in one archive.

### Tools

Python 3, standard library only. Every script prints its usage with `--help`.

| Script | Commands | What it does |
|---|---|---|
| `tools/egs_tables.py` | `info`, `scan`, `dump`, `cell`, `shift`, `programs`, `diff`, `ids`, `verify-shift` | table scanner and dumper; `verify-shift` checks the shift points against your engine limiter by the matrix roles from code |
| `tools/gs860_crc.py` | `check` | the three CRC-16 checksums of an image |
| `tools/make_xdf.py` | `check`, `build`, `import` | checks a catalog and generates the XDF from it |

How to rebuild the XDF and run the tests: [CONTRIBUTING.md](CONTRIBUTING.md).

### Documentation

| | |
|---|---|
| [01 · Firmware layout](docs/en/01-firmware-layout.md) | memory map, table format, the 536 tables, pointer catalogue, the two calibration branches, the 16 programs, DS2 dispatcher |
| [02 · Shift points](docs/en/02-shift-points.md) | the 16 matrices, their unit (output shaft rpm / 32), how to check a point against your engine limiter |
| [03 · Torque converter lockup](docs/en/03-torque-converter-lockup.md) | the real lockup (request 0/1/2, thresholds, clutch automaton), AGS, where the temperatures really are |
| [04 · Shift execution and hydraulics](docs/en/04-shift-execution-hydraulics.md) | record sets, phases, the slip-time controller, clutch pressures, stock vs Alpina |
| [05 · Protections](docs/en/05-protections.md) | voltage monitor `0x265F4`, warm-up program (not a thermal derate), limp mode, turbine monitor `0x26C84` |
| [06 · Logging over DS2](docs/en/06-logging-ds2.md) | 9600 baud, reading RAM, status-frame bytes, addresses worth logging |
| [07 · Reading and flashing](docs/en/07-reading-and-flashing.md) | full vs partial, order of operations, Reset Adaptation, the three checksums |
| [09 · What not to touch](docs/en/09-what-not-to-touch.md) | the prohibitions, each with the reason |
| [10 · Methodology](docs/en/10-methodology.md) | how the reverse was done, what counts as proven, refuted readings |
| [11 · GS8.60.4 (20C0)](docs/en/11-gs8604-20c0.md) | the 512 KB image: map, checksums, matrices and roles, lockup, AGS, warm-up, kick-down, record roots, the `0B 03` frame |
| [12 · GS8.60.0 and GS8.60.4](docs/en/12-gs8600-vs-gs8604.md) | the two programs side by side, and stock against stock: why GS8.60.4 feels faster (§10) |
| [Glossary](docs/en/glossary.md) | terms |

Every document also exists in Russian under `docs/ru/`, with the same structure and facts.

### Repository layout

```
docs/en, docs/ru     documentation, identical set of files, index in README.md of each folder
catalog/             the source of the XDF files: gs8600_19d0.json (19x0, 256K) and gs8604_20c0.json (20C0, 512K)
xdf/                 TunerPro definitions generated from the catalogs: 19D0 full 256K, 19x0 partial 32K, 20C0 full 512K (RU and EN)
tools/               egs_tables.py, gs860_crc.py, make_xdf.py
tests/               python3 tests/test_tools.py (GS860_STOCK=stock19x0.bin GS8604_STOCK=stock20c0.bin for the full set)
assets/              logo
.github/             issue and pull request templates, funding link
LICENSE, LICENSE-Apache-2.0  PolyForm Noncommercial 1.0.0 for the repository; Apache-2.0 for two files (below)
NOTICE, CITATION.cff  the credit to keep, a ready citation
SECURITY.md          how to report a dangerous error privately
```

### Disclaimer

This is hobby reverse engineering of a safety-relevant control unit. It may be incomplete or wrong: several earlier readings **were** wrong and are listed as refuted in [document 10](docs/en/10-methodology.md) and in the corrections inside the documents. A bad calibration can damage the gearbox, drop the unit into limp mode or leave the car immobile. You flash at your own risk, only with your own full dump saved first, and you are responsible for compliance with the law where you live. Bosch, ZF, Siemens, BMW and Alpina are trademarks of their owners; this project is not affiliated with them.

### Licence

**[PolyForm Noncommercial License 1.0.0](LICENSE)** (SPDX: `PolyForm-Noncommercial-1.0.0`) for the repository, except the two files below. It is a *source-available* licence, not an open-source one: the documents, catalogs, XDF and code are public and you may use them, but not to make money.

In plain words (the text of [`LICENSE`](LICENSE) is what counts):

- **You can** read, run, copy, change and share it for any non-commercial purpose: hobby, your own car, study, research, charities, schools, public and government bodies.
- **Keep the credit.** The line `Required Notice: Copyright (c) 2026 Rudy Wolf (https://github.com/therudywolf)` goes with every copy and every copy of your changes ([`NOTICE`](NOTICE)), together with the licence text or its URL; say what you changed. Every XDF carries it in its header: keep it.
- **You cannot** sell it, build it into a paid product or service, or use it in a business (a paid tune built on these files, for example). Anything beyond the licence: write to me, contacts above.

**Two files are still under Apache-2.0.** `tools/make_xdf.py` and `tests/test_tools.py` hold code by Jason King (KingAI) that came in under Apache-2.0 with his pull request. Until it is rewritten, these two files stay under the [Apache License 2.0](LICENSE-Apache-2.0) ([`NOTICE`](NOTICE) says what exactly is his). The XDF files are the output of the tool, not a part of it, and are under PolyForm Noncommercial like the catalogs and the documents.

The WOLF4X name and logo are not licensed for reuse; firmware of Bosch, ZF, Siemens and BMW is not part of this repository ([`NOTICE`](NOTICE)). GitHub offers a ready citation under "Cite this repository" ([`CITATION.cff`](CITATION.cff)).

**Earlier versions.** Until 3 December 2026 this repository was distributed under Apache-2.0 (code) and CC BY-SA 4.0 (documents, catalogs, XDF). The change takes nothing back: copies obtained before it stay under those licences for whoever holds them. The texts as they were are in the history; the last commit under them is [`29012d8`](https://github.com/therudywolf/gs860-5hp19/tree/29012d8a595401abe75318598101f9e33163c6a8).

### Credits

The [MS4X wiki](https://www.ms4x.net): the reference for the engine side and the source of the factory reference files. [TunerPro RT](https://www.tunerpro.net): the calibration editor and the XDF format. Everyone who asked awkward questions and shared dumps: they forced the lockup module, the gate and the warm-up program to be read to the end.

Jason King (KingAI, [@KingAiCodeForge](https://github.com/KingAiCodeForge)): his questions about the 19D0 axes and the RAM writers led to a mis-modelled object, wrong "no reader" notes and the converter torque ratio (19D0 catalog v3.3, document 10 §9); the hashes of his own Alpina B3 19C0 and SP-Daten 19C0 KA20 images confirmed the reference files independently; the field-placement part of his catalog guard became `test_english_field_placement`; his pull request added the optional `labels_en` for table axes (the code in `tools/make_xdf.py` and `tests/test_tools.py`, which stay under Apache-2.0: see Licence).

AI tools were used for parts of the disassembly, cross-checking and writing. Every number in these documents was verified against the binaries.

### Support the work

Unpaid hobby research: dumps read by hand, code disassembled instruction by instruction, every finding checked against the code and, wherever possible, on a real car, including the mistakes, which are documented too. Everything here stays free to read and to use non-commercially. If it saved you time, money or a gearbox, support it on **[Boosty: boosty.to/therudywolf](https://boosty.to/therudywolf)**.

### Custom work

Want a custom tune for **MS42 / MS43**, a custom tune of the **5HP19** gearbox (GS8.60), or a custom logger for your car? Write to me, I take paid work: Telegram **[t.me/rudy_wolf](https://t.me/rudy_wolf)**, e-mail **[itsrudywolf@gmail.com](mailto:itsrudywolf@gmail.com)**.

---

<a name="русский"></a>

## Русский

**Bosch GS8.60.0** и **GS8.60.4** (ZF 5HP19 / A5S 325Z) это блоки управления АКПП множества BMW E39, E46, E38, E53, Z3 и Z4. Публичного описания того, что у них внутри, не было, и коробку настраивали, заливая в свой дамп заводские файлы Alpina и надеясь на лучшее. Работает до первого раза, когда не сработало.

Здесь то самое описание: что каждая таблица делает **в коде**, какие трогать можно, какие нельзя, и как проверить свою правку до того, как она попадёт в машину. Всё получено дизассемблированием прошивки (capstone m68k), сравнением заводских калибровок BMW и Alpina и логами DS2 с живых машин. Документация Bosch и ZF не использовалась.

### Что нового

- **09.12.2026.** Каталоги: в 19D0 кодом доказаны ещё 810 записей (897 из 921, было 87), у каждой роль, единицы, заводские значения и цепочка доказательства; 142 таблицы записей автомата переключения разложены так, как их читает код. В 20C0 описаны последние 36 записей, у которых была только форма (33 доказаны, 3 по структуре), на русском и английском. XDF пересобраны.
- **04.11.2026.** Чистый старт: репозиторий пересоздан одним коммитом. В нём реверс прошивки GS8.60.0 / GS8.60.4, определения TunerPro (XDF), собранные из каталогов, проверялки и документы на английском и русском.

Все изменения с датами: [CHANGELOG](CHANGELOG.md).

### Что покрыто

| | |
|---|---|
| **GS8.60.0, программа 19x0** (256 КБ) | Адреса полностью, роли почти полностью. Проверено на двух заводских дампах, BMW `19C0 KA20` (E39 2.5) и Alpina B3 3.3 `19D0 620P`, код байт в байт одинаковый: **один XDF подходит обоим**. `catalog/gs8600_19d0.json`: 921 запись, 849 таблиц + 72 константы, все объекты, которые находит сканер (девять оказались массивами или списками порогов и описаны по коду); 897 ролей доказаны кодом, 1 по структуре (доказано, кто читает и с какими входами, роль нет), 4 перенесены из XDF v2.1, 18 только форма, 1 гипотеза. 142 таблицы записей автомата переключения разложены так, как их читает код: слово числа точек впереди не данные, значения и оси 16-битные там, где код читает слова, у массивов нет оси. |
| **GS8.60.4, программа 20C0** (512 КБ) | `catalog/gs8604_20c0.json`: 1779 записей, 1069 таблиц + 710 констант, **1776 ролей доказаны кодом 20C0**, 3 по структуре (доказано, кто читает и с какими входами, роль нет), записей только с формой не осталось. Карта образа и суммы, 16 матриц с ролями, блокировка ГДТ (верхний уровень, 1-я передача, ворота нижнего уровня), AGS и кулиса, прогрев и кикдаун, защиты, поля записей автомата переключения с путём до каналов давления и кадра CAN. XDF на русском и английском. |
| **Не покрыто** | Другие сборки ПО GS8.60.4 (BMW `22C0` с другими адресами матриц и констант, документ 12 §11; BMW `15C0` сопоставлен только для сравнения), блок двигателя: заводские карты — на [вики MS4X](https://www.ms4x.net), дизассемблер, ассемблер и проверялка образа для C167 — в [MS4X](https://github.com/therudywolf/MS4X). |

### Чего здесь нет

Патчей и калибровок для этих блоков. Репозиторий даёт реверс заводских программ, определения XDF и инструменты, чтобы читать и проверять образы. Если нужна сборка под вашу машину — [Работа на заказ](#работа-на-заказ).

И не будет никогда: дампов прошивок, VIN, серийных номеров блоков, логов с маршрутами.

Моторная часть — в [MS4X](https://github.com/therudywolf/MS4X).

### Быстрый старт

```bash
python3 tools/egs_tables.py info my_dump.bin               # ПО, хэш кода, метки, три контрольные суммы
python3 tools/egs_tables.py shift my_dump.bin --turbine    # 16 матриц переключения в оборотах турбины
python3 tools/gs860_crc.py  check my_image.bin              # три контрольные суммы образа
python3 tools/egs_tables.py verify-shift my_image.bin --spark 6400 --cut 6300 --stock my_dump.bin
python3 tools/egs_tables.py diff my_dump.bin my_image.bin  # что изменилось, таблица за таблицей
```

XDF открывается в TunerPro: `xdf/GS8600_19D0_Full256K.xdf` для дампа 256 КБ, `xdf/GS8600_19x0_Partial32K.xdf` для партиала 32 КБ, `xdf/GS8604_20C0_Full512K.xdf` (русский) и `xdf/GS8604_20C0_Full512K_EN.xdf` (английский) для дампа GS8.60.4 на 512 КБ. **Перед любой прошивкой прочитайте [документ 07](docs/ru/07-reading-and-flashing.md).**

**Скачать:** [последний релиз](https://github.com/therudywolf/gs860-5hp19/releases/latest): XDF, инструменты и документы одним архивом.

### Инструменты

Python 3, только стандартная библиотека. Каждый скрипт печатает справку по `--help`.

| Скрипт | Команды | Что делает |
|---|---|---|
| `tools/egs_tables.py` | `info`, `scan`, `dump`, `cell`, `shift`, `programs`, `diff`, `ids`, `verify-shift` | сканер и распечатка таблиц; `verify-shift` проверяет точки под ограничитель мотора по ролям матриц из кода |
| `tools/gs860_crc.py` | `check` | три контрольные суммы CRC-16 образа |
| `tools/make_xdf.py` | `check`, `build`, `import` | проверяет каталог и собирает из него XDF |

Как пересобрать XDF и запустить тесты: [CONTRIBUTING.md](CONTRIBUTING.md).

### Документация

| | |
|---|---|
| [01 · Устройство прошивки](docs/ru/01-firmware-layout.md) | карта памяти, формат таблиц, 536 таблиц, каталог указателей, две ветки калибровки, 16 программ, диспетчер DS2 |
| [02 · Точки переключения](docs/ru/02-shift-points.md) | 16 матриц, их единица (обороты выходного вала / 32), как проверить точку под ограничитель мотора |
| [03 · Блокировка гидротрансформатора](docs/ru/03-torque-converter-lockup.md) | настоящая блокировка (запрос 0/1/2, пороги, автомат муфты), AGS, где на самом деле температуры |
| [04 · Исполнение переключения и гидравлика](docs/ru/04-shift-execution-hydraulics.md) | наборы записей, фазы, регулятор времени скольжения, давления сцеплений, сток против Alpina |
| [05 · Защиты](docs/ru/05-protections.md) | монитор напряжения `0x265F4`, программа прогрева (не термодерейт), аварийный режим, монитор турбины `0x26C84` |
| [06 · Логирование по DS2](docs/ru/06-logging-ds2.md) | 9600 бод, чтение RAM, байты статусного кадра, адреса, которые стоит писать |
| [07 · Чтение и прошивка](docs/ru/07-reading-and-flashing.md) | полный образ против партиала, порядок действий, сброс адаптаций, три суммы |
| [09 · Что не трогать](docs/ru/09-what-not-to-touch.md) | запреты, у каждого своя причина |
| [10 · Методика](docs/ru/10-methodology.md) | как делался реверс, что считается доказанным, опровергнутые трактовки |
| [11 · GS8.60.4 (20C0)](docs/ru/11-gs8604-20c0.md) | образ 512 КБ: карта, суммы, матрицы и роли, блокировка, AGS, прогрев, кикдаун, корни записей, кадр `0B 03` |
| [12 · GS8.60.0 и GS8.60.4](docs/ru/12-gs8600-vs-gs8604.md) | две программы рядом и сток против стока: почему GS8.60.4 кажется быстрее (§10) |
| [Глоссарий](docs/ru/glossary.md) | термины |

Английские версии всех документов лежат в `docs/en/`, структура и факты те же.

### Структура репозитория

```
docs/en, docs/ru     документация, одинаковый набор файлов, оглавление в README.md каждой папки
catalog/             источник XDF: gs8600_19d0.json (19x0, 256K) и gs8604_20c0.json (20C0, 512K)
xdf/                 определения TunerPro, собранные из каталогов: 19D0 полный 256K, 19x0 партиал 32K, 20C0 полный 512K (RU и EN)
tools/               egs_tables.py, gs860_crc.py, make_xdf.py
tests/               python3 tests/test_tools.py (GS860_STOCK=stock19x0.bin GS8604_STOCK=stock20c0.bin для полного набора)
assets/              логотип
.github/             шаблоны issue и pull request, ссылка на поддержку
LICENSE, LICENSE-Apache-2.0  PolyForm Noncommercial 1.0.0 на репозиторий; Apache-2.0 на два файла (ниже)
NOTICE, CITATION.cff  указание автора, которое нужно сохранять, готовая ссылка для цитирования
SECURITY.md          как лично сообщить об опасной ошибке
```

### Ответственность

Это любительский реверс блока, отвечающего за безопасность. Он может быть неполным или ошибочным: несколько прежних трактовок **оказались неверными** и перечислены как опровергнутые в [документе 10](docs/ru/10-methodology.md) и в поправках внутри документов. Неудачная калибровка может повредить коробку, отправить блок в аварийный режим или оставить машину без хода. Вы прошиваете на свой риск, только сохранив собственный полный дамп, и сами отвечаете за соблюдение законов своей страны. Bosch, ZF, Siemens, BMW и Alpina — товарные знаки их владельцев, проект с ними не связан.

### Лицензия

На репозиторий, кроме двух файлов ниже, — **[PolyForm Noncommercial License 1.0.0](LICENSE)** (SPDX: `PolyForm-Noncommercial-1.0.0`). Это *source-available*, а не «открытая» лицензия в смысле OSI: документы, каталоги, XDF и код выложены, ими можно пользоваться, но не ради заработка.

Простыми словами (решает текст [`LICENSE`](LICENSE)):

- **Можно** читать, запускать, копировать, менять и передавать дальше в любых некоммерческих целях: хобби, своя машина, учёба, исследования, благотворительные организации, школы и вузы, государственные и общественные учреждения.
- **Указывать автора.** Строка `Required Notice: Copyright (c) 2026 Rudy Wolf (https://github.com/therudywolf)` идёт с каждой копией и с каждой копией ваших изменений ([`NOTICE`](NOTICE)), вместе с текстом лицензии или ссылкой на него; скажите, что вы изменили. В заголовке каждого XDF она уже есть: сохраняйте её.
- **Нельзя** продавать, встраивать в платный продукт или сервис и использовать в бизнесе (например, платный тюн на этих файлах). Что-то сверх лицензии: пишите мне, контакты выше.

**Два файла пока под Apache-2.0.** `tools/make_xdf.py` и `tests/test_tools.py` содержат код Jason King (KingAI), который пришёл под Apache-2.0 с его pull request. Пока он не переписан, эти два файла остаются под [Apache License 2.0](LICENSE-Apache-2.0) ([`NOTICE`](NOTICE) называет, что именно его). XDF — результат работы инструмента, а не его часть, и лежат под PolyForm Noncommercial, как каталоги и документы.

Имя и логотип WOLF4X для повторного использования не лицензируются; прошивок Bosch, ZF, Siemens и BMW в репозитории нет ([`NOTICE`](NOTICE)). Готовая ссылка для цитирования — кнопка «Cite this repository» на GitHub ([`CITATION.cff`](CITATION.cff)).

**Прежние версии.** До 3 декабря 2026 года репозиторий распространялся под Apache-2.0 (код) и CC BY-SA 4.0 (документы, каталоги, XDF). Изменение ничего не отбирает: копии, полученные раньше, остаются под этими лицензиями у кого бы они ни были. Тексты в прежнем виде лежат в истории; последний коммит под ними — [`29012d8`](https://github.com/therudywolf/gs860-5hp19/tree/29012d8a595401abe75318598101f9e33163c6a8).

### Благодарности

[Wiki MS4X](https://www.ms4x.net): источник по моторной части и заводским эталонным файлам. [TunerPro RT](https://www.tunerpro.net): редактор калибровок и формат XDF. Все, кто задавал неудобные вопросы и делился дампами: они заставили дочитать до конца модуль блокировки, кулису и программу прогрева.

Jason King (KingAI, [@KingAiCodeForge](https://github.com/KingAiCodeForge)): его вопросы об осях 19D0 и о том, кто пишет ячейки RAM, привели к неверно описанному объекту, ошибочным пометкам «читателей нет» и коэффициенту трансформации ГДТ (каталог 19D0 v3.3, документ 10 §9); хэши его собственных образов Alpina B3 19C0 и SP-Daten 19C0 KA20 независимо подтвердили эталонные файлы; проверка размещения полей из его сторожа каталога стала тестом `test_english_field_placement`; его pull request добавил необязательное `labels_en` для осей таблиц (код в `tools/make_xdf.py` и `tests/test_tools.py`, эти файлы остаются под Apache-2.0: см. Лицензия).

Часть дизассемблирования, перекрёстных проверок и текста сделана с помощью ИИ-инструментов. Каждое число в этих документах проверено по бинарникам.

### Поддержать

Это хобби-исследование без бюджета: дампы читаются руками, код разбирается инструкция за инструкцией, каждая находка проверяется по коду и, где можно, на живой машине, включая ошибки, которые тоже документируются. Всё здесь остаётся бесплатным для чтения и некоммерческого использования. Если это сэкономило вам время, деньги или коробку, поддержите на **[Boosty: boosty.to/therudywolf](https://boosty.to/therudywolf)**.

### Работа на заказ

Нужен кастомный тюн **MS42 / MS43**, кастомный тюн коробки **5HP19** (GS8.60) или свой логгер под машину? Напишите мне, готов взять работу платно: Telegram **[t.me/rudy_wolf](https://t.me/rudy_wolf)**, почта **[itsrudywolf@gmail.com](mailto:itsrudywolf@gmail.com)**.
