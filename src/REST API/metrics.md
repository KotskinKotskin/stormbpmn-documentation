---
title: "Метрики процессов"
order: 2
---

[[toc]]

# Метрики процессов

Чтение и запись показателей KPI процессов через REST API. Общие правила (авторизация по `X-Api-Key`, скоупы, `Idempotency-Key`, `X-Request-Id`, лимиты) — в [обзоре REST API](./README.md). Идентификаторы процессов (`processId`) можно получить через [Реестр процессов](./processes.md).

| Метод | Требуемый скоуп | Назначение |
| ----- | --------------- | ---------- |
| `GET /public-api/v1/processes/{id}/metrics` | `metrics.read` | Чтение заполненных KPI процесса и рядов по периодам |
| `PATCH /public-api/v1/processes/{id}/metrics/{fieldId}` | `metrics.write` | Чистая write-only запись фактического значения без затирания плана и комментария |
| `POST /public-api/v1/metrics/batch` | `metrics.write` | Пакетная запись фактов KPI (1–100 строк за запрос, построчные статусы) |
| `POST /public-api/v1/processes/metrics` | `metrics.write` *(+ `metrics.read` для плана/комментария у `TEAM_API`)* | Запись показателя по `metricName` (API-имени поля) |

---

## Ограничение ключа по парам KPI и аудит источника

