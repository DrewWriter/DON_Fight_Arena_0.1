# DON Fight Arena — Pitch (GitHub Pages)

## Быстрый деплой

1. Создай новый репозиторий на GitHub (например `don-fight-pitch`)

2. В этой папке выполни:

```bash
git init
git add .
git commit -m "Initial pitch release"

git remote add origin https://github.com/ТВОЙ_ЮЗЕРНЕЙМ/don-fight-pitch.git
git branch -M main
git push -u origin main
```

3. В настройках репозитория:
   - Settings → Pages
   - Source: **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`

4. Готово! Сайт будет доступен по адресу:
   `https://твой-юзернейм.github.io/don-fight-pitch`

## Примечания

- Все тяжёлые файлы сжаты для веб-использования.
- Если хочешь добавить gameplay.mp4 — сожми его до ~1-2 МБ и положи в `assets/videos/`.
- Для Telegram Mini App эту страницу можно открывать через InlineKeyboardButton с url.

