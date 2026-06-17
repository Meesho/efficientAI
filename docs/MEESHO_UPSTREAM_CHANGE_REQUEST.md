# Upstream change request — for the EfficientAI team

> From: Meesho (self-hosting EfficientAI on internal GKE infrastructure).
> Contact: uddeshya.agrawal@meesho.com

## TL;DR

For our planned self-hosted setup, **we do not need any source-code changes from you.** The app is already config/env-driven and self-hostable as-is. This note exists only to (a) confirm that, and (b) pre-stage two *small, generically useful* changes that we'd want **only if** our security team mandates a specific deployment constraint.

We keep all Meesho-specific deployment plumbing (CI files, Helm values, internal config) in **our private fork** — those do **not** belong upstream. The only things we'd ever ask you to merge upstream are the generic code improvements below.

## What requires NO changes (confirmed against the code)

Our deployment uses only standard, configurable surfaces:
- **PostgreSQL** via `database.url`, **Redis** via `redis.url` / Celery broker URLs, **GCS** via the built-in `gcs` blob provider.
- **Secrets** injected as environment variables (exactly as your `docker-compose.yml` does) — no code change.
- **Health probes** use the existing `GET /health`.
- **CORS** via `cors.origins`; **metrics** via the existing Prometheus `/metrics`.
- No telemetry/license-server phone-home at startup (safe in an egress-restricted network).

## Conditional change #1 — env-var expansion in the YAML config loader (nice-to-have)

**Observation:** `load_config_from_file()` in `app/config.py` uses `yaml.safe_load()`, which does **not** expand `${ENV_VAR}` placeholders written inside the config file — yet `config.docker.yml` ships such placeholders (e.g. `${S3_ACCESS_KEY_ID}`). Today those would be read as literal strings unless the value is supplied via the env var directly.

**Our workaround (no change needed):** we inject every secret as a real environment variable matching the app's field names, and avoid `${...}` inside the YAML.

**Optional upstream fix (~20 lines):** run `os.path.expandvars` over the loaded config values in `load_config_from_file()` so `${VAR}` placeholders inside `config.yml` resolve from the environment. This would make the documented `${...}` syntax actually work and benefits all self-hosters.

## Conditional change #2 — configurable provider base URLs (only if we must route via an internal gateway)

**When needed:** only if Meesho security mandates that all LLM/STT/TTS traffic go through an **internal AI gateway** instead of calling providers directly. (Our current plan is direct egress, so this may not be needed at all.)

**What we'd request — make the provider endpoint configurable for the providers we use:**
- **LLM (LiteLLM):** accept a configurable `api_base` and pass it through in `app/services/ai/llm_service.py` (LiteLLM supports `api_base` natively — small change).
- **STT:** the hardcoded endpoint URLs in `app/services/ai/stt_clients.py` (around the Sarvam / ElevenLabs / Smallest calls) — make them overridable via config/env.
- **TTS:** SDK clients instantiated without a `base_url` (e.g. OpenAI/Google in `app/services/ai/tts_service.py` and `src/efficientai/services/*/http_tts.py`) — allow a configurable base URL / proxy.

We'd scope this to the **minimal provider set** we actually use and can share that list.

## How we'll consume your changes

We track your repo via GitHub **sync-fork**. Anything you merge upstream flows into our fork automatically — no manual porting. That's exactly why we prefer these generic improvements to live upstream rather than as a local diff we'd have to re-apply on every sync.
