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
git switch main
git pull --ff-only origin main
# Ensure the release/version bump commit is already on main before tagging
git tag -a v1.0.0 -m "v1.0.0"
git push origin v1.0.0
```

That triggers image publishing to GitHub Container Registry.

### Safe release flow

1. Create the version bump in the repository files (`Cargo.toml`, `Cargo.lock`, Helm chart, OpenAPI spec, and any other release metadata).
2. Merge that commit into `main`.
3. Tag the commit from `main`.
4. Push the tag.

Do **not** create the release commit only on a topic branch after that branch has already been merged. If the tag points at a commit that is not reachable from `main`, GitHub Releases and container publishing will still work, but `main` will not contain the release metadata.

### Recommended verification

```bash
git rev-parse v1.0.0^{}
git branch -r --contains v1.0.0^{}
```

`origin/main` should appear in the second command's output.

## Dependabot

`.github/dependabot.yml` opens weekly updates for:

- Cargo dependencies
- npm dependencies
- GitHub Actions
