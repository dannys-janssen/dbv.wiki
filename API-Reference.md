# API Reference

The full interactive spec is available at **`/docs`**. This page mirrors the current routes in `src/main.rs`.

## Access model

- `GET /api/health` and `GET /api/connection` do **not** require a token
- `POST /api/auth/login` and `POST /api/auth/refresh` do **not** require a token
- All other endpoints use `Authorization: Bearer <JWT>`

Roles:

- `dbv-viewer` — read access
- `dbv-admin` — read + write access

## Authentication

| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/api/auth/login` | none | Login via Keycloak |
| POST | `/api/auth/refresh` | none | Refresh an access token |

## Health and connection

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/api/health` | none | Ping MongoDB |
| GET | `/api/connection` | none | Current connection info |
| POST | `/api/connection` | viewer+ | Switch to a new MongoDB connection |
| POST | `/api/connection/reconnect` | viewer+ | Reconnect using stored settings |

## Databases and collections

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/api/databases` | viewer+ | List databases |
| POST | `/api/databases/{db}` | admin | Create database with initial collection |
| DELETE | `/api/databases/{db}` | admin | Drop database |
| GET | `/api/databases/{db}/stats` | viewer+ | Database stats |
| GET | `/api/databases/{db}/collections` | viewer+ | List collections |
| POST | `/api/databases/{db}/collections` | admin | Create collection |
| DELETE | `/api/databases/{db}/collections/{collection}` | admin | Drop collection |
| GET | `/api/databases/{db}/collections/{collection}/stats` | viewer+ | Collection stats |

## Documents

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/api/databases/{db}/collections/{collection}/documents` | viewer+ | List documents with page/filter/sort/projection |
| POST | `/api/databases/{db}/collections/{collection}/documents` | admin | Insert a document |
| DELETE | `/api/databases/{db}/collections/{collection}/documents` | admin | Bulk delete by `_id` list or `deleteMany`-style `filter` payload |
| GET | `/api/databases/{db}/collections/{collection}/documents/{id}` | viewer+ | Get document by `_id` |
| PUT | `/api/databases/{db}/collections/{collection}/documents/{id}` | admin | Replace document by `_id` |
| DELETE | `/api/databases/{db}/collections/{collection}/documents/{id}` | admin | Delete document by `_id` |

Bulk delete supports two request shapes:

```json
{ "ids": ["507f1f77bcf86cd799439011", "custom-id"] }
```

```json
{
  "filter": { "status": "inactive" },
  "options": {
    "hint": "_id_",
    "maxTimeMS": 30000
  }
}
```

## Query, schema, indexes, and commands

| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/api/databases/{db}/collections/{collection}/aggregate` | viewer+ | Run aggregation pipeline |
| GET | `/api/databases/{db}/collections/{collection}/schema` | viewer+ | Infer schema from sampled documents |
| GET | `/api/databases/{db}/collections/{collection}/indexes` | viewer+ | List indexes |
| POST | `/api/databases/{db}/collections/{collection}/indexes` | admin | Create index |
| DELETE | `/api/databases/{db}/collections/{collection}/indexes/{name}` | admin | Drop index |
| POST | `/api/databases/{db}/run_command` | admin | Run a MongoDB command |

`POST /api/databases/{db}/run_command` can also execute collection-scoped delete commands. Example:

```json
{
  "command": {
    "delete": "users",
    "deletes": [
      { "q": { "status": "inactive" }, "limit": 0 }
    ]
  },
  "admin": false
}
```

`limit: 0` deletes all matching documents for the collection command, which matches the built-in **delete** command template in the UI.

## Transfer

| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/api/databases/{db}/collections/{collection}/export` | viewer+ | Export JSON |
| GET | `/api/databases/{db}/collections/{collection}/export/bson` | viewer+ | Export BSON |
| POST | `/api/databases/{db}/collections/{collection}/import` | admin | Import JSON |
| POST | `/api/databases/{db}/collections/{collection}/import/bson` | admin | Import BSON |

## OpenAPI

- Raw spec: `GET /api/openapi.yaml`
- UI: [[OpenAPI Swagger UI]]
