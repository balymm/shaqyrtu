# Мерейтойға шақыру — 70 жыл

Full-stack сайт-приглашение: React (Vite + Tailwind + Framer Motion) + Express + Prisma + PostgreSQL.

## Структура

```
mereitoi/
  frontend/   — React SPA (Vercel)
  backend/    — Express API (Render)
```

## 1. Что поменять перед запуском

Все тексты, дата и место — в одном файле: `frontend/src/eventConfig.js`.
Заполните: `personName`, `eventDateISO`, `monthLabel`, `eventDay`, `venueName/City/Address`, `mapUrl`, `invitationText`.

Положите два медиафайла в `frontend/public/`:
- `hero.jpg` — фоновое фото
- `music.mp3` — фоновая музыка

## 2. Backend — локальный запуск

```bash
cd backend
cp .env.example .env      # впишите DATABASE_URL (Render Postgres или Neon)
npm install
npx prisma migrate dev --name init
npm run dev                # http://localhost:4000
```

Проверка: `GET http://localhost:4000/` должен вернуть `{"ok":true}`.

## 3. Frontend — локальный запуск

```bash
cd frontend
cp .env.example .env       # VITE_API_BASE_URL=http://localhost:4000
npm install
npm run dev                # http://localhost:5173
```

## 4. База данных — Neon (бесплатно, без срока)

> ⚠️ Render free Postgres удаляется через 30 дней после создания — из-за этого пропадает
> список гостей. Поэтому используем Neon.

1. Зарегистрируйтесь на https://neon.tech → Create project (регион ближе к Render, напр. Frankfurt).
2. Dashboard → Connect → снимите галочку **Connection pooling** → скопируйте строку
   `postgresql://...neon.tech/neondb?sslmode=require`.
3. Вставьте её в Render → ваш сервис → Environment → `DATABASE_URL` → Save, rebuild and deploy.
   Таблица создастся автоматически при сборке (`prisma db push`).

## 5. Деплой backend на Render

1. Залейте `backend/` в GitHub-репозиторий.
2. В Render: New → Blueprint → укажите репозиторий, Render подхватит `render.yaml`
   (создаст Web Service; `DATABASE_URL` из Neon впишите вручную).
3. Либо вручную: New → Web Service → Build command `npm install && npx prisma db push`,
   Start command `npm start`. Добавьте env vars: `DATABASE_URL` (из вашей Postgres), `CORS_ORIGIN`
   (домен фронтенда после деплоя на Vercel), `ADMIN_KEY` (любая секретная строка).

## 6. Деплой frontend на Vercel

1. Залейте `frontend/` в GitHub-репозиторий (или тот же репо, укажите Root Directory `frontend`).
2. Vercel → New Project → выберите репозиторий → Framework Preset: Vite.
3. Env var: `VITE_API_BASE_URL` = URL вашего backend на Render (например `https://mereitoi-backend.onrender.com`).
4. Deploy.

После этого вернитесь в Render и обновите `CORS_ORIGIN` на реальный домен Vercel.

## 7. Просмотр списка гостей

```
GET https://<backend-url>/api/rsvp
Header: x-admin-key: <значение ADMIN_KEY>
```

Вернёт сводку (`coming` / `comingWithSpouse` / `notComing`) и полный список.

## Заметки по дизайну

- Референс (той-стиль на скриншотах) переработан под юбилей: вместо пары имён — большая
  цифра `70` и имя именинницы, палитра сменена с серо-синей на кремово-золотую.
- Автоплей музыки: браузеры (особенно Safari iOS) блокируют звук без действия пользователя.
  Экран приветствия («Шақыруды ашу») — обязательный первый клик, после него музыка запускается.
- Все компоненты — в `frontend/src/components/`, каждый компонент отвечает за одну секцию.
