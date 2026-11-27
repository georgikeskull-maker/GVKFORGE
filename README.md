# GVKFORGE

Сайт **GVKFORGE OÜ** — инженерия под заказ: 3D-проектирование, реверс-инжиниринг, 3D-печать и мелкосерийная механика.

- **Компания:** GVKFORGE OÜ
- **Регистрационный код:** 17623024
- **Сайт:** https://gvkforge.ee/
- **Контакт:** info@gvkforge.ee
- **Адрес:** Tallinn, Eesti

## Даты и вехи

- **27.11.2026** — запуск сайта.
- Cloudflare: DNS и Email Routing.
- GitHub Pages и HTTPS для `gvkforge.ee`.
- Google Tag Manager, контейнер `GTM-P9LDCH98`.
- Эстонский сплэш с эмблемой и визитка по `#card`.
- Подтверждение владения в Google Search Console.
- `sitemap.xml` и `robots.txt` в корне репозитория.

## Архитектура и стек

- **Хостинг:** GitHub Pages из ветки `main`, домен `gvkforge.ee` (файл `CNAME`).
- **DNS и почта:** Cloudflare.
- **Аналитика:** Google Tag Manager, контейнер `GTM-P9LDCH98` (скрипт в `<head>`, `<noscript>` сразу после `<body>`).
- **Страница:** один статичный `index.html`, без сборки. Эстонский язык по умолчанию, тёмная тема `#0b0d10`, акцент `#ff6a00`.
- **Анимации:** CSS и canvas. Учитывается `prefers-reduced-motion`.
- **Локальные секреты:** папка `.secrets/` и файлы с ключами (`.env`, `*.key`) исключены из Git через `.gitignore`. В репозиторий попадает только `.env.example` с именами переменных без значений.

## Структура репозитория

| Путь | Назначение |
|---|---|
| `index.html` | Единственная страница: сплэш, визитка `#card`, футер |
| `CNAME` | Домен `gvkforge.ee` для GitHub Pages |
| `assets/banner/gvkforge-banner-4k.png` | Баннер 3840×2143 (4K) |
| `assets/banner/gvkforge-banner.jpg` | Баннер 2752×1536, исходный размер |
| `assets/logo/gvkforge-round-logo.png` | Круглая эмблема 1196×1196 с полем вокруг медного кольца |
| `sitemap.xml` | Карта сайта для поисковиков |
| `robots.txt` | Правила для поисковых роботов и ссылка на карту сайта |
| `.env.example` | Шаблон переменных окружения (только имена) |
| `.gitignore` | Исключения: `.secrets/`, `.env`, `.env.*` (кроме шаблона), `*.key` |
| `README.md` | Этот файл |

## Обновление

1. Изменения в `index.html` или `assets/` проверяются локально.
2. `git add` выборочно, коммит в `main`, `git push origin main`.
3. GitHub Pages публикует новую версию автоматически, обычно за несколько минут.
