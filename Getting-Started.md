# Getting Started

## Prerequisites

- Docker
- Docker Compose v2

## Quick start

```bash
git clone https://github.com/dannys-janssen/dbv.git
cd dbv
cp .env.example .env
# Edit .env and set a secure KEYCLOAK_ADMIN_PASSWORD
```

Add the local hostnames:

```bash
echo '127.0.0.1  dbv.localhost keycloak.localhost' | sudo tee -a /etc/hosts
```

Start the stack:

```bash
docker compose up -d
```

This starts four services:

| Service | Purpose |
|---|---|
| `traefik` | HTTPS reverse proxy and routing |
| `dbv` | Rust backend + React frontend |
| `mongo` | MongoDB |
| `keycloak` | Authentication server |

Open:

| URL | Description |
|---|---|
| `https://dbv.localhost` | dbv application |
| `https://keycloak.localhost` | Keycloak admin console |
| `http://localhost:8888` | Traefik dashboard |

> In local development, Traefik serves a self-signed certificate. Your browser will show a warning the first time.

## First login

Before you can use dbv, create Keycloak roles, a user, and a client as described in [[Keycloak Setup]].

## Environment

At minimum, review:

| Variable | Default |
|---|---|
| `MONGODB_URI` | `mongodb://mongo:27017` |
| `MONGODB_DB` | `dbv` |
| `KEYCLOAK_REALM` | `master` |
| `KEYCLOAK_CLIENT_ID` | `dbv` |
| `DBV_HOST` | `dbv.localhost` |
| `KEYCLOAK_PUBLIC_HOST` | `keycloak.localhost` |

See [[Configuration]] for the full reference.

## Stopping

```bash
docker compose down
docker compose down -v
```
