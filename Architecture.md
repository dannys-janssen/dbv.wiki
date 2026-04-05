# Architecture

## Container topology

```
Browser
  │  HTTPS
  ▼
Traefik (reverse proxy / TLS termination)
  │  HTTP  
  ├──▶ dbv (Rust/Axum + embedded React SPA)
  │         │  MongoDB wire protocol
  │         ├──▶ MongoDB
  │         │  HTTPS (JWKS endpoint)
  │         └──▶ Keycloak
  └──▶ Keycloak (admin console)
```

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Rust · Axum 0.8 · Tokio async runtime |
| Database driver | mongodb 3 (official async driver) |
| Auth | JWT validation via JWKS (Keycloak) |
| Frontend | React 18 · TypeScript · Vite |
| Styling | CSS modules |
| i18n | react-i18next (12 languages) |
| API docs | utoipa + Swagger UI (`/docs`) |
| Container | Multi-arch Docker image (amd64 + arm64) |
| Proxy | Traefik v3 |
| Orchestration | Docker Compose · Helm chart |

## Request flow

1. Browser sends `Authorization: Bearer <JWT>` with every API request
2. Axum middleware fetches the JWKS from Keycloak (cached for 5 minutes)
3. JWT signature is verified; `realm_access.roles` is checked
4. `ReadAccess` extractor requires role `dbv-read`; `WriteAccess` requires `dbv-write`
5. Route handler calls `DbClient` which wraps the MongoDB async driver
6. Response is serialised to JSON and returned

## Single binary

The React SPA is built at Docker image build time and embedded into the Rust binary via `include_str!` / static file serving. No separate web server is needed — the same Axum process serves both the API (`/api/*`) and the frontend.

## BSON handling

MongoDB's native BSON types (ObjectId, Date, Decimal128, etc.) are serialised to MongoDB Extended JSON v2 format for the API. The frontend renders these with type-aware display components.
