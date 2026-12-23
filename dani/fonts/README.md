# Шрифти «Рутенії»: реєстр цифрових файлів

*“Rutenia” typefaces: a registry of digital font files*

Укладачі: інфоВАРТА, Нестор Воля. Версія 1.0, випуск 2026-11-19. DOI: https://doi.org/10.5281/zenodo.24187872

Реєстр цифрових файлів шрифтів проєкту «Рутенія. Графіка української мови». Склад:
- файли в реєстрі — 39
- гарнітури — 20
- вільні файли в наборі (CC BY-SA 4.0) — 26

Для кожного файлу — SHA-256, статус збірки, метадані name і head, кількість гліфів, покриття української абетки й латинки, ліцензія, автори графіки й оцифрування. Архівні збірки й комерційні збірки Rentafont описано лише метаданими.

## Склад / Contents

| Файл / File | Що / What | Рядків / Rows |
|---|---|---:|
| `data/sources.csv` | Джерела: документи, публікації, носії / Sources: documents, publications, carriers | 8 |
| `data/works.csv` | Твори й шрифти Василя Чебаника / Vasyl Chebanyk's works and typefaces | 12 |
| `data/constants.csv` | Біографічні константи / Biographical constants | 4 |
| `data/relations.csv` | Зв’язки між записами / Relations between records | 2 |
| `data/font_files.csv` | Реєстр цифрових файлів шрифтів / Registry of digital font files | 39 |
| `fonts/` | файли шрифтів (CC BY-SA 4.0) / font files | 26 |

CSV — UTF-8 з BOM, роздільник кома, закінчення рядків CRLF. Кілька значень у клітинці — через «; ». Порожня клітинка означає, що значення не внесено, а не доведену відсутність. `index.html` відкривається без мережі: пошук по всіх записах, картка запису зі зворотними посиланнями, блок «Цитувати». Поля — у `CODEBOOK.md`, контрольні суми — у `SHA256SUMS.txt`. Ідентифікатори в примітках можуть вказувати на записи єдиного корпусу «Рутенія: відкриті дані» поза цим набором.

## Методика й межі / Method and limits

Один рядок — один унікальний файл (SHA-256). Статус: чинна — найновіша збірка гарнітури; архівна — попередня; вебформат — WOFF / WOFF2 чинної збірки; похідна — файл, зроблений із наявного (конвертація тощо), з посиланням на батьківський SHA-256. Метадані прочитано з файлів (таблиці name, head, cmap). У частині вільних файлів оцифрування не зазначено в метаданих — атрибуцію подано в реєстрі й у цьому README.

## Шкала перевірки / Verification scale

| Клас | Значення | Способи |
|---|---|---|
| A | звірено з первинним носієм de visu / checked against the primary carrier de visu | друк, PDF-зображення, скан, растр, вебсторінка de visu, аудіо / відео de visu |
| B | звірено з копією носія / checked against a copy of the carrier | текстовий шар PDF, текстова копія, архівна копія, знімок вебсторінки, фотокопія, PDF-копія, транскрипт (ручний) |
| C | вторинне або неповне підтвердження / secondary or partial confirmation | ASR (машинний), вебсторінка без знімка, пошуковий фрагмент, Вікіцитати, перенесений витяг, журнал організатора |
| D | свідчення без носія / testimony without a carrier | свідчення |

Клас запису не вищий за клас його джерела, якщо в примітці до перевірки не пояснено інакше.

## Права / Rights

Дані й документація — CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/), якщо не вказано інше. Цитати подано в обсязі, виправданому метою (право цитування); права на цитовані твори належать їхнім правовласникам. Повних текстів чужих публікацій набір не містить.

Цифрові шрифти — спільні твори Василя Чебаника й учасників ініціативи інфоВАРТА; співавторів окремих гарнітур названо у свідоцтвах (PR-0028, PR-0031), на сторінках шрифтів і в полі `оцифрування`. Правовласники поширюють вільні збірки на сайті abetkarutenia.com.ua за ліцензією CC BY-SA 4.0 (сторінка «Ліцензія» — PR-0024; KS-0017); файли в `fonts/` включено до набору на тих самих умовах. Ліцензійний договір № 1 від 29.01.2024 (KS-0019) стосується творів В. Чебаника проєкту «Графіка української мови» (графіки), а не цифрових шрифтів. Напис «All rights reserved» у метаданих частини файлів передує вільній ліцензії. Форма зазначення авторства: «назва шрифту» © «рік» by Vasyl Chebanyk, abetkarutenia.com.ua, CC BY-SA 4.0 (KS-0018). Архівні збірки й комерційні збірки Rentafont до набору не включено, їх описано лише метаданими.

## Як цитувати / How to cite

ДСТУ 8302:2015:

> Шрифти «Рутенії»: реєстр цифрових файлів : набір даних / інфоВАРТА, Н. Воля. Версія 1.0. Zenodo, 2026. DOI: https://doi.org/10.5281/zenodo.24187872 (дата звернення: ДД.ММ.РРРР).

Для запису додайте його номер: «… Запис TV-0036.»

APA:

> інфоВАРТА, & Воля, Н. (2026). “Rutenia” typefaces: a registry of digital font files (Version 1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24187872

BibTeX — у `CITATION.md`.

---

## English summary

A registry of the digital font files of the project “Rutenia. The Graphics of the Ukrainian Language”. Contents:
- files in the registry — 39
- typefaces — 20
- free files included (CC BY-SA 4.0) — 26

For each file: SHA-256, build status, name/head metadata, glyph count, Ukrainian and Latin coverage, licence, authors of the letterforms and of the digitisation. Archival builds and commercial Rentafont builds are described by metadata only.

One row per unique file (SHA-256). Status: current, archival, web format, derived (with parent SHA-256). Metadata are read from the files (name, head, cmap). Where the digitisation credit is missing from a file, attribution is given in the registry and this README.

Licence: CC BY-SA 4.0 unless stated otherwise. Quotations are used under the right of quotation; rights in quoted works remain with their holders.
