# OpenAPI / Swagger UI

An interactive API reference is bundled with the app and available without authentication.

## Accessing Swagger UI

Navigate to **`/docs`** while the app is running:

- Local: https://dbv.localhost/docs
- Production: https://your-domain.com/docs

## Getting a token for testing

1. In Swagger UI, scroll to `POST /api/auth/login`
2. Click **Try it out** → enter your username and password → **Execute**
3. Copy the `access_token` value from the response
4. Click **Authorize** (padlock icon, top right)
5. Paste the token — Swagger UI automatically prepends `Bearer `
6. Click **Authorize** → **Close**

All subsequent requests will include the `Authorization` header.

> `persistAuthorization: true` means the token survives page refresh.

## Raw spec

The OpenAPI 3.0 YAML spec is also available at:

```
GET /api/openapi.yaml
```

You can import this into Postman, Insomnia, or any other API tool.

## Keeping the spec in sync

The spec lives at `src/openapi.yaml` and is embedded into the binary at compile time via `include_str!`. When adding or modifying routes, update this file in the same PR.
