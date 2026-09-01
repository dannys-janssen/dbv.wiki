# Release v0.3.2

**Released:** 2026-09-02

## What's Changed

* #273 chore(deps): Bump @mui/material from 9.3.1 to 9.4.0 in /frontend by @app/dependabot
* #272 chore(deps-dev): Bump @types/node from 26.2.0 to 26.4.0 in /frontend by @app/dependabot
* #271 chore(deps): Bump axios from 1.19.0 to 1.20.0 in /frontend by @app/dependabot
* #270 chore(deps-dev): Bump eslint-plugin-react-refresh from 0.5.4 to 0.5.5 in /frontend by @app/dependabot
* #269 chore(deps-dev): Bump typescript-eslint from 8.67.0 to 8.68.0 in /frontend by @app/dependabot
* #268 chore(deps): Bump mongodb from 3.8.0 to 3.8.2 by @app/dependabot
* #267 chore(deps-dev): Bump @types/react-dom from 19.2.4 to 19.2.5 in /frontend by @app/dependabot
* #266 chore(deps): Bump uuid from 1.24.1 to 1.26.0 by @app/dependabot
* #265 chore(deps-dev): Bump @vitejs/plugin-react from 6.1.0 to 6.1.1 in /frontend by @app/dependabot
* #264 chore(deps): Bump i18next from 26.3.6 to 26.4.0 in /frontend by @app/dependabot
* #263 chore(deps): Bump react-i18next from 17.0.11 to 17.0.12 in /frontend by @app/dependabot
* #250 fix: display UUID values in TreeView instead of [UUID] placeholder by @app/copilot-swe-agent
* #241 fix: mask password in MongoDB URI before logging by @app/copilot-swe-agent

## Commits

```
1462a22 chore: release v0.3.2
e373107 chore(deps-dev): Bump eslint-plugin-react-refresh in /frontend (#270)
a79fa85 chore(deps-dev): Bump typescript-eslint in /frontend (#269)
a7889bc chore(deps): Bump @mui/material from 9.3.1 to 9.4.0 in /frontend (#273)
fd515d1 chore(deps-dev): Bump @types/node from 26.2.0 to 26.4.0 in /frontend (#272)
b60fe6c chore(deps): Bump axios from 1.19.0 to 1.20.0 in /frontend (#271)
1b04784 chore(deps): Bump mongodb from 3.8.0 to 3.8.2 (#268)
6e94788 chore(deps-dev): Bump @types/react-dom in /frontend (#267)
882e911 chore(deps): Bump uuid from 1.24.1 to 1.26.0 (#266)
b6564ca chore(deps-dev): Bump @vitejs/plugin-react in /frontend (#265)
1383207 chore(deps): Bump i18next from 26.3.6 to 26.4.0 in /frontend (#264)
4962b2a chore(deps): Bump react-i18next from 17.0.11 to 17.0.12 in /frontend (#263)
d9e701a chore(deps-dev): Bump @vitejs/plugin-react in /frontend (#261)
3638b2a chore(deps-dev): Bump vite from 8.2.1 to 8.2.2 in /frontend (#260)
615a43d chore(deps-dev): Bump vitest from 4.1.10 to 4.1.11 in /frontend (#259)
89a385a chore(deps): Bump uuid from 1.24.0 to 1.24.1 (#258)
962778f chore(deps-dev): Bump typescript-eslint in /frontend (#257)
5d5b847 chore(deps-dev): Bump @types/node from 26.1.2 to 26.2.0 in /frontend (#256)
fe13dc3 chore(deps-dev): Bump globals from 17.9.0 to 17.11.0 in /frontend (#255)
92e4878 chore(deps-dev): Bump eslint-plugin-react-refresh in /frontend (#254)
afc067e chore(deps): Bump thiserror from 2.0.19 to 2.0.20 (#253)
c0860d3 chore(deps): Bump futures from 0.3.33 to 0.3.34 (#252)
7d7bacc chore(deps): Bump async-trait from 0.1.91 to 0.1.92 (#251)
db35790 fix: display UUID values in TreeView instead of [UUID] placeholder (#250)
4721e86 fix: mask password in MongoDB URI before logging
```

## Docker Image

```
docker pull ghcr.io/dannys-janssen/dbv:v0.3.2
docker pull ghcr.io/dannys-janssen/dbv:0.3.2
docker pull ghcr.io/dannys-janssen/dbv:latest
```

## Upgrade

Update your `docker-compose.yml` or Helm `values.yaml` to reference the new version tag.

### Docker Compose

```yaml
image: ghcr.io/dannys-janssen/dbv:0.3.2
```

### Helm

```bash
helm upgrade dbv ./kubernetes/helm/dbv --set image.tag=0.3.2
```

## Full Changelog

https://github.com/dannys-janssen/dbv/compare/v0.3.1...v0.3.2
