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

Namespaces: `swing-trade-test`, `swing-trade-production`. Hosts per environment (`mattgerega.net` for test, `mattgerega.com` for production): UI `swingtrade.<environment_hostname>` (UI and BFF only, no MCP path) and MCP `swingtrade-mcp.<environment_hostname>` (only `/mcp` and `/.well-known/oauth-protected-resource`), both on the existing `main` Gateway in `envoy-gateway-system` as PitStop. `Mcp__PublicUrl` is `https://swingtrade-mcp.<environment_hostname>/mcp` and `Mcp__AllowedHosts__0` the MCP host. Identity authority is `https://auth.<environment_hostname>`. Sessions use the shared PitStop Redis with cookie `swingtrade.session`. Four DNS records are needed (two UI, two MCP); the `.net` MCP host is only reachable from the internet if `.net` is publicly published, which is unconfirmed.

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

## Still open for the owner (search for `TODO(owner)`)

- `apps/swing-trade-app/config/values.yaml.gotmpl`: nothing open. The optional MCP source allowlist stays off until the connector works; then enable it with `160.79.104.0/21` plus your own `/32`.
- Vault entries above, in particular the BFF client (`auth`; created in the identity admin UI), the Alpaca and Tiingo credentials, and `mcp/owner_subject`.
- `.devops/deploy.yml`: the `apps/swing-trade` directories and Argo CD applications in `ops-nonprod-cluster` and `ops-prod-cluster`, and registering `pipeline-deploy.yml` in Azure DevOps.
- DNS records and gateway TLS for the four hostnames (`swingtrade` and `swingtrade-mcp`, on `.net` and `.com`).
- `environments/*/images.yaml` hold `0.0.0` until the app's first CI run publishes images and the chart and bumps them.
