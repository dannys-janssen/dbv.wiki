# Kubernetes / Helm

A Helm chart is included at `kubernetes/helm/dbv/`.

> The chart deploys **only the dbv container**. MongoDB and Keycloak are assumed to be running externally or already deployed in-cluster.

## Install

```bash
helm install dbv ./kubernetes/helm/dbv \
  --set config.mongodbUri="mongodb://user:pass@mongo-host:27017" \
  --set config.keycloakUrl="https://auth.yourdomain.com" \
  --set config.keycloakRealm="dbv" \
  --set config.keycloakClientId="dbv-client" \
  --set ingress.host="dbv.yourdomain.com"
```

## Upgrade

```bash
helm upgrade dbv ./kubernetes/helm/dbv --reuse-values \
  --set image.tag="1.2.0"
```

## Key values

| Value | Default | Description |
|---|---|---|
| `image.repository` | `ghcr.io/dannys-janssen/dbv` | Container image |
| `image.tag` | `latest` | Image tag |
| `config.mongodbUri` | *(required)* | MongoDB connection string — stored in a Secret |
| `config.mongodbDb` | `test` | Default database |
| `config.keycloakUrl` | *(required)* | Keycloak URL reachable from the pod |
| `config.keycloakRealm` | *(required)* | Keycloak realm |
| `config.keycloakClientId` | *(required)* | OAuth2 client ID |
| `ingress.enabled` | `true` | Create an Ingress resource |
| `ingress.host` | `dbv.localhost` | Hostname for the Ingress |
| `replicaCount` | `1` | Number of replicas |
| `autoscaling.enabled` | `false` | Enable HPA |

## Probes

Both liveness and readiness probes hit `GET /api/health`.

## Lint

```bash
helm lint ./kubernetes/helm/dbv \
  --set config.mongodbUri=x \
  --set config.keycloakUrl=x \
  --set config.keycloakRealm=x \
  --set config.keycloakClientId=x
```
