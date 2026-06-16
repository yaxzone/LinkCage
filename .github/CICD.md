# CI/CD

GitHub Actions pipeline for LinkCage.

## Workflows

| Workflow | Trigger | What it does |
|----------|---------|--------------|
| `ci.yml` | every PR + push to `master` | Python lint (fatal rules) + byte-compile + `pytest`; `shellcheck` (`setup.sh`, `host/launcher.sh`); `PSScriptAnalyzer` (`setup.ps1`); manifest JSON validation + `web-ext lint` |
| `image-scan.yml` | `docker/**` changes, weekly cron, manual | Build the hardened sandbox image and Trivy-scan it; **fails on fixable HIGH/CRITICAL** CVEs |
| `release.yml` | push a `v*` tag | Build + push `luisyax/linkcage-sandbox:hardened` (and `:vX.Y.Z`) to Docker Hub; build per-browser extension zips and attach them to a GitHub Release |

## Required repository secrets

Set under **Settings → Secrets and variables → Actions**:

| Secret | Used by | Notes |
|--------|---------|-------|
| `DOCKERHUB_USERNAME` | `release.yml` | Docker Hub account that owns `luisyax/linkcage-sandbox` |
| `DOCKERHUB_TOKEN` | `release.yml` | Docker Hub **access token** (not the password) with read/write |

CI (`ci.yml`) and the image scan need **no secrets**.

## Cutting a release

```bash
git tag v1.1.0
git push origin v1.1.0
```

The image and extension zips publish automatically. Submitting the zips to the
Chrome Web Store / Edge Add-ons / AMO remains a manual step.
