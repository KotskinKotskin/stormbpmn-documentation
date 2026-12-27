---
title: "База знаний (Вики)"
order: 6
---

[[toc]]

# База знаний (Вики)

Методы чтения опубликованных статей базы знаний команды для корпоративного поиска, ИИ-ассистентов и RAG-индексации. Общие правила (авторизация по `X-Api-Key`, `X-Request-Id`, лимиты и коды ошибок) — в [обзоре REST API](./README.md).

| Метод | Требуемый скоуп | Назначение |
| ----- | --------------- | ---------- |
| `GET /public-api/v1/wiki/pages` | `wiki.read` | Постраничный список опубликованных обычных статей команды |
| `GET /public-api/v1/wiki/pages/{id}` | `wiki.read` | Метаданные и структурированные блоки статьи (с раскрытыми вставками `embed`) |

::: warning Недоступно для ключа Legacy
Скоуп `wiki.read` не входит в права старого ключа команды (`LEGACY`). Вызов по ключу `LEGACY` вернёт `403 PUBLIC_API_INSUFFICIENT_SCOPE` (`meta.requiredScope: "wiki.read"`). Выпустите командный ключ с правом `wiki.read`.
:::

## Какие страницы доступны через API

Из соображений изоляции данных и безопасности API отдаёт **строго опубликованные обычные статьи команды**:

-   только страницы типа `ARTICLE` без системного типа (`systemKind = null`);
-   только страницы, которые хотя бы раз были опубликованы (`currentVersionNumber > 0`);
-   только в рамках команды API-ключа.

Черновики без опубликованной версии, шаблоны, системные корневые разделы (`SYSTEM_ROOT`) и предметные страницы, привязанные к отдельным диаграммам или объектам (`SUBJECT`), **не попадают** в список `GET /public-api/v1/wiki/pages` и при прямом запросе по ID возвращают `404 PUBLIC_API_RESOURCE_UNAVAILABLE`.

---

## Список статей Вики

**Путь:** `GET /public-api/v1/wiki/pages`

**Скоуп:** `wiki.read`

### Query-параметры

| Параметр | Тип | Обязательный | Описание |
| -------- | --- | ------------ | -------- |
| **search** | `string` | 📄 | Поиск по подстроке в заголовке (`title`), без учёта регистра |
| **page** | `number` | 📄 | Номер страницы, с `0` (по умолчанию `0`) |
| **size** | `number` | 📄 | Размер страницы: по умолчанию `20`, максимум `100` (большие значения обрезаются до `100`) |
| **sort** | `string` | 📄 | Сортировка: допускается только поле `id` (`id,asc` или `id,desc`). Другое поле вернёт `400 SORT_FIELD_INVALID` |

### Пример запроса

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "X-Request-Id: rag-wiki-list-01" \
  "https://stormbpmn.com/public-api/v1/wiki/pages?search=регламент&page=0&size=100"
```

### Структура ответа

```json
{
    "content": [
        {
            "id": "5e7a1c20-3f41-4b90-8d12-9a0b1c2d3e4f",
            "title": "Регламент согласования договоров",
            "revision": 4,
            "updatedOn": "2026-12-18T09:42:15.112000"
        }
    ],
    "last": true,
    "totalElements": 1,
    "totalPages": 1,
    "size": 100,
    "number": 0
}
```

| Поле | Тип | Описание |
| ---- | --- | -------- |
| **id** | `UUID` | Идентификатор статьи |
| **title** | `string` | Заголовок статьи |
| **revision** | `number` | Счётчик ревизий содержимого (`contentRevision`): увеличивается при правках содержимого, в том числе инлайн-редактировании без выпуска новой опубликованной версии (факт публикации страницы проверяется отдельно по `currentVersionNumber > 0`) |
| **updatedOn** | `datetime` | Время последнего обновления статьи |

Для инкрементального обновления RAG-индекса сравнивайте `revision` и `updatedOn` из списка с ранее сохранёнными значениями и догружайте блоки только для изменившихся статей.

---

## Содержимое статьи по ID

**Путь:** `GET /public-api/v1/wiki/pages/{id}`

**Скоуп:** `wiki.read`

Возвращает метаданные статьи и упорядоченный массив блоков её текущей опубликованной версии. Для переиспользуемых вставок (блоков с `type: "embed"`) сервер сразу раскрывает актуальное содержимое целевой страницы в поле `embed`.

### Параметры пути

| Параметр | Тип | Обязательный | Описание |
| -------- | --- | ------------ | -------- |
| **id** | `UUID` | ✅ | Идентификатор статьи |

### Пример запроса

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/wiki/pages/5e7a1c20-3f41-4b90-8d12-9a0b1c2d3e4f"
```

