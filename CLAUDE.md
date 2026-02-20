# CLAUDE.md - AI Assistant Guide for cw-service-environments

## Repository Overview

This is a **GitOps configuration-only repository** containing environment-specific Helm values for the `paved-road-service`. It does NOT contain application source code, Helm chart templates, or CI/CD pipeline definitions.

**Key principle**: All files in this repository are YAML configuration files that Helm and ArgoCD consume. The only things that ever change here are:
- `image.tag` values — updated automatically by Kargo (never edit manually)
- Helm value overrides — updated by humans via PRs

## Repository Structure

```
environments/
├── dev/
│   ├── dev.yaml          # Default dev (1 replica, debug logging, Always pull)
│   └── devprod.yaml      # Shadow prod in dev cluster (mirrors prod config)
├── lab/
│   ├── qa1.yaml          # QA environment 1 (2 replicas, info logging)
│   ├── qa2.yaml          # QA environment 2 (2 replicas, info logging)
│   ├── qa3.yaml          # QA environment 3 (2 replicas, info logging)
│   └── qaprod.yaml       # Shadow prod in lab cluster (mirrors prod config)
└── prod/
    ├── preview.yaml      # Pre-production validation (sync wave 0, deploys FIRST)
    ├── prod.yaml         # Production default (sync wave 1, 3 replicas, autoscaling 3-20)
    ├── pp1.yaml          # Production A/B testing variant
    ├── apptest1.yaml     # Application testing in prod
    └── apptest2.yaml     # Application testing in prod
```

## Critical Constraints for AI Assistants

### NEVER do these:
1. **Do not edit `image.tag`** — this field is managed exclusively by Kargo. Leave it as `tag: ''` if empty.
2. **Do not commit secrets** — DATABASE_URL and other credentials must reference Kubernetes Secrets via `secretKeyRef`, never inline values.
3. **Do not create new environment files** without understanding the full Kargo/ArgoCD pipeline — new files must be registered in the `gitops-platform` repository too.
4. **Do not change the `ENVIRONMENT` or `FLAVOR` env vars** unless explicitly requested — these identify the deployment to observability systems.
5. **Do not add Helm chart template logic** — this repo is values-only. Templates live in `helm-charts-paved-road`.

### ALWAYS do these:
1. **Validate YAML syntax** before committing — use `helm template` or a YAML linter.
2. **Follow existing patterns** — replicate the structure of existing files when adding new config.
3. **Keep only environment-specific overrides** — do not duplicate values already set as chart defaults.
4. **Use PRs for human changes** — direct pushes to `master`/`main` are reserved for Kargo bot.

## Configuration Schema

Each YAML file is a Helm values override. Common top-level keys and their conventions:

| Key | Description | Notes |
|-----|-------------|-------|
| `replicaCount` | Base replica count | Dev: 1, QA: 2, Prod: 3 |
| `image.repository` | Image path without tag | Always `cloudwalkersinc/paved-road-service` |
| `image.tag` | Image tag | **Kargo-managed. Never edit.** |
| `image.pullPolicy` | Pull policy | Dev: `Always`, others: `IfNotPresent` |
| `service.ports` | Service port definitions | HTTP on 8080, metrics on 9090 (prod/preview only) |
| `env` | Environment variables | Include `ENVIRONMENT`, `FLAVOR`, `LOG_LEVEL` |
| `resources.requests` | Guaranteed resource floor | Dev: 100m/128Mi, Prod: 500m/512Mi |
| `resources.limits` | Resource ceiling | Dev: 500m/512Mi, Prod: 2000m/2Gi |
| `autoscaling` | HPA configuration | Disabled in dev, enabled in QA/Prod |
| `livenessProbe` | Health check at `/health` | `initialDelaySeconds: 30`, `periodSeconds: 10` |
| `readinessProbe` | Readiness at `/ready` | `initialDelaySeconds: 10`, `periodSeconds: 5` |
| `ingress` | Nginx ingress config | TLS required in prod via cert-manager |

## Environment Comparison

