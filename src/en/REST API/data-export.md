---
title: "Reading diagrams and catalogs"
order: 4
source_hash: f31a5916bfe0211e
---

[[toc]]

# Reading diagrams and catalogs {#чтение-диаграмм-и-справочников}

These methods only read data. They return the structure of a diagram as JSON: pools, lanes, elements, roles, architecture elements and links between diagrams. You do not need to parse BPMN XML on your side. Use them to export data into search, a knowledge base, RAG or an LLM.

Every request passes the team key in the `X-Api-Key` header. See the [REST API overview](./README.md) for issuing multi-keys, scopes, `X-Request-Id`, rate limits, and the common error format. The [`get-diagram-by-id`](./diagrams.md) method works as before.

| Method | Scope | Returns |
| ------ | ----- | ------- |
| `GET /public-api/v1/diagrams` | `diagrams.read` | A list of diagrams with filters and pagination |
| `GET /public-api/v1/diagrams/{diagramId}` | `diagrams.read` | The full structure of one diagram (with `?includeXml=true`) |
| `GET /public-api/v1/roles` | `catalog.read` | A list of roles |
| `GET /public-api/v1/roles/{roleId}` | `catalog.read` | One role |
| `GET /public-api/v1/assets` | `catalog.read` | A list of architecture elements |
| `GET /public-api/v1/assets/{assetId}` | `catalog.read` | One architecture element |
| `GET /public-api/v1/asset-types` | `catalog.read` | Custom architecture element types |

