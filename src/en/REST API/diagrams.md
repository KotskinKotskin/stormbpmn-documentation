---
title: "Diagrams and architecture elements"
order: 1
source_hash: 03cf9079ac9f044a
---

[[toc]]

# Diagrams and architecture elements {#диаграммы-и-элементы-архитектуры}

REST API methods for uploading and deleting diagrams, managing architecture elements, element descriptions, and approvals. General rules (multi-keys `X-Api-Key`, scopes, `Idempotency-Key`, `X-Request-Id`, rate limits) are covered in the [REST API overview](./README.md).

| Method | Required scope | Purpose |
| ------ | -------------- | ------- |
| `POST /public-api/v1/upload-diagrams` | `diagrams.write` | Create and update BPMN diagrams in batches of up to 20 |
| `DELETE /public-api/v1/diagrams/{id}` | `diagrams.delete` | Soft-delete a team diagram to the trash |
| `GET /public-api/v1/get-diagram-list` | `diagrams.read` | Paginated diagram list (v1) |
| `GET /public-api/v1/get-diagram-by-id` | `diagrams.read` | Retrieve a diagram and its XML by ID (v1) |
| `POST /public-api/v1/element-description/{diagramId}/{elementId}` | `diagrams.write` | Update a diagram element card |
| `POST /public-api/v1/assets` | `catalog.write` | Create and update architecture elements |
| `GET /public-api/v1/approvals` | `approvals.read` | Retrieve team or user approvals |