### Структура ответа

```json
{
    "page": {
        "id": "5e7a1c20-3f41-4b90-8d12-9a0b1c2d3e4f",
        "title": "Регламент согласования договоров",
        "revision": 4,
        "updatedOn": "2026-12-18T09:42:15.112000"
    },
    "blocks": [
        {
            "entryId": "a1b2c3d4-0001-4000-8000-000000000001",
            "position": 0,
            "block": {
                "id": "b1b2c3d4-0001-4000-8000-000000000010",
                "teamId": "3a7f2c10-9c4b-4c72-9d81-2f4b8e6a1100",
                "type": "paragraph",
                "content": {
                    "text": "Все договоры на сумму свыше 500 000 руб. проходят юридическую экспертизу."
                },
                "createdOn": "2026-11-10T10:00:00",
                "updatedOn": "2026-12-18T09:42:15",
                "createdBy": {
                    "id": 1042,
                    "email": "ivanova@company.ru",
                    "fullName": "Иванова Анна"
                },
                "updatedBy": {
                    "id": 1042,
                    "email": "ivanova@company.ru",
                    "fullName": "Иванова Анна"
                }
            }
        },
        {
            "entryId": "a1b2c3d4-0002-4000-8000-000000000002",
            "position": 1,
            "block": {
                "id": "b1b2c3d4-0002-4000-8000-000000000020",
                "teamId": "3a7f2c10-9c4b-4c72-9d81-2f4b8e6a1100",
                "type": "embed",
                "content": {
                    "targetPageId": "9f8e7d6c-5b4a-4321-8765-abcdef123456"
                },
                "createdOn": "2026-11-12T12:00:00",
                "updatedOn": "2026-11-12T12:00:00",
                "createdBy": {
                    "id": 1042,
                    "email": "ivanova@company.ru",
                    "fullName": "Иванова Анна"
                },
                "updatedBy": {
                    "id": 1042,
                    "email": "ivanova@company.ru",
                    "fullName": "Иванова Анна"
                }
            },
            "embed": {
                "targetPageId": "9f8e7d6c-5b4a-4321-8765-abcdef123456",
                "targetTitle": "Список обязательных реквизитов",
                "available": true,
                "resolvedVersionNumber": 2,
                "blocks": [],
                "depthExceeded": false
            }
        }
    ]
}
```

### Поля ответа

| Поле | Тип | Описание |
| ---- | --- | -------- |
| **page** | `object` | Метаданные статьи (`id`, `title`, `revision`, `updatedOn`) |
| **blocks** | `object[]` | Упорядоченный список блоков версии |
| **blocks[].entryId** | `UUID` | Идентификатор вхождения блока в версию страницы |
| **blocks[].position** | `number` | Порядковая позиция блока |
| **blocks[].block** | `object` | Данные блока: `id`, `teamId`, `type`, `content` (JSON-содержимое блока), `createdOn`, `updatedOn`, `createdBy`, `updatedBy` |
| **blocks[].embed** | `object` *(только для `type: "embed"`)* | Раскрытое содержимое встроенной страницы: `targetPageId`, `targetTitle`, `available`, `resolvedVersionNumber`, `blocks` (рекурсивно), `depthExceeded`. Если целевая страница удалена или недоступна, `available: false` и `blocks: []` |

---

## Коды ошибок

| Статус | `code` | Когда возникает |
| ------ | ------ | --------------- |
| `400` | `SORT_FIELD_INVALID` | В `sort` передано поле, отличное от `id` |
| `401` | `API_KEY_MISSING` / `API_KEY_INVALID` / `PUBLIC_API_MCP_KEY` | Отсутствует, недействителен ключ или передан MCP-ключ `sk_storm_...` |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | У ключа нет скоупа `wiki.read` (указан в `meta.requiredScope`) |
| `404` | `PUBLIC_API_RESOURCE_UNAVAILABLE` | Страница не найдена, не опубликована, удалена, является системной/предметной или принадлежит другой команде |
| `429` | `PLAN_LIMIT` | В облаке превышена частота запросов; пауза — в `Retry-After` |

::: tip Полная выгрузка для корпоративного RAG
Для полной индексации знаний компании комбинируйте три источника Public REST API:
- [Чтение диаграмм и справочников](./data-export.md) (`diagrams.read`, `catalog.read`);
- [Реестр процессов](./processes.md) (`processes.read`);
- [База знаний (Вики)](./wiki.md) (`wiki.read`).
:::

---