To also export process cards and knowledge base articles into corporate RAG pipelines, see [Process registry](./processes.md) (`processes.read`) and [Knowledge base (Wiki)](./wiki.md) (`wiki.read`). To soft-delete a team diagram to trash, use [`DELETE /public-api/v1/diagrams/{id}`](./diagrams.md#удаление-диаграммы-в-корзину) (`diagrams.delete`).

---

## Pagination and sorting {#пагинация-и-сортировка}

The lists of diagrams, roles and architecture elements are split into pages.

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| **page** | `0` | Page number, starting at 0 |
| **size** | `20` | Page size, 100 at most. A larger value is reduced to 100 |
| **sort** | depends on the method | `field,asc` or `field,desc`. The parameter can be repeated |

`id,asc` is appended to any sort order, so records with equal values keep their order from page to page.

| List | Fields for `sort` | Default order |
| ---- | ----------------- | ------------- |
| `/diagrams` | `id`, `name`, `status`, `type`, `versionNumber`, `processType`, `createdOn`, `updatedOn` | `updatedOn,desc` (empty values last) |
| `/roles` | `id`, `name`, `type`, `hourRate`, `createdOn`, `updatedOn` | `name,asc` |
| `/assets` | `id`, `name`, `type`, `status`, `externalId`, `createdOn`, `updatedOn` | `name,asc` |

Any other field in `sort` returns `400` with the code `SORT_FIELD_INVALID`.

A paged response looks like this:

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

To go through all records, increase `page` until `last` is `true`. The examples below keep only the main paging fields.

---

## Diagram list {#список-диаграмм}

**Path:** `GET /public-api/v1/diagrams`

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| **name** | `string` | Part of the name, case-insensitive |
| **status** | `enum` | `NEW`, `IN_PROGRESS`, `APPROVAL`, `DONE`, `ARCHIVE` |
| **type** | `enum` | `BPMN`, `DRAW`, `PLANT`, `ORGCHART`, `BCM`, `BCM2`. `BPMN` also includes old models with no type set |
| **folderId** | `number` | Team folder ID |
| **withoutFolder** | `boolean` | `true` — only models outside team folders. Defaults to `false` |
| **page**, **size**, **sort** | | See [pagination and sorting](#пагинация-и-сортировка) |

`folderId` together with `withoutFolder=true` returns `400` with the code `FOLDER_FILTER_CONFLICT`.

```bash
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/diagrams?type=BPMN&status=DONE&page=0&size=50"
```

```json
{
    "content": [
        {
            "id": "6b547a8f-a78f-4375-b39e-59c4afd9388e",
            "name": "Contract approval",
            "description": "From request to signature",
            "type": "BPMN",
            "status": "DONE",
            "versionNumber": 7,
            "processType": "ASIS",
            "partnerDiagram": { "id": "fbeb4c64-e172-4e09-9fa1-6e509a11ffde", "name": "Contract approval TO-BE" },
            "folder": { "id": 12, "name": "Sales" },
            "tags": ["contracts"],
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

`processType` is `ASIS` or `TOBE`. `partnerDiagram` is the paired AS-IS / TO-BE model, if it exists and the key can access it.

---

## Diagram structure {#структура-диаграммы}

**Path:** `GET /public-api/v1/diagrams/{diagramId}`

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| **diagramId** | `UUID` | Diagram identifier, in the path |
| **includeXml** | `boolean` | `true` adds the source BPMN XML in the `xml` field. Defaults to `false`; non-BPMN models have no `xml` field |

```bash
# JSON structure only (recommended for RAG and analytics)
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/diagrams/6b547a8f-a78f-4375-b39e-59c4afd9388e"

# JSON structure together with raw BPMN XML in the xml field
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/diagrams/6b547a8f-a78f-4375-b39e-59c4afd9388e?includeXml=true"
```

```json
{
    "id": "6b547a8f-a78f-4375-b39e-59c4afd9388e",
    "name": "Contract approval",
    "description": "From request to signature",
    "type": "BPMN",
    "status": "DONE",
    "versionNumber": 7,
    "processType": "ASIS",
    "partnerDiagram": null,
    "folder": { "id": 12, "name": "Sales" },
    "tags": ["contracts"],
    "authorEmail": "petrov@company.ru",
    "updatedBy": "ivanova@company.ru",
    "createdOn": "2026-05-02T17:19:41.459888",
    "updatedOn": "2026-11-20T11:02:07.695362",
    "pools": [
        {
            "id": "Participant_1",
            "name": "Company",
            "collapsed": false,
            "lanes": [{ "id": "Lane_1", "name": "Lawyer", "elementIds": ["Task_Check"] }],
            "role": null,
            "assets": [],
            "links": []
        }
    ],
    "elements": [
        {
            "id": "Task_Check",
            "name": "Check the contract",
            "type": "userTask",
            "eventDefinition": null,
            "attachedToId": null,
            "forCompensation": false,
            "poolId": "Participant_1",
            "poolName": "Company",
            "laneId": "Lane_1",
            "laneName": "Lawyer",
            "description": "<p>Check company details and payment terms</p>",
            "duration": 3600,
            "externalLink": null,
            "role": {
                "id": 41,
                "name": "Lawyer",
                "type": "HUMAN",
                "color": "#4ECDC4",
                "hourRate": 2500.0,
                "description": null
            },
            "assets": [
                {
                    "edgeId": "0f9d8c1e-2b7a-4a35-9d4e-6c1f0b2a7e11",
                    "assetId": 305,
                    "name": "EDMS",
                    "type": "SYSTEM",
                    "customTypeId": null,
                    "customTypeName": null,
                    "direction": "INTERNAL",
                    "edgeDescription": null,
                    "assetDescription": "Electronic document management",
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
                    "diagramName": "Counterparty check",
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
            "fromDiagramName": "Contract approval",
            "fromElementId": "Task_Check",
            "fromElementName": "Check the contract",
            "toDiagramId": "94d2e63f-f84a-40d4-b4a3-592b0cc7c7d9",
            "toDiagramName": "Counterparty check",
            "toElementId": null,
            "toElementName": null
        }
    ],
    "incomingLinks": []
}
```

The example is shortened: in a real response `elements` and `flows` contain the whole diagram.

### Metadata {#метаданные}

The fields are the same as in the diagram list, plus `xml` and `parseWarning`. These two fields are absent from the response when there is nothing to put in them.

### Pools and lanes {#пулы-и-дорожки}

`pools` lists the pools, including collapsed ones (`collapsed: true`). A pool has `id`, `name`, `lanes` (`id`, `name`, `elementIds`) and its own `role`, `assets` and `links`. The `description` field appears only for a pool that has a description.

### Elements {#элементы}

`elements` holds all nodes of the diagram, including steps without roles or architecture elements and the artifacts `dataObjectReference`, `dataStoreReference`, `textAnnotation` and `group`. An element of type `process` describes the whole process; it is present only if the process itself has a role, an architecture element, a link or a filled-in card.

| Field | Description |
| ----- | ----------- |
| **id**, **name**, **type** | Identifier, name and BPMN type: `userTask`, `startEvent`, `exclusiveGateway` and others |
| **eventDefinition** | Event kind: `timer`, `message`, `signal`, `error`, `escalation`, `conditional`, `link`, `compensation`, `terminate`, `cancel` |
| **attachedToId** | For a boundary event, the element it is attached to |
| **forCompensation** | Compensation element |
| **poolId**, **poolName**, **laneId**, **laneName** | Where the element is placed |
| **description**, **duration**, **externalLink** | Element card: HTML description, duration in seconds, link |
| **role** | Role: `id`, `name`, `type`, `color`, `hourRate`, `description` |
| **assets** | Linked architecture elements |
| **links** | Links from this element to other diagrams |

### Linked architecture elements {#привязанные-эа}

| Field | Description |
| ----- | ----------- |
| **edgeId** | Identifier of the binding |
| **assetId**, **name** | The architecture element from the [catalog](#элементы-архитектуры) |
| **type** | `SYSTEM`, `DOCUMENT` or `CUSTOM` |
| **customTypeId**, **customTypeName** | The custom type for `CUSTOM` |
| **direction** | `INCOMING`, `OUTGOING`, `BIDIRECTIONAL`, `INTERNAL` |
| **edgeDescription** | Description of the binding |
| **assetDescription** | Description of the architecture element itself |
| **externalId**, **externalUrl** | ID in the external system and the link; `${externalId}` in the link is already substituted |
| **color**, **status** | Color and status: `NEW`, `TRIAL`, `PRODUCTION`, `DECOMMISSIONING`, `ARCHIVE` |

### Flows {#потоки}

`flows` holds the connections inside the diagram: `id`, `type`, `sourceId`, `targetId`, `name`, `isDefault`, `condition`. Values of `type`: `sequenceFlow`, `messageFlow`, `association`, `dataAssociation`. `isDefault` and `condition` describe `sequenceFlow` transitions.

### Links between diagrams {#связи-между-диаграммами}

`outgoingLinks` and `incomingLinks` are the outgoing and incoming links of the whole diagram. Types: `CALL_ACTIVITY`, `MESSAGE`, `POOL`, `OTHER`. For `MESSAGE`, only links connected at both ends are returned (`messageType: "LINKED"`). Loops to the same element and references to models that are deleted or unavailable to the key are not included.

The `links` of an element or a pool contain the same links in a shorter form: `linkId`, `direction` (`OUTGOING` or `INCOMING`), `type`, `diagramId` and `diagramName` of the other diagram, `targetElementId` and `targetElementName` on it, `name`, `description`.

### Diagrams without BPMN structure and parseWarning {#диаграммы-без-bpmn-структуры-и-parsewarning}

For `BCM`, `BCM2`, `DRAW`, `PLANT`, `ORGCHART` and empty models, `pools`, `elements` and `flows` are empty. Metadata and links are filled in; non-BPMN models and empty BPMN models have no `xml` field.

If the BPMN XML is damaged and cannot be parsed, the response is still `200`:

- `parseWarning` contains a text describing the reason;
- `pools` and `flows` are empty;
- `elements` contains only the elements that have stored roles, architecture elements or links, with `type: "unknown"`.

Mark such a diagram as incomplete: a step missing from the response may still exist on the diagram.

---

## Roles {#роли}

**Paths:** `GET /public-api/v1/roles`, `GET /public-api/v1/roles/{roleId}`

| List parameter | Type | Description |
| -------------- | ---- | ----------- |
| **name** | `string` | Part of the name, case-insensitive |
| **type** | `enum` | `HUMAN`, `SYSTEM`, `UNSPECIFIED` |
| **page**, **size**, **sort** | | See [pagination and sorting](#пагинация-и-сортировка) |

```bash
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/roles?type=HUMAN&sort=name,asc&size=100"

curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/roles/41"
```

A response for one role (the list holds the same objects in `content`):

```json
{
    "id": 41,
    "name": "Lawyer",
    "type": "HUMAN",
    "color": "#4ECDC4",
    "hourRate": 2500.0,
    "description": "Reviews and approves contracts",
    "usageCount": 14,
    "createdOn": "2026-02-11T09:30:00",
    "updatedOn": "2026-10-03T15:12:44.120000"
}
```

---

## Architecture elements {#элементы-архитектуры}

**Paths:** `GET /public-api/v1/assets`, `GET /public-api/v1/assets/{assetId}`

Creating and updating architecture elements is a separate method, [`POST /public-api/v1/assets`](./diagrams.md).

| List parameter | Type | Description |
| -------------- | ---- | ----------- |
| **name** | `string` | Part of the name, case-insensitive |
| **type** | `enum` | `SYSTEM`, `DOCUMENT`, `CUSTOM` |
| **customTypeId** | `UUID` | Custom type ID |
| **externalId** | `string` | ID in the external system, exact match |
| **page**, **size**, **sort** | | See [pagination and sorting](#пагинация-и-сортировка) |

```bash
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/assets?type=SYSTEM&page=0&size=100"

curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/assets/305"
```

```json
{
    "id": 305,
    "name": "EDMS",
    "type": "SYSTEM",
    "customTypeId": null,
    "customTypeName": null,
    "description": "Electronic document management",
    "color": null,
    "externalId": "CMDB-1042",
    "externalUrl": "https://cmdb.company.ru/systems/CMDB-1042",
    "status": "PRODUCTION",
    "usageCount": 23,
    "createdOn": "2026-01-15T12:00:00",
    "updatedOn": "2026-09-21T08:45:10.500000"
}
```

In `externalUrl`, the `${externalId}` template is already replaced with the value of `externalId`.

### Custom architecture element types {#пользовательские-типы-эа}

**Path:** `GET /public-api/v1/asset-types`

Returns an array without pagination, sorted by name.

```bash
curl -s -H "X-Api-Key: $STORM_API_KEY" \
  "https://stormbpmn.com/public-api/v1/asset-types"
```

```json
[
    {
        "id": "3f0c2a8e-1b7d-4c55-9a61-0d2f7e4b9c10",
        "name": "Customer",
        "description": "Customer segments",
        "icon": null
    }
]
```

---

## What the key can see {#что-видит-ключ}

The key reads the models of its team with the permissions of the administrator it acts for (see [authorization](./README.md#авторизация)).

`usageCount` of a role or an architecture element is the number of active bindings on models visible to the key: the team's shared models and this administrator's own models. Private drafts of colleagues are not counted.

If the `enableCommonRoles` or `enableCommonAssets` settings are enabled on the server, the catalogs and diagram structure include common roles, architecture elements and custom types. If they are disabled, only the data of the key's team is returned.

---

## Errors {#ошибки}

Error body:

```json
{
    "time": "2026-12-20T10:15:03.438+00:00",
    "message": "Something not found",
    "details": "Model 6b547a8f-a78f-4375-b39e-59c4afd9388e not found or unavailable",
    "code": "DIAGRAM_UNAVAILABLE_ID",
    "meta": null
}
```

Branch on the HTTP status and `code`. The `message` and `details` texts are meant for people and may change.

| Status | `code` | When |
| ------ | ------ | ---- |
| `400` | `SORT_FIELD_INVALID` | A field in `sort` is not in the allowed list |
| `400` | `FOLDER_FILTER_CONFLICT` | Both `folderId` and `withoutFolder=true` are passed |
| `400` | `LICENSE_INVALID` | The Enterprise license is not valid |
| `400` | none | A parameter value has the wrong type, for example an unknown `status` or a malformed UUID. The body format may differ |
| `401` | `API_KEY_MISSING` | The `X-Api-Key` header is missing |
| `401` | `API_KEY_INVALID` | The key is invalid, expired, revoked, or rotated |
| `401` | `PUBLIC_API_MCP_KEY` | A personal MCP key (`sk_storm_...`) was passed instead of a REST API key |
| `403` | `PUBLIC_API_INSUFFICIENT_SCOPE` | The key lacks the required scope (`diagrams.read` or `catalog.read`); see `meta.requiredScope` |
| `403` | `PLAN_LIMIT` | In the cloud: the plan has no API access |
| `404` | `DIAGRAM_UNAVAILABLE_ID` | The diagram is not found or unavailable to the key |
| `404` | `ASSIGNEE_UNAVAILABLE_ID` | The role is not found or unavailable to the key |
| `404` | `ASSET_UNAVAILABLE_ID` | The architecture element is not found or unavailable to the key |
| `429` | `PLAN_LIMIT` | In the cloud: the request rate is exceeded; the pause is in the `Retry-After` header |

The `404` response is the same for a missing object and for another team's object.

---

## Export example for RAG and LLM {#пример-выгрузки-для-rag-и-llm}

The order of work:

1. Read the `/roles`, `/assets` and `/asset-types` catalogs once: they contain descriptions that are convenient to index as separate documents.
2. Page through `/diagrams`, filtering what you need, for example `type=BPMN&status=DONE`.
3. Request the structure of each diagram without `includeXml`: the JSON already has everything needed, and XML only makes the response larger.
4. Build one chunk per element: process, step, role, architecture elements, links, description.
5. Mark diagrams with `parseWarning` as incomplete and show them to the model owner.

The script needs Python 3 and the `requests` library. It repeats a request on `429` and writes the result to `chunks.jsonl`.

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
    role = element["role"]["name"] if element["role"] else "not set"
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
            f"Process: {diagram['name']}",
            f"Step: {element['name'] or element['id']} ({element['type']})",
            f"Pool and lane: {element['poolName'] or '-'} / {element['laneName'] or '-'}",
            f"Role: {role}",
            f"Systems and documents: {assets or 'none'}",
            f"Related processes: {links or 'none'}",
            f"Description: {element['description'] or '-'}",
        ]),
    }


with open("chunks.jsonl", "w", encoding="utf-8") as out:
    def write(chunk):
        out.write(json.dumps(chunk, ensure_ascii=False) + "\n")

    for role in fetch_all("/roles"):
        write({"id": f"role:{role['id']}",
               "text": f"Role: {role['name']}\n{role['description'] or ''}"})
    asset_types = {t["id"]: t["name"] for t in get_json("/asset-types")}
    for asset in fetch_all("/assets"):
        kind = asset_types.get(asset["customTypeId"], asset["type"])
        write({"id": f"asset:{asset['id']}",
               "text": f"{kind}: {asset['name']}\n{asset['description'] or ''}"})

    for summary in fetch_all("/diagrams", type="BPMN", status="DONE"):
        try:
            diagram = get_json(f"/diagrams/{summary['id']}")
        except requests.HTTPError as error:
            if error.response.status_code == 404:  # deleted during the export
                continue
            raise
        if diagram.get("parseWarning"):
            print(f"Incomplete diagram {diagram['id']}: {diagram['parseWarning']}")
        for element in diagram["elements"]:
            if element["type"] not in ("textAnnotation", "group"):
                write(element_chunk(diagram, element))
```

Run it with `STORM_URL=https://<your Storm address> STORM_API_KEY=your_key python export.py`.

On repeated exports, compare `versionNumber` and `updatedOn` from the list with the stored values to skip unchanged diagrams. Changes to roles and architecture elements are not reflected in these fields, so run a full export from time to time.

::: tip Full corporate RAG indexing
To include process cards and text regulations in your index, add exports from the [Process registry](./processes.md) (`GET /public-api/v1/processes`, `processes.read` scope) and [Knowledge base (Wiki)](./wiki.md) (`GET /public-api/v1/wiki/pages`, `wiki.read` scope).
:::
