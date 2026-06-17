# Self-Hosting EfficientAI on Meesho Infrastructure — DevOps Hand-off

> Audience: Meesho DevOps / Platform / DB / Security teams.
> Purpose: everything needed to build and run this forked open-source app on Meesho's GKE platform.
> Owner: uddeshya.agrawal@meesho.com

## 1. What this is

An open-source voice-AI **evaluation** web app, forked into the Meesho workspace. Per the security team's guidance we **build the images ourselves in Meesho CI** (no pulling vendor binaries from `ghcr.io`), then deploy them on GKE like any other service.

**Stack:** Python 3.11 / FastAPI backend · Celery background workers · React/Vite frontend (pre-built into the API image) · needs PostgreSQL + standard Redis + a GCS bucket.
    
**Scope decisions (pilot):**
- Login: email + password (app's built-in `local_password` + API keys). **No SSO** (SSO is license-gated upstream; we have no license).
- Access: **external-facing** — public `*.meeshogcp.in` domain via `contour-external-1` / edge-proxy, behind app login + security sign-off.
- AI providers: **direct egress** with keys in Vault (pending confirmation a Meesho AI gateway isn't mandatory).

## 2. Build & deployables — ONE image, two deployables (Meesho Python convention)

We follow the established Meesho Python pattern (reference: `cx-gen-ai-voicebot`): **build a single image, run multiple deployables from it, and select the in-container process(es) via `supervisord`.** No separate per-role images.

- **One image** `…/efficientai/efficientai:<tag>` containing the frontend build **and** the full Python deps (api + worker). This means one combined `Dockerfile` + `supervisord` config authored in the fork (the two upstream `docker/Dockerfile.{api,worker}` are references; a single combined build is what ships).
- **Two deployables** in `config.yaml` `deployment_order`, each from that same image, differentiated by `supervisord_config_path` (or `deployment_args`):

| Deployable | In-container process (via supervisord) | Effect | Exposed? |
|---|---|---|---|
| **efficientai-api** | `eai start --config /app/config.yml --host 0.0.0.0 --port 8000 --no-build-frontend --no-reload` | FastAPI + React UI; runs DB migrations via lifespan on startup | Yes, HTTP **:8000** |
| **efficientai-worker** | `eai worker --config /app/config.yml --loglevel info` | Celery background worker | No |

- Build config: `build_tool: docker`, `dockerBuildVersion: python-3.13` (per `cx-gen-ai-voicebot/config.yaml`). Registry target: `asia-southeast1-docker.pkg.dev/meesho-devops-admin-0622/<env>/<bu>/<team>/efficientai/<image>:<tag>`.
- **Migrations run automatically on api startup and the api will NOT start if they fail.** On first deploy ensure a single api replica wins the migration (start with 1 replica, or run `eai migrate` as a pre-deploy Job) to avoid concurrent-migration races.
- The `worker-imports` deployable from the upstream compose is **skipped** for the pilot (the call-import feature is license-gated).

### Open question for DevOps — build mechanism
`cx-gen-ai-voicebot` builds via the devops-lib base-image convention (`dockerBuildVersion: python-3.13`), not a repo Dockerfile. EfficientAI has a complex build (Node frontend build + WeasyPrint system libs + CPU torch/pyannote). Confirm whether `eksCICD` / `build_tool: docker` can **build from the repo's own combined Dockerfile**, or whether we adapt the build to the devops-lib python convention + a `supervisord` config like `cx-gen-ai-voicebot`'s.

## 3. Managed infra to provision

| Need | Request | Notes |
|---|---|---|
| **PostgreSQL 15** | Managed CloudSQL Postgres + creds (host/port/db/user/password) | ⚠️ Postgres is **not** a standard Meesho offering (org leans MongoDB/MDB) — confirm CloudSQL Postgres can be provisioned. App connects via a single `database.url` (standard `postgresql://`). **Do NOT use MDB** — app is not Mongo. |
| **Redis (standard)** | A standard Redis endpoint — Cloud Memorystore (`${REDIS_HOST}/PORT/PASSWORD` pattern) **or** self-run `redis:7` in-cluster for the pilot | ⚠️ **Do NOT use `mcache`.** mcache is a proprietary gRPC cache (auth token + client SDK) that the app has no concept of, and it **cannot** serve as a Celery broker. The app needs real Redis wire protocol (used as cache **and** Celery broker/result-backend). |
| **GCS bucket** | Bucket + Workload Identity for the app's GKE service account (object read/write) | **Mandatory** — GKE replicas can't share local disk, so all uploaded audio/artifacts must go to object storage. App has native GCS support. |

## 4. Secrets (Vault → ExternalSecrets)

Path `meesho/<env>/<bu>/<team>/efficientai`, injected via the standard `external-secrets.yaml` (`secretStoreRef: vault-backend`). **The app reads these as environment variables — it never talks to Vault directly.** Inject as real env vars (do **not** rely on `${VAR}` substitution inside the YAML config file — the loader doesn't expand it).

- `SECRET_KEY` — random 32+ chars (must differ from the repo default).
- `ENCRYPTION_KEY` — data-at-rest encryption.
- `DATABASE_URL` — managed Postgres connection string.
- `REDIS_URL` (+ `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`) — standard Redis URL.
- LLM/STT/TTS provider API keys — only for the providers actually used (see §6).
- GCS SA key — **only if** not using Workload Identity.

TLS to datastores (if required) is expressed in the connection string (`rediss://`, Postgres `?sslmode=require`); confirm whether a CA cert must be mounted.

## 5. Helm / GKE (`devops-helm-charts`)

Standard chart under `values_v3/<bu>/<team>/efficientai/values.yaml` (+ env overrides). Two deployables:

- **api:** containerPort 8000, Service 80→8000, liveness/readiness probes on **`GET /health`** (exists, returns migration status), `externalSecret.enabled: true`, Workload Identity SA for GCS, KEDA autoscaling (start `minReplicas: 2`), `ingress.ingressClassName: contour-external-1`, host on `*.meeshogcp.in`.
- **worker:** no Service/ingress, same secrets/config. **Sizing decision:** the default worker build bundles multi-GB ML models (torch/pyannote, pulled from HuggingFace at runtime). Either (a) build the worker **without** the `qualitative-voice` extra for the pilot (smaller, faster), or (b) attach a cache PVC for `/root/.cache/huggingface` + `/root/.cache/torch`. We'll confirm which.

## 6. Networking / egress

- **Ingress:** external-facing → `contour-external-1`, public `*.meeshogcp.in` host, route registered in the `edge-configs` repo (`services/efficientai.yaml` + namespace route), TLS at edge. App has its own login; security sign-off required for public exposure.
- **Egress:** the app calls external AI providers (final minimal list TBD with the efficientAI team — the repo supports OpenAI, Anthropic, Gemini, Deepgram, ElevenLabs, Cartesia, Sarvam, Plivo) plus **HuggingFace** (model downloads at worker runtime, unless models are pre-baked). Either route via Meesho's AI gateway (confirm if mandatory) or allow-list each provider domain + store keys in Vault.

## 7. Observability

App exposes standard Prometheus metrics at **`/metrics`** (`prometheus-fastapi-instrumentator`). Wire the standard Telegraf/Prometheus scrape; logs go to stdout (loguru) for the platform pipeline. Keep the app's in-app Loki **off**. (To expose `/metrics`, set `observability.enabled: true` in the config; leave `observability.loki.enabled: false`.)

## 8. App config file

### 8.1 How the app loads config (read this first)

The app resolves config in **two layers**, and the precedence is non-standard:
1. **Env vars + `.env`** — at import, `app/config.py` builds a Pydantic `Settings()` singleton from OS env vars matching field names exactly (`DATABASE_URL`, `REDIS_URL`, `SECRET_KEY`, `S3_ACCESS_KEY_ID`, `GCS_BUCKET_NAME`, `CORS_ORIGINS`, `AUTH_PROVIDERS`, …; `case_sensitive=True`), then a `.env` file, then class defaults.
2. **YAML file** — `load_config_from_file()` then **overwrites** `settings.X` for any key present in the YAML. So **the YAML wins over env vars** for keys it contains, and `yaml.safe_load` does **not** expand `${ENV_VAR}` (a `${VAR}` string is stored literally — do not use that syntax).

**Config-file discovery (important — custom filenames are NOT auto-found):**
- `app/main.py` auto-loads **only** a file literally named `config.yml` in the working dir (`/app`).
- `app/cli.py` loads whatever path is passed to `eai … --config <path>`.

➡️ **Deliver the Meesho config into the container at `/app/config.yml`** (the name/path the app already expects), so both the auto-loader and the CLI find it with no special flag. Keep the source file descriptively named in git (e.g. `config.meesho.yml`) but map it to `/app/config.yml` via either:
- a Dockerfile `COPY config.meesho.yml /app/config.yml`, **or** (preferred)
- a **k8s ConfigMap mounted at `/app/config.yml`** (lets you change config without rebuilding the image).

`ENCRYPTION_KEY` is **env-only** (read via `os.getenv` in `app/core/encryption.py`, no YAML path).

### 8.2 What goes in the YAML vs. env (strict split)

Because YAML overrides env and `${}` is not expanded, keep a clean split: **YAML = non-secrets only; secrets/connection strings = env vars (Vault → ExternalSecrets), and OMIT those keys from the YAML** so the env values survive.

**In `/app/config.yml` (non-secrets — safe to bake/ConfigMap):**
- `app.debug: false`.
- `storage.blob_provider: gcs` + `gcs.{enabled, bucket_name, project_id, prefix}`; **`s3.enabled: false`** (the sample enables S3 by default).
- `auth.providers: [api_key, local_password]`, `local_password.allow_signup: false` after seeding admins. Leave `external_oidc` and `license` out/commented.
- `cors.origins` → the public Meesho domain(s).
- **Do NOT include** `database`, `redis`, `celery`, or `app.secret_key` blocks here — leaving them out lets the env vars take effect.

**As env vars (from Vault, §4):** `SECRET_KEY`, `ENCRYPTION_KEY`, `DATABASE_URL`, `REDIS_URL`, `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`, provider API keys, and GCS creds (if not using Workload Identity).

⚠️ Trap: putting `database.url`/`redis.url` in the YAML would override the Vault-injected env vars — keep them out of the YAML.

## 9. Bootstrap

Create the first org + admin API key as a one-off in-cluster Job/exec:
```
python -m scripts.create_api_key --new-org "Meesho" --name "admin"
```

## 10. End-to-end verification

1. **CI:** Jenkins build produces api + worker images in Artifact Registry.
2. **DB:** api pod starts; logs show migrations applied; `schema_migrations` table populated.
3. **Cache/broker:** worker connects to Redis; `celery` logs "ready"; a test eval job is picked off the queue.
4. **Blob:** upload audio → object lands in the GCS bucket; a second api replica reads it back.
5. **Auth:** sign up / log in with email+password; create an API key; call `/api/v1/...` with `X-API-Key`.
6. **Edge:** public `*.meeshogcp.in` URL serves the React UI over TLS; `/docs` renders.
7. **Egress:** run one real evaluation that calls a configured provider and confirm it returns.
8. **Metrics:** `/metrics` scraped and visible in Meesho's metrics UI.

## 11. Files Meesho creates in the fork (vs. elsewhere)

**In this repo (fork only — add new files, don't edit upstream-owned ones):**
- `Jenkinsfile`, `config.yaml`, `deployments/efficientai-api.yaml`, `deployments/efficientai-worker.yaml`, `config.meesho.yml`, a combined `Dockerfile` + `configurations/supervisord/...conf` (one image serving both api and worker processes).

**In platform repos / systems:**
- Helm `values.yaml` → `devops-helm-charts`. Edge route → `edge-configs`. Secrets → Vault.

## 12. Open items to confirm

- DevOps: build mechanism — repo combined Dockerfile vs devops-lib python convention + supervisord (per `cx-gen-ai-voicebot`); app-config delivery (baked vs ConfigMap).
- DB team: managed **PostgreSQL 15** (CloudSQL) availability.
- Cache team: **standard Redis** endpoint (Memorystore) — **not mcache**.
- Platform/Security: AI gateway mandatory vs. direct egress + Vault keys; egress allow-list (providers + HuggingFace); public-exposure sign-off.
- Worker build flavor: with/without `qualitative-voice` ML extras.
