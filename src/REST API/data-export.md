---
title: "Чтение диаграмм и справочников"
order: 4
---

[[toc]]

# Чтение диаграмм и справочников

Методы только читают данные. Они отдают структуру диаграммы в JSON: пулы, дорожки, элементы, роли, элементы архитектуры (ЭА) и связи между диаграммами. Разбирать BPMN XML на своей стороне не нужно. Подходит для выгрузки в поиск, базу знаний, RAG и LLM.

Все запросы передают ключ команды в заголовке `X-Api-Key`. Выпуск мультиключей, скоупы, `X-Request-Id`, лимиты и общий формат ошибок описаны в [обзоре REST API](./README.md). Метод [`get-diagram-by-id`](./diagrams.md) работает как прежде.

| Метод | Скоуп | Что возвращает |
| ----- | ----- | -------------- |
| `GET /public-api/v1/diagrams` | `diagrams.read` | Список диаграмм с фильтрами и пагинацией |
| `GET /public-api/v1/diagrams/{diagramId}` | `diagrams.read` | Полную структуру одной диаграммы (с опцией `?includeXml=true`) |
| `GET /public-api/v1/roles` | `catalog.read` | Список ролей |
| `GET /public-api/v1/roles/{roleId}` | `catalog.read` | Одну роль |
| `GET /public-api/v1/assets` | `catalog.read` | Список элементов архитектуры |
| `GET /public-api/v1/assets/{assetId}` | `catalog.read` | Один элемент архитектуры |
| `GET /public-api/v1/asset-types` | `catalog.read` | Пользовательские типы ЭА |

