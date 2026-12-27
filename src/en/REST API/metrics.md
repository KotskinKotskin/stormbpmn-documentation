---
title: "Process metrics"
order: 2
source_hash: 5c28ed835605ed28
---

[[toc]]

# Process metrics {#метрики-процессов}

Reading and writing process KPI metrics via the REST API. General rules (`X-Api-Key` authorization, scopes, `Idempotency-Key`, `X-Request-Id`, rate limits) are covered in the [REST API overview](./README.md). Obtain process identifiers (`processId`) via the [Process registry](./processes.md).

| Method | Required scope | Purpose |
| ------ | -------------- | ------- |
| `GET /public-api/v1/processes/{id}/metrics` | `metrics.read` | Read populated process KPIs and periodic series |
| `PATCH /public-api/v1/processes/{id}/metrics/{fieldId}` | `metrics.write` | Clean write-only actual value update without overwriting plan or comment |
| `POST /public-api/v1/metrics/batch` | `metrics.write` | Batch ingestion of KPI actuals (1–100 rows per request, per-row statuses) |
| `POST /public-api/v1/processes/metrics` | `metrics.write` *(+ `metrics.read` for plan/comment on `TEAM_API`)* | Update a metric by its `metricName` (field API Name) |

---

## Restricting a key by KPI pairs and source audit {#ограничение-ключа-по-парам-kpi-и-аудит-источника}

