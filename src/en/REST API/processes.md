---
title: "Process registry"
order: 5
source_hash: e74eaf0cf13829ca
---

[[toc]]

# Process registry {#реестр-процессов}

Read-only methods for team process cards and registry folders. General rules (`X-Api-Key` authorization, `X-Request-Id`, rate limits, and error codes) are described in the [REST API overview](./README.md).

| Method | Required scope | Purpose |
| ------ | -------------- | ------- |
| `GET /public-api/v1/processes` | `processes.read` | Paginated list of active team processes with folder and search filters |
| `GET /public-api/v1/processes/{id}` | `processes.read` | Single process card |
| `GET /public-api/v1/processes/folders` | `processes.read` | Team process registry folders |

::: warning Not available to Legacy keys
The `processes.read` scope belongs to Wave 2 of the Public REST API and is not granted to the Legacy team key (`LEGACY`). Calling these endpoints with a `LEGACY` key returns `403 PUBLIC_API_INSUFFICIENT_SCOPE` (`meta.requiredScope: "processes.read"`). Issue a team key with `processes.read`.
:::

---

## Process list {#список-процессов}

**Path:** `GET /public-api/v1/processes`

**Scope:** `processes.read`

Returns only active (non-deleted) processes belonging to the key's team.

### Query parameters {#query-параметры}

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| **folderId** | `UUID` | 📄 | Filter by registry folder (returns processes linked to that folder) |
| **search** | `string` | 📄 | Case-insensitive substring match against `shortName` and `fullName` |
| **page** | `number` | 📄 | 0-based page number (default `0`) |
| **size** | `number` | 📄 | Page size: default `20`, max `100` (larger values are capped at `100`) |
| **sort** | `string` | 📄 | Sort order: only `id` is allowed (`id,asc` or `id,desc`). Any other field returns `400 SORT_FIELD_INVALID` |

### Request example {#пример-запроса}

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "X-Request-Id: registry-sync-01" \
  "https://stormbpmn.com/public-api/v1/processes?search=contract&page=0&size=50"
```

### Response structure {#структура-ответа}

```json
{
    "content": [
        {
            "id": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
            "shortName": "Contract approval",
            "fullName": "Commercial contract review and sign-off process",
            "description": "<p>Covers terms review, legal sign-off, and execution.</p>",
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

| Field | Type | Description |
| ----- | ---- | ----------- |
| **id** | `UUID` | Process card identifier; also used in [Process metrics](./metrics.md) endpoints |
| **shortName** | `string` | Short process name |
| **fullName** | `string \| null` | Full process name |
| **description** | `string \| null` | Process description |
| **updatedOn** | `datetime` | Last update timestamp |

To iterate through the entire registry, increment `page` until `last` is `true`.

---

## Process card by ID {#карточка-процесса-по-id}

**Path:** `GET /public-api/v1/processes/{id}`

**Scope:** `processes.read`

### Path parameters {#параметры-пути}

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| **id** | `UUID` | ✅ | Process card identifier |

### Request example {#пример-запроса-1}

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/processes/94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9"
```

### Response structure {#структура-ответа-1}

Returns an object in the same shape as an element of `content` (`id`, `shortName`, `fullName`, `description`, `updatedOn`).

If the process is not found, deleted (archived), or belongs to another team, the server returns `404` with `"code": "PUBLIC_API_RESOURCE_UNAVAILABLE"`.

---

## Process registry folders {#папки-реестра-процессов}

**Path:** `GET /public-api/v1/processes/folders`

**Scope:** `processes.read`

Returns a flat list of all team registry folders (unpaginated). Reconstruct the tree on the client side using `parentId` → `id`.

### Request example {#пример-запроса-2}

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/processes/folders"
```

### Response structure {#структура-ответа-2}

```json
[
    {
        "id": "1c4a9e80-7b32-4e1a-9f55-0a1b2c3d4e5f",
        "name": "Core processes",
        "parentId": null
    },
    {
        "id": "2d5b0f91-8c43-4f2b-8a66-1b2c3d4e5f60",
        "name": "Sales and contracts",
        "parentId": "1c4a9e80-7b32-4e1a-9f55-0a1b2c3d4e5f"
    }
]
```

| Field | Type | Description |
| ----- | ---- | ----------- |
| **id** | `UUID` | Folder identifier (can be passed as `folderId` to `GET /public-api/v1/processes`) |
| **name** | `string` | Folder name |
| **parentId** | `UUID \| null` | Parent folder identifier, or `null` for root folders |

---

## Error codes {#коды-ошибок}

| Status | `code` | When it occurs |
| ------ | ------ | -------------- |
| `400` | `SORT_FIELD_INVALID` | `sort` specifies a field other than `id` |
| `401` | `API_KEY_MISSING` / `API_KEY_INVALID` / `PUBLIC_API_MCP_KEY` | Missing or invalid key, or an MCP key (`sk_storm_...`) was supplied |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | Key lacks the `processes.read` scope (reported in `meta.requiredScope`) |
| `404` | `PUBLIC_API_RESOURCE_UNAVAILABLE` | Process not found, deleted, or belongs to another team |
| `429` | `PLAN_LIMIT` | Cloud request rate exceeded; wait per `Retry-After` |

---