При выпуске командного ключа `TEAM_API` администратор может ограничить доступ конкретными парами `(processId, fieldId)` в поле `metricScopes` (проверить активные ограничения можно в [`GET /public-api/v1/whoami`](./README.md#передача-ключа-и-проверка-через-whoami)):

-   **Пустой список `metricScopes`** — ключ работает со всеми процессами и метриками команды.
-   **Заданный список `metricScopes`** — при чтении (`GET /processes/{id}/metrics`) возвращаются только разрешённые пары; при попытке записи в другую пару возвращается `403 PUBLIC_API_METRIC_DENIED`. Удаление процесса или поля из реестра не расширяет список доступа.
-   **Источник в истории KPI:** каждая запись через REST API сохраняет в истории изменений показателя `integration_id` и открытый префикс ключа `key_prefix`, чтобы было видно, какая интеграция передала факт.

---

## Чтение метрик процесса

**Путь:** `GET /public-api/v1/processes/{id}/metrics`

**Скоуп:** `metrics.read`

::: warning Недоступно для ключа Legacy
Скоуп `metrics.read` не входит в набор прав старого ключа команды (`LEGACY`). Вызов вернёт `403 PUBLIC_API_INSUFFICIENT_SCOPE`.
:::

### Параметры пути

| Параметр | Тип    | Обязательный | Описание                               |
| -------- | ------ | ------------ | -------------------------------------- |
| **id**   | `UUID` | ✅           | Идентификатор карточки процесса в реестре |

### Пример запроса

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/processes/94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9/metrics"
```

### Структура ответа

Возвращает массив заполненных показателей процесса (отфильтрованных по `metricScopes`, если они заданы для ключа):

```json
[
    {
        "fieldId": "7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001",
        "name": "Среднее время исполнения",
        "actualValue": 45.5,
        "plannedValue": 30.0,
        "comment": "Данные из ERP",
        "metricPeriod": "MONTH",
        "periods": [
            {
                "periodStart": "2026-10-01",
                "actualValue": 45.5,
                "plannedValue": 30.0,
                "plannedInherited": false,
                "delta": -15.5,
                "comment": "Данные из ERP",
                "updatedOn": "2026-10-31T18:10:00",
                "updatedBy": "admin@company.ru"
            }
        ]
    }
]
```

| Поле | Тип | Описание |
| ---- | --- | -------- |
| **fieldId** | `UUID` | Идентификатор пользовательского поля-метрики |
| **name** | `string \| null` | Отображаемое название показателя |
| **actualValue**, **plannedValue** | `number \| null` | Текущие фактическое и плановое значения |
| **comment** | `string \| null` | Комментарий к значению |
| **metricPeriod** | `enum \| null` | Периодичность: `WEEK`, `MONTH`, `QUARTER`, `YEAR` или `null` для метрики без периодов |
| **periods** | `object[]` | Ряд значений по периодам (пустой для метрики без периодичности) |
| **periods[].periodStart** | `date` | Первый день периода (`YYYY-MM-DD`) |
| **periods[].actualValue**, **plannedValue** | `number \| null` | Факт и план за период (явный или перенесённый) |
| **periods[].plannedInherited** | `boolean` | `true`, если план перенесён с ближайшего прошлого периода |
| **periods[].delta** | `number \| null` | Отклонение от плана с учётом направления метрики (больше нуля — лучше плана) |
| **periods[].comment**, **updatedOn**, **updatedBy** | `string \| null`, `datetime \| null` | Комментарий, время и автор записи периода |

Если процесс не найден, удалён или принадлежит другой команде, сервер вернёт `404 PUBLIC_API_RESOURCE_UNAVAILABLE`.

---

## Чистая запись факта KPI (write-only)

Рекомендуемый метод для автоматических выгрузок из BI, ERP и BPMS: интеграция передаёт только фактическое значение, не видит и не перезаписывает планы и комментарии владельцев процессов.

**Путь:** `PATCH /public-api/v1/processes/{id}/metrics/{fieldId}`

**Скоуп:** `metrics.write`

### Параметры пути

| Параметр    | Тип    | Обязательный | Описание                                  |
| ----------- | ------ | ------------ | ----------------------------------------- |
| **id**      | `UUID` | ✅           | Идентификатор карточки процесса в реестре |
| **fieldId** | `UUID` | ✅           | Идентификатор поля-метрики (`type=METRIC`) |

### Тело запроса

| Поле            | Тип      | Обязательное | Описание                                                                                     |
| --------------- | -------- | ------------ | -------------------------------------------------------------------------------------------- |
| **actualValue** | `number` | ✅           | Конечное числовое значение факта                                                             |
| **period**      | `date`   | 📄           | Только для периодических метрик: первый день периода (`YYYY-MM-DD`), не позже текущего периода. Если не указан — текущий период по московскому времени |

```bash
curl -s -X PATCH \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "Idempotency-Key: kpi-2026-10-avg-time" \
  -H "Content-Type: application/json" \
  -d '{"actualValue": 45.5, "period": "2026-10-01"}' \
  "https://stormbpmn.com/public-api/v1/processes/94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9/metrics/7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001"
```

### Ответ (write-only квитанция)

Ответ подтверждает запись и намеренно **не содержит** `plannedValue`, `delta` и `comment`:

```json
{
    "status": "UPDATED",
    "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
    "fieldId": "7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001",
    "period": "2026-10-01",
    "revision": "2026-12-27T14:20:05.123456"
}
```

-   **`status`** — `CREATED` (если запись за этот процесс/период создана впервые) или `UPDATED` (если обновлена существующая).
-   **`period`** — первый день записанного периода или `null` для непериодической метрики.
-   **`revision`** — метка времени сохранённой версии значения.
-   **Сохранение плана и комментария:** существующие план и комментарий процесса (или конкретного периода) не изменяются и не затираются; наследуемый план прошлого периода в новый период не копируется.

---

## Пакетная запись фактов KPI

Позволяет отправить от **1 до 100** фактических значений за один HTTP-запрос.

**Путь:** `POST /public-api/v1/metrics/batch`

**Скоуп:** `metrics.write`

### Тело запроса

JSON-массив объектов (от 1 до 100 элементов; пустой массив или больше 100 строк вернут `400 PUBLIC_API_INVALID_BATCH`):

```bash
curl -s -X POST \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "Idempotency-Key: kpi-batch-2026-10" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
      "fieldId": "7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001",
      "actualValue": 45.5,
      "period": "2026-10-01"
    },
    {
      "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
      "fieldId": "2d88f1c0-4a12-49e0-9f11-8e7a6c5d4321",
      "actualValue": 99.2
    }
  ]' \
  "https://stormbpmn.com/public-api/v1/metrics/batch"
