# dbv — MongoDB Browser Wiki

**dbv** is a browser-based MongoDB viewer and editor secured with Keycloak OAuth2/JWT. It runs entirely in Docker and exposes a React UI accessible from any browser.

## Key features

- Browse databases and collections in a resizable two-column sidebar
- View, filter, sort, and project documents in **Table** or **Tree** view
- **MQL mode** — MongoDB Query Language with schema-aware Monaco autocomplete
- **SQL mode** — write familiar SQL `SELECT` statements; automatically translated to MQL filter / sort / projection / limit with a live preview
- Edit documents via a schema-driven form editor or full JSON editor in a larger modal
- Manage indexes with partial filter expression support, view schema inference, run aggregation pipelines
- Import / export collections as JSON
- Run arbitrary MongoDB commands from a built-in command palette, including explain plan templates
- Resize query, SQL, aggregation, and command editors to fit your workflow
- See busy indicators and elapsed time for queries, aggregations, and commands
- Manage tabs faster with a right-click context menu for closing other tabs or all tabs
- Role-based access: `dbv-viewer` (read-only) and `dbv-admin` (read + write)
- **18 supported UI languages**

## Pages

| Page | Description |
|---|---|
| [[Getting Started]] | Installation, first-run, Docker Compose quickstart |
| [[Keycloak Setup]] | Creating a realm, client, and user for authentication |
| [[User Guide]] | Using the UI: databases, collections, documents, indexes |
| [[Configuration]] | All environment variables and config options |
| [[Architecture]] | Tech stack, data flow, container topology |
| [[API Reference]] | All 28 REST endpoints at a glance |
| [[OpenAPI Swagger UI]] | Testing the API interactively at `/docs` |
| [[Internationalisation]] | 12 supported languages and how to add more |
| [[Accessibility]] | WCAG 2.1 AA features for keyboard and screen-reader users |
| [[Kubernetes Helm]] | Deploying to Kubernetes with the included Helm chart |
| [[CI CD]] | GitHub Actions workflows, releases, and Dependabot |
| [[Development Guide]] | Contributing, local dev, architecture decisions |

## Quick links

- **Source**: https://github.com/dannys-janssen/dbv
- **Container image**: `ghcr.io/dannys-janssen/dbv`
- **CI status**: [![CI](https://github.com/dannys-janssen/dbv/actions/workflows/ci.yml/badge.svg)](https://github.com/dannys-janssen/dbv/actions/workflows/ci.yml)
