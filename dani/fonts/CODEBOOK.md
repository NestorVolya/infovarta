# CODEBOOK — Шрифти «Рутенії»: реєстр цифрових файлів

*“Rutenia” typefaces: a registry of digital font files*

## `sources.csv` — Джерела: документи, публікації, носії / Sources: documents, publications, carriers

| Поле / Field | Опис | Description |
|---|---|---|
| `id` | сталий ідентифікатор запису; не змінюється й не перевикористовується | stable record identifier; never changed or reused |
| `тип` | тип запису | record type |
| `опис_ДСТУ` | бібліографічний опис за ДСТУ 8302:2015 | bibliographic description following DSTU 8302:2015 |
| `дата` | дата (РРРР, РРРР-ММ або РРРР-ММ-ДД) | date (YYYY, YYYY-MM or YYYY-MM-DD) |
| `жанр` | жанр академічної праці | genre of an academic work |
| `вибірка` | належність до вибірки академічної рецепції («академічна 2019–2026» — 52 праці) | membership in the academic reception sample (52 works, 2019–2026) |
| `група_праці` | група праці у вибірці: Система / проєкт, Гарнітура, Мимохідь, Звуження | group of the work in the sample: System / project, Typeface, In passing, Narrowing |
| `назва_носія` | коротка назва носія (видання, канал, сайт) | short name of the carrier (outlet, channel, website) |
| `URL` | адреса онлайн-носія | URL of the online carrier |
| `архівні_копії` | архівні копії: адреса (дата знімка); кілька — через «; » | archived copies: URL (snapshot date); several "; "-separated |
| `DOI` | DOI публікації | DOI of the publication |
| `права` | що з носія відтворено в наборі (зазвичай лише метадані й цитати) | what of the carrier is reproduced (usually metadata and quotations only) |
| `дата_перевірки` | дата останньої перевірки (РРРР-ММ-ДД) | date of last verification (YYYY-MM-DD) |
| `клас_перевірки` | клас перевірки A–D (див. «Шкала перевірки») | verification class A–D (see "Verification scale") |
| `спосіб_перевірки` | спосіб перевірки з закритого словника | verification method (controlled vocabulary) |
| `примітка_перевірки` | пояснення до класу й способу перевірки | note on verification |
| `примітка` | примітка | note |
| `набори` | набори даних, до яких належить запис (через «; ») | datasets the record belongs to ("; "-separated) |
| `статус_запису` | редакційний стан: порожньо — чинний; «вилучено: …» — запис зберігається лише для сталості посилань; «потребує перевірки: …» — відкрите питання | editorial status: empty = current; "вилучено" = withdrawn, kept for stable references; "потребує перевірки" = open question |

## `works.csv` — Твори й шрифти Василя Чебаника / Vasyl Chebanyk's works and typefaces

| Поле / Field | Опис | Description |
|---|---|---|
| `id` | сталий ідентифікатор запису; не змінюється й не перевикористовується | stable record identifier; never changed or reused |
| `назва` | назва | title |
| `рік` | рік | year |
| `тип` | тип запису | record type |
| `родина` | шрифтова родина | type family |
| `накреслення` | накреслення | style |
| `рік_©` | рік у знаку охорони авторського права | year in the copyright notice |
| `сторінка_2024` | сторінка у виданні 2024 р. | page in the 2024 edition |
| `техніка` | техніка | technique |
| `місце_зберігання` | місце зберігання | holding |
| `зображення` | чи є зображення | image available |
| `id_джерел` | ідентифікатори джерел (sources.csv) через «; » | source identifiers (sources.csv), "; "-separated |
| `клас_перевірки` | клас перевірки A–D (див. «Шкала перевірки») | verification class A–D (see "Verification scale") |
| `спосіб_перевірки` | спосіб перевірки з закритого словника | verification method (controlled vocabulary) |
| `примітка` | примітка | note |
| `набори` | набори даних, до яких належить запис (через «; ») | datasets the record belongs to ("; "-separated) |

## `constants.csv` — Біографічні константи / Biographical constants

| Поле / Field | Опис | Description |
|---|---|---|
| `id` | сталий ідентифікатор запису; не змінюється й не перевикористовується | stable record identifier; never changed or reused |
| `поле` | біографічне поле | biographical field |
| `значення` | прийняте значення | accepted value |
| `варіанти` | варіанти імені в джерелах (через « | ») | name variants in sources (" | "-separated) |
| `id_джерел` | ідентифікатори джерел (sources.csv) через «; » | source identifiers (sources.csv), "; "-separated |
| `клас_перевірки` | клас перевірки A–D (див. «Шкала перевірки») | verification class A–D (see "Verification scale") |
| `спосіб_перевірки` | спосіб перевірки з закритого словника | verification method (controlled vocabulary) |
| `примітка` | примітка | note |
| `набори` | набори даних, до яких належить запис (через «; ») | datasets the record belongs to ("; "-separated) |

## `relations.csv` — Зв’язки між записами / Relations between records

| Поле / Field | Опис | Description |
|---|---|---|
| `id_з` | запис-початок зв’язку | source record of the relation |
| `відношення` | тип зв’язку (автор, стосується, документує, та сама подія, передує, засвідчує…) | relation type |
| `id_до` | запис-кінець зв’язку | target record of the relation |
| `примітка` | примітка | note |

## `font_files.csv` — Реєстр цифрових файлів шрифтів / Registry of digital font files

