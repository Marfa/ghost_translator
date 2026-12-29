# Ghost Translator

**Опубликовали на русском Ghost — на английском появится черновик с переводом.**

Синхронизация двух сайтов [Ghost](https://ghost.org/) через [DeepL](https://www.deepl.com/pro-api): один Python-файл (`app.py`), webhook, фоновый перевод.

```bash
git clone https://github.com/Marfa/ghost_translator.git
cd ghost_translator
cp .env.example .env
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8080
```

Docker: `mkdir -p data && docker compose up -d --build`

## Возможности

| Что | Как |
|-----|-----|
| Автоперевод | Webhook `post.published` на `/webhook/ghost` (посты после 2026-12-29) |
| Пропущенный пост | `POST /sync/{id}` с заголовком `X-Sync-Secret` |
| По ссылке | `POST /sync-url` с JSON `{"url":"…"}` (в т.ч. draft) |
| Копия без перевода | `POST /copy-url` — те же поля RU→EN draft, без DeepL |
| Автосверка | `POST /reconcile` — посты за последние 24 ч после 2026-12-29, без map |
| Движок | DeepL |
| Длинные статьи | HTML режется на части (лимит запроса) |
| AI-пометки | Layer A: невидимый Unicode + AI meta в HTML до перевода ([watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover)) |
| Обложка | Скачать → снять C2PA → при грязной метке заменить на RU (`feature`/`og`/`twitter` + HTML) → залить на EN |

## Что копируется в черновик

| Поле | Примечание |
|------|------------|
| Заголовок, slug, HTML | Теги `#…` и ссылки `/tag/…` вырезаются |
| Excerpt, meta/SEO | |
| Facebook card | `og_title`, `og_description`, `og_image` |
| X card | `twitter_title`, `twitter_description`, `twitter_image` |
| Обложка | на RU при необходимости заменяется очищенной; на EN — заливка (`feature` = `og` = `twitter`), alt |
| Теги поста | **не копируются** (`tags: []`) |

Card description берётся из своего поля; если в API пусто — из excerpt или meta.

## Быстрый старт

### Что нужно заранее

1. **Admin API keys** на обоих Ghost: Settings → Integrations → Add custom integration
2. **DeepL API key**: [deepl.com/pro-api](https://www.deepl.com/pro-api)
3. **Публичный HTTPS-URL** для webhook

### Webhook

На **исходном Ghost** → Settings → Integrations → Add webhook:

| Event | URL |
|-------|-----|
| `post.published` | `https://ВАШ-ХОСТ/webhook/ghost` |
| `post.published.edited` | тот же URL |

**Secret** = `WEBHOOK_SECRET` из `.env`. Ghost ждёт ответ ~2 с; сервис сразу отвечает `200 OK` и переводит в фоне.

### Пропущенный пост

```bash
curl -X POST "https://ВАШ-ХОСТ/sync/POST_ID" \
  -H "X-Sync-Secret: ВАШ_WEBHOOK_SECRET"
```

`POST_ID` — id поста в URL редактора Ghost.

### По ссылке (в т.ч. черновик)

```bash
curl -X POST "https://ВАШ-ХОСТ/sync-url" \
  -H "X-Sync-Secret: ВАШ_WEBHOOK_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://blog.example/slug-posta/"}'
```

Принимает публичный URL, ссылку Admin (`…/ghost/#/editor/post/{id}`), превью `/p/{uuid}/`, slug или id. Ответ синхронный (дождаться перевода).

**GitHub Actions** (`.github/workflows/sync-post.yml`): Actions → Sync post by URL (translate) → Run workflow → вставить ссылку. Вызов идёт по SSH на VPS (`VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `WEBHOOK_SECRET`).

### Копия без перевода

```bash
curl -X POST "https://ВАШ-ХОСТ/copy-url" \
  -H "X-Sync-Secret: ВАШ_WEBHOOK_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://blog.example/slug-posta/"}'
```

Тот же разбор ссылки, что у `/sync-url`, но текст/slug/SEO копируются как есть (watermark scrub и обложка — да).

**GitHub Actions** (`.github/workflows/copy-post.yml`): Actions → Copy post by URL (no translate) → Run workflow.

### Автосверка (вместо UptimeRobot)

```bash
curl -X POST "https://ВАШ-ХОСТ/reconcile" \
  -H "X-Sync-Secret: ВАШ_WEBHOOK_SECRET"
```

Переводятся published-посты **за последние 24 часа**, которых нет в `map.json`. Если map сбросился — черновик ищется по slug. Автосверка и webhook берут только посты **после 29 декабря 2026** (архив после переезда Ghost на VPS остаётся как есть). Ручной `/sync-url` и `/copy-url` по-прежнему принимают любой пост.

**GitHub Actions** (`.github/workflows/reconcile.yml`): SSH на VPS и `POST http://127.0.0.1:8082/reconcile`. Secrets: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `WEBHOOK_SECRET`. Запуск каждые 6 ч или вручную: Actions → Reconcile missed posts → Run workflow.

## Переменные окружения

| Переменная | Назначение |
|------------|------------|
| `SOURCE_GHOST_URL` | URL исходного (RU) сайта: `https://blog.themarfa.name` |
| `SOURCE_GHOST_ADMIN_API_KEY` | Admin API key источника |
| `TARGET_GHOST_URL` | URL целевого (EN) сайта: `https://en.blog.themarfa.name` |
| `TARGET_GHOST_ADMIN_API_KEY` | Admin API key цели |
| `DEEPL_API_KEY` | Перевод RU→EN |
| `WEBHOOK_SECRET` | Подпись webhook и `X-Sync-Secret` |
| `MAP_FILE` | Маппинг source→target id (по умолчанию `map.json`) |

## Проверка

```bash
curl https://ВАШ-ХОСТ/health
```

Опубликуйте пост на RU — на EN появится draft.

## Деплой на VPS (HostKey)

Прод: Docker Compose на HostKey VPS + nginx + Let's Encrypt.  
Публичный хост: `https://ghost-translator.themarfa.name`.

```bash
# первичная установка на сервере
git clone https://github.com/Marfa/ghost_translator.git /opt/ghost-translator
cd /opt/ghost-translator
cp .env.example .env   # заполнить секреты
./scripts/deploy_vps.sh
```

**Автообновление:** GitHub Actions (`.github/workflows/deploy-vps.yml`) на каждый push в `main` (и вручную) по SSH запускает `scripts/deploy_vps.sh`. Secrets: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`.

Ручной деплой на сервере: `/opt/ghost-translator/scripts/deploy_vps.sh`.

Webhook / reconcile:

`https://ghost-translator.themarfa.name/webhook/ghost`, `…/reconcile`, `…/sync-url`, `…/copy-url`.

### Локально / Oracle Cloud Always Free

```bash
git clone https://github.com/Marfa/ghost_translator.git && cd ghost_translator
cp .env.example .env && mkdir -p data
docker compose up -d --build
```

### Cloudflare Tunnel (локально)

```bash
uvicorn app:app --port 8080
cloudflared tunnel --url http://localhost:8080
```

## Лицензия

[CC BY-NC-SA 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) — см. [LICENSE](LICENSE).

Некоммерческое использование; производные работы — с тем же лицензированием; указание авторства обязательно.

## Авторство и поддержка

Код подготовлен с помощью [Cursor](https://cursor.com).

[![Donate](https://img.shields.io/badge/Donate-DonationAlerts-orange)](https://www.donationalerts.com/r/themarfa)
[![Crypto](https://img.shields.io/badge/Crypto-NOWPayments-blue)](https://nowpayments.io/donation/themarfa)

Поддержка проекта:

- [DonationAlerts](https://www.donationalerts.com/r/themarfa)
- [Донат криптой (NOWPayments)](https://nowpayments.io/donation/themarfa)
