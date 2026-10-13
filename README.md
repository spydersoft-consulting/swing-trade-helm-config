# swing-trade-helm-config

Deployment configuration for the Swing Trade app (`spydersoft-consulting/swing-trade`). It mirrors `pitstop-helm-config`: a helmfile with `test` and `production` environments, the image tags written by the app's CI, ExternalSecrets for Vault-backed secrets, and a Postgres chart.

## Layout

| Path | What |
| --- | --- |
| `helmfile.yaml.gotmpl`, `environments.yaml` | Root helmfile and the two environments |
| `environments/<env>/values.yaml` | Per-environment hostname, `env_name`, OTLP endpoint |
| `environments/<env>/images.yaml` | `imageTags.chart_version`, `api`, `web`; **written by CI** (`scripts/process-cicd.ps1`), do not hand-edit |
| `apps/data/` | Release `swing-trade-data`: Postgres plus the ExternalSecrets that create `api-secrets`, `web-secrets` and `postgres-secrets` |
| `apps/swing-trade-app/` | Release `swing-trade-app`: the app, from the OCI chart `oci://ghcr.io/spydersoft-consulting/charts/swing-trade` (source: `charts/swing-trade` in the app repo) |
| `.devops/` | Deploy pipeline: renders manifests and commits them to the Argo CD repos |
| `scripts/` | `process-cicd.ps1` and `edit-value.py` (tag bump used by the app's pipeline) |

Namespaces: `swing-trade-test`, `swing-trade-production`. Host: `swingtrade.<environment_hostname>` (`mattgerega.net` for test, `mattgerega.com` for production), on a private route for the UI and a public route for `/mcp` only.

## Secrets (Vault, never committed)

| Vault path (`secrets-k8/swing-trade/<env>/...`) | Properties | Lands in |
| --- | --- | --- |
| `postgres` | `rootUser`, `rootPassword`, `user`, `password` | `postgres-secrets`, connection string in `api-secrets` |
| `market-data` | `alpaca_key_id`, `alpaca_secret_key`, `tiingo_token` | `api-secrets` |
| `mcp` | `owner_subject` (the owner's identity-server `sub`) | `api-secrets` as `Mcp__OwnerSubject` |
| `auth` | `authority`, `client_id`, `client_secret` (the BFF's Duende client) | `web-secrets` |
| `secrets-k8/redis/<nonproduction\|production>` | `host`, `password` (shared Redis, as PitStop) | `web-secrets` as `Redis__ConnectionString` |

## Rendering locally

```sh
# the data release (Postgres + ExternalSecrets)
helmfile -e test --selector name=swing-trade-data template

# the app release needs the chart to exist in the registry (published by the app's CI). To check the values
# before that, point apps/swing-trade-app/helmfile.yaml.gotmpl temporarily at ../swing-trade/charts/swing-trade.
helmfile -e test --selector name=swing-trade-app template
```

To keep your own Helm repository list untouched, set `HELM_CONFIG_HOME`, `HELM_CACHE_HOME` and `HELM_DATA_HOME` to a scratch directory first.

## Owner TODOs (search for `TODO(owner)`)

- `apps/swing-trade-app/config/values.yaml.gotmpl`: the public gateway (name, namespace) for the `/mcp` route in each environment; the optional `160.79.104.0/21` allowlist.
- Vault entries above, in particular the Duende client for the BFF (`auth`), the Alpaca and Tiingo credentials, and `mcp/owner_subject`.
- `.devops/deploy.yml`: the `apps/swing-trade` directories and Argo CD applications in `ops-nonprod-cluster` and `ops-prod-cluster`, and registering `pipeline-deploy.yml` in Azure DevOps.
- `environments/*/images.yaml` hold `0.0.0` until the app's first CI run publishes images and the chart and bumps them.
