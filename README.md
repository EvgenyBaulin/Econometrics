# Курс «Эконометрика» на ФТиАД, 2026/2027

Конспект лекций и семинаров, теория для подготовки к контрольной и материалы курса.

## Что где лежит

| Путь | Содержимое |
| --- | --- |
| [`Notes/main.pdf`](Notes/main.pdf) | Полный конспект: лекции 1–7, семинары 1–8, разбор пробной контрольной |
| [`Notes/exam_prep.pdf`](Notes/exam_prep.pdf) | Теория по темам для подготовки к контрольной: формулы, типовые задачи с решениями, вопросы «верно/неверно», шпаргалки |
| `Notes/sections/` | Исходники конспекта по занятиям (`main.tex` собирает их вместе) |
| `Notes/data/` | Датасеты, используемые в конспекте |
| `Notes/seminar01` … `Notes/seminar08` | Ноутбуки и данные семинаров (семинар 6 входит в `seminar05`) |
| `Notes/materials/lectures/` | Слайды лекций |
| `Notes/materials/course/` | Описание курса и пробная контрольная |
| `Notes/materials/archive/` | Архивы и старые версии файлов |

## Сборка PDF

Нужен TeX с XeLaTeX и `latexmk`:

```bash
cd Notes
latexmk -xelatex -outdir=out main.tex && cp out/main.pdf main.pdf
latexmk -xelatex -outdir=out exam_prep.tex && cp out/exam_prep.pdf exam_prep.pdf
```

Код из конспекта запускается из папки `Notes`; зависимости Python перечислены в `requirements.txt`.

## Ссылки

- [Google Drive с материалами курса](https://drive.google.com/drive/folders/1e8s9vTZWyk2HHJh6tHfEJ-FtTs13sTG0)
- [Telegram-канал курса @ftiad_econ](https://t.me/ftiad_econ)
- [Telegram преподавателя @ann_zhi](https://t.me/ann_zhi)

Папка `Homeworks` скрыта до окончания курса.

Нашли ошибку или хотите что-то дополнить — пишите в Telegram: [@tarakan_tuc](https://t.me/tarakan_tuc)
