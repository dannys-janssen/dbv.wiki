# Architecture

## Container topology

```text
browser (HTTPS)
  └── Traefik v3
        ├── https://dbv.localhost       → dbv:8080
        └── https://keycloak.localhost  → keycloak:8080

dbv
  ├── Axum API under /api/*
  ├── static React build from frontend/dist
  ├── MongoDB client connection
  └── Keycloak JWKS validation
```

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Rust, Axum 0.8, Tokio |
| MongoDB driver | `mongodb` 3.7 |
| Frontend | React 19, TypeScript, Vite 8 |
| Auth | Keycloak OIDC, RS256 JWT validation via JWKS |
| API docs | Embedded OpenAPI YAML + Swagger UI |
| Proxy / TLS | Traefik v3 |
| Deployment | Docker Compose and Helm |

## Request flow

1. The browser calls `/api/*` with a bearer token
2. dbv validates the JWT against Keycloak's JWKS endpoint
3. `ReadAccess` and `WriteAccess` enforce `dbv-viewer` and `dbv-admin`
4. Route handlers use a shared `DbClient`
5. Responses are returned as JSON or BSON-aware payloads

## Backend structure

- `src/main.rs` wires the router and static file serving
- `src/auth/mod.rs` handles claims extraction and JWKS caching
- `src/auth/rbac.rs` enforces read/write roles
- `src/db/mod.rs` owns the MongoDB client and connection metadata
- `src/routes/data.rs` handles CRUD, aggregate, stats, indexes, and commands
- `src/routes/transfer.rs` handles JSON and BSON import/export
- `src/routes/connection.rs` handles connection inspection and reconnect/swap

## Frontend structure

- `frontend/src/pages/BrowserPage.tsx` owns the app shell and tabs
- `frontend/src/components/CollectionView.tsx` owns per-collection state
- `frontend/src/utils/sqlToMql.ts` translates SQL `SELECT` to MQL state
- `frontend/src/utils/mongoSchema.ts` builds Monaco JSON schemas
- `frontend/src/utils/bsonFormat.ts` renders Extended JSON values cleanly

## BSON handling

dbv uses MongoDB Extended JSON for document editing and transport. The UI understands both relaxed and canonical forms for values such as dates, ObjectIds, UUIDs, long integers, and decimals.
