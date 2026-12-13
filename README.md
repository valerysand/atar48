# Atar48 — сайты для малого бизнеса за 48 часов

Статический сайт, публикуется через **Cloudflare Pages** при каждом push в `main`.

## Настройки Cloudflare Pages
- Framework preset: **None**
- Build command: *(пусто)*
- Build output directory: **public**

## Что внутри `public/`
- `index.html` — лендинг RU/HE с анкетой (заявки → Supabase `atar48_leads`)
- `draft.html?id=…` — мгновенный черновик сайта клиента: 3 стиля, загрузка фото
- `demo/` — демо-сайты (вымышленные бизнесы)
- `natalia/` — превью сайта клиента на согласование (noindex)

Ключ Supabase в страницах — публичный anon-ключ: доступ ограничен RLS (только вставка заявок и событий, чтение черновика по UUID через RPC). Секретов в репозитории нет.
