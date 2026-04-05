# Getting Started

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) 24+
- [Docker Compose](https://docs.docker.com/compose/install/) v2+
- A running Keycloak instance (see [[Keycloak Setup]])

## Quick start

```bash
git clone https://github.com/dannys-janssen/dbv.git
cd dbv
cp .env.example .env   # edit values as needed
docker compose up -d
```

Then open **https://dbv.localhost** in your browser.

> Traefik handles TLS termination. On first run, accept the self-signed cert (dev only). In production, use a real cert via cert-manager or a trusted CA.

## Environment variables

Copy `.env.example` to `.env` and set at minimum:

| Variable | Example |
|---|---|
| `MONGODB_URI` | `mongodb://root:pass@mongo:27017` |
| `KEYCLOAK_URL` | `http://keycloak:8080` |
| `KEYCLOAK_REALM` | `dbv` |
| `KEYCLOAK_CLIENT_ID` | `dbv-client` |

See [[Configuration]] for the full list.

## Stopping

```bash
docker compose down          # stop containers
docker compose down -v       # also remove volumes (data loss!)
```

## Upgrading

```bash
docker compose pull
docker compose up -d
```