```

### Ответ (построчная изоляция)

Каждая строка пакета выполняется в отдельной транзакции: ошибка в одной строке (например, запрещённая пара или неверная дата периода) **не отменяет запись остальных строк**. Сервер возвращает `200 OK` с массивом квитанций в исходном порядке:

```json
[
    {
        "status": "UPDATED",
        "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
        "fieldId": "7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001",
        "period": "2026-10-01",
        "revision": "2026-12-27T14:21:10.004120",
        "index": 0
    },
    {
        "status": "ERROR",
        "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
        "fieldId": "2d88f1c0-4a12-49e0-9f11-8e7a6c5d4321",
        "period": null,
        "index": 1,
        "errorCode": "PUBLIC_API_METRIC_DENIED",
        "message": "Пара процесс и показатель недоступна ключу"
    }
]
```

Поля элемента ответа:

-   `index` — порядковый номер строки в запросе (с `0`).
-   `status` — `CREATED`, `UPDATED` или `ERROR`.
-   `revision` — время записи (при `CREATED`/`UPDATED`).
-   `errorCode`, `message` — код и описание ошибки (при `ERROR`). Плановые значения и комментарии в ответе не возвращаются.

---

## Запись по API-имени метрики (v1)

**Путь:** `POST /public-api/v1/processes/metrics`

**Скоуп:** `metrics.write` (для изменения плана/комментария ключом `TEAM_API` дополнительно требуется `metrics.read`)

Метод позволяет обновлять метрику по её `metricName` (полю «API Name» в настройках пользовательского поля). Метрика должна быть предварительно создана в интерфейсе Storm.

### Поведение для разных типов ключей

| Тип ключа | План и комментарий в запросе | Что возвращается в ответе | Архивные процессы |
| --------- | ---------------------------- | ------------------------- | ----------------- |
| **`TEAM_API` без `metrics.read`** *(write-only)* | Запрещены: передача `metricPlanValue` или `comment` вернёт `403 PUBLIC_API_METRIC_FACT_ONLY` (`meta.requiredScope: "metrics.read"`). Существующие план и комментарий в БД сохраняются | Только факт: `metricPlanValue`, `delta` и `comment` всегда `null` | Недоступны (`404 PUBLIC_API_RESOURCE_UNAVAILABLE`) |
| **`TEAM_API` с `metrics.write` + `metrics.read`** | Разрешены: обновляются по правилам метода | Полный ответ (`metricValue`, `metricPlanValue`, `delta`, `comment`) | Недоступны (`404 PUBLIC_API_RESOURCE_UNAVAILABLE`) |
| **`LEGACY`** | Разрешены (прежнее поведение) | Полный ответ | Доступны для совместимости |

Если у ключа `TEAM_API` заданы ограничения `metricScopes`, то для `POST /public-api/v1/processes/metrics` любое имя метрики вне разрешённого списка (включая несуществующее или не являющееся метрикой) возвращает `403 PUBLIC_API_METRIC_DENIED`.

### Структура запроса

```json
{
    "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
    "metricName": "avg_execution_time",
    "metricValue": 45.5,
    "metricPlanValue": 30.0,
    "comment": "Значение за январь 2025"
}
```

### Параметры запроса

| Поле                | Тип        | Обязательное | Описание                                                                                                   |
| ------------------- | ---------- | ------------ | ---------------------------------------------------------------------------------------------------------- |
| **processId**       | `UUID`     | ✅           | Идентификатор карточки процесса в реестре процессов (не модели)                                            |
| **metricName**      | `string`   | ✅           | API-имя метрики: поле «API Name» в настройках пользовательского поля, а не его название                    |
| **metricValue**     | `number`   | 📄 *(✅ для write-only)* | Фактическое значение метрики                                                                               |
| **metricPlanValue** | `number`   | 📄           | Плановое значение метрики (для `TEAM_API` требует `metrics.read`)                                          |
| **comment**         | `string`   | 📄           | Комментарий к значению (для `TEAM_API` требует `metrics.read`)                                             |
| **period**          | `date`     | 📄           | Только у метрики с периодичностью: первый день периода (`YYYY-MM-DD`), см. [ниже](#метрика-с-периодичностью) |
| **metricDate**      | `datetime` | 📄           | Не используется: сервер не сохраняет это поле, период им не задаётся                                       |

### Структура ответа

Для ключа с правом чтения (`TEAM_API` с `metrics.read` или `LEGACY`):

```json
{
    "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
    "metricName": "avg_execution_time",
    "metricValue": 45.5,
    "metricPlanValue": 30.0,
    "delta": 15.5,
    "comment": "Значение за январь 2025",
    "metricDate": null,
    "period": null
}
```

Для write-only ключа `TEAM_API` (только `metrics.write`) поля `metricPlanValue`, `delta` и `comment` в ответе равны `null`.

### Метрика с периодичностью

У метрики может быть задана периодичность: неделя, месяц, квартал или год. Тогда план, факт и комментарий хранятся за каждый период отдельно, и запрос записывает значение одного периода.

- **Какой период.** `period` — первый день периода: у недели понедельник, у месяца первое число, у квартала 1 января, 1 апреля, 1 июля или 1 октября, у года 1 января. Без `period` значение пишется в текущий период по московскому времени.
- **Обновление периода.** В `PATCH /processes/{id}/metrics/{fieldId}`, `POST /metrics/batch` и write-only режиме `POST /processes/metrics` обновляется только факт, а сохранённые план и комментарий периода остаются нетронутыми. При полной записи (`LEGACY` или `TEAM_API` с `metrics.read`) через `POST /processes/metrics` поля периода заменяются целиком.
- **План переносится.** Если у периода нет своего плана, при чтении действует план ближайшего прошлого периода (`plannedInherited: true` в `GET /processes/{id}/metrics`).
- **Будущие периоды.** Факт за будущий период записать нельзя; в будущий период можно записать только план (при полной записи через `POST /processes/metrics`).
- **Что видно в интерфейсе.** В карточке процесса, реестре и выгрузке у такой метрики показан факт последнего периода, где он есть, и план этого же периода.

Пример — факт и план месячной метрики за октябрь 2026:

```json
{
    "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
    "metricName": "avg_execution_time",
    "metricValue": 45.5,
    "metricPlanValue": 30.0,
    "period": "2026-10-01"
}
```

В ответе — значение этого периода и `"period": "2026-10-01"`.

---

## Коды ошибок

| Статус | `code` | Когда возникает |
| ------ | ------ | --------------- |
| `400` | `PUBLIC_API_INVALID_FACT` | Не передано или некорректно `actualValue` / `metricValue`, передан `period` для непериодической метрики, указана не начальная дата периода или будущий период |
| `400` | `PUBLIC_API_INVALID_BATCH` | В `POST /metrics/batch` передан пустой массив или больше 100 строк |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | Не хватает скоупа `metrics.read` или `metrics.write` (указан в `meta.requiredScope`) |
| `403` | `PUBLIC_API_METRIC_DENIED` | Пара `(processId, fieldId)` не входит в `metricScopes` ключа |
| `403` | `PUBLIC_API_METRIC_FACT_ONLY` | Ключ `TEAM_API` без `metrics.read` передал `metricPlanValue` или `comment` в `POST /processes/metrics` |
| `404` | `PUBLIC_API_RESOURCE_UNAVAILABLE` | Процесс или поле-метрика не найдены, удалены либо принадлежат другой команде |
| `409` | `IDEMPOTENCY_CONFLICT` | Повтор `Idempotency-Key` с другим телом запроса или другим ключом |

::: tip Сценарии использования
- **Поток фактов из BI и DWH**: выдайте ключ с пресетом `kpi_write` (`metrics.write`), ограничьте `metricScopes` и отправляйте данные пакетами до 100 строк через `POST /public-api/v1/metrics/batch` с `Idempotency-Key`.
- **Интеграция с BPMS**: автоматическая выгрузка времени исполнения и SLA из систем исполнения процессов (Camunda, Activiti и др.) через `PATCH /public-api/v1/processes/{id}/metrics/{fieldId}`.
- **Дашборды руководства**: чтение план/факт рядов по периодам через `GET /public-api/v1/processes/{id}/metrics` со скоупом `metrics.read`.
:::

---