When issuing a `TEAM_API` key, an administrator can restrict access to specific `(processId, fieldId)` pairs via `metricScopes` (inspect active restrictions with [`GET /public-api/v1/whoami`](./README.md#передача-ключа-и-проверка-через-whoami)):

-   **Empty `metricScopes`** — the key can access all team processes and metrics.
-   **Non-empty `metricScopes`** — `GET /processes/{id}/metrics` returns only allowed pairs; writing to any other pair returns `403 PUBLIC_API_METRIC_DENIED`. Deleting a process or metric field never widens a restricted key's scope.
-   **KPI history source tracking:** every write via the REST API records `integration_id` and `key_prefix` in KPI value history so you can see which integration reported each actual value.

---

## Reading process metrics {#чтение-метрик-процесса}

**Path:** `GET /public-api/v1/processes/{id}/metrics`

**Scope:** `metrics.read`

::: warning Not available to Legacy keys
The `metrics.read` scope is not granted to the Legacy team key (`LEGACY`). Calling this endpoint with a `LEGACY` key returns `403 PUBLIC_API_INSUFFICIENT_SCOPE`.
:::

### Path parameters {#параметры-пути}

| Parameter | Type   | Required | Description                            |
| --------- | ------ | -------- | -------------------------------------- |
| **id**    | `UUID` | ✅       | Process card identifier in the registry|

### Request example {#пример-запроса}

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/processes/94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9/metrics"
```

### Response structure {#структура-ответа}

Returns an array of populated KPI metrics for the process (filtered to allowed `metricScopes` pairs if configured on the key):

```json
[
    {
        "fieldId": "7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001",
        "name": "Average execution time",
        "actualValue": 45.5,
        "plannedValue": 30.0,
        "comment": "Imported from ERP",
        "metricPeriod": "MONTH",
        "periods": [
            {
                "periodStart": "2026-10-01",
                "actualValue": 45.5,
                "plannedValue": 30.0,
                "plannedInherited": false,
                "delta": -15.5,
                "comment": "Imported from ERP",
                "updatedOn": "2026-10-31T18:10:00",
                "updatedBy": "admin@company.ru"
            }
        ]
    }
]
```

| Field | Type | Description |
| ----- | ---- | ----------- |
| **fieldId** | `UUID` | Metric custom field identifier |
| **name** | `string \| null` | Display name of the metric |
| **actualValue**, **plannedValue** | `number \| null` | Current actual and planned values |
| **comment** | `string \| null` | Comment on the value |
| **metricPeriod** | `enum \| null` | Periodicity: `WEEK`, `MONTH`, `QUARTER`, `YEAR`, or `null` for non-periodic metrics |
| **periods** | `object[]` | Time series by period (empty for non-periodic metrics) |
| **periods[].periodStart** | `date` | First day of the period (`YYYY-MM-DD`) |
| **periods[].actualValue**, **plannedValue** | `number \| null` | Actual and planned values for the period (explicit or carried over) |
| **periods[].plannedInherited** | `boolean` | `true` when the plan is carried over from the nearest past period |
| **periods[].delta** | `number \| null` | Deviation from plan accounting for metric direction (greater than zero means better than plan) |
| **periods[].comment**, **updatedOn**, **updatedBy** | `string \| null`, `datetime \| null` | Period comment, timestamp, and author |

If the process is not found, deleted, or belongs to another team, the server returns `404 PUBLIC_API_RESOURCE_UNAVAILABLE`.

---

## Clean write-only KPI fact update {#чистая-запись-факта-kpi-write-only}

Recommended endpoint for automated feeds from BI, ERP, and BPMS: the integration writes only the actual value without seeing or overwriting owner-maintained plans and comments.

**Path:** `PATCH /public-api/v1/processes/{id}/metrics/{fieldId}`

**Scope:** `metrics.write`

### Path parameters {#параметры-пути-1}

| Parameter   | Type   | Required | Description                                |
| ----------- | ------ | -------- | ------------------------------------------ |
| **id**      | `UUID` | ✅       | Process card identifier in the registry    |
| **fieldId** | `UUID` | ✅       | Metric custom field ID (`type=METRIC`)     |

### Request body {#тело-запроса}

| Field           | Type     | Required | Description                                                                                  |
| --------------- | -------- | -------- | -------------------------------------------------------------------------------------------- |
| **actualValue** | `number` | ✅       | Finite numeric actual value                                                                  |
| **period**      | `date`   | 📄       | Periodic metrics only: first day of the period (`YYYY-MM-DD`), not in the future. If omitted, uses the current period in Moscow time |

```bash
curl -s -X PATCH \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "Idempotency-Key: kpi-2026-10-avg-time" \
  -H "Content-Type: application/json" \
  -d '{"actualValue": 45.5, "period": "2026-10-01"}' \
  "https://stormbpmn.com/public-api/v1/processes/94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9/metrics/7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001"
```

### Response (write-only receipt) {#ответ-write-only-квитанция}

The receipt confirms the write and intentionally **omits** `plannedValue`, `delta`, and `comment`:

```json
{
    "status": "UPDATED",
    "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
    "fieldId": "7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001",
    "period": "2026-10-01",
    "revision": "2026-12-27T14:20:05.123456"
}
```

-   **`status`** — `CREATED` (first write for this process/period) or `UPDATED` (existing record updated).
-   **`period`** — first day of the written period, or `null` for a non-periodic metric.
-   **`revision`** — timestamp of the saved value revision.
-   **Plan and comment preservation:** existing plan and comment values on the process (or period) are preserved untouched; inherited plans from prior periods are not materialized into new periods.

---

## Batch KPI fact ingestion {#пакетная-запись-фактов-kpi}

Writes **1 to 100** KPI actuals in a single HTTP request.

**Path:** `POST /public-api/v1/metrics/batch`

**Scope:** `metrics.write`

### Request body {#тело-запроса-1}

A JSON array of 1 to 100 objects (an empty array or more than 100 rows returns `400 PUBLIC_API_INVALID_BATCH`):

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

### Response (per-row isolation) {#ответ-построчная-изоляция}

Each row runs in its own transaction: an error on one row (such as a denied pair or invalid period start) **does not roll back the other rows**. The server returns `200 OK` with an array of receipts in input order:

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
        "message": "Process and metric pair not allowed"
    }
]
```

Receipt fields:

-   `index` — 0-based row index from the request.
-   `status` — `CREATED`, `UPDATED`, or `ERROR`.
-   `revision` — write timestamp (for `CREATED`/`UPDATED`).
-   `errorCode`, `message` — error code and description (for `ERROR`). Planned values and comments are never returned.

---

## Writing by metric API name (v1) {#запись-по-api-имени-метрики-v1}

**Path:** `POST /public-api/v1/processes/metrics`

**Scope:** `metrics.write` (updating plan/comment with a `TEAM_API` key additionally requires `metrics.read`)

Updates a metric by its `metricName` (the "API Name" field in custom field settings). The metric field must already exist in Storm.

### Behavior by key type {#поведение-для-разных-типов-ключеи}

| Key type | Plan and comment in request | Response payload | Archived processes |
| -------- | --------------------------- | ---------------- | ------------------ |
| **`TEAM_API` without `metrics.read`** *(write-only)* | Forbidden: passing `metricPlanValue` or `comment` returns `403 PUBLIC_API_METRIC_FACT_ONLY` (`meta.requiredScope: "metrics.read"`). Stored plan and comment remain untouched | Fact only: `metricPlanValue`, `delta`, and `comment` are always `null` | Unavailable (`404 PUBLIC_API_RESOURCE_UNAVAILABLE`) |
| **`TEAM_API` with `metrics.write` + `metrics.read`** | Allowed: updated as requested | Full response (`metricValue`, `metricPlanValue`, `delta`, `comment`) | Unavailable (`404 PUBLIC_API_RESOURCE_UNAVAILABLE`) |
| **`LEGACY`** | Allowed (previous behavior) | Full response | Allowed for compatibility |

When `metricScopes` is configured on a `TEAM_API` key, any `metricName` outside the allowed list (including nonexistent or non-metric fields) returns `403 PUBLIC_API_METRIC_DENIED`.

### Request structure {#структура-запроса}

```json
{
    "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
    "metricName": "avg_execution_time",
    "metricValue": 45.5,
    "metricPlanValue": 30.0,
    "comment": "Value for January 2025"
}
```

### Request parameters {#параметры-запроса}

| Field               | Type       | Required                    | Description                                                                                             |
| ------------------- | ---------- | --------------------------- | ------------------------------------------------------------------------------------------------------- |
| **processId**       | `UUID`     | ✅                          | Identifier of the process card in the registry (not the diagram)                                        |
| **metricName**      | `string`   | ✅                          | Metric API name ("API Name" in custom field settings, not the display label)                            |
| **metricValue**     | `number`   | 📄 *(✅ for write-only)*     | Actual metric value                                                                                     |
| **metricPlanValue** | `number`   | 📄                          | Planned metric value (requires `metrics.read` for `TEAM_API`)                                           |
| **comment**         | `string`   | 📄                          | Comment on the value (requires `metrics.read` for `TEAM_API`)                                           |
| **period**          | `date`     | 📄                          | Periodic metrics only: first day of the period (`YYYY-MM-DD`), see [below](#метрика-с-периодичностью)   |
| **metricDate**      | `datetime` | 📄                          | Unused: ignored by the server and does not set the period                                               |

### Response structure {#структура-ответа-1}

For keys with read access (`TEAM_API` with `metrics.read`, or `LEGACY`):

```json
{
    "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
    "metricName": "avg_execution_time",
    "metricValue": 45.5,
    "metricPlanValue": 30.0,
    "delta": 15.5,
    "comment": "Value for January 2025",
    "metricDate": null,
    "period": null
}
```

For write-only `TEAM_API` keys (`metrics.write` only), `metricPlanValue`, `delta`, and `comment` are returned as `null`.

### Periodic metrics {#метрика-с-периодичностью}

A metric can have a period: week, month, quarter, or year. Its plan, actual value, and comment are stored separately per period, and each write targets one period.

- **Which period.** `period` is the first day of the period: Monday for a week, the 1st for a month, January 1 / April 1 / July 1 / October 1 for a quarter, January 1 for a year. Without `period`, the value is written to the current period in Moscow time.
- **Updating a period.** `PATCH /processes/{id}/metrics/{fieldId}`, `POST /metrics/batch`, and write-only mode on `POST /processes/metrics` update only the actual value while keeping the period's stored plan and comment intact. Full writes (`LEGACY` or `TEAM_API` with `metrics.read`) via `POST /processes/metrics` replace all period fields.
- **Plan carry-over.** If a period has no explicit plan, reads use the plan from the nearest past period (`plannedInherited: true` in `GET /processes/{id}/metrics`).
- **Future periods.** Actual values cannot be written for future periods; only plans can be written to future periods (via full `POST /processes/metrics`).
- **UI display.** The process card, registry, and exports show the actual value of the latest period that has one, together with that period's plan.

Example — actual and plan for a monthly metric for October 2026:

```json
{
    "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
    "metricName": "avg_execution_time",
    "metricValue": 45.5,
    "metricPlanValue": 30.0,
    "period": "2026-10-01"
}
```

The response returns that period's values and `"period": "2026-10-01"`.

---

## Error codes {#коды-ошибок}

| Status | `code` | When it occurs |
| ------ | ------ | -------------- |
| `400` | `PUBLIC_API_INVALID_FACT` | Missing or non-finite `actualValue`/`metricValue`, `period` passed for a non-periodic metric, non-start period date, or future period |
| `400` | `PUBLIC_API_INVALID_BATCH` | `POST /metrics/batch` received an empty array or more than 100 rows |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | Missing `metrics.read` or `metrics.write` scope (reported in `meta.requiredScope`) |
| `403` | `PUBLIC_API_METRIC_DENIED` | `(processId, fieldId)` pair is not in the key's `metricScopes` |
| `403` | `PUBLIC_API_METRIC_FACT_ONLY` | A `TEAM_API` key without `metrics.read` passed `metricPlanValue` or `comment` to `POST /processes/metrics` |
| `404` | `PUBLIC_API_RESOURCE_UNAVAILABLE` | Process or metric field not found, deleted, or belongs to another team |
| `409` | `IDEMPOTENCY_CONFLICT` | `Idempotency-Key` reused with a different payload or different key |

::: tip Use cases
- **BI / DWH fact feeds**: issue a key with the `kpi_write` preset (`metrics.write`), restrict `metricScopes`, and push up to 100 rows per call to `POST /public-api/v1/metrics/batch` with `Idempotency-Key`.
- **BPMS integration**: push execution time and SLA actuals from workflow engines (Camunda, Activiti, etc.) via `PATCH /public-api/v1/processes/{id}/metrics/{fieldId}`.
- **Executive dashboards**: read periodic plan/actual series via `GET /public-api/v1/processes/{id}/metrics` with `metrics.read`.
:::

---