| Поле / Field | Опис | Description |
|---|---|---|
| `sha256` | контрольна сума SHA-256 файлу шрифту | SHA-256 checksum of the font file |
| `id_твору` | твір (works.csv) | work (works.csv) |
| `файл_у_наборі` | ім’я файлу в реєстрі шрифтів | file name in the font registry |
| `гарнітура` | гарнітура | typeface |
| `статус` | статус файлу: чинна, архівна, похідна, вебформат | file status: current, archival, derived, web format |
| `тип` | тип запису | record type |
| `батько_sha256` | SHA-256 вихідного файлу для похідної | SHA-256 of the parent file for a derivative |
| `операція` | операція створення похідної | operation that produced the derivative |
| `інструмент` | інструмент | tool |
| `дата_похідної` | дата похідної | date of the derivative |
| `name_1` | таблиця name, ID 1 (родина) | name table, ID 1 (family) |
| `name_2` | таблиця name, ID 2 (накреслення) | name table, ID 2 (subfamily) |
| `name_4` | таблиця name, ID 4 (повна назва) | name table, ID 4 (full name) |
| `версія` | версія у файлі | version string in the file |
| `копірайт` | копірайт у файлі | copyright string in the file |
| `дизайнер_9` | таблиця name, ID 9 (дизайнер) | name table, ID 9 (designer) |
| `head_created` | дата створення (таблиця head) | created date (head table) |
| `head_modified` | дата зміни (таблиця head) | modified date (head table) |
| `гліфів` | кількість гліфів | glyph count |
| `укр_з_66` | покриття української абетки (з 66 знаків) | Ukrainian alphabet coverage (of 66) |
| `лат_з_52` | покриття латинки (з 52) | Latin coverage (of 52) |
| `цифри` | кількість цифр (з 10) | digits (of 10) |
| `ЁЪЫЭ_з_8` | наявність знаків Ё Ъ Ы Э (з 8) | presence of Ё Ъ Ы Э (of 8) |
| `ліцензія` | ліцензія файлу | licence of the file |
| `сторінка` | сторінка шрифту | typeface web page |
| `автор_графіки` | автор графіки | author of the letterforms |
| `оцифрування` | хто оцифрував | digitised by |
| `оцифрування_у_файлі` | чи зазначено оцифрування в метаданих файлу | digitisation credited in the file metadata |
| `примітка` | примітка | note |
| `id_автора_графіки` | автор графіки (persons.csv) | author of the letterforms (persons.csv) |
| `id_оцифрування` | хто оцифрував (persons.csv) | digitised by (persons.csv) |
| `набори` | набори даних, до яких належить запис (через «; ») | datasets the record belongs to ("; "-separated) |

## Префікси ідентифікаторів / Identifier prefixes

| Префікс | Що | What |
|---|---|---|
| AT | академічна праця | academic work |
| AT-####-Q# | цитата з академічної праці | quotation from an academic work |
| PR | первинний документ, видання проєкту | primary document, project publication |
| OF | офіційний документ, повідомлення установи | official document |
| MD | медійна публікація | media publication |
| PB | особистий канал: допис, блог | personal channel: post, blog |
| AV | аудіо / відео | audio / video |
| LT | література | literature |
| WQ | Вікіцитати | Wikiquote |
| OS | особа або установа | person or organisation |
| VS | висловлення | statement |
| EV | подія | event |
| TV | твір, шрифт | work, typeface |
| ST | означення | designation |
| KS | біографічна константа | biographical constant |
| SV | свідчення | testimony |

Похідні форми: `AT-####-Q#` — цитата з праці AT-####; `VS-####-#` — рядок кодування висловлення VS-####; у кодуванні академічних цитат id рядка збігається з id цитати.

## Шкала перевірки / Verification scale

| Клас | Значення / Meaning | Способи (словник) |
|---|---|---|
| A | звірено з первинним носієм de visu / checked against the primary carrier de visu | друк, PDF-зображення, скан, растр, вебсторінка de visu, аудіо / відео de visu |
| B | звірено з копією носія / checked against a copy of the carrier | текстовий шар PDF, текстова копія, архівна копія, знімок вебсторінки, фотокопія, PDF-копія, транскрипт (ручний) |
| C | вторинне або неповне підтвердження / secondary or partial confirmation | ASR (машинний), вебсторінка без знімка, пошуковий фрагмент, Вікіцитати, перенесений витяг, журнал організатора |
| D | свідчення без носія / testimony without a carrier | свідчення |

## Коди / Codes

**Групи праць (вибірка академічної рецепції):** Система / проєкт — опис абетки, графем або проєкту; Гарнітура — конкретне шрифтове втілення; Мимохідь — згадка без характеристики; Звуження — перенесення класу чи властивостей гарнітури на графемну пропозицію.

**Коди рецепції:** +Г — графемний рівень; −Г — звуження до декоративної гарнітури або подання графем як невиконаного завдання; ◆ — обізнаність; ⊘ — релігійна / сектантська рамка; ¤ — ринкове пояснення; описові коди (умови показу, розподіл авторських ролей, лише ім’я в переліку тощо) — без оцінки.

**Смуги рецепції:** 1 — академічні тексти; 2 — освітні; 3 — фахова (й комерційна) публіцистика; 4 — виступи, інтерв’ю, відео; 5 — авторські дописи; 6 — коментарі; 7 — новини й офіційні повідомлення.

**Тип медійного повідомлення (медіа-2026):** А — повна формула повідомлення Мінкульту про каліграфію, церемонійний примірник Конституції та шрифтовий спадок; А′ — варіант повної формули; Б — скорочена характеристика каліграфії та / або Конституції; В — лише ім’я в переліку шести майстрів; Г — Чебаника не названо; Д — згадано абетку й «Рутенію»; Е — візуальне подання: каліграфічні написи без абетки.

**Ліцензія файлу шрифту:** «CC BY-SA 4.0 (README гарнітури)» — ліцензію зазначено в README гарнітури на сайті, а не в самому файлі.
