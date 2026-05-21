# CI/CD

## CI workflow

`.github/workflows/ci.yml` runs on pushes and pull requests to `main`.

| Job | Steps |
|---|---|
| Rust | `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo test --all-features` |
| Frontend | `npm ci`, `npm run build` |

The workflow uses explicit permissions and concurrency cancellation.

## Docker workflow

`.github/workflows/docker.yml` runs on `v*.*.*` tags and `workflow_dispatch`.

- Builds `linux/amd64` and `linux/arm64`
- Pushes to `ghcr.io/dannys-janssen/dbv`
- Publishes OCI metadata labels
- Uses GitHub Actions cache for Docker layers

| Trigger | Tags produced |
|---|---|
| Manual dispatch | `latest`, `sha-<short>` |
| Tag `v1.2.3` | `latest`, `1.2.3`, `1.2`, `1`, `sha-<short>` |

## Releases

```bash
git tag v1.0.0
git push origin v1.0.0
```

That triggers image publishing to GitHub Container Registry.

## Dependabot

`.github/dependabot.yml` opens weekly updates for:

- Cargo dependencies
- npm dependencies
- GitHub Actions
