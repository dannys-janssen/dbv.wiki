# Keycloak Setup

dbv uses Keycloak for OAuth2/JWT authentication. The Docker Compose file starts a Keycloak container automatically.

## Default admin credentials

| Field | Value |
|---|---|
| URL | http://keycloak:8080 (internal) or http://localhost:8081 |
| Username | `admin` |
| Password | `admin` (change in production!) |

## Creating a realm

1. Log in to the Keycloak admin console
2. Hover over the realm dropdown (top left) → **Create realm**
3. Set **Realm name** to `dbv` → **Create**

## Creating a client

1. In the `dbv` realm → **Clients** → **Create client**
2. **Client ID**: `dbv-client`
3. **Client Protocol**: `openid-connect`
4. **Root URL**: `https://dbv.localhost`
5. Set **Valid redirect URIs**: `https://dbv.localhost/*`
6. Set **Web origins**: `https://dbv.localhost`
7. **Save**

## Creating roles

1. **Realm roles** → **Create role**
2. Create: `dbv-read` (read-only) and `dbv-write` (full access)

## Creating a user

1. **Users** → **Create user**
2. Set username and email → **Create**
3. **Credentials** tab → set a password → turn off "Temporary"
4. **Role mappings** → assign `dbv-read` and/or `dbv-write`

## Token configuration

dbv expects roles inside the JWT under `realm_access.roles`. No mapper changes are needed — this is the default Keycloak behaviour.
