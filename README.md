# zifter.github.io

Блог переехал на [zifter.dev](https://zifter.dev/). Здесь остались статические страницы-редиректы (meta refresh и canonical)
и политика конфиденциальности [Turtle Dice](https://zifter.github.io/dice-roller/privacy/), она живёт по этому адресу.

- Свой домен (CNAME) сюда не ставить: GitHub перенаправит на него и страницы других репозиториев
  (`/helm-charts/`, `/dev-flow-sim/`).
- `.nojekyll` — файлы отдаются как есть, без сборки.
- `feed.xml` — одна запись со ссылкой на новый фид.
- Исходники старых статей и тема — в истории git, до коммита с редиректами: `git show 4cf205f:_posts/<файл>`.
