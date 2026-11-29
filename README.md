# Keepa API Data Extractor

[![Release](https://img.shields.io/github/v/release/sni10/keepa-api-data-extractor?logo=github)](https://github.com/sni10/keepa-api-data-extractor/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/sni10/keepa-api-data-extractor/tests.yml?logo=githubactions&logoColor=white&label=tests)](https://github.com/sni10/keepa-api-data-extractor/actions/workflows/tests.yml)
![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony-7.2-000000?logo=symfony&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Воркер на Symfony Messenger: отримує з RabbitMQ запит «бренд + період», шукає товари в Keepa Product Finder і публікує кожен знайдений ASIN у вихідну чергу.

![architecture](architecture-Keepa_API_Data_Extractor___Architecture.png)

## Як працює

1. `KeepaInputMessageHandler` бере повідомлення з `input_queue`, `MessageValidator` перевіряє DTO.
2. `KeepaService` посторінково шукає товари і стежить за токенами Keepa: чекає їх відновлення і повторює запити.
3. `FinderProductsService` відправляє результати в `output_queue` через генератор, без накопичення в пам'яті.

Вхід:

```json
{"id": 123, "domain_id": 1, "brand": "adidas", "time_from": "2025-01-01", "time_to": "2025-01-31", "status": "PENDING", "step": 1, "version": 1}
```

Вихід (на кожен товар):

```json
{"search_request_id": 123, "domain_id": 1, "brand": "adidas", "asin": "B08N5WRWNW", "title": "...", "upc_list": [], "ean_list": [], "json_data": {}, "time_from": "...", "time_to": "...", "version": 1}
```

## Налаштування

`.env.prod` / `.env.test` на основі `.env.example`:

- `KEEPA_API_KEY`
- `RABBITMQ_INPUT_TRANSPORT_DSN`, `RABBITMQ_OUTPUT_TRANSPORT_DSN`
- `KEEPA_TOKEN_WAIT_TIMEOUT`, `KEEPA_TOKEN_MAX_RETRIES`, `KEEPA_TOKEN_MIN_LIMIT`, `KEEPA_REQUEST_MAX_RETRIES` — ліміти токенів і ретраї
- `SLACK_WEBHOOK_URL` — логи в Slack (необов'язково)

## Запуск

```bash
make init          # build + up (test-оточення, Xdebug)
make test          # PHPUnit
make help          # усі команди
```

Prod: `make prod-build && make prod-up`. У контейнері supervisord тримає `messenger:consume input_queue`.

Тести на PR у `dev`, реліз `vX.Y.Z` — автоматично при мержі `stage` → `main`.
