@AGENTS.md

## CI quality gates

GitHub Actions `.github/workflows/ci.yml` runs on push to `main` (and manually); there is no Jenkinsfile. Any failing job fails the run. CI never deploys: deploys are manual `kubectl diff -k` then `kubectl apply -k` with the right `--context`.

| Gate | Fails when | Local command |
|---|---|---|
| Gitleaks 8.30.1 | any finding in full history (`.gitleaks.toml`, no path allowlists) | `docker run --rm -v "$PWD:/repo" zricethezav/gitleaks:v8.30.1 git /repo --config /repo/.gitleaks.toml --redact --exit-code 1` |
| Trivy fs | vuln or misconfig, CRITICAL/HIGH, fixable | `docker run --rm -v "$PWD:/src" aquasec/trivy:0.76.0 fs /src --scanners vuln,misconfig --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1` |
| No staging references in prod | `stayledger-staging`, `stg-app`, `stg-api`, `:30010`, `:30011` or `tekcent.com` appear under `stayledger-api/production/`, `stayledger-admin-web/production/`, `stayledger-shared/production/` or `stayledger-shared/datastores/production/` | the `grep -rn` in that step |
| Prod API ConfigMap | `stayledger-api/production/configmap.yaml` lacks `SWAGGER_ENABLED "false"` or `APP_ENV "production"`, or has `THROTTLE_LIMIT "6000"` | the greps in that step |
| `ALLOWED_ORIGINS` | `stayledger-api/production/deployment.yaml` mentions `stg-app`/`tekcent`, or not `app.stayledger.io` | the greps in that step |
| Prod namespaces | any `namespace:` in the four prod dirs other than `stayledger` (except kube-system, observability, cert-manager) | the grep in that step |
| Client dry-run (kubectl v1.35.3) | `kubectl apply -f <dir> --dry-run=client` fails for any of the four prod dirs | same; no cluster needed |

- There is no `gate` script; the equivalent is the `validate` job's steps in `ci.yml`. Run them before every push, plus `kubectl kustomize <overlay>` for every overlay you touched, plus the Gitleaks and Trivy Docker commands.
- `kubectl apply` prompts for approval in Claude Code even with `--dry-run=client`. Never drop `--dry-run=client`, and never point it at a cluster context.
- No Sonar and no lint hook here.
- Never print, `cat` or `grep` secret manifests: `secrets/` and `secret.yaml` files are gitignored and must stay out of git.
