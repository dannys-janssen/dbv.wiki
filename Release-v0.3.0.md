# Release v0.3.0

**Released:** 2026-07-02

## What's Changed

* #175 feat: add release skill for Copilot CLI by @dannys-janssen
* #174 Theme DocFormEditor for dark-mode parity by @app/copilot-swe-agent
* #172 fix: prevent UI freeze when editing complex documents in form mode by @app/copilot-swe-agent
* #170 chore(deps): Bump axios from 1.18.0 to 1.18.1 in /frontend by @app/dependabot
* #169 chore(deps): Bump i18next from 26.3.1 to 26.3.4 in /frontend by @app/dependabot
* #168 chore(deps-dev): Bump typescript-eslint from 8.61.1 to 8.62.1 in /frontend by @app/dependabot
* #167 chore(deps-dev): Bump @types/node from 26.0.0 to 26.1.0 in /frontend by @app/dependabot
* #166 chore(deps): Bump @mui/material from 7.3.11 to 9.1.2 in /frontend by @app/dependabot
* #165 chore(deps-dev): Bump globals from 17.6.0 to 17.7.0 in /frontend by @app/dependabot
* #164 chore(deps): Bump uuid from 1.23.3 to 1.23.4 by @app/dependabot
* #163 chore(deps-dev): Bump @vitejs/plugin-react from 6.0.2 to 6.0.3 in /frontend by @app/dependabot
* #162 chore(deps-dev): Bump vite from 8.0.16 to 8.1.0 in /frontend by @app/dependabot
* #161 chore(deps): Bump anyhow from 1.0.102 to 1.0.103 by @app/dependabot
* #160 chore(deps): Bump actions/cache from 5 to 6 by @app/dependabot
* #158 chore(deps-dev): Bump typescript-eslint from 8.61.0 to 8.61.1 in /frontend by @app/dependabot
* #157 chore(deps): Bump react-router-dom from 7.17.0 to 7.18.0 in /frontend by @app/dependabot
* #155 chore(deps-dev): Bump @types/node from 25.9.3 to 26.0.0 in /frontend by @app/dependabot
* #154 chore(deps-dev): Bump @vitest/coverage-v8 from 4.1.8 to 4.1.9 in /frontend by @app/dependabot
* #153 chore(deps): Bump tower-http from 0.6.11 to 0.7.0 by @app/dependabot
* #152 chore(deps): Bump actions/checkout from 6 to 7 by @app/dependabot
* #151 Unblock Dependabot security updates by pinning patched `@babel/core` resolution by @app/copilot-swe-agent
* #150 chore(deps-dev): Bump js-yaml from 4.1.1 to 4.2.0 in /frontend by @app/dependabot
* #149 chore(deps): Bump form-data from 4.0.5 to 4.0.6 in /frontend by @app/dependabot
* #148 chore(deps): Bump dompurify from 3.4.0 to 3.4.11 in /frontend by @app/dependabot
* #146 chore(deps): Bump axios from 1.16.1 to 1.18.0 in /frontend by @app/dependabot
* #145 chore(deps-dev): Bump eslint-plugin-react-refresh from 0.5.2 to 0.5.3 in /frontend by @app/dependabot
* #144 chore(deps-dev): Bump @types/node from 25.9.1 to 25.9.3 in /frontend by @app/dependabot
* #143 chore(deps-dev): Bump typescript-eslint from 8.60.1 to 8.61.0 in /frontend by @app/dependabot
* #142 chore(deps): Bump uuid from 1.23.2 to 1.23.3 by @app/dependabot
* #140 chore(deps-dev): Bump @types/react from 19.2.16 to 19.2.17 in /frontend by @app/dependabot

## Docker Image

```
docker pull ghcr.io/dannys-janssen/dbv:v0.3.0
docker pull ghcr.io/dannys-janssen/dbv:0.3.0
docker pull ghcr.io/dannys-janssen/dbv:latest
```

## Upgrade

### Docker Compose

```yaml
image: ghcr.io/dannys-janssen/dbv:0.3.0
```

### Helm

```bash
helm upgrade dbv ./kubernetes/helm/dbv --set image.tag=0.3.0
```

## Full Changelog

https://github.com/dannys-janssen/dbv/compare/v0.2.9...v0.3.0
