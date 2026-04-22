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

Runs on **`v*.*.*` tags** and via **manual dispatch**.

- Builds multi-arch image: `linux/amd64` + `linux/arm64`
- Pushes to **`ghcr.io/dannys-janssen/dbv`**
- Adds OCI labels for authors, vendor, title, documentation, source, description, and license metadata

| Trigger | Tags produced |
|---|---|
| Manual dispatch | `:latest`, `:sha-<short>` |
| Tag `v1.2.3` | `:latest`, `:1.2.3`, `:1.2`, `:1`, `:sha-<short>` |

### Dependabot

Weekly PRs for Cargo, npm, and GitHub Actions version pins.

## Releasing

```bash
git tag v1.2.3
git push origin v1.2.3
```

You can also trigger the Docker workflow manually from the **Actions** tab when you need an on-demand publish without creating a new release tag.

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
