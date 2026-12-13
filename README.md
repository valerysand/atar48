# Atar48 — сайты для малого бизнеса за 48 часов

Статический сайт, публикуется на Cloudflare при каждом push в `main`.

## Настройки Cloudflare
- **Workers** (рекомендуемый Cloudflare вариант): Build command — пусто, Deploy command — `npx wrangler deploy`. Конфиг — `wrangler.jsonc` (раздаёт папку `public/` как статические файлы).
- **Pages** (запасной вариант): Framework preset — None, Build command — пусто, Build output directory — `public`.

## Что внутри `public/`
- `index.html` — лендинг RU/HE с анкетой (заявки → Supabase `atar48_leads`)
- `draft.html?id=…` — мгновенный черновик сайта клиента: 3 стиля, загрузка фото
- `demo/` — демо-сайты (вымышленные бизнесы)
- `natalia/` — превью сайта клиента на согласование (noindex)

Ключ Supabase в страницах — публичный anon-ключ: доступ ограничен RLS (только вставка заявок и событий, чтение черновика по UUID через RPC). Секретов в репозитории нет.
