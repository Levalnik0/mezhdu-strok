# Между строк

[![Deploy static site](https://github.com/Levalnik0/mezhdu-strok/actions/workflows/deploy.yml/badge.svg)](https://github.com/Levalnik0/mezhdu-strok/actions/workflows/deploy.yml)

Лендинг книжного клуба «Между строк» (Санкт-Петербург). Сайт создан в лабораторной работе №4 с помощью LLM и доработан в лабораторной работе №5 с помощью ИИ-агента Claude Code в VS Code.

Сайт: https://levalnik0.github.io/mezhdu-strok/

Технологии: HTML5, CSS3.

## Автоматическая публикация (CI/CD)

Сайт публикуется на GitHub Pages через GitHub Actions (файл `.github/workflows/deploy.yml`) при каждом push в ветку `main`:

1. **lint** – проверка разметки `index.html` (html-validate) и стилей `style.css` (stylelint);
2. **deploy** – публикация на GitHub Pages, запускается только если проверка прошла успешно.

Для pull request в `main` выполняется только проверка, поэтому ошибка в коде видна до слияния и не попадает на сайт.
