---
title: "Knowledge base (Wiki)"
order: 6
source_hash: a4f3fd7ea60bad2f
---

[[toc]]

# Knowledge base (Wiki) {#база-знании-вики}

Read-only methods for exporting published team knowledge base articles into enterprise search, AI assistants, and corporate RAG pipelines. General rules (`X-Api-Key` authorization, `X-Request-Id`, rate limits, and error codes) are described in the [REST API overview](./README.md).

| Method | Required scope | Purpose |
| ------ | -------------- | ------- |
| `GET /public-api/v1/wiki/pages` | `wiki.read` | Paginated list of published ordinary team articles |
| `GET /public-api/v1/wiki/pages/{id}` | `wiki.read` | Article metadata and structured content blocks (with inline-resolved `embed` blocks) |

::: warning Not available to Legacy keys
The `wiki.read` scope is not granted to the Legacy team key (`LEGACY`). Calling these endpoints with a `LEGACY` key returns `403 PUBLIC_API_INSUFFICIENT_SCOPE` (`meta.requiredScope: "wiki.read"`). Issue a team key with `wiki.read`.
:::

## Which pages are exposed through the API {#какие-страницы-доступны-через-api}

For data isolation and security, the API exposes **strictly published ordinary team articles**:

-   only `ARTICLE` pages with no system kind (`systemKind = null`);
-   only pages that have been published at least once (`currentVersionNumber > 0`);
-   strictly within the API key's team.

Unpublished drafts, templates, system root pages (`SYSTEM_ROOT`), and subject pages attached to individual diagrams or objects (`SUBJECT`) are **excluded** from `GET /public-api/v1/wiki/pages` and return `404 PUBLIC_API_RESOURCE_UNAVAILABLE` when requested by ID.

---

## Wiki articles list {#список-статеи-вики}

**Path:** `GET /public-api/v1/wiki/pages`

**Scope:** `wiki.read`

### Query parameters {#query-параметры}

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| **search** | `string` | 📄 | Case-insensitive substring match on `title` |
| **page** | `number` | 📄 | 0-based page number (default `0`) |
| **size** | `number` | 📄 | Page size: default `20`, max `100` (larger values are capped at `100`) |
| **sort** | `string` | 📄 | Sort order: only `id` is allowed (`id,asc` or `id,desc`). Any other field returns `400 SORT_FIELD_INVALID` |

### Request example {#пример-запроса}

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "X-Request-Id: rag-wiki-list-01" \
  "https://stormbpmn.com/public-api/v1/wiki/pages?search=policy&page=0&size=100"
```

### Response structure {#структура-ответа}

```json
{
    "content": [
        {
            "id": "5e7a1c20-3f41-4b90-8d12-9a0b1c2d3e4f",
            "title": "Contract approval policy",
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

| Field | Type | Description |
| ----- | ---- | ----------- |
| **id** | `UUID` | Article identifier |
| **title** | `string` | Article title |
| **revision** | `number` | Content revision counter (`contentRevision`): increments on content edits, including inline edits without publishing a new version (publication status is checked separately via `currentVersionNumber > 0`) |
| **updatedOn** | `datetime` | Last update timestamp |

For incremental RAG indexing, compare `revision` and `updatedOn` against your stored state and fetch full block content only for changed articles.

---

## Article content by ID {#содержимое-статьи-по-id}

**Path:** `GET /public-api/v1/wiki/pages/{id}`

**Scope:** `wiki.read`

Returns article metadata and the ordered list of blocks from its current published version. For reusable embedded fragments (`type: "embed"`), the server resolves the target page inline inside the `embed` field.

### Path parameters {#параметры-пути}

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| **id** | `UUID` | ✅ | Article identifier |

### Request example {#пример-запроса-1}

```bash
curl -s \
  -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/wiki/pages/5e7a1c20-3f41-4b90-8d12-9a0b1c2d3e4f"
```

### Response structure {#структура-ответа-1}

```json
{
    "page": {
        "id": "5e7a1c20-3f41-4b90-8d12-9a0b1c2d3e4f",
        "title": "Contract approval policy",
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
                    "text": "All contracts exceeding $10,000 require legal review."
                },
                "createdOn": "2026-11-10T10:00:00",
                "updatedOn": "2026-12-18T09:42:15",
                "createdBy": {
                    "id": 1042,
                    "email": "ivanova@company.ru",
                    "fullName": "Anna Ivanova"
                },
                "updatedBy": {
                    "id": 1042,
                    "email": "ivanova@company.ru",
                    "fullName": "Anna Ivanova"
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
                    "fullName": "Anna Ivanova"
                },
                "updatedBy": {
                    "id": 1042,
                    "email": "ivanova@company.ru",
                    "fullName": "Anna Ivanova"
                }
            },
            "embed": {
                "targetPageId": "9f8e7d6c-5b4a-4321-8765-abcdef123456",
                "targetTitle": "Mandatory contract details",
                "available": true,
                "resolvedVersionNumber": 2,
                "blocks": [],
                "depthExceeded": false
            }
        }
    ]
}
```

### Response fields {#поля-ответа}

| Field | Type | Description |
| ----- | ---- | ----------- |
| **page** | `object` | Article metadata (`id`, `title`, `revision`, `updatedOn`) |
| **blocks** | `object[]` | Ordered list of version blocks |
| **blocks[].entryId** | `UUID` | Block entry identifier within the page version |
| **blocks[].position** | `number` | Block display order |
| **blocks[].block** | `object` | Block details: `id`, `teamId`, `type`, `content` (JSON payload), `createdOn`, `updatedOn`, `createdBy`, `updatedBy` |
| **blocks[].embed** | `object` *(present on `type: "embed"`)* | Inline resolution of the embedded page: `targetPageId`, `targetTitle`, `available`, `resolvedVersionNumber`, `blocks` (recursive), `depthExceeded`. When the target is deleted or unavailable, `available` is `false` and `blocks` is empty |

---

## Error codes {#коды-ошибок}

| Status | `code` | When it occurs |
| ------ | ------ | -------------- |
| `400` | `SORT_FIELD_INVALID` | `sort` specifies a field other than `id` |
| `401` | `API_KEY_MISSING` / `API_KEY_INVALID` / `PUBLIC_API_MCP_KEY` | Missing or invalid key, or an MCP key (`sk_storm_...`) was supplied |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | Key lacks the `wiki.read` scope (reported in `meta.requiredScope`) |
| `404` | `PUBLIC_API_RESOURCE_UNAVAILABLE` | Page not found, unpublished, deleted, system/subject page, or belongs to another team |
| `429` | `PLAN_LIMIT` | Cloud request rate exceeded; wait per `Retry-After` |

::: tip Complete corporate RAG export
Combine all three read sources from the Public REST API for full knowledge coverage:
- [Reading diagrams and catalogs](./data-export.md) (`diagrams.read`, `catalog.read`);
- [Process registry](./processes.md) (`processes.read`);
- [Knowledge base (Wiki)](./wiki.md) (`wiki.read`).
:::

---
