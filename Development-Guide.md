# Development Guide

## Prerequisites

- Rust (stable, via [rustup](https://rustup.rs/))
- Node.js 24+
- Docker + Docker Compose
- `cargo-watch` (optional, for hot reload)

## Running locally

```bash
# Start dependencies (MongoDB + Keycloak) only
docker compose up mongo keycloak traefik -d

# Backend
MONGODB_URI=mongodb://root:secret@localhost:27017 \
KEYCLOAK_URL=http://localhost:8081 \
KEYCLOAK_REALM=dbv \
KEYCLOAK_CLIENT_ID=dbv-client \
cargo run

# Frontend (separate terminal)
cd frontend
npm install
npm run dev
```

The Vite dev server proxies `/api` to `http://localhost:8080`.

## Code structure

```
dbv/
├── src/
│   ├── main.rs          # Axum setup, routes
│   ├── auth/
│   │   ├── mod.rs       # JWT validation, JWKS cache
│   │   └── rbac.rs      # ReadAccess / WriteAccess extractors
│   ├── db/
│   │   └── mod.rs       # DbClient MongoDB wrapper
│   ├── routes/
│   │   ├── auth.rs      # Login/logout/me handlers
│   │   ├── data.rs      # All data route handlers
│   │   └── health.rs    # Health check
│   └── openapi.yaml     # OpenAPI 3.0 spec (embedded)
├── frontend/
│   ├── src/
│   │   ├── pages/       # BrowserPage, LoginPage
│   │   ├── components/  # Reusable UI components
│   │   ├── locales/     # i18n translation files (18 languages)
│   │   └── i18n.ts      # i18next configuration
│   └── vite.config.ts
├── kubernetes/
│   └── helm/dbv/        # Helm chart
├── Dockerfile
└── docker-compose.yml
```

## Unit tests

The project has unit tests for both the Rust backend and frontend utilities. Run them before every PR.

### Rust

```bash
cargo test
```

Key test modules:

| Module | What is tested |
|---|---|
| `src/auth/mod.rs` | JWT validation, JWKS cache, claims extraction |
| `src/config.rs` | Env var parsing and defaults |
| `src/db/mod.rs` | `mask_uri_password` and URI helpers |
| `src/errors.rs` | `AppError` → HTTP response mapping |
| `src/routes/data.rs` | Route handler logic |

### Frontend

```bash
cd frontend && npm test
```

Key test files:

| File | What is tested |
|---|---|
| `src/utils/bsonFormat.test.ts` | BSON Extended JSON display helpers |
| `src/utils/mongoSchema.test.ts` | JSON Schema builders for Monaco autocomplete |
| `src/utils/sqlToMql.test.ts` | SQL→MQL translator (WHERE, ORDER BY, SELECT, LIMIT) |

## Before every commit

```bash
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cd frontend && npm run build
```

CI enforces all four checks. Failing any will block the PR.

## PR workflow

1. Create a branch: `git checkout -b feat/my-feature`
2. Make changes and run checks above
3. Commit with a conventional message: `feat:`, `fix:`, `chore:`, `docs:`
4. Push and open a PR: `gh pr create --base main`
5. CI must be green before merging

## Releasing

Tag the commit you want to release:

```bash
git tag v1.2.3
git push origin v1.2.3
```

The Docker workflow automatically builds and publishes the multi-arch image to `ghcr.io/dannys-janssen/dbv:1.2.3`, `:1.2`, `:1`, and `:latest`.

If you need to publish the image without cutting a release tag, run the Docker workflow manually from GitHub Actions. The published image also includes OCI metadata labels so registries can classify it correctly.

## Adding a new API endpoint

1. Add the handler function in `src/routes/`
2. Register the route in `src/main.rs`
3. Add the OpenAPI entry in `src/openapi.yaml`
4. Update the frontend API client if needed
5. Add translations if the feature surfaces new UI strings

## Adding a new language

See [[Internationalisation]].
