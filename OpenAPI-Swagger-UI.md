# OpenAPI / Swagger UI

dbv ships with an interactive API reference.

## URLs

| Path | Purpose |
|---|---|
| `/docs` | Swagger UI |
| `/api/openapi.yaml` | Raw OpenAPI 3.0 YAML |

The UI is served without authentication. Individual endpoints still enforce their own auth rules.

## Testing authenticated endpoints

1. Open `POST /api/auth/login`
2. Click **Try it out**
3. Execute with your username and password
4. Copy `access_token`
5. Click **Authorize**
6. Paste the token without the `Bearer ` prefix

Swagger UI stores the token across refreshes with `persistAuthorization: true`.

## Source of truth

The spec lives in `src/openapi.yaml` and is embedded into the binary at compile time. If a route changes, update the YAML in the same change.