To read diagram structure as JSON (pools, lanes, roles, architecture elements, links) and raw BPMN XML via `?includeXml=true`, use the modern [`GET /public-api/v1/diagrams` and `GET /public-api/v1/diagrams/{diagramId}`](./data-export.md#структура-диаграммы) endpoints (`diagrams.read` scope).

## Uploading diagrams {#загрузка-диаграмм}

Creates new BPMN models and updates existing ones. Typically called after deploying an application to Camunda so diagrams in Storm stay in sync with executable models.

### Main method {#основнои-метод}

**Path:** `POST /public-api/v1/upload-diagrams`

**Scope:** `diagrams.write`

### Request structure {#структура-запроса}

The request body is an array of models, **no more than 20 per request**.

```json
[
    {
        "id": "Meeting_Scheduling:1:1123",
        "name": "Meeting scheduling",
        "source": "CamundaMeetingsBackend",
        "xml": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><bpmn:definitions ...>...</bpmn:definitions>"
    }
]
```

### Request parameters {#параметры-запроса}

| Field      | Type     | Required | Description                                                                    |
| ---------- | -------- | -------- | ------------------------------------------------------------------------------ |
| **id**     | `string` | ✅       | Model identifier in your system; returned in the response for matching         |
| **name**   | `string` | ✅       | Model name, up to 255 characters; **used to look up existing models on update**|
| **xml**    | `string` | ✅       | Full BPMN XML as a JSON string (quotes and newlines escaped)                   |
| **source** | `string` | 📄       | Source system, recorded in the version comment                                 |

### Create or update {#создание-или-обновление}

-   If the team **already has a model with the same `name`**, the uploaded XML becomes its new version. Otherwise a new BPMN model is created.
-   If you rename the model in Storm, the link is broken: the next upload will create a new model under the old name. Do not rename models managed via the API.
-   A single request can contain multiple versions of a model with the same `name`: they are applied in order, and the last one becomes current.
-   Each upload replaces the model description and version comment with a service string `uploaded via Api from <source> at <time>, source id <id>`. Store custom descriptions elsewhere, such as on the process card in the registry.

::: warning Which XML is accepted
A full BPMN 2.0 file with graphical diagram interchange (`bpmndi:BPMNDiagram`), as saved by Camunda Modeler, is required. Files containing only process logic without shape coordinates are rejected.
:::

### Response structure {#структура-ответа}

```json
{
    "createdDiagrams": [
        { "stormDiagramId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9", "sourceDiagramId": "Meeting_Scheduling:1:1123" }
    ],
    "updatedDiagrams": [],
    "errors": {
        "emptyName": [],
        "nameTooLong": [],
        "emptyDefinition": [],
        "notXml": []
    }
}
```

`stormDiagramId` is the model identifier in Storm; `sourceDiagramId` is your `id`. `errors` lists the `id`s of models that failed to upload; all other models in the batch are saved.

| Key in `errors`   | Reason                                                                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `emptyName`       | empty `name`                                                                                                                                  |
| `nameTooLong`     | `name` exceeds 255 characters                                                                                                                 |
| `emptyDefinition` | missing `xml`                                                                                                                                 |
| `notXml`          | `xml` is not valid XML                                                                                                                        |
| `BPMN_NOT_BPMN`   | XML is not a BPMN model                                                                                                                       |
| `BPMN_MISSING_DI` | BPMN has no graphical diagram section                                                                                                         |
| `noEditAccess`    | a model with this name exists, but the administrator on whose behalf the key acts cannot edit it (another user's personal model, read-only)   |

The keys `BPMN_NOT_BPMN`, `BPMN_MISSING_DI`, and `noEditAccess` appear only when such errors occur.

### Whole-request errors {#ошибки-всего-запроса}

-   `400` `No diagrams in request` — empty array.
-   `400` `More than 20 diagrams in request` — more than 20 models.
-   `403` with `"code": "PUBLIC_API_INSUFFICIENT_SCOPE"` — key lacks the `diagrams.write` scope.
-   `403` with `"code": "PLAN_LIMIT"` — new models do not fit within the plan's model limit; none of the batch is uploaded.
-   `429` — rate limit exceeded; retry after the delay in the `Retry-After` header.

### Example: upload all .bpmn files from a folder {#пример-загрузить-все-bpmn-из-папки}

::: tip Automation for Camunda
Python 3 script using only the standard library: reads all `.bpmn` files in a folder, sends batches of 20, pauses between calls, and retries on `429`. Suitable as a CI deployment step.
:::

```python
import json, os, pathlib, sys, time, urllib.error, urllib.request

BASE = os.environ.get("STORM_URL", "https://stormbpmn.com")
KEY = os.environ["STORM_API_KEY"]
FOLDER = pathlib.Path(sys.argv[1] if len(sys.argv) > 1 else "src/main/resources/bpmn")

def send(batch):
    body = json.dumps(batch, ensure_ascii=False).encode("utf-8")
    for attempt in range(5):
        req = urllib.request.Request(
            f"{BASE}/public-api/v1/upload-diagrams", data=body, method="POST",
            headers={"X-Api-Key": KEY, "Content-Type": "application/json; charset=utf-8"})
        try:
            with urllib.request.urlopen(req) as resp:
                return json.load(resp)
        except urllib.error.HTTPError as e:
            if e.code == 429:
                time.sleep(int(e.headers.get("Retry-After", "1")) + 1)
                continue
            sys.exit(f"Error {e.code}: {e.read().decode('utf-8', 'replace')}")
    sys.exit("Failed to upload batch: too many retries")

files = sorted(FOLDER.glob("*.bpmn"))
for i in range(0, len(files), 20):
    batch = [{"id": f.stem, "name": f.stem, "source": "ci",
              "xml": f.read_text(encoding="utf-8")} for f in files[i:i + 20]]
    result = send(batch)
    print(f"created {len(result['createdDiagrams'])}, updated {len(result['updatedDiagrams'])}")
    for reason, ids in result["errors"].items():
        if ids:
            print(f"failed ({reason}): {', '.join(ids)}")
    time.sleep(1.1)  # Team plan: 1 request per second
```

Run: `STORM_API_KEY=your_key python upload_bpmn.py path/to/folder`. The model name defaults to the filename without `.bpmn`; to take it from the BPMN process `name` attribute, adjust the `"name"` field.

---

## Moving a diagram to trash {#удаление-диаграммы-в-корзину}

Soft-deletes a team diagram by moving it to the Storm trash.

**Path:** `DELETE /public-api/v1/diagrams/{id}`

**Scope:** `diagrams.delete`

::: warning Not available to Legacy keys
The `diagrams.delete` scope is not part of the Legacy team key (`LEGACY`) permission snapshot. Calling this endpoint with a `LEGACY` key returns `403 PUBLIC_API_INSUFFICIENT_SCOPE` (`meta.requiredScope: "diagrams.delete"`). Issue a team key with `diagrams.delete`.
:::

### Path parameters {#параметры-пути}

| Parameter | Type   | Required | Description        |
| --------- | ------ | -------- | ------------------ |
| **id**    | `UUID` | ✅       | Diagram identifier |

### Request example {#пример-запроса}

```bash
curl -i -X DELETE \
  -H "X-Api-Key: $STORM_API_KEY" \
  -H "Idempotency-Key: trash-diagram-6b547a8f" \
  -H "X-Request-Id: cleanup-20261227-01" \
  "https://stormbpmn.com/public-api/v1/diagrams/6b547a8f-a78f-4375-b39e-59c4afd9388e"
```

### Behavior and responses {#поведение-и-ответы}

-   **`204 No Content`** — the team diagram was moved to trash.
-   **Strictly team-scoped:** personal (solo) diagrams and diagrams belonging to another team are never deleted and return **`404`** (`DIAGRAM_UNAVAILABLE_ID`).
-   **Repeated calls:** calling `DELETE` again on an already trashed diagram **without `Idempotency-Key`** returns `404`. With the same `Idempotency-Key` within 24 hours, the server replays `204 No Content` with `Idempotency-Replayed: true`.
-   **`403`** — missing `diagrams.delete` scope (`PUBLIC_API_INSUFFICIENT_SCOPE`), or the acting team administrator lacks delete permissions (`DIAGRAM_DELETE_FORBIDDEN`).

---

## Managing architecture elements {#управление-элементами-архитектуры}

### Creating and updating {#загрузка-и-обновление}

**Path:** `POST /public-api/v1/assets`

**Scope:** `catalog.write`

### Request structure {#структура-запроса-1}

The request body is an array of elements. One request can both create and update elements.

```json
[
    {
        "externalId": "CMDB-1042",
        "name": "1C:Accounting",
        "description": "<p>Primary document and ledger accounting</p>",
        "externalUrl": "https://cmdb.company.ru/systems/${externalId}",
        "type": "SYSTEM",
        "status": "PRODUCTION"
    }
]
```

### Request parameters {#параметры-запроса-1}

| Field                     | Type     | Required    | Description                                  |
| ------------------------- | -------- | ----------- | -------------------------------------------- |
| **id**                    | `number` | 📎          | Element ID in Storm, for updates             |
| **externalId**            | `string` | 📎          | Element ID in the external system            |
| **name**                  | `string` | ✅          | Element name                                 |
| **type**                  | `enum`   | ✅          | `SYSTEM`, `DOCUMENT`, or `CUSTOM`            |
| **customAssetDefinition** | `object` | for `CUSTOM`| Custom type: `{"id": "<type UUID>"}`         |
| **status**                | `enum`   | 📄          | Status; defaults to `NEW`                    |
| **description**           | `string` | 📄          | HTML description (unescaped)                 |
| **externalUrl**           | `string` | 📄          | Link to the element in the external system   |
| **color**                 | `string` | 📄          | HEX color, e.g. `#4ECDC4`                    |

### Architecture element types {#типы-элементов-архитектуры}

| Value      | Description                                                                   |
| ---------- | ----------------------------------------------------------------------------- |
| `SYSTEM`   | System                                                                        |
| `DOCUMENT` | Document                                                                      |
| `CUSTOM`   | Custom type element: role, data, client, or any custom type defined by team   |

::: warning Type changes
Former built-in types (`CLIENT`, `ENTITY`, `DATA`, `UNSPECIFIED`, and others) are now custom types. Passing them in `type` returns an error: pass `CUSTOM` and set the type UUID in `customAssetDefinition`.
:::

```json
[
    {
        "externalId": "SEG-B2C",
        "name": "Retail client",
        "type": "CUSTOM",
        "customAssetDefinition": { "id": "3f0c2a8e-1b7d-4c55-9a61-0d2f7e4b9c10" }
    }
]
```

### Element statuses {#статусы-элементов}

| Value             | Description     |
| ----------------- | --------------- |
| `NEW`             | New             |
| `TRIAL`           | Testing         |
| `PRODUCTION`      | In production   |
| `DECOMMISSIONING` | Decommissioning |
| `ARCHIVE`         | Archived        |

### Update logic {#логика-обновления}

| Condition                  | Action                                                                   |
| -------------------------- | ------------------------------------------------------------------------ |
| **Only `id`**              | Update by internal ID                                                    |
| **Only `externalId`**      | Update by external ID; create if no element matches `externalId`         |
| **Both `id` and `externalId`** | Update by internal ID                                                |
| **Neither `id` nor `externalId`** | Create a new element                                              |

### External system link {#ссылка-на-внешнюю-систему}

You can include the `${externalId}` placeholder in `externalUrl`: Storm substitutes the element's `externalId`. Links using `javascript:`, `data:`, or `vbscript:` schemes are rejected.

### Response {#ответ}

An array of saved elements in the same format with populated `id`, creation/update timestamps, and the login of the user who last modified the element. If new elements exceed the plan's architecture element limit, the server returns `403` with `"code": "PLAN_LIMIT"`.

---

## Listing diagrams {#получение-списка-диаграмм}

### Main method {#основнои-метод-1}

**Path:** `GET /public-api/v1/get-diagram-list`

**Scope:** `diagrams.read`

### Query parameters {#query-параметры}

| Parameter | Type     | Required | Description                        |
| --------- | -------- | -------- | ---------------------------------- |
| **page**  | `number` | 📄       | Page number, 0-based; defaults to 0|

Each page contains 20 diagrams (page size is fixed). Increment `page` until you retrieve `totalElements` items. For filtering by status, type, folder, and configurable page size, use [`GET /public-api/v1/diagrams`](./data-export.md#список-диаграмм).

### Response structure {#структура-ответа-1}

```json
{
    "totalElements": 223,
    "page": 0,
    "size": 20,
    "returnDiagrams": [
        {
            "id": "6b547a8f-a78f-4375-b39e-59c4afd9388e",
            "name": "Draft",
            "status": "NEW",
            "versionNumber": 3,
            "updatedBy": "kotov@bpmn2.ru",
            "teamFolderName": "Sales",
            "createdOn": "2024-05-02T17:19:41.459888",
            "updatedOn": "2024-05-02T17:28:07.695362"
        }
    ]
}
```

::: info Access rights
The list reflects the permissions of the team administrator on whose behalf the key operates. Additional fields may be present; read only the fields you need.
:::

---

## Getting a diagram by ID {#получение-диаграммы-по-id}

### Main method {#основнои-метод-2}

**Path:** `GET /public-api/v1/get-diagram-by-id`

**Scope:** `diagrams.read`

### Query parameters {#query-параметры-1}

| Parameter     | Type   | Required | Description               |
| ------------- | ------ | -------- | ------------------------- |
| **diagramId** | `UUID` | ✅       | Unique diagram identifier |

### Key response fields {#ключевые-поля-ответа}

| Field             | Type     | Description                   |
| ----------------- | -------- | ----------------------------- |
| **id**            | `UUID`   | Diagram identifier            |
| **name**          | `string` | Diagram name                  |
| **body**          | `string` | Diagram XML content           |
| **versionNumber** | `number` | Version number                |
| **status**        | `string` | Diagram status                |
| **type**          | `string` | Diagram type, e.g. `BPMN`     |

::: warning Contract evolution
Response fields may expand over time: read only what you need (typically `body`). If the diagram does not exist in the key's team or is inaccessible, `404` is returned. To fetch both parsed JSON structure and raw XML in one call, use [`GET /public-api/v1/diagrams/{diagramId}?includeXml=true`](./data-export.md#структура-диаграммы).
:::

---

## Updating an element description {#обновление-описания-элемента}

### Main method {#основнои-метод-3}

**Path:** `POST /public-api/v1/element-description/{diagramId}/{elementId}`

**Scope:** `diagrams.write`

### Path parameters {#параметры-пути-1}

| Parameter     | Type     | Description        |
| ------------- | -------- | ------------------ |
| **diagramId** | `UUID`   | Diagram identifier |
| **elementId** | `string` | Element identifier |

### Request structure {#структура-запроса-2}

```json
{
    "description": "Detailed element description",
    "duration": 3600,
    "externalLink": "https://wiki.company.com/process"
}
```

### Request parameters {#параметры-запроса-2}

| Field            | Type     | Description                 |
| ---------------- | -------- | --------------------------- |
| **description**  | `string` | HTML description (escaped)  |
| **duration**     | `number` | Duration in seconds         |
| **externalLink** | `string` | External link               |

---

## Getting approvals {#получение-согласовании}

Returns approvals associated with a team member (as approver or requester) or across the whole team.

### Main method {#основнои-метод-4}

**Path:** `GET /public-api/v1/approvals`

**Scope:** `approvals.read`

### Query parameters {#query-параметры-2}

| Parameter       | Type      | Required | Description                                                                         |
| --------------- | --------- | -------- | ----------------------------------------------------------------------------------- |
| **userEmail**   | `string`  | ✅       | Team member email                                                                   |
| **status**      | `enum`    | 📄       | Status filter                                                                       |
| **isApprover**  | `boolean` | 📄       | `true` — only where the member is the approver                                      |
| **isCreator**   | `boolean` | 📄       | `true` — only approvals created by the member                                       |
| **view**        | `enum`    | 📄       | `USER` (default) — member's approvals; `TEAM` — all accessible team approvals       |
| **diagramName** | `string`  | 📄       | Substring of the model name                                                         |
| **createdOn**   | `date`    | 📄       | Approval creation date, ISO 8601                                                    |
| **approvedOn**  | `date`    | 📄       | Decision date, ISO 8601                                                             |
| **page**        | `number`  | 📄       | Page number, 0-based                                                                |
| **size**        | `number`  | 📄       | Page size; defaults to 20                                                           |

Results are sorted newest first. If no team member matches `userEmail`, the server returns `403`.

### Statuses {#статусы}

Statuses in the response:

| Value      | Description      |
| ---------- | ---------------- |
| `PENDING`  | Pending approval |
| `ACCEPTED` | Accepted         |
| `DECLINED` | Declined         |

The `status` query filter also accepts `COMPLETED` (both accepted and declined). `COMPLETED` is never returned in response items.

### Response structure {#структура-ответа-2}

```json
{
    "content": [
        {
            "id": "867bc39c-9145-4eb5-b59f-00545a6a9a3f",
            "approverEmail": "ivanova@company.ru",
            "approverName": "Anna Ivanova",
            "createdBy": "petrov@company.ru",
            "diagramId": "fbeb4c64-e172-4e09-9fa1-6e509a11ffde",
            "diagramName": "Contractor onboarding",
            "diagramVersion": "11",
            "status": "PENDING",
            "comment": null,
            "createdOn": "2026-01-23T17:44:27.323817",
            "approvalTime": null
        }
    ],
    "totalElements": 1,
    "totalPages": 1,
    "size": 20,
    "number": 0
}
```

| Field                                              | Description                             |
| -------------------------------------------------- | --------------------------------------- |
| **approverEmail**, **approverName**                | Approver                                |
| **createdBy**                                      | Who submitted the model for approval    |
| **diagramId**, **diagramName**, **diagramVersion** | Model and version under approval        |
| **comment**                                        | Approver comment                        |
| **createdOn**                                      | When the approval was created           |
| **approvalTime**                                   | When the decision was made              |

---
