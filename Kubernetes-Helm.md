# Kubernetes / Helm

The Helm chart lives in `kubernetes/helm/dbv/`.

> The chart deploys **only dbv**. MongoDB and Keycloak must already exist in-cluster or externally.

## Minimal install

```bash
helm install dbv ./kubernetes/helm/dbv \
  --set image.repository=ghcr.io/your-org/dbv \
  --set config.mongodbUri="mongodb://user:pass@mongo:27017" \
  --set config.keycloakUrl="http://keycloak.keycloak.svc.cluster.local:8080" \
  --set config.keycloakRealm="dbv" \
  --set config.keycloakClientId="dbv" \
  --set ingress.hosts[0].host=dbv.example.com
```

## Existing secret

`MONGODB_URI` can come from an existing Kubernetes Secret:

```bash
kubectl create secret generic my-mongo-secret --from-literal=MONGODB_URI="mongodb://..."
helm install dbv ./kubernetes/helm/dbv --set existingSecret=my-mongo-secret ...
```

## Important values

| Value | Default | Description |
|---|---|---|
| `image.repository` | `ghcr.io/dannys-janssen/dbv` | Image repository |
| `image.tag` | chart `appVersion` | Image tag override |
| `config.mongodbUri` | `""` | MongoDB URI stored in a Secret |
| `config.mongodbDb` | `test` | Default database |
| `config.keycloakUrl` | `""` | Keycloak URL reachable from the pod |
| `config.keycloakRealm` | `""` | Keycloak realm |
| `config.keycloakClientId` | `""` | OAuth2 client ID |
| `config.mongodbTlsCaFile` | `""` | Optional CA file path |
| `config.mongodbTlsCertKeyFile` | `""` | Optional client cert/key path |
| `config.mongodbTlsAllowInvalidCerts` | `"false"` | Allow invalid certs in dev |
| `existingSecret` | `""` | Existing Secret containing `MONGODB_URI` |
| `ingress.enabled` | `true` | Create Ingress |
| `autoscaling.enabled` | `false` | Enable HPA |

## Probes and rollout behavior

- Liveness and readiness probes both hit `GET /api/health`
- Config and secret changes trigger a rollout through checksum annotations

## Lint

```bash
helm lint ./kubernetes/helm/dbv \
  --set config.mongodbUri=x \
  --set config.keycloakUrl=x \
  --set config.keycloakRealm=x \
  --set config.keycloakClientId=x
```
