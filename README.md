# #інфоВАРТА — публічні сторінки

Громадська ініціатива #інфоВАРТА: впровадження національної абетки на основі проєкту Василя Чебаника «Рутенія. Графіка української мови».

Репозиторій — джерело сайту на GitHub Pages: https://nestorvolya.github.io/infovarta/

## Розділи

| Розділ | Адреса | Тека | Як оновлюється |
|---|---|---|---|
| Дашборд подій інфоВАРТА 2019–2026 | [/infovarta/](https://nestorvolya.github.io/infovarta/) | `index.html`, `img/` | один самодостатній HTML (дані, карта, зображення вбудовані); збирається з робочого проєкту дашборда командою `python build_dashboard.py --public` |
| Відкриті дані інфоВАРТА (набори на Zenodo) | [/infovarta/dani/](https://nestorvolya.github.io/infovarta/dani/) | `dani/` | лише опубліковані набори з їхніми сторінками; збирається в `Rutenia-articles/00_shared/corpus` командою `python build_navigator.py --public <шлях до infovarta>/dani` |
| Індекс ресурсів «Рутенії» | [/infovarta/rutenia/](https://nestorvolya.github.io/infovarta/rutenia/) | `rutenia/index.html` | автоматично з `session-handoffs` (workflow `publish-index.yml`) |
| Робочий індекс (з паролем) | [/infovarta/rutenia/r/](https://nestorvolya.github.io/infovarta/rutenia/r/) | `rutenia/r/index.html` | те саме; вміст зашифровано (AES-256-GCM), пароля в репозиторії немає |
| Видання циклу «Рутенія» (з паролем) | [/infovarta/rutenia/r/vydannia/](https://nestorvolya.github.io/infovarta/rutenia/r/vydannia/) | `rutenia/r/vydannia/index.html` | автоматично з `Rutenia-articles` (workflow `publish-vydannia.yml`) |
| Каталог шрифтів «Рутенія» | [/infovarta/rutenia-fonts/](https://nestorvolya.github.io/infovarta/rutenia-fonts/) | `rutenia-fonts/` | вручну; опис — [rutenia-fonts/README.md](rutenia-fonts/README.md) |
| Фонд шрифтів (оригінальні файли) | [/infovarta/fonts/](https://nestorvolya.github.io/infovarta/fonts/) | `fonts/` | вручну; перелік і авторство — [fonts/README.md](fonts/README.md), умови — [fonts/LICENSE-NOTICE.md](fonts/LICENSE-NOTICE.md), суми — `fonts/SHA256SUMS.txt` |
| Олексій Чекаль — документальне досьє, 2014–2025 | [/infovarta/chekal_ru/](https://nestorvolya.github.io/infovarta/chekal_ru/) | `chekal_ru/` | вручну |
| Олексій Чекаль — архів сторінки Вікіпедії | [/infovarta/wiki-arc/](https://nestorvolya.github.io/infovarta/wiki-arc/) | `wiki-arc/` | вручну |

Сторінки, що оновлюються автоматично, вручну не правити: наступне оновлення перезапише правку. Зміни вносити в джерело — у відповідний репозиторій.

## Шрифти

Автор графіки — Василь Чебаник. Шрифти взято з https://abetkarutenia.com.ua/fonts/, де для них зазначено CC BY-SA 4.0; оригінальні файли не змінено. Сторінки набрано шрифтами RutheniaRada (заголовки), RutheniaRadaText і Rutenia Arial 2009 (текст).

## Контакти

https://abetkarutenia.com.ua/contact/
