# CI/CD

## Workflows

### CI (`.github/workflows/ci.yml`)

Runs on every **push** and **pull request** to `main`.

| Job | Steps |
|---|---|
| **Rust** | `cargo fmt --check` → `cargo clippy -D warnings` → `cargo test` |
| **Frontend** | `npm ci` → `npm run build` → `npm test` |

Workflows use explicit `permissions` blocks (principle of least privilege) to satisfy code-scanning security rules.

### Docker (`.github/workflows/docker.yml`)

Runs on **push to `main`** and on **`v*.*.*` tags**.

- Builds multi-arch image: `linux/amd64` + `linux/arm64`
- Pushes to **`ghcr.io/dannys-janssen/dbv`**

| Trigger | Tags produced |
|---|---|
| Push to `main` | `:latest`, `:sha-<short>` |
| Tag `v1.2.3` | `:1.2.3`, `:1.2`, `:1`, `:sha-<short>` |

### Dependabot

Weekly PRs for Cargo, npm, and GitHub Actions version pins.

## Releasing

```bash
git tag v1.2.3
git push origin v1.2.3
```

## Development workflow

```bash
git checkout -b feat/my-change
# ... make changes ...
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cd frontend && npm run build
git commit -m "feat: description"
git push -u origin feat/my-change
gh pr create --base main
```
