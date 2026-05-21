# dbv — MongoDB Browser Wiki

**dbv** is a browser-based MongoDB viewer and editor secured with Keycloak OAuth2/JWT authentication. It ships as a Rust + React application, runs cleanly in Docker, and also includes a Helm chart for Kubernetes deployment.

## Key features

- Browse databases and collections in a resizable two-column sidebar
- Open multiple collections in parallel with persistent per-tab state
- Query in **MQL** or **SQL** with Monaco editors and schema-aware autocomplete
- View documents in **Table**, **Tree**, or **JSON** layouts
- Edit documents in a schema-driven **Form** editor or full **JSON** editor
- Import and export collections as **JSON** or **BSON**
- Run aggregation pipelines, inspect inferred schema, and manage indexes
- Switch MongoDB connections at runtime, including optional TLS overrides
- Run MongoDB commands from a built-in command palette
- Enforce role-based access with `dbv-viewer` and `dbv-admin`
- Localise the UI into **18 languages**

## Pages

| Page | Description |
|---|---|
| [[Getting Started]] | Docker Compose quick start and first launch |
| [[Keycloak Setup]] | First-time Keycloak setup for dbv roles, users, and client |
| [[User Guide]] | Day-to-day use of the browser UI |
| [[Configuration]] | Environment variables, TLS options, and connection examples |
| [[Architecture]] | Container topology, request flow, and backend/frontend layout |
| [[API Reference]] | Current REST endpoints and role requirements |
| [[OpenAPI Swagger UI]] | Interactive API docs at `/docs` |
| [[Internationalisation]] | Supported languages and how translations are wired |
| [[Accessibility]] | Current accessibility patterns and UI conventions |
| [[Kubernetes Helm]] | Deploying dbv with the bundled Helm chart |
| [[CI CD]] | GitHub Actions, image publishing, and releases |
| [[Development Guide]] | Local development, project structure, and contribution workflow |

## Quick links

- **Repository**: https://github.com/dannys-janssen/dbv
- **README**: https://github.com/dannys-janssen/dbv/blob/main/README.md
- **Container image**: `ghcr.io/dannys-janssen/dbv`
- **CI**: [actions/workflows/ci.yml](https://github.com/dannys-janssen/dbv/actions/workflows/ci.yml)
- **Docker publish**: [actions/workflows/docker.yml](https://github.com/dannys-janssen/dbv/actions/workflows/docker.yml)