Для выгрузки карточек процессов и статей базы знаний в корпоративный RAG также используйте разделы [Реестр процессов](./processes.md) (`processes.read`) и [База знаний (Вики)](./wiki.md) (`wiki.read`). Для мягкого удаления диаграммы команды в корзину — [`DELETE /public-api/v1/diagrams/{id}`](./diagrams.md#удаление-диаграммы-в-корзину) (`diagrams.delete`).

---

## Пагинация и сортировка

Списки диаграмм, ролей и ЭА разбиты на страницы.

| Параметр | По умолчанию | Описание |
| -------- | ------------ | -------- |
| **page** | `0` | Номер страницы, с 0 |
| **size** | `20` | Размер страницы, не больше 100. Большее значение уменьшается до 100 |
| **sort** | зависит от метода | `поле,asc` или `поле,desc`. Параметр можно повторить |

К любой сортировке добавляется `id,asc`, поэтому порядок записей с одинаковыми значениями не меняется от страницы к странице.

| Список | Поля для `sort` | Сортировка по умолчанию |
| ------ | --------------- | ----------------------- |
| `/diagrams` | `id`, `name`, `status`, `type`, `versionNumber`, `processType`, `createdOn`, `updatedOn` | `updatedOn,desc` (пустые значения в конце) |
| `/roles` | `id`, `name`, `type`, `hourRate`, `createdOn`, `updatedOn` | `name,asc` |
| `/assets` | `id`, `name`, `type`, `status`, `externalId`, `createdOn`, `updatedOn` | `name,asc` |

Другое поле в `sort` даёт `400` с кодом `SORT_FIELD_INVALID`.

Ответ со страницей выглядит так:

```json
{
    "content": [],
    "pageable": {
        "pageNumber": 0,
        "pageSize": 20,
        "sort": { "empty": false, "sorted": true, "unsorted": false },
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "last": true,
    "totalElements": 0,
    "totalPages": 0,
    "size": 20,
    "number": 0,
    "sort": { "empty": false, "sorted": true, "unsorted": false },
    "first": true,
    "numberOfElements": 0,
    "empty": true
}
```

Для обхода всех записей увеличивайте `page`, пока `last` не станет `true`. В примерах ниже из служебных полей оставлены только основные.

---

## Список диаграмм

**Путь:** `GET /public-api/v1/diagrams`

| Параметр | Тип | Описание |
| -------- | --- | -------- |
| **name** | `string` | Часть названия, без учёта регистра |
| **status** | `enum` | `NEW`, `IN_PROGRESS`, `APPROVAL`, `DONE`, `ARCHIVE` |
| **type** | `enum` | `BPMN`, `DRAW`, `PLANT`, `ORGCHART`, `BCM`, `BCM2`. В `BPMN` входят и старые модели без указанного типа |
| **folderId** | `number` | ID командной папки |
| **withoutFolder** | `boolean` | `true` — только модели без командной папки. По умолчанию `false` |
| **page**, **size**, **sort** | | См. [пагинацию и сортировку](#пагинация-и-сортировка) |

`folderId` вместе с `withoutFolder=true` даёт `400` с кодом `FOLDER_FILTER_CONFLICT`.

```bash
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/diagrams?type=BPMN&status=DONE&page=0&size=50"
```

```json
{
    "content": [
        {
            "id": "6b547a8f-a78f-4375-b39e-59c4afd9388e",
            "name": "Согласование договора",
            "description": "От заявки до подписания",
            "type": "BPMN",
            "status": "DONE",
            "versionNumber": 7,
            "processType": "ASIS",
            "partnerDiagram": { "id": "fbeb4c64-e172-4e09-9fa1-6e509a11ffde", "name": "Согласование договора TO-BE" },
            "folder": { "id": 12, "name": "Продажи" },
            "tags": ["договоры"],
            "authorEmail": "petrov@company.ru",
            "updatedBy": "ivanova@company.ru",
            "createdOn": "2026-05-02T17:19:41.459888",
            "updatedOn": "2026-11-20T11:02:07.695362"
        }
    ],
    "last": true,
    "totalElements": 1,
    "totalPages": 1,
    "size": 50,
    "number": 0
}
```

`processType` — `ASIS` или `TOBE`. `partnerDiagram` — парная модель AS-IS / TO-BE, если она есть и доступна ключу.

---

## Структура диаграммы

**Путь:** `GET /public-api/v1/diagrams/{diagramId}`

| Параметр | Тип | Описание |
| -------- | --- | -------- |
| **diagramId** | `UUID` | Идентификатор диаграммы, в пути |
| **includeXml** | `boolean` | `true` — добавить исходный BPMN XML в поле `xml`. По умолчанию `false`; для не-BPMN моделей поля `xml` нет |

```bash
# Только JSON-структура (рекомендуется для RAG и аналитики)
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/diagrams/6b547a8f-a78f-4375-b39e-59c4afd9388e"

# JSON-структура вместе с исходным BPMN XML в поле xml
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/diagrams/6b547a8f-a78f-4375-b39e-59c4afd9388e?includeXml=true"
```

```json
{
    "id": "6b547a8f-a78f-4375-b39e-59c4afd9388e",
    "name": "Согласование договора",
    "description": "От заявки до подписания",
    "type": "BPMN",
    "status": "DONE",
    "versionNumber": 7,
    "processType": "ASIS",
    "partnerDiagram": null,
    "folder": { "id": 12, "name": "Продажи" },
    "tags": ["договоры"],
    "authorEmail": "petrov@company.ru",
    "updatedBy": "ivanova@company.ru",
    "createdOn": "2026-05-02T17:19:41.459888",
    "updatedOn": "2026-11-20T11:02:07.695362",
    "pools": [
        {
            "id": "Participant_1",
            "name": "Компания",
            "collapsed": false,
            "lanes": [{ "id": "Lane_1", "name": "Юрист", "elementIds": ["Task_Check"] }],
            "role": null,
            "assets": [],
            "links": []
        }
    ],
    "elements": [
        {
            "id": "Task_Check",
            "name": "Проверить договор",
            "type": "userTask",
            "eventDefinition": null,
            "attachedToId": null,
            "forCompensation": false,
            "poolId": "Participant_1",
            "poolName": "Компания",
            "laneId": "Lane_1",
            "laneName": "Юрист",
            "description": "<p>Проверить реквизиты и условия оплаты</p>",
            "duration": 3600,
            "externalLink": null,
            "role": {
                "id": 41,
                "name": "Юрист",
                "type": "HUMAN",
                "color": "#4ECDC4",
                "hourRate": 2500.0,
                "description": null
            },
            "assets": [
                {
                    "edgeId": "0f9d8c1e-2b7a-4a35-9d4e-6c1f0b2a7e11",
                    "assetId": 305,
                    "name": "СЭД",
                    "type": "SYSTEM",
                    "customTypeId": null,
                    "customTypeName": null,
                    "direction": "INTERNAL",
                    "edgeDescription": null,
                    "assetDescription": "Электронный документооборот",
                    "externalId": "CMDB-1042",
                    "externalUrl": "https://cmdb.company.ru/systems/CMDB-1042",
                    "color": null,
                    "status": "PRODUCTION"
                }
            ],
            "links": [
                {
                    "linkId": "c7a1e5d2-8f43-4b19-a0c6-3d2e9b8f5a70",
                    "direction": "OUTGOING",
                    "type": "CALL_ACTIVITY",
                    "diagramId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
                    "diagramName": "Проверка контрагента",
                    "targetElementId": null,
                    "targetElementName": null,
                    "name": null,
                    "description": null
                }
            ]
        }
    ],
    "flows": [
        {
            "id": "Flow_1",
            "type": "sequenceFlow",
            "sourceId": "Task_Check",
            "targetId": "Gateway_1",
            "name": null,
            "isDefault": false,
            "condition": null
        }
    ],
    "outgoingLinks": [
        {
            "id": "c7a1e5d2-8f43-4b19-a0c6-3d2e9b8f5a70",
            "type": "CALL_ACTIVITY",
            "messageType": null,
            "name": null,
            "description": null,
            "fromDiagramId": "6b547a8f-a78f-4375-b39e-59c4afd9388e",
            "fromDiagramName": "Согласование договора",
            "fromElementId": "Task_Check",
            "fromElementName": "Проверить договор",
            "toDiagramId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
            "toDiagramName": "Проверка контрагента",
            "toElementId": null,
            "toElementName": null
        }
    ],
    "incomingLinks": []
}
```

Пример сокращён: в настоящем ответе `elements` и `flows` содержат всю схему.

### Метаданные

Поля те же, что в списке диаграмм, плюс `xml` и `parseWarning`. Этих двух полей нет в ответе, когда им нечего сообщить.

### Пулы и дорожки

`pools` — пулы, включая свёрнутые (`collapsed: true`). У пула есть `id`, `name`, дорожки `lanes` (`id`, `name`, `elementIds`), а также собственные `role`, `assets` и `links`. Поле `description` появляется только у пула с описанием.

### Элементы

`elements` — все узлы схемы, в том числе шаги без ролей и ЭА, артефакты `dataObjectReference`, `dataStoreReference`, `textAnnotation` и `group`. Элемент с типом `process` описывает процесс целиком; он есть, только если к самому процессу привязаны роль, ЭА, связь или заполнена карточка.

| Поле | Описание |
| ---- | -------- |
| **id**, **name**, **type** | Идентификатор, название и тип BPMN: `userTask`, `startEvent`, `exclusiveGateway` и другие |
| **eventDefinition** | Вид события: `timer`, `message`, `signal`, `error`, `escalation`, `conditional`, `link`, `compensation`, `terminate`, `cancel` |
| **attachedToId** | Для граничного события — элемент, к которому оно прикреплено |
| **forCompensation** | Элемент компенсации |
| **poolId**, **poolName**, **laneId**, **laneName** | Где расположен элемент |
| **description**, **duration**, **externalLink** | Карточка элемента: HTML-описание, длительность в секундах, ссылка |
| **role** | Роль: `id`, `name`, `type`, `color`, `hourRate`, `description` |
| **assets** | Привязанные ЭА |
| **links** | Связи этого элемента с другими диаграммами |

### Привязанные ЭА

| Поле | Описание |
| ---- | -------- |
| **edgeId** | Идентификатор привязки |
| **assetId**, **name** | ЭА из [справочника](#элементы-архитектуры) |
| **type** | `SYSTEM`, `DOCUMENT` или `CUSTOM` |
| **customTypeId**, **customTypeName** | Пользовательский тип для `CUSTOM` |
| **direction** | `INCOMING`, `OUTGOING`, `BIDIRECTIONAL`, `INTERNAL` |
| **edgeDescription** | Описание привязки |
| **assetDescription** | Описание самого ЭА |
| **externalId**, **externalUrl** | ID во внешней системе и ссылка; `${externalId}` в ссылке уже подставлен |
| **color**, **status** | Цвет и статус: `NEW`, `TRIAL`, `PRODUCTION`, `DECOMMISSIONING`, `ARCHIVE` |

### Потоки

`flows` — связи внутри диаграммы: `id`, `type`, `sourceId`, `targetId`, `name`, `isDefault`, `condition`. Значения `type`: `sequenceFlow`, `messageFlow`, `association`, `dataAssociation`. `isDefault` и `condition` описывают переходы `sequenceFlow`.

### Связи между диаграммами

`outgoingLinks` и `incomingLinks` — исходящие и входящие связи всей диаграммы. Тип: `CALL_ACTIVITY`, `MESSAGE`, `POOL`, `OTHER`. Для `MESSAGE` отдаются только связи, соединённые с обеих сторон (`messageType: "LINKED"`). Петли на тот же элемент и ссылки на удалённые или недоступные ключу модели в ответ не попадают.

В `links` элемента и пула те же связи записаны короче: `linkId`, `direction` (`OUTGOING` или `INCOMING`), `type`, `diagramId` и `diagramName` другой диаграммы, `targetElementId` и `targetElementName` на ней, `name`, `description`.

### Диаграммы без BPMN-структуры и parseWarning

Для `BCM`, `BCM2`, `DRAW`, `PLANT`, `ORGCHART` и пустой модели `pools`, `elements` и `flows` пустые. Метаданные и связи заполнены, поля `xml` нет у не-BPMN моделей и пустых BPMN.

Если BPMN XML повреждён и не разбирается, ответ всё равно `200`:

- в `parseWarning` — текст о причине;
- `pools` и `flows` пустые;
- в `elements` — только элементы, у которых есть сохранённые роли, ЭА или связи, с `type: "unknown"`.

Такую диаграмму помечайте как неполную: отсутствие шага в ответе не значит, что его нет на схеме.

---

## Роли

**Пути:** `GET /public-api/v1/roles`, `GET /public-api/v1/roles/{roleId}`

| Параметр списка | Тип | Описание |
| --------------- | --- | -------- |
| **name** | `string` | Часть названия, без учёта регистра |
| **type** | `enum` | `HUMAN`, `SYSTEM`, `UNSPECIFIED` |
| **page**, **size**, **sort** | | См. [пагинацию и сортировку](#пагинация-и-сортировка) |

```bash
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/roles?type=HUMAN&sort=name,asc&size=100"

curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/roles/41"
```

Ответ по одной роли (в списке такие же объекты лежат в `content`):

```json
{
    "id": 41,
    "name": "Юрист",
    "type": "HUMAN",
    "color": "#4ECDC4",
    "hourRate": 2500.0,
    "description": "Проверка и согласование договоров",
    "usageCount": 14,
    "createdOn": "2026-02-11T09:30:00",
    "updatedOn": "2026-10-03T15:12:44.120000"
}
```

---

## Элементы архитектуры

**Пути:** `GET /public-api/v1/assets`, `GET /public-api/v1/assets/{assetId}`

Создание и обновление ЭА — отдельный метод [`POST /public-api/v1/assets`](./diagrams.md).

| Параметр списка | Тип | Описание |
| --------------- | --- | -------- |
| **name** | `string` | Часть названия, без учёта регистра |
| **type** | `enum` | `SYSTEM`, `DOCUMENT`, `CUSTOM` |
| **customTypeId** | `UUID` | ID пользовательского типа |
| **externalId** | `string` | ID во внешней системе, точное совпадение |
| **page**, **size**, **sort** | | См. [пагинацию и сортировку](#пагинация-и-сортировка) |

```bash
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/assets?type=SYSTEM&page=0&size=100"

curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/assets/305"
```

```json
{
    "id": 305,
    "name": "СЭД",
    "type": "SYSTEM",
    "customTypeId": null,
    "customTypeName": null,
    "description": "Электронный документооборот",
    "color": null,
    "externalId": "CMDB-1042",
    "externalUrl": "https://cmdb.company.ru/systems/CMDB-1042",
    "status": "PRODUCTION",
    "usageCount": 23,
    "createdOn": "2026-01-15T12:00:00",
    "updatedOn": "2026-09-21T08:45:10.500000"
}
```

В `externalUrl` шаблон `${externalId}` уже заменён на значение `externalId`.

### Пользовательские типы ЭА

**Путь:** `GET /public-api/v1/asset-types`

Возвращает массив без пагинации, отсортированный по названию.

```bash
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/asset-types"
```

```json
[
    {
        "id": "3f0c2a8e-1b7d-4c55-9a61-0d2f7e4b9c10",
        "name": "Клиент",
        "description": "Сегменты клиентов",
        "icon": null
    }
]
```

---

## Что видит ключ

Ключ читает модели своей команды с правами администратора, от имени которого он работает (см. [авторизацию](./README.md#авторизация)).

`usageCount` у роли и ЭА — число действующих привязок на моделях, видимых ключу: общих моделях команды и собственных моделях этого администратора. Приватные черновики коллег не считаются.

Если на сервере включены настройки `enableCommonRoles` или `enableCommonAssets`, в справочниках и структуре диаграмм появляются общие роли, ЭА и пользовательские типы. Если выключены — только данные команды ключа.

---

## Ошибки

Тело ошибки:

```json
{
    "time": "2026-12-20T10:15:03.438+00:00",
    "message": "Something not found",
    "details": "Модель 6b547a8f-a78f-4375-b39e-59c4afd9388e не найдена или недоступна",
    "code": "DIAGRAM_UNAVAILABLE_ID",
    "meta": null
}
```

Ветвите обработку по HTTP-статусу и `code`. Тексты `message` и `details` предназначены для человека и могут меняться.

| Статус | `code` | Когда |
| ------ | ------ | ----- |
| `400` | `SORT_FIELD_INVALID` | Поле в `sort` не из разрешённого списка |
| `400` | `FOLDER_FILTER_CONFLICT` | Переданы и `folderId`, и `withoutFolder=true` |
| `400` | `LICENSE_INVALID` | Лицензия Enterprise недействительна |
| `400` | нет | Значение параметра не того типа: например, неизвестный `status` или неверный UUID. Формат тела может отличаться |
| `401` | `API_KEY_MISSING` | Нет заголовка `X-Api-Key` |
| `401` | `API_KEY_INVALID` | Ключ неверный, просрочен, отозван или заменён новым |
| `401` | `PUBLIC_API_MCP_KEY` | Передан персональный MCP-ключ (`sk_storm_...`) вместо ключа REST API |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | У ключа нет требуемого скоупа (`diagrams.read` или `catalog.read`); нужный скоуп указан в `meta.requiredScope` |
| `403` | `PLAN_LIMIT` | В облаке: тариф без доступа к API |
| `404` | `DIAGRAM_UNAVAILABLE_ID` | Диаграмма не найдена или недоступна ключу |
| `404` | `ASSIGNEE_UNAVAILABLE_ID` | Роль не найдена или недоступна ключу |
| `404` | `ASSET_UNAVAILABLE_ID` | ЭА не найден или недоступен ключу |
| `429` | `PLAN_LIMIT` | В облаке: превышена частота запросов; пауза — в заголовке `Retry-After` |

На отсутствующий и на чужой объект ответ `404` одинаковый.

---

## Пример выгрузки для RAG и LLM

Порядок обхода:

1. Один раз прочитать справочники `/roles`, `/assets` и `/asset-types`: в них есть описания, которые удобно индексировать отдельными документами.
2. Постранично пройти `/diagrams`, отобрав нужное: например, `type=BPMN&status=DONE`.
3. Для каждой диаграммы запросить структуру без `includeXml`: JSON уже содержит всё нужное, а XML только увеличит ответ.
4. Собрать по фрагменту на элемент: процесс, шаг, роль, ЭА, связи, описание.
5. Диаграммы с `parseWarning` пометить как неполные и показать их владельцу модели.

Скрипту нужен Python 3 и библиотека `requests`. Он повторяет запрос при `429` и пишет результат в `chunks.jsonl`.

```python
import json
import os
import time

import requests

BASE_URL = os.environ.get("STORM_URL", "https://stormbpmn.com") + "/public-api/v1"
session = requests.Session()
session.headers["X-Api-Key"] = os.environ["STORM_API_KEY"]


def get_json(path, params=None, retries=5):
    for attempt in range(retries + 1):
        response = session.get(BASE_URL + path, params=params, timeout=60)
        if response.status_code == 429 and attempt < retries:
            time.sleep(int(response.headers.get("Retry-After", "1")) + 1)
            continue
        response.raise_for_status()
        return response.json()


def fetch_all(path, **params):
    page = 0
    while True:
        data = get_json(path, {**params, "page": page, "size": 100})
        yield from data["content"]
        if data["last"]:
            return
        page += 1


def element_chunk(diagram, element):
    role = element["role"]["name"] if element["role"] else "не указана"
    assets = ", ".join(
        f"{a['name']} ({a['customTypeName'] or a['type']})" for a in element["assets"]
    )
    links = ", ".join(
        f"{link['direction']}: {link['diagramName']}" for link in element["links"]
    )
    return {
        "id": f"{diagram['id']}:{element['id']}",
        "diagramId": diagram["id"],
        "version": diagram["versionNumber"],
        "incomplete": bool(diagram.get("parseWarning")),
        "text": "\n".join([
            f"Процесс: {diagram['name']}",
            f"Шаг: {element['name'] or element['id']} ({element['type']})",
            f"Пул и дорожка: {element['poolName'] or '-'} / {element['laneName'] or '-'}",
            f"Роль: {role}",
            f"Системы и документы: {assets or 'нет'}",
            f"Связанные процессы: {links or 'нет'}",
            f"Описание: {element['description'] or '-'}",
        ]),
    }


with open("chunks.jsonl", "w", encoding="utf-8") as out:
    def write(chunk):
        out.write(json.dumps(chunk, ensure_ascii=False) + "\n")

    for role in fetch_all("/roles"):
        write({"id": f"role:{role['id']}",
               "text": f"Роль: {role['name']}\n{role['description'] or ''}"})
    asset_types = {t["id"]: t["name"] for t in get_json("/asset-types")}
    for asset in fetch_all("/assets"):
        kind = asset_types.get(asset["customTypeId"], asset["type"])
        write({"id": f"asset:{asset['id']}",
               "text": f"{kind}: {asset['name']}\n{asset['description'] or ''}"})

    for summary in fetch_all("/diagrams", type="BPMN", status="DONE"):
        try:
            diagram = get_json(f"/diagrams/{summary['id']}")
        except requests.HTTPError as error:
            if error.response.status_code == 404:  # удалили во время обхода
                continue
            raise
        if diagram.get("parseWarning"):
            print(f"Неполная диаграмма {diagram['id']}: {diagram['parseWarning']}")
        for element in diagram["elements"]:
            if element["type"] not in ("textAnnotation", "group"):
                write(element_chunk(diagram, element))
```

Запуск: `STORM_URL=https://<адрес вашего Storm> STORM_API_KEY=ваш_ключ python export.py`.

При повторных выгрузках сравнивайте `versionNumber` и `updatedOn` из списка с сохранёнными, чтобы не запрашивать неизменившиеся диаграммы. Изменения ролей и ЭА эти поля не отражают, поэтому время от времени делайте полную выгрузку.

::: tip Полная индексация для корпоративного RAG
Чтобы добавить в индекс также карточки процессов и текстовые регламенты, подключите выгрузку из [Реестра процессов](./processes.md) (`GET /public-api/v1/processes`, скоуп `processes.read`) и [Базы знаний (Вики)](./wiki.md) (`GET /public-api/v1/wiki/pages`, скоуп `wiki.read`).
:::
