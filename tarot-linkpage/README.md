# Таро · Link Page

Одностраничный сайт-открытка в стиле Bandlink для личного блога на тему Таро и эзотерики.

## Быстрый старт

Откройте `index.html` в браузере или запустите локальный сервер:

```bash
cd tarot-linkpage
python3 -m http.server 8080
```

Затем откройте http://localhost:8080

## Настройка

Все тексты и ссылки редактируются в одном файле — **`config.js`**:

- `name` — имя на странице
- `bio` — подзаголовок
- `links` — кнопки-ссылки на соцсети (Telegram, Instagram и т.д.)

Удалите ненужные пункты из массива `links` или добавьте свои.

## Деплой

Сайт статический — можно бесплатно разместить на:

- [GitHub Pages](https://pages.github.com/)
- [Netlify](https://www.netlify.com/)
- [Vercel](https://vercel.com/)

Просто загрузите папку `tarot-linkpage` целиком.
