# dbv — MongoDB Browser Wiki

**dbv** is a browser-based MongoDB viewer and editor secured with Keycloak OAuth2/JWT. It runs entirely in Docker and exposes a React UI accessible from any browser.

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
