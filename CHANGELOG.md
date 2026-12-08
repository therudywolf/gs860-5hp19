# Changelog

Newest first. Each entry: date and title, then **EN** and **RU** with the same facts.

## 2026-12-05: XDF files load in TunerPro

**EN**

- Fixed: TunerPro refused all four XDF files with "Expecting '<![CDATA['". The files started with a `<!DOCTYPE xdf>` line, which TunerPro's own parser does not accept. The line is removed from `tools/make_xdf.py` and from the files in `xdf/`; nothing else changed. Reported by a user.

**RU**

- Исправлено: TunerPro не открывал все четыре XDF с ошибкой «Expecting '<![CDATA['». Файлы начинались строкой `<!DOCTYPE xdf>`, которую собственный парсер TunerPro не принимает. Строка убрана из `tools/make_xdf.py` и из файлов в `xdf/`, больше ничего не менялось. Об ошибке сообщил пользователь.

## 2026-12-03: licence changed to PolyForm Noncommercial 1.0.0

**EN**

- The repository moves from Apache-2.0 (code) and CC BY-SA 4.0 (documents, catalogs, XDF) to the PolyForm Noncommercial License 1.0.0: read, use, change and share for non-commercial purposes with the credit, no commercial use. `LICENSE` is the official text with the Required Notice line, `LICENSE-docs` is gone, `NOTICE` lists what the licence does not cover, every XDF carries the new note (rebuilt from the catalogs: only the header line changed), `CITATION.cff` and `CONTRIBUTING.md` follow.
- Two files stay under Apache-2.0 (`LICENSE-Apache-2.0`): `tools/make_xdf.py` and `tests/test_tools.py` still hold code of Jason King (KingAI) from his pull request on `labels_en`, accepted under Apache-2.0; they move to PolyForm Noncommercial when that code is rewritten (`NOTICE`).
- Copies obtained before this change stay under the old licences (README, "Licence").

**RU**

- Репозиторий переходит с Apache-2.0 (код) и CC BY-SA 4.0 (документы, каталоги, XDF) на PolyForm Noncommercial License 1.0.0: читать, использовать, менять и передавать можно в некоммерческих целях с указанием автора, коммерческое использование нельзя. `LICENSE` теперь официальный текст со строкой Required Notice, `LICENSE-docs` удалён, `NOTICE` перечисляет, чего лицензия не охватывает, в каждом XDF новая пометка (пересобраны из каталогов: изменилась только строка заголовка), `CITATION.cff` и `CONTRIBUTING.md` обновлены.
- Два файла остаются под Apache-2.0 (`LICENSE-Apache-2.0`): `tools/make_xdf.py` и `tests/test_tools.py` ещё содержат код Jason King (KingAI) из его pull request про `labels_en`, принятого под Apache-2.0; они перейдут на PolyForm Noncommercial, когда этот код будет переписан (`NOTICE`).
- Копии, полученные до этого изменения, остаются под прежними лицензиями (README, «Лицензия»).

## 2026-11-04: clean start

**EN**

- The repository starts here with one commit. What it holds: the reverse engineering of the Bosch GS8.60.0 (19C0 / 19D0) and GS8.60.4 (20C0) firmware in `docs/en` and `docs/ru` (documents 01-07 and 09-12), the catalogs `catalog/gs8600_19d0.json` (921 entries) and `catalog/gs8604_20c0.json` (1779 entries), the TunerPro XDF files generated from them, `tools/egs_tables.py` (scan, dump, compare, check shift points), `tools/gs860_crc.py` (check the three checksums), `tools/make_xdf.py` (check the catalogs, build the XDF), tests in `tests/test_tools.py`.
- New material is paused (README, "Status"); error reports are read and fixed.

**RU**

- Репозиторий начинается здесь одним коммитом. Что в нём: реверс прошивки Bosch GS8.60.0 (19C0 / 19D0) и GS8.60.4 (20C0) в `docs/en` и `docs/ru` (документы 01-07 и 09-12), каталоги `catalog/gs8600_19d0.json` (921 запись) и `catalog/gs8604_20c0.json` (1779 записей), собранные из них XDF для TunerPro, `tools/egs_tables.py` (скан, распечатка, сравнение, проверка точек переключения), `tools/gs860_crc.py` (проверка трёх контрольных сумм), `tools/make_xdf.py` (проверка каталогов, сборка XDF), тесты в `tests/test_tools.py`.
- Новое наполнение на паузе (README, «Статус»); сообщения об ошибках читаю и исправляю.
