# Configuration

All configuration is passed via environment variables. When using Docker Compose, set them in a `.env` file at the project root.

## Required variables

| Variable | Description |
|---|---|
| `MONGODB_URI` | Full MongoDB connection string (e.g. `mongodb://user:pass@host:27017`) |
| `KEYCLOAK_URL` | Keycloak base URL reachable from the dbv container |
| `KEYCLOAK_REALM` | Keycloak realm name |
| `KEYCLOAK_CLIENT_ID` | OAuth2 client ID registered in Keycloak |

## Optional variables

| Variable | Default | Description |
|---|---|---|
| `MONGODB_DB` | `test` | Default database to open on startup |
| `LISTEN_ADDR` | `0.0.0.0:8080` | Address and port the Axum server binds to |
| `RUST_LOG` | `info` | Log level (`trace`, `debug`, `info`, `warn`, `error`) |

## TLS / certificates

TLS is handled by **Traefik** in Docker Compose and by the **ingress controller** in Kubernetes. The dbv container itself always listens on plain HTTP internally.

## Example `.env`

```env
MONGODB_URI=mongodb://root:secret@mongo:27017
MONGODB_DB=myapp
KEYCLOAK_URL=http://keycloak:8080
KEYCLOAK_REALM=dbv
KEYCLOAK_CLIENT_ID=dbv-client
RUST_LOG=info
```

## Kubernetes / Helm

See [[Kubernetes Helm]] for how these variables map to Helm values.
