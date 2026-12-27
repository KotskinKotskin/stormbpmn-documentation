---
title: "Реестр процессов"
order: 5
---

[[toc]]

# Реестр процессов

Методы чтения карточек процессов и структуры папок реестра команды. Общие правила (авторизация по `X-Api-Key`, `X-Request-Id`, лимиты и коды ошибок) — в [обзоре REST API](./README.md).

| Метод | Требуемый скоуп | Назначение |
| ----- | --------------- | ---------- |
| `GET /public-api/v1/processes` | `processes.read` | Постраничный список активных процессов команды с фильтрацией по папке и поиску |
| `GET /public-api/v1/processes/{id}` | `processes.read` | Карточка одного процесса |
| `GET /public-api/v1/processes/folders` | `processes.read` | Список папок реестра процессов команды |

::: warning Недоступно для ключа Legacy
Скоуп `processes.read` относится ко второй волне Public REST API и не входит в права старого ключа команды (`LEGACY`). Вызов по ключу `LEGACY` вернёт `403 PUBLIC_API_INSUFFICIENT_SCOPE` (`meta.requiredScope: "processes.read"`). Выпустите командный ключ с правом `processes.read`.
:::

---

## Список процессов

**Путь:** `GET /public-api/v1/processes`

**Скоуп:** `processes.read`

Возвращает только активные (неудалённые) процессы команды ключа.

### Query-параметры

| Параметр | Тип | Обязательный | Описание |
| -------- | --- | ------------ | -------- |
| **folderId** | `UUID` | 📄 | Фильтр по папке реестра процессов (возвращает процессы, привязанные к указанной папке) |
| **search** | `string` | 📄 | Поиск по подстроке в `shortName` и `fullName`, без учёта регистра |
| **page** | `number` | 📄 | Номер страницы, с `0` (по умолчанию `0`) |
| **size** | `number` | 📄 | Размер страницы: по умолчанию `20`, максимум `100` (большие значения обрезаются до `100`) |
| **sort** | `string` | 📄 | Сортировка: допускается только поле `id` (`id,asc` или `id,desc`). Другое поле вернёт `400 SORT_FIELD_INVALID` |

### Пример запроса

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "X-Request-Id: registry-sync-01" \
  "https://stormbpmn.com/public-api/v1/processes?search=договор&page=0&size=50"
```

### Структура ответа

```json
{
    "content": [
        {
            "id": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
            "shortName": "Согласование договора",
            "fullName": "Процесс согласования и подписания коммерческих договоров",
            "description": "<p>Охватывает проверку условий, согласование с юристами и подписание.</p>",
            "updatedOn": "2026-12-20T14:35:12.410200"
        }
    ],
    "last": true,
    "totalElements": 1,
    "totalPages": 1,
    "size": 50,
    "number": 0
}
```

| Поле | Тип | Описание |
| ---- | --- | -------- |
| **id** | `UUID` | Идентификатор карточки процесса; используется также в методах [Метрик процессов](./metrics.md) |
| **shortName** | `string` | Краткое название процесса |
| **fullName** | `string \| null` | Полное название процесса |
| **description** | `string \| null` | Описание процесса |
| **updatedOn** | `datetime` | Время последнего обновления карточки |

Для обхода всего реестра увеличивайте `page`, пока `last` не станет `true`.

---

## Карточка процесса по ID

**Путь:** `GET /public-api/v1/processes/{id}`

**Скоуп:** `processes.read`

### Параметры пути

| Параметр | Тип | Обязательный | Описание |
| -------- | --- | ------------ | -------- |
| **id** | `UUID` | ✅ | Идентификатор карточки процесса |

### Пример запроса

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/processes/94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9"
```

### Структура ответа

Возвращает объект того же формата, что и элемент `content` в списке процессов (`id`, `shortName`, `fullName`, `description`, `updatedOn`).

Если процесс не найден, удалён (в архиве) или принадлежит другой команде, сервер вернёт `404` с кодом `PUBLIC_API_RESOURCE_UNAVAILABLE`.

---

## Папки реестра процессов

**Путь:** `GET /public-api/v1/processes/folders`

**Скоуп:** `processes.read`

Возвращает плоский список всех папок реестра команды (без пагинации). Дерево собирается на стороне клиента по связке `parentId` → `id`.

### Пример запроса

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/processes/folders"
```

### Структура ответа

```json
[
    {
        "id": "1c4a9e80-7b32-4e1a-9f55-0a1b2c3d4e5f",
        "name": "Основные процессы",
        "parentId": null
    },
    {
        "id": "2d5b0f91-8c43-4f2b-8a66-1b2c3d4e5f60",
        "name": "Продажи и договоры",
        "parentId": "1c4a9e80-7b32-4e1a-9f55-0a1b2c3d4e5f"
    }
]
```

| Поле | Тип | Описание |
| ---- | --- | -------- |
| **id** | `UUID` | Идентификатор папки (можно передавать в `folderId` метода `GET /public-api/v1/processes`) |
| **name** | `string` | Название папки |
| **parentId** | `UUID \| null` | Идентификатор родительской папки или `null` для корневого уровня |

---

## Коды ошибок

| Статус | `code` | Когда возникает |
| ------ | ------ | --------------- |
| `400` | `SORT_FIELD_INVALID` | В `sort` передано поле, отличное от `id` |
| `401` | `API_KEY_MISSING` / `API_KEY_INVALID` / `PUBLIC_API_MCP_KEY` | Отсутствует, недействителен ключ или передан MCP-ключ `sk_storm_...` |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | У ключа нет скоупа `processes.read` (указан в `meta.requiredScope`) |
| `404` | `PUBLIC_API_RESOURCE_UNAVAILABLE` | Процесс не найден, удалён или принадлежит другой команде |
| `429` | `PLAN_LIMIT` | В облаке превышена частота запросов; пауза — в `Retry-After` |

---
