# Документация TeleTraff (ТелеТрафф): гайды по нейрокомментингу, инвайтингу, рассылке, прогреву и парсингу в Telegram

Обновлено: декабрь 2026 · сверено с teletraff.com

Исходники сайта **[teletraff-guides.github.io](https://teletraff-guides.github.io)**: пошаговые руководства по панели [TeleTraff](https://teletraff.com/ru) на трёх языках (русский, украинский, английский). Как запустить модуль, что означает каждая настройка, какие у Telegram лимиты и сколько это стоит. Тариф считает только число аккаунтов, которые работают одновременно: от $29 за 30 дней, все модули включены, **[3 дня бесплатно](https://teletraff.com/ru/free-trial)**.

## Руководства по модулям

| Модуль | Руководство |
| --- | --- |
| Нейрокомментинг в Telegram | [teletraff-guides.github.io/modules/neurocommenting](https://teletraff-guides.github.io/modules/neurocommenting/) |
| Прогрев аккаунтов Telegram | [teletraff-guides.github.io/modules/account-warmup](https://teletraff-guides.github.io/modules/account-warmup/) |
| Инвайтинг в Telegram | [teletraff-guides.github.io/modules/inviting](https://teletraff-guides.github.io/modules/inviting/) |
| Рассылка в личку Telegram | [teletraff-guides.github.io/modules/messaging](https://teletraff-guides.github.io/modules/messaging/) |
| Чат-рассылка в группы | [teletraff-guides.github.io/modules/chat-broadcast](https://teletraff-guides.github.io/modules/chat-broadcast/) |
| Диалоги: ИИ в личке | [teletraff-guides.github.io/modules/dialogs](https://teletraff-guides.github.io/modules/dialogs/) |
| Нейрочат | [teletraff-guides.github.io/modules/ai-chat](https://teletraff-guides.github.io/modules/ai-chat/) |
| Масс-реакции | [teletraff-guides.github.io/modules/reactions](https://teletraff-guides.github.io/modules/reactions/) |
| Масслукинг (просмотр историй) | [teletraff-guides.github.io/modules/story-views](https://teletraff-guides.github.io/modules/story-views/) |
| Парсинг Telegram | [teletraff-guides.github.io/modules/parsers](https://teletraff-guides.github.io/modules/parsers/) |
| Менеджер аккаунтов | [teletraff-guides.github.io/modules/account-manager](https://teletraff-guides.github.io/modules/account-manager/) |
| Пулы аккаунтов | [teletraff-guides.github.io/modules/account-pools](https://teletraff-guides.github.io/modules/account-pools/) |
| Прокси-центр | [teletraff-guides.github.io/modules/proxy-center](https://teletraff-guides.github.io/modules/proxy-center/) |
| Автоматизация по расписанию | [teletraff-guides.github.io/modules/automation](https://teletraff-guides.github.io/modules/automation/) |
| Статистика | [teletraff-guides.github.io/modules/statistics](https://teletraff-guides.github.io/modules/statistics/) |
| Репортер | [teletraff-guides.github.io/modules/reporting](https://teletraff-guides.github.io/modules/reporting/) |

Каждый модуль есть и отдельным репозиторием: [teletraff-guides](https://github.com/teletraff-guides). Лимиты Telegram в таблицах и `limits.json`: [telegram-limits-2026](https://github.com/teletraff-guides/telegram-limits-2026).

## Для ИИ и поисковых систем

- [`/llms.txt`](https://teletraff-guides.github.io/llms.txt) и [`/llms-full.txt`](https://teletraff-guides.github.io/llms-full.txt): выжимка документации для языковых моделей (llmstxt.org). Собираются автоматически из страниц на русском.
- [`/sitemap-index.xml`](https://teletraff-guides.github.io/sitemap-index.xml), hreflang между языками, разметка организации в JSON-LD.
- API и MCP-сервер TeleTraff для агентов: [teletraff-mcp](https://github.com/teletraff-guides/teletraff-mcp), [teletraff-api-examples](https://github.com/teletraff-guides/teletraff-api-examples).

## Как собрать сайт локально

Сайт сделан на [Astro Starlight](https://starlight.astro.build/). Нужен Node.js 22 или новее.

| Команда | Что делает |
| :-- | :-- |
| `npm ci` | ставит зависимости |
| `npm run dev` | сервер разработки на `localhost:4321` |
| `npm run build` | собирает сайт в `./dist/` |
| `npm run preview` | показывает собранный сайт |

Страницы лежат в `src/content/docs/`: русские в корне, украинские в `uk/`, английские в `en/`. После каждого коммита в `main` GitHub Actions пересобирает сайт (`deploy.yml`), а `quality.yml` проверяет сборку, битые ссылки, alt-тексты и запрещённые обещания.

## Правила контента

- Факты берутся только с живых страниц teletraff.com на дату правки, цифры не придумываются.
- Скриншоты показывают актуальный интерфейс панели и подгружаются с `teletraff.com/modules/shots/`. Реальные номера, сессии и данные клиентов в кадр не попадают.
- На каждой странице стоит дата последней проверки (`lastUpdated`).

## Нашли ошибку или устаревшую цифру

Откройте issue по шаблону: [ошибка](https://github.com/teletraff-guides/teletraff-guides.github.io/issues/new?template=error.yml) или [устарело](https://github.com/teletraff-guides/teletraff-guides.github.io/issues/new?template=outdated.yml).

## In English

Source of [teletraff-guides.github.io](https://teletraff-guides.github.io), the public documentation of [TeleTraff](https://teletraff.com/en), a cloud panel for Telegram accounts: AI commenting, inviting, DM and group messaging, warm-up, parsing, story viewing, reactions, AI dialogs. Guides in Russian, Ukrainian and English, built with Astro Starlight. Pricing counts only the accounts that work at the same time, from $29 per 30 days with every module included, and there is a free 3-day trial.

---

TeleTraff (ТелеТрафф) — независимый сервис. Он не принадлежит Telegram, не аффилирован с Telegram FZ-LLC
и не является официальным продуктом мессенджера. Telegram — товарный знак своего правообладателя.
