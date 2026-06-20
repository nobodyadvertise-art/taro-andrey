# Таролог Андрей — Link Page

Одностраничный сайт-открытка в стиле Bandlink для личного блога на тему Таро и эзотерики.

## Структура

```
tarot-linkpage/
├── index.html      # главная страница
├── styles.css      # стили
├── main.js         # логика и анимации
├── config.js       # имя, bio и ссылки (редактировать здесь)
├── assets/logo.png # аватар
├── vercel.json     # конфиг для Vercel
└── .gitignore
```

## Локальный запуск

```bash
cd tarot-linkpage
python3 -m http.server 8080
```

Откройте http://localhost:8080

## Деплой на GitHub

### 1. Создайте репозиторий на GitHub

На [github.com/new](https://github.com/new) создайте пустой репозиторий, например `tarot-linkpage` (без README).

### 2. Загрузите код

```bash
cd tarot-linkpage
git init
git add .
git commit -m "Initial commit: tarot link page"
git branch -M main
git remote add origin https://github.com/ВАШ_НИК/tarot-linkpage.git
git push -u origin main
```

## Деплой на Vercel

### Вариант A — через GitHub (рекомендуется)

1. Зайдите на [vercel.com](https://vercel.com) и войдите через GitHub.
2. **Add New Project** → выберите репозиторий `tarot-linkpage`.
3. Настройки проекта:
   - **Framework Preset:** Other
   - **Root Directory:** `.` (корень репозитория)
   - **Build Command:** оставить пустым
   - **Output Directory:** `.`
4. Нажмите **Deploy**.

После деплоя сайт будет доступен по адресу вида `https://tarot-linkpage.vercel.app`.

### Вариант B — через CLI

```bash
npm i -g vercel
cd tarot-linkpage
vercel
```

Следуйте подсказкам в терминале. Для продакшена:

```bash
vercel --prod
```

## Настройка ссылок

Все ссылки редактируются в `config.js`:

```js
links: [
  { label: "Telegram-канал", url: "https://t.me/...", icon: "telegram", highlight: true },
  // ...
]
```

## Кастомный домен (Vercel)

1. В проекте Vercel: **Settings → Domains**.
2. Добавьте свой домен (например `tarologandrey.ru`).
3. Настройте DNS у регистратора по инструкции Vercel.