| Aspect | dev | qa1-3 | qaprod/devprod | preview | prod | pp1/apptest* |
|--------|-----|-------|----------------|---------|------|--------------|
| `replicaCount` | 1 | 2 | 1-2 | 2 | 3 | 2 |
| `pullPolicy` | Always | IfNotPresent | IfNotPresent | IfNotPresent | IfNotPresent | IfNotPresent |
| `LOG_LEVEL` | debug | info | warn | info | warn | varies |
| Autoscaling | off | 2-5 | off/on | 2-10 | 3-20 | 2-10 |
| TLS | no | no | no | yes | yes | yes |
| Metrics port | no | no | no | yes | yes | yes |
| DB credentials | no | no | yes | yes | yes | yes |

## Secret Management

Secrets are **never stored in this repository**. Reference pre-existing Kubernetes Secrets:

```yaml
# Correct pattern - reference a secret
env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: db-credentials-prod   # Kubernetes Secret name
        key: url

# Alternative - use envFrom for multiple values
envFrom:
  - secretRef:
      name: paved-road-secrets-sealed
```

Secrets are provisioned separately via SealedSecrets or ExternalSecrets (see `gitops-platform` repository).

## Git Workflow

### Human changes (config updates, resource tuning, etc.):
```bash
git checkout -b config/describe-your-change
# edit the relevant YAML file(s)
git add environments/<env>/<flavor>.yaml
git commit -m "Brief description of what changed and why"
git push origin config/describe-your-change
# Open PR → get review → merge to master
```

### Kargo automation (image tag updates):
Kargo bot writes directly to `master` with bypassed branch protection. Its commits update only `image.tag`. Do not interfere with or revert these commits.

### Monitoring changes:
```bash
git log --oneline                          # All commits
git log --author="kargo-bot"              # Only Kargo image updates
git log --author="kargo-bot" --invert-grep  # Only human changes
```

## Deployment Pipeline Context

```
Container Registry (new image pushed)
        ↓
Kargo Warehouse (detects new tag)
        ↓
Kargo updates image.tag in this repo → commits to master
        ↓
ArgoCD detects change → syncs to Kubernetes cluster
        ↓
Deployment order (prod): preview (wave 0) → prod (wave 1)
```

ArgoCD ApplicationSet references this repository as a values source alongside the Helm chart OCI artifact:
```yaml
sources:
  - chart: paved-road-service
    repoURL: oci://registry.cloudwalkersinc.com/helm-charts
    targetRevision: 0.1.0
  - repoURL: https://github.com/cloudwalkersinc/cw-service-environments.git
    targetRevision: master
    ref: values
```

## Validating Changes

This repo has no local test runner. To validate YAML before committing:

```bash
# Check YAML syntax
python3 -c "import yaml, sys; yaml.safe_load(open(sys.argv[1]))" environments/prod/prod.yaml

# Dry-run with Helm (requires chart + helm CLI)
helm template my-release oci://registry.cloudwalkersinc.com/helm-charts/paved-road-service \
  --version 0.1.0 \
  -f environments/prod/prod.yaml

# Verify ArgoCD would accept values
argocd app diff paved-road-prod
```

## Related Repositories

| Repository | Purpose |
|------------|---------|
| `helm-charts-paved-road` | Helm chart templates and default values |
| `gitops-platform` | ArgoCD ApplicationSets, Kargo Pipelines, cluster config |
| `paved-road-service` | Application source code, Dockerfile, CI builds |

Container registry: `registry.cloudwalkersinc.com/cloudwalkersinc/paved-road-service`

## Common Tasks

### Increase resource limits for an environment
Edit `resources.limits` and/or `resources.requests` in the target YAML file. Match the existing formatting. Do not change both requests and limits unless specifically asked.

### Add a new environment variable
Add an entry under `env:` using the `name`/`value` pattern (or `valueFrom.secretKeyRef` for secrets). Never use `envFrom` with inline values.

### Change replica count
Edit `replicaCount`. If autoscaling is enabled, also verify `autoscaling.minReplicas` is consistent.

### Add a new flavor
1. Create `environments/<env>/<flavor>.yaml` following an existing file as a template.
2. Set the `FLAVOR` env var to the new flavor name.
3. Coordinate with the platform team to register the new flavor in the ArgoCD ApplicationSet and Kargo pipeline in `gitops-platform`.

### Tune autoscaling behavior
Edit `autoscaling.minReplicas`, `maxReplicas`, `targetCPUUtilizationPercentage`, and/or `targetMemoryUtilizationPercentage`. The `behavior` block controls scale-up/down speed — do not modify unless explicitly requested.
