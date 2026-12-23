# Курсовая работа по дисциплине «Системы обработки больших данных»

**Тема:** Исследование датасета рыночных показателей видеоигр с использованием фреймворка Apache Spark

**Студент:** Крутов Андрей Павлович, группа ЭВМ-1.3  
**Руководитель:** П.Д. Кравченя  
**Год:** 2026

---


## Состав проекта

- `main.tex` — главный файл (точка входа)
- `coursework.sty` — стилевой файл (оформление)
- `Content/` — содержимое работы:
  - `title.tex` — данные титула (тема, ФИО, группа…)
  - `introduction.tex` — введение
  - `chapter1.tex` — глава 1 «Разведочный анализ данных с использованием PySpark»
  - `chapter2.tex` — глава 2 «Машинное обучение на больших данных»
  - `chapter3.tex`, `chapter4.tex` — пустые (шаблон ожидает 4 главы)
  - `conclusion.tex` — заключение
  - `bibliography.bib` — источники (BibTeX)
  - `appendix.tex` — приложение А (листинг кода)
  - `roc_curve.png`, `pr_curve.png` — рисунки 1 и 2
- `main.pdf` — собранный PDF (15 страниц)

## Сборка

**Компилятор — XeLaTeX** (обязательно, не pdfLaTeX: используется `fontspec`/`polyglossia`).

```bash
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex

xelatex — первый прогон (создаёт .aux, .bcf).

biber main — обрабатывает библиографию (bibliography.bib → .bbl).

xelatex — второй прогон (подставляет список источников и ссылки).

xelatex — третий прогон (финальные номера страниц, оглавление).

Overleaf
Проект доступен в Overleaf:

[https://www.overleaf.com/project/6b2c042dab920a8e22ff0f4d/share#f70cc7b29fc3249d747dcbd27d5ea114c626d02a3b93a582](https://www.overleaf.com/project/6b2c042dab920a8e22ff0f4d/share#f70cc7b29fc3249d747dcbd27d5ea114c626d02a3b93a582)

Настройки:

Compiler: XeLaTeX

Main document: main.tex

TeX Live version: 2024 (или последняя доступная)

Примечание: на бесплатном плане Overleaf возможен таймаут компиляции из-за biblatex-gost + biber. В этом случае используйте main.pdf из репозитория (он собран локально в MiKTeX XeLaTeX).

Используемые технологии
LaTeX (XeLaTeX) — вёрстка

memoir — базовый класс документа

coursework.sty — стилевой файл кафедры

biblatex + biber — библиография (стиль gost-numeric)

listings — листинги кода (Python)

graphicx — рисунки (PNG)

polyglossia + fontspec — русский язык и шрифты (Times New Roman, Courier New, Arial)

Структура работы
Введение — актуальность, цель, задачи.

Глава 1 — разведочный анализ данных (EDA) с PySpark: описание датасета, пропущенные значения, визуализация распределений.

Глава 2 — машинное обучение: регрессия (LinearRegression, RMSE = 33 587 917.55, R² = 0.78) и бинарная классификация (GBTClassifier, AUC-ROC = 0.93, Precision = 0.3056, Recall = 0.5992, F1 = 0.4048).

Заключение — выводы и направления развития.

Список источников — 6 позиций.

Приложение А — листинг кода PySpark.
