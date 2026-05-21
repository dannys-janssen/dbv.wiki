# Configuration

All backend configuration comes from environment variables. In Docker Compose, set them in `.env`.

## Core variables

| Variable | Required | Default | Description |
|---|:---:|---|---|
| `MONGODB_URI` | ✅ | — | MongoDB connection string |
| `MONGODB_DB` | ✅ | — | Default database |
| `KEYCLOAK_URL` | ✅ | — | Keycloak base URL reachable from dbv |
| `KEYCLOAK_REALM` | ✅ | — | Keycloak realm |
| `KEYCLOAK_CLIENT_ID` | ✅ | — | OAuth2 client ID |
| `SERVER_HOST` |  | `0.0.0.0` | Bind host |
| `SERVER_PORT` |  | `8080` | Bind port |
| `FRONTEND_DIST` |  | `./frontend/dist` | Built frontend assets |
| `DBV_HOST` |  | `dbv.localhost` | Public dbv hostname |
| `KEYCLOAK_PUBLIC_HOST` |  | `keycloak.localhost` | Public Keycloak hostname |
| `TLS_RESOLVER` |  | *(blank)* | Traefik resolver; use `letsencrypt` in production |
| `ACME_EMAIL` |  | `admin@example.com` | Let's Encrypt email |

## MongoDB URI examples

| Scenario | Example |
|---|---|
| Standalone | `mongodb://localhost:27017` |
| With auth | `mongodb://user:pass@host:27017/?authSource=admin` |
| Replica set | `mongodb://h1,h2,h3/?replicaSet=myRS` |
| Atlas SRV | `mongodb+srv://user:pass@cluster.mongodb.net/?retryWrites=true&w=majority` |
| TLS | `mongodb://user:pass@host:27017/?tls=true` |

## TLS overrides

Use these when TLS certificate files cannot be expressed directly in the URI:

| Variable | Description |
|---|---|
| `MONGODB_TLS_CA_FILE` | PEM CA certificate path |
| `MONGODB_TLS_CERT_KEY_FILE` | PEM client certificate + private key path |
| `MONGODB_TLS_ALLOW_INVALID_CERTS` | `true` to skip certificate validation in development |

## Example `.env`

```env
MONGODB_URI=mongodb://mongo:27017
MONGODB_DB=dbv
KEYCLOAK_REALM=master
KEYCLOAK_CLIENT_ID=dbv
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=change_me
DBV_HOST=dbv.localhost
KEYCLOAK_PUBLIC_HOST=keycloak.localhost
TLS_RESOLVER=
ACME_EMAIL=admin@example.com
```

## Related pages

- [[Getting Started]]
- [[Kubernetes Helm]]
