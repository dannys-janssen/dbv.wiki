# API Reference

The full interactive spec is available at **`/docs`** (Swagger UI). Below is a quick reference.

For details on request/response bodies, see the [OpenAPI spec](https://github.com/dannys-janssen/dbv/blob/main/src/openapi.yaml) or [[OpenAPI Swagger UI]].

## Authentication

All endpoints (except `/api/health` and `/api/auth/login`) require:

```
Authorization: Bearer <JWT>
```

## Endpoints

### Auth
| Method | Path | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Exchange credentials for JWT |
| `POST` | `/api/auth/logout` | Invalidate session |
| `GET` | `/api/auth/me` | Current user info |

### Health
| Method | Path | Description |
|---|---|---|
| `GET` | `/api/health` | Liveness check |

### Databases
| Method | Path | Description |
|---|---|---|
| `GET` | `/api/databases` | List all databases |
| `DELETE` | `/api/databases/{db}` | Drop a database |

### Collections
| Method | Path | Description |
|---|---|---|
| `GET` | `/api/databases/{db}/collections` | List collections |
| `POST` | `/api/databases/{db}/collections` | Create collection |
| `DELETE` | `/api/databases/{db}/collections/{coll}` | Drop collection |
| `GET` | `/api/databases/{db}/collections/{coll}/stats` | Collection stats |

### Documents
| Method | Path | Description |
|---|---|---|
| `GET` | `/api/databases/{db}/collections/{coll}/documents` | List (filter/sort/page) |
| `POST` | `/api/databases/{db}/collections/{coll}/documents` | Insert one |
| `PUT` | `/api/databases/{db}/collections/{coll}/documents/{id}` | Replace one |
| `DELETE` | `/api/databases/{db}/collections/{coll}/documents/{id}` | Delete one |
| `DELETE` | `/api/databases/{db}/collections/{coll}/documents` | Delete many (by filter) |

### Schema & Aggregation
| Method | Path | Description |
|---|---|---|
| `GET` | `/api/databases/{db}/collections/{coll}/schema` | Inferred schema |
| `POST` | `/api/databases/{db}/collections/{coll}/aggregate` | Run pipeline |

### Indexes
| Method | Path | Description |
|---|---|---|
| `GET` | `/api/databases/{db}/collections/{coll}/indexes` | List indexes |
| `POST` | `/api/databases/{db}/collections/{coll}/indexes` | Create index (supports partial filter expression) |
| `DELETE` | `/api/databases/{db}/collections/{coll}/indexes/{name}` | Drop index |

### Import / Export
| Method | Path | Description |
|---|---|---|
| `GET` | `/api/databases/{db}/collections/{coll}/export` | Export JSON/CSV |
| `POST` | `/api/databases/{db}/collections/{coll}/import` | Import JSON/CSV |

### Commands
| Method | Path | Description |
|---|---|---|
| `POST` | `/api/databases/{db}/command` | Run raw MongoDB command, including explain plan templates |
