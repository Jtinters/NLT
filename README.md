# PKV Notlagentarif Simulation

Статический сайт (HTML + Tailwind CDN + Chart.js), публикуется через GitHub Pages.

## Что уже есть в проекте

- `index.html` — основная страница сайта.
- `.nojekyll` — отключает Jekyll обработку на GitHub Pages.
- `.github/workflows/pages.yml` — автоматический деплой в GitHub Pages при push в `main`.

## Как опубликовать

1. Загрузите все файлы в корень репозитория.
2. В GitHub откройте `Settings` -> `Pages`.
3. В `Source` выберите `GitHub Actions`.
4. Сделайте commit/push в `main` (или запустите workflow вручную во вкладке `Actions`).
5. После успешного workflow откройте сайт:
   - `https://<username>.github.io/<repo>/`

## Важно

- Убедитесь, что репозиторий публичный.
- Если сайт не открывается сразу, подождите 1-3 минуты и обновите страницу.
