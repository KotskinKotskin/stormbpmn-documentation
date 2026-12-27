---
dir:
  order: 7
  link: true
  text: 7. REST API
  collapsible: true
index: true
order: 7
source_hash: 2dce0186597631cd
---

[[toc]]

# REST API {#rest-api}

Storm provides a Public REST API for integrating with enterprise systems: uploading and reading BPMN diagrams, syncing org structures, managing architecture elements, reading the process registry, streaming actual KPI values, and exporting knowledge base articles to corporate RAG pipelines. The API operates over HTTP with JSON serialization.

::: warning Limits by plan
In the cloud at stormbpmn.com the API is available on the Team and Business plans and is rate limited. Enterprise (on your own servers) has no rate limits. See [Limits by plan](#ограничения-по-тарифам).
:::

Base prefix for all v1 endpoints — `/public-api/v1`:

-   in the cloud: `https://stormbpmn.com/public-api/v1/...`
-   in Enterprise: `https://<your Storm address>/public-api/v1/...`

---

## Interactive documentation and OpenAPI 3.1 {#интерактивная-документация-и-openapi-3-1}

Every Storm server exposes an interactive playground and the OpenAPI 3.1.0 specification:

| Endpoint | Purpose |
| -------- | ------- |
| `GET /public-api/docs` | Canonical link to the interactive documentation and playground (`302` redirect to `/app/api-docs`, the built-in Scalar UI inside Storm; also accessible under **Team Settings → REST API → Documentation**) |
| `GET /public-api/openapi.json` | OpenAPI 3.1.0 specification in JSON format (`Cache-Control: no-cache`) |
| `GET /public-api/openapi.yaml` | OpenAPI 3.1.0 specification in YAML format (`Cache-Control: no-cache`) |

All three endpoints are public: they require neither a JWT session nor an `X-Api-Key` header, do not count toward rate limits, and work **100% offline** in Enterprise without internet access. Import `/public-api/openapi.json` or `/public-api/openapi.yaml` directly into Postman, Insomnia, or SDK generators, and open `/public-api/docs` to test requests interactively.

::: info Static OpenAPI specification coverage
The initial static OpenAPI specification (`/public-api/openapi.json` and `/public-api/openapi.yaml`) covers the **44 Wave 1 operations** (43 scoped routes plus `GET /public-api/v1/whoami`). The 9 new Wave 2 routes are being added to the static specification in a follow-up update.
:::

---

## Authorization and REST API keys {#авторизация}

### Team REST API multi-keys {#командные-мультиключи-rest-api}

A REST API key belongs to a team rather than an individual user. Only a **team administrator** can issue, rotate, or revoke keys (non-administrators receive `403 PUBLIC_API_ADMIN_ONLY`).

1. Open **Team Settings** → **REST API** → **Keys** tab (the adjacent **Documentation** tab opens the built-in Scalar playground at `/app/api-docs`).
2. Start creating a key and configure its settings:
   - **Name** — 1 to 255 characters (after trimming).
   - **Responsible member** — an active team member.
   - **Permissions (scopes)** — pick a preset or select scopes manually.
   - **Expiration** — **30, 90, or 365 days**.
   - **KPI restrictions** *(optional)* — allowed `(processId, fieldId)` pairs for keys with metrics permissions.
3. Copy the key secret and store it in your secrets vault or integration environment variables.

The prefix of a new team key (`kind: "TEAM_API"`) depends on the deployment:

-   in Enterprise (with an active license): `st_ent_...`
-   in the cloud: `st_live_...`

The full secret is shown **once** upon issuance or rotation (the response is sent with `Cache-Control: no-store`). Storm stores only the SHA-256 hash and the first 16 characters (`keyPrefix`) for display in the UI and audit logs.

-   **Key limit:** up to **50 active** `TEAM_API` keys per team (`400 PUBLIC_API_KEY_LIMIT` when exceeded).
-   **Explicit rotation:** issues a new key (`keyId`) with the same `integrationId`, immediately revokes the previous key, and links it via `replacedById`. Rotating an active key is allowed even when the team is at the 50-key limit.
-   **Instant revocation:** a revoked key stops working immediately without waiting for cache expiration.

::: warning REST API keys and personal MCP keys are different keys
Personal MCP keys are created in **Profile** → **MCP keys** and start with `sk_storm_`. They **do not work** for the Public REST API — the server rejects them with `401` and `"code": "PUBLIC_API_MCP_KEY"`.
:::

### Legacy team key {#старыи-ключ-команды-legacy}

If your team previously used the single API key from General settings, it continues to work in compatibility mode (`kind: "LEGACY"`, `keyPrefix: "legacy"`, `expiresAt: null`):

-   **Frozen scope snapshot:** the Legacy key keeps the **9 Wave 1 scopes** (43 routes) and **does not automatically inherit** the 4 new Wave 2 scopes (`processes.read`, `metrics.read`, `wiki.read`, `diagrams.delete`). Because `metrics.write` is already included in the Legacy snapshot, the new KPI fact write routes (`PATCH /public-api/v1/processes/{id}/metrics/{fieldId}` and `POST /public-api/v1/metrics/batch`) are also available to a Legacy key; `403 PUBLIC_API_INSUFFICIENT_SCOPE` is returned specifically on routes requiring the 4 new scopes (`processes.read`, `metrics.read`, `wiki.read`, `diagrams.delete`).
-   **Personal (solo) models:** accessible only with the Legacy key. New `TEAM_API` keys operate strictly on team resources.
-   **Migrating to multi-keys:** in **Team Settings → REST API → Keys**, replace the Legacy key with scoped keys and revoke the old key. Once revoked, the Legacy key hash is added to the revocation list and cannot be restored.

### Passing the key and checking with `whoami` {#передача-ключа-и-проверка-через-whoami}

Pass the key in the `X-Api-Key` HTTP header on every `/public-api/v1/**` request:

| Parameter        | Value              | Description                                                               |
| ---------------- | ------------------ | ------------------------------------------------------------------------- |
| **Header**       | `X-Api-Key`        | Required on every `/public-api/v1/**` request                             |
| **Permissions**  | Scoped to the key  | Actions run on behalf of a team administrator within the granted scopes   |
| **Security**     | Confidential       | Keep in a secrets vault; never put in URLs or logs                        |

Requests run on behalf of a team administrator: the team creator if they are still an administrator, otherwise always the same other administrator. The API exposes team resources accessible to that administrator and records them as the author in version history.

To verify a key, its scopes, expiration date, and metric restrictions, call **`GET /public-api/v1/whoami`**. No separate scope is needed — any valid REST API key (`TEAM_API` or `LEGACY`) is accepted.

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/whoami"
```

Example response:

```json
{
    "teamId": "3a7f2c10-9c4b-4c72-9d81-2f4b8e6a1100",
    "teamName": "Operations",
    "integrationId": "8f2a9c40-51d3-4b88-b67e-1c9d0e4f2211",
    "keyId": "c1e4a720-7b21-4d55-8a03-9f6e2d1b3322",
    "keyName": "BI KPI Sync",
    "keyPrefix": "st_ent_9f2c4a81e",
    "kind": "TEAM_API",
    "scopes": ["metrics.write", "processes.read"],
    "responsibleUserId": 1042,
    "expiresAt": "2027-03-27T12:00:00",
    "lastUsedAt": "2026-12-27T11:55:10",
    "createdOn": "2026-12-27T12:00:00",
    "revokedAt": null,
    "replacedById": null,
    "status": "ACTIVE",
    "responsibleUser": null,
    "metricScopes": [
        {
            "processId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
            "fieldId": "7c11e9a4-3b55-4f21-a8d0-6b4e1c2f9001"
        }
    ]
}
```

| Field | Type | Description |
| ----- | ---- | ----------- |
| **teamId**, **teamName** | `UUID`, `string` | Identifier and name of the key's team |
| **integrationId** | `UUID` | Stable integration identifier; **preserved across key rotations**. Equal to `teamId` for `LEGACY` |
| **keyId** | `UUID` | Identifier of this specific key; changes on rotation |
| **keyName**, **keyPrefix** | `string` | Key name and first 16 characters of the secret (`"legacy"` for `LEGACY`) |
| **kind** | `enum` | `TEAM_API` or `LEGACY` |
| **scopes** | `string[]` | Set of granted scopes |
| **responsibleUserId** | `number \| null` | ID of the responsible team member (`responsibleUser` personal details are omitted in `whoami`) |
| **expiresAt** | `datetime \| null` | Key expiration timestamp (`null` for `LEGACY`) |
| **lastUsedAt**, **createdOn**, **revokedAt** | `datetime \| null` | Timestamps for last use, creation, and revocation |
| **replacedById** | `UUID \| null` | ID of the replacement key if this key was rotated |
| **status** | `enum` | `ACTIVE`, `EXPIRED`, or `REVOKED` |
| **metricScopes** | `object[]` | Allowed `{processId, fieldId}` pairs for KPI metrics; an empty array `[]` means access to all team metrics |

---

## Scopes and presets {#скоупы-и-пресеты}

Every `/public-api/v1/**` endpoint (except `GET /public-api/v1/whoami`) requires exactly one scope. If the key lacks the required scope, the server returns `403` with `"code": "PUBLIC_API_INSUFFICIENT_SCOPE"` and the missing scope in `meta.requiredScope`.

### Scope catalog {#каталог-скоупов}

| Scope | Group | Grants access to | Available to Legacy |
| ----- | ----- | ---------------- | ------------------- |
| `org.read` | Org structure | Reading org units, positions, employees, and links (`GET /org-items*`, `/persons*`, `/org-item-edges*`, `/org-item-person-edges*`) | Yes |
| `org.write` | Org structure | Creating and updating org units, employees, and links (`POST`/`PUT`) | Yes |
| `org.delete` | Org structure | Deleting org units, employees, links, and assignments (`DELETE`) | Yes |
| `diagrams.read` | Models | Reading diagram lists and structures, including raw XML (`GET /diagrams*`, `/get-diagram-*`) | Yes |
| `diagrams.write` | Models | Uploading BPMN models and updating element descriptions (`POST /upload-diagrams`, `/element-description/...`) | Yes |
| `diagrams.delete` | Models | Soft-deleting a team diagram to the trash (`DELETE /diagrams/{id}`) | No |
| `catalog.read` | Catalogs | Reading roles, architecture elements, and custom asset types (`GET /roles*`, `/assets*`, `/asset-types`) | Yes |
| `catalog.write` | Catalogs | Creating and updating architecture elements (`POST /assets`) | Yes |
| `approvals.read` | Approvals | Reading approvals (`GET /approvals`) | Yes |
| `processes.read` | Registry | Reading process lists, process cards, and registry folders (`GET /processes`, `/processes/{id}`, `/processes/folders`) | No |
| `metrics.read` | Metrics | Reading periodic KPI values (`GET /processes/{id}/metrics`), and updating plans/comments in `POST /processes/metrics` | No |
| `metrics.write` | Metrics | Writing actual KPI values (`PATCH /processes/{id}/metrics/{fieldId}`, `POST /metrics/batch`, `POST /processes/metrics`) | Yes |
| `wiki.read` | Wiki | Reading published ordinary team knowledge base articles (`GET /wiki/pages`, `/wiki/pages/{id}`) | No |

### Presets {#готовые-пресеты}

Four presets are available in the key issuance screen:

| Preset code | Name | Default scopes | Optional scopes |
| ----------- | ---- | -------------- | --------------- |
| `models_read` | Read models and catalogs | `diagrams.read`, `catalog.read`, `org.read`, `approvals.read` | — |
| `org_sync` | Org structure sync | `org.read`, `org.write` | `org.delete` |
| `kpi_write` | Write KPI metrics | `metrics.write` | — |
| `full_v1` | Full v1 access | All 13 scopes in the v1 catalog | — |

---

## Cross-cutting headers {#сквозные-заголовки}

### Request tracing (`X-Request-Id`) {#трассировка-x-request-id}

Pass an `X-Request-Id` header on `/public-api/v1/**` calls to correlate integration logs with Storm audit and SIEM records:

-   **Format:** 1–64 characters matching `[A-Za-z0-9._-]{1,64}`.
-   If omitted, duplicated, or invalid, Storm generates a random UUID.
-   The effective ID is always echoed back in the `X-Request-Id` response header and written to the `requestId` field in audit logs (including for `400`/`401`/`403` denials).

### Idempotency (`Idempotency-Key`) {#идемпотентность-idempotency-key}

Mutating requests (`POST`, `PUT`, `PATCH`, `DELETE`) under `/public-api/v1/**` support the `Idempotency-Key` header:

-   **Format:** 1–128 characters matching `[A-Za-z0-9._-]{1,128}`. An invalid or duplicated header returns `400 IDEMPOTENCY_KEY_INVALID`.
-   **TTL:** 24 hours, scoped to `(team, Idempotency-Key, HTTP method, request path)`.
-   **Identical retry:** when the API key (or Legacy key generation), query string, and canonical JSON body (key order and whitespace are ignored) match, the server replays the stored HTTP status and response body with the **`Idempotency-Replayed: true`** header.
-   **Conflict (`409 IDEMPOTENCY_CONFLICT`):** returned if the same `Idempotency-Key` is reused within 24 hours on the same method and path with a different body/query, with a different API key (or a rotated Legacy key generation), or while the initial request is still running.
-   **Validation order:** `X-Api-Key`, scope checks, and rate limits run before replaying a stored response. Responses containing the raw `X-Api-Key` are never cached.

```bash
curl -i -X PATCH \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "X-Request-Id: erp-sync-20261227-01" \
  -H "Idempotency-Key: kpi-order-2026-12-01" \
  -H "Content-Type: application/json" \
  -d '{"actualValue": 45.5, "period": "2026-12-01"}' \
  "https://stormbpmn.com/public-api/v1/processes/$PROCESS_ID/metrics/$FIELD_ID"
```

---

## SIEM and request auditing {#siem-и-аудит-запросов}

Every `/public-api/v1/**` call is recorded by the Storm audit subsystem (see [Audit logging](/en/configure/security/audit-logging.md)): in the `audit_log` table (`database` / TimescaleDB channel), in `syslog` (with `resource: "public-api"`), and in `console`.

To protect confidential business data and credentials, Public API audit records store only safe metadata — **no request/response bodies, no query strings, and no raw API keys**:

| Audit field | Description |
| ----------- | ----------- |
| `method` | HTTP method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| `path` | Route template (for example `/public-api/v1/processes/{id}/metrics`), not the raw path with IDs |
| `status` | HTTP response status |
| `request.requestId` | Effective `X-Request-Id` value (client-supplied or generated UUID) |
| `request.teamId` | Team UUID (`null` for unrecognized keys) |
| `request.integration_id` | Stable integration UUID (preserved across key rotations; equals `teamId` for `LEGACY`) |
| `request.kind` | Key kind: `TEAM_API` or `LEGACY` |
| `request.key_prefix` | Visible key prefix (`st_ent_...` / `st_live_...`, 16 characters, or `"legacy"`) |

The `X-Api-Key` header and key-issuance responses containing secrets are scrubbed from HTTP logs and excluded from error tracking.

---

## Limits by plan {#ограничения-по-тарифам}

| Plan                           | API access | Request rate                    |
| ------------------------------ | ---------- | ------------------------------- |
| Personal                       | no         | —                               |
| Trial period                   | no         | —                               |
| Team                           | yes        | 1 request per second per team   |
| Business                       | yes        | 5 requests per second per team  |
| Enterprise (on your servers)   | yes        | unlimited                       |

The rate is counted per team: all keys belonging to the same team share one per-second limit. Other plan limits also apply to the API: for example, if the new models in a batch do not fit within the plan's model limit, the whole batch is rejected. The account is not blocked for exceeding the rate; retry after the delay.

### Error codes {#коды-ошибок}

Branch error handling by HTTP status and the `code` field in the response body.

| Status | `code` | When it occurs | What to do |
| ------ | ------ | -------------- | ---------- |
| `400` | `IDEMPOTENCY_KEY_INVALID` | Invalid or duplicated `Idempotency-Key` header | Use a string matching `[A-Za-z0-9._-]{1,128}` |
| `400` | `PUBLIC_API_INVALID_FACT` | Invalid KPI actual value or period | Check `actualValue` and `period` |
| `400` | `PUBLIC_API_INVALID_BATCH` | `POST /metrics/batch` received 0 or more than 100 rows | Split the batch into chunks of 1–100 rows |
| `400` | `SORT_FIELD_INVALID` | Field in `sort` is not in the allowlist | Use an allowed sort field |
| `400` | `FOLDER_FILTER_CONFLICT` | Both `folderId` and `withoutFolder=true` were passed | Keep only one filter |
| `400` | `LICENSE_INVALID` | Enterprise license is invalid | Check the server license |
| `401` | `API_KEY_MISSING` | Missing `X-Api-Key` header | Add the `X-Api-Key` header |
| `401` | `API_KEY_INVALID` | Key is invalid, expired, revoked, or rotated | Check key status in team settings or rotate it |
| `401` | `PUBLIC_API_MCP_KEY` | A personal MCP key (`sk_storm_...`) was passed | Issue a team REST API key (`st_ent_...` / `st_live_...`) |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | Key lacks the scope required for this route (`meta.requiredScope`) | Issue or rotate the key with the required scope |
| `403` | `PUBLIC_API_METRIC_DENIED` | The `(processId, fieldId)` pair is outside the key's `metricScopes` | Add the pair to the key settings |
| `403` | `PUBLIC_API_METRIC_FACT_ONLY` | A write-only key without `metrics.read` tried to modify plan or comment | Send only the actual value or add `metrics.read` |
| `403` | `PLAN_LIMIT` | Plan has no API access or model/asset quota is exhausted | Upgrade the plan or free up quota |
| `404` | `PUBLIC_API_RESOURCE_UNAVAILABLE` / `DIAGRAM_UNAVAILABLE_ID` / `ASSIGNEE_UNAVAILABLE_ID` / `ASSET_UNAVAILABLE_ID` | Resource not found in the key's team, deleted, or unavailable | Verify the UUID and team ownership |
| `409` | `IDEMPOTENCY_CONFLICT` | `Idempotency-Key` reused with a different body/query, different key/Legacy generation, or while the first call is in flight | Generate a new `Idempotency-Key` for a new change |
| `429` | `PLAN_LIMIT` | Cloud request rate limit exceeded | Wait for the seconds specified in `Retry-After` and retry |

Earlier versions of Storm returned status `400` for a missing or invalid key.

Example `403 PUBLIC_API_INSUFFICIENT_SCOPE` response:

```json
{
    "time": "2026-12-27T10:15:03.438+00:00",
    "message": "Forbidden",
    "details": "Required scope: processes.read",
    "code": "PUBLIC_API_INSUFFICIENT_SCOPE",
    "meta": {
        "requiredScope": "processes.read"
    }
}
```

Example `429` response:

```json
{
    "time": "2026-11-24T10:15:03.438+00:00",
    "message": "Too Many Requests",
    "details": "API request rate limit exceeded: at most 1 per second on your plan. Retry later or upgrade to Business",
    "code": "PLAN_LIMIT",
    "meta": null
}
```

---

## Reference sections {#разделы-справочника}

- **[Diagrams and architecture elements](./diagrams.md)** — uploading diagrams, soft-deleting to trash, architecture elements, listing/reading by ID, descriptions, approvals.
- **[Process metrics](./metrics.md)** — reading periodic KPIs, clean write-only fact updates, batch ingestion up to 100 rows, `metricScopes` restrictions, and v1 compatibility.
- **[Org structure](./org-structure.md)** — org units, positions, employees, relationships, and idempotent `by-external-id` sync.
- **[Reading diagrams and catalogs](./data-export.md)** — diagram structure as JSON and `?includeXml=true`, roles, architecture elements, export for RAG and LLM.
- **[Process registry](./processes.md)** — process list, process card, and registry folder tree (`processes.read`).
- **[Knowledge base (Wiki)](./wiki.md)** — exporting published team articles and their blocks for corporate RAG (`wiki.read`).

::: warning Changing architecture element types
Built-in architecture element types (except **Document** and **System**) are now classified as **Custom types**. This affects the format of API requests and data import rules.
:::

---

## Best practices {#лучшие-практики}

-   **Least privilege:** issue a dedicated key per integration (HR/AD, BI/KPI, CI/CD, RAG) with only the scopes it needs. Restrict KPI ingestion keys to specific `metricScopes` pairs.
-   **Secrets:** store keys in environment variables or a secrets manager, never in source code or logs.
-   **Retries and idempotency:** send `Idempotency-Key` on mutating requests so network retries never duplicate changes; honor `Retry-After` on `429`.
-   **Tracing:** pass `X-Request-Id` on every request for fast lookup in SIEM.
-   **Batches:** send up to 20 diagrams per `/upload-diagrams` call and up to 100 rows per `/metrics/batch` call; pause at least 1 second between requests on the Team plan.
-   **Responses:** read only the fields you need and tolerate new fields, as responses evolve over time.
-   **Rotation:** rotate keys before `expiresAt` using explicit replacement in team settings — `integrationId` remains continuous in audit logs.

::: tip CI/CD Integration
Integrate the API into deployment pipelines to automatically update BPMN diagrams after code changes using a dedicated key with the `diagrams.write` scope.
:::

---

## Related sections {#связанные-разделы}

-   **[Configuration](/en/configure/README.md)** — system configuration
-   **[Security](/en/configure/security/)** — security settings
-   **[Audit logging](/en/configure/security/audit-logging.md)** — audit log channels and SIEM integration
-   **[Support](/en/support/README.md)** — assistance with API issues
