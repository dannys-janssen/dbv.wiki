# Keycloak Setup

dbv validates Keycloak-issued bearer tokens and reads roles from `realm_access.roles`.

## Admin console

Open `https://keycloak.localhost` and sign in with the admin credentials from your `.env` file.

Default values from `.env.example`:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `admin` |
| Realm used by dbv | `master` |
| Client ID used by dbv | `dbv` |

## Create roles

1. Open **Realm roles**
2. Click **Create role**
3. Create `dbv-admin`
4. Create `dbv-viewer`

`dbv-viewer` is read-only. `dbv-admin` has read and write access.

## Create a user

1. Open **Users** → **Add user**
2. Enter a username and create the user
3. Open **Credentials** → **Set password**
4. Disable **Temporary**
5. Open **Role mapping** → **Assign role**
6. Assign either `dbv-admin` or `dbv-viewer`

## Create a client

1. Open **Clients** → **Create client**
2. Set **Client ID** to the value of `KEYCLOAK_CLIENT_ID` in `.env` (default: `dbv`)
3. Enable **Direct access grants**
4. Set **Valid redirect URIs** to `https://dbv.localhost/*`
5. Save

## Notes

- dbv uses password-grant login through `POST /api/auth/login`
- Tokens are refreshed through `POST /api/auth/refresh`
- No custom mapper is required as long as the roles are present in `realm_access.roles`
