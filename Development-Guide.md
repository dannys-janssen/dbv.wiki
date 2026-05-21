# Development Guide

## Prerequisites

- Rust stable
- Node.js 24+
- Docker + Docker Compose v2

## Local development

### 1. Start infrastructure

```bash
docker compose up -d traefik mongo keycloak
```

### 2. Run the backend

```bash
cp .env.example .env
# Edit .env — set MONGODB_URI=mongodb://localhost:27017 if you want a local backend
export $(grep -v '^#' .env | xargs)
cargo run
```

The backend listens on `http://localhost:8080`.

### 3. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Vite serves the UI on `http://localhost:5173` and proxies `/api` to `http://localhost:8080`.

### 4. Production build

```bash
cd frontend && npm run build && cd ..
cargo build --release
```

## Project structure

```text
src/
├── main.rs
├── config.rs
├── state.rs
├── errors.rs
├── auth/
│   ├── mod.rs
│   └── rbac.rs
├── db/mod.rs
└── routes/
    ├── auth_proxy.rs
    ├── connection.rs
    ├── data.rs
    ├── health.rs
    ├── openapi.rs
    ├── schema.rs
    └── transfer.rs

frontend/src/
├── api/
├── components/
├── context/
├── locales/
├── pages/
└── utils/
```

## Validation commands

Backend:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

Frontend:

```bash
cd frontend
npm run build
npm test
```

## Adding a new route

1. Add the handler in `src/routes/<feature>.rs`
2. Register it in `src/main.rs`
3. Export the module from `src/routes/mod.rs`
4. Add the frontend client call in `frontend/src/api/mongo.ts`
5. Update `src/openapi.yaml`
6. Add translations for any new UI strings

## Areas worth knowing

- JWT validation and JWKS caching live in `src/auth/mod.rs`
- Role enforcement lives in `src/auth/rbac.rs`
- MongoDB connection management lives in `src/db/mod.rs` and `src/routes/connection.rs`
- SQL-to-MQL translation lives in `frontend/src/utils/sqlToMql.ts`
- Monaco JSON schemas live in `frontend/src/utils/mongoSchema.ts`

## Internationalisation

See [[Internationalisation]].
