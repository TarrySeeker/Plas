# Магазин

Статический сайт-витрина для GitHub Pages.

## Просмотр

После публикации репозитория на GitHub включите GitHub Pages:

1. **Settings** → **Pages**
2. **Source**: Deploy from a branch
3. **Branch**: main (или master) → папка **/ (root)**
4. Сохраните (Save).

Сайт будет доступен по адресу: `https://<ваш-username>.github.io/<имя-репозитория>/`

## Структура

- `index.html` — главная страница (обязательна для GitHub Pages)
- `files/` — стили, скрипты и ресурсы
- `.nojekyll` — отключает Jekyll, чтобы все файлы отдавались как есть
