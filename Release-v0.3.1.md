# Release v0.3.1

**Released:** 2026-08-04

## What's Changed

* #238 Fix SQL date/datetime filters to emit Extended JSON dates in SQL→MQL translation by @copilot-swe-agent
* #236 Enable Monaco context menu in CollectionView Documents editors by @copilot-swe-agent
* #234 chore(deps): Bump react-router-dom from 7.18.1 to 7.18.2 in /frontend by @dependabot
* #233 chore(deps-dev): Bump vite from 8.1.5 to 8.2.0 in /frontend by @dependabot
* #232 chore(deps-dev): Bump typescript from 5.9.3 to 7.0.2 in /frontend by @dependabot
* #231 chore(deps-dev): Bump @vitejs/plugin-react from 6.0.4 to 6.0.5 in /frontend by @dependabot
* #230 chore(deps-dev): Bump @types/react-dom from 19.2.3 to 19.2.4 in /frontend by @dependabot
* #229 chore(deps): Bump axios from 1.18.1 to 1.19.0 in /frontend by @dependabot
* #228 chore(deps-dev): Bump @types/react from 19.2.17 to 19.2.18 in /frontend by @dependabot
* #226 fix: downgrade typescript to resolve typescript-eslint peer dependency conflict by @copilot-swe-agent
* #225 chore(deps): Bump quinn-proto from 0.11.14 to 0.11.16 by @dependabot
* #215 fix: keep pagination bar always visible in Documents tab by @copilot-swe-agent
* #213 Fix nested array/object expansion in Documents TreeView by @copilot-swe-agent

## Commits

```
980a779 chore: release v0.3.1
5c6cafa fix(sql): coerce SQL date predicates to Extended JSON $date
cb7ce3d Fix Monaco context menu in documents editors
6228959 fix: downgrade typescript to ~6.0.3 for typescript-eslint compatibility
6f98865 fix(frontend): prevent nested tree toggle clicks from bubbling
0cce0c6 fix(frontend): treat arrays as expandable nodes in TreeView
6c25c9f fix: keep pagination bar always visible in Documents tab
```

## Docker Image

```
docker pull ghcr.io/dannys-janssen/dbv:v0.3.1
docker pull ghcr.io/dannys-janssen/dbv:0.3.1
docker pull ghcr.io/dannys-janssen/dbv:latest
```

## Upgrade

Update your `docker-compose.yml` or Helm `values.yaml` to reference the new version tag.

### Docker Compose

```yaml
image: ghcr.io/dannys-janssen/dbv:0.3.1
```

### Helm

```bash
helm upgrade dbv ./kubernetes/helm/dbv --set image.tag=0.3.1
```

## Full Changelog

https://github.com/dannys-janssen/dbv/compare/v0.3.0...v0.3.1
