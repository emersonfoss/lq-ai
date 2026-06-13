# lq-ai

> LQ.AI — self-hosted, bring-your-own-keys AI platform for legal teams: matter-scoped conversational chat, a four-stage citation engine with character-verifiable citations, an anonymization layer for cloud inference, and open-format workflow skills; FastAPI services (api + inference gateway security boundary) with Alembic migrations, Helm deployment, and a Word add-in. The vendored Open WebUI frontend fork (web/) is excluded from this analysis as upstream. Note: this project has over 100 source files; consider scoping analysis to a subdirectory for faster results.

## Project Overview

- Languages: config, css, dockerfile, example, html, javascript, json, makefile, mako, markdown, python, shell, toml, tpl, txt, typescript, unknown, xml, yaml
- Frameworks: FastAPI, Uvicorn, Pydantic, SQLAlchemy, Alembic, Docker, Helm, GitHub Actions
- Components: 1794 nodes, 2638 relationships

## Architecture Layers

### .github Source

Files grouped under .github source for repository navigation.

- `.github/CODEOWNERS` — Unknown source file at `.github/CODEOWNERS`.

### .understand-anything Source

Files grouped under .understand-anything source for repository navigation.

- `.understand-anything/.understandignore` — Unknown source file at `.understand-anything/.understandignore`.

### Configuration and Operations

Files grouped under configuration and operations for repository navigation.

- `.env.example` — Configuration file for the config toolchain or runtime at `.env.example`.
- `.github/ISSUE_TEMPLATE/bug-report.yml` — Configuration file for the yaml toolchain or runtime at `.github/ISSUE_TEMPLATE/bug-report.yml`.
- `.github/ISSUE_TEMPLATE/config.yml` — Configuration file for the yaml toolchain or runtime at `.github/ISSUE_TEMPLATE/config.yml`.
- `.github/ISSUE_TEMPLATE/feature-request.yml` — Configuration file for the yaml toolchain or runtime at `.github/ISSUE_TEMPLATE/feature-request.yml`.
- `.github/ISSUE_TEMPLATE/security-vulnerability.yml` — Configuration file for the yaml toolchain or runtime at `.github/ISSUE_TEMPLATE/security-vulnerability.yml`.
- `.github/ISSUE_TEMPLATE/skill-proposal.yml` — Configuration file for the yaml toolchain or runtime at `.github/ISSUE_TEMPLATE/skill-proposal.yml`.
- `.github/dependabot.yml` — Configuration file for the yaml toolchain or runtime at `.github/dependabot.yml`.
- `api/alembic.ini` — Configuration file for the config toolchain or runtime at `api/alembic.ini`.
- `api/app/data/word_addin_manifest.xml` — Configuration file for the xml toolchain or runtime at `api/app/data/word_addin_manifest.xml`.
- `api/pyproject.toml` — Configuration file for the toml toolchain or runtime at `api/pyproject.toml`.
- `deploy/helm/lq-ai/Chart.yaml` — Configuration file for the yaml toolchain or runtime at `deploy/helm/lq-ai/Chart.yaml`.
- `deploy/helm/lq-ai/templates/configmap-gateway.yaml` — Configuration file for the yaml toolchain or runtime at `deploy/helm/lq-ai/templates/configmap-gateway.yaml`.

### Documentation

Files grouped under documentation for repository navigation.

- `.github/MAINTAINERS/repo-opening-checklist.md` — Documentation file covering project context for `.github/MAINTAINERS/repo-opening-checklist.md`.
- `.github/PULL_REQUEST_TEMPLATE.md` — Documentation file covering project context for `.github/PULL_REQUEST_TEMPLATE.md`.
- `CLAUDE.md` — Documentation file covering project context for `CLAUDE.md`.
- `CODE_OF_CONDUCT.md` — Documentation file covering project context for `CODE_OF_CONDUCT.md`.
- `CONTRIBUTING.md` — Documentation file covering project context for `CONTRIBUTING.md`.
- `NOTICES.md` — Documentation file covering project context for `NOTICES.md`.
- `README.md` — Documentation file covering project context for `README.md`.
- `SECURITY.md` — Documentation file covering project context for `SECURITY.md`.
- `api/README.md` — Documentation file covering project context for `api/README.md`.
- `deploy/helm/lq-ai/NOTES.txt` — Documentation file covering project context for `deploy/helm/lq-ai/NOTES.txt`.
- `deploy/observability/README.md` — Documentation file covering project context for `deploy/observability/README.md`.
- `deploy/observability/grafana-tempo-loki/README.md` — Documentation file covering project context for `deploy/observability/grafana-tempo-loki/README.md`.

### Root Source

Files grouped under root source for repository navigation.

- `.gitmodules` — Unknown source file at `.gitmodules`.
- `gateway.yaml.example` — Example source file at `gateway.yaml.example`.

### Tests

Files grouped under tests for repository navigation.

- `tests/pyproject.toml` — Configuration file for the toml toolchain or runtime at `tests/pyproject.toml`.
- `slack-bridge/tests/__init__.py` — Python source file at `slack-bridge/tests/__init__.py`.
- `slack-bridge/tests/conftest.py` — Python source file at `slack-bridge/tests/conftest.py`.
- `slack-bridge/tests/test_config.py` — Python source file at `slack-bridge/tests/test_config.py` with 3 functions, 3 exports.
- `slack-bridge/tests/test_oauth.py` — Python source file at `slack-bridge/tests/test_oauth.py` with 11 functions, 2 classes, 13 exports.
- `slack-bridge/tests/test_signing.py` — Python source file at `slack-bridge/tests/test_signing.py` with 9 functions, 9 exports.
- `teams-bridge/tests/__init__.py` — Python source file at `teams-bridge/tests/__init__.py`.
- `teams-bridge/tests/conftest.py` — Python source file at `teams-bridge/tests/conftest.py`.
- `teams-bridge/tests/test_config.py` — Python source file at `teams-bridge/tests/test_config.py` with 3 functions, 3 exports.
- `teams-bridge/tests/test_oauth.py` — Python source file at `teams-bridge/tests/test_oauth.py` with 17 functions, 17 exports.
- `tests/__init__.py` — Python source file at `tests/__init__.py`.
- `tests/conftest.py` — Python source file at `tests/conftest.py` with 1 functions, 1 exports.

### api Source

Files grouped under api source for repository navigation.

- `api/alembic/env.py` — Alembic migration environment that wires the ORM metadata and database URL for autogenerate and online/offline migration runs.
- `api/alembic/script.py.mako` — Mako source file at `api/alembic/script.py.mako`.
- `api/alembic/versions/.gitkeep` — Unknown source file at `api/alembic/versions/.gitkeep`.
- `api/alembic/versions/0001_initial.py` — Python source file at `api/alembic/versions/0001_initial.py` with 2 functions, 2 exports.
- `api/alembic/versions/0002_add_must_change_password.py` — Python source file at `api/alembic/versions/0002_add_must_change_password.py` with 2 functions, 2 exports.
- `api/alembic/versions/0003_create_files_table.py` — Python source file at `api/alembic/versions/0003_create_files_table.py` with 2 functions, 2 exports.
- `api/alembic/versions/0004_create_projects.py` — Python source file at `api/alembic/versions/0004_create_projects.py` with 2 functions, 2 exports.
- `api/alembic/versions/0005_create_documents_and_chunks.py` — Python source file at `api/alembic/versions/0005_create_documents_and_chunks.py` with 2 functions, 2 exports.
- `api/alembic/versions/0006_create_chats_and_messages.py` — Python source file at `api/alembic/versions/0006_create_chats_and_messages.py` with 2 functions, 2 exports.
- `api/alembic/versions/0007_create_knowledge_bases.py` — Python source file at `api/alembic/versions/0007_create_knowledge_bases.py` with 2 functions, 2 exports.
- `api/alembic/versions/0008_drop_inference_routing_log_message_fks.py` — Python source file at `api/alembic/versions/0008_drop_inference_routing_log_message_fks.py` with 2 functions, 2 exports.
- `api/alembic/versions/0009_create_user_export_jobs.py` — Python source file at `api/alembic/versions/0009_create_user_export_jobs.py` with 2 functions, 2 exports.

### deploy Source

Files grouped under deploy source for repository navigation.

- `deploy/helm/lq-ai/.helmignore` — Unknown source file at `deploy/helm/lq-ai/.helmignore`.
- `deploy/helm/lq-ai/templates/_helpers.tpl` — Tpl source file at `deploy/helm/lq-ai/templates/_helpers.tpl`.

### docs Source

Files grouped under docs source for repository navigation.

- `docs/quickstart/sample-msas/render.py` — Python source file at `docs/quickstart/sample-msas/render.py` with 2 functions, 2 exports.

### gateway Source

Files grouped under gateway source for repository navigation.

- `gateway/app/__init__.py` — Package marker for the gateway application module.
- `gateway/app/anonymization/__init__.py` — Package barrel for the anonymization subsystem, re-exporting the pseudonym mapper.
- `gateway/app/anonymization/engine.py` — Core anonymization engine that detects sensitive entities via a Presidio-style analyzer and pseudonymizes or rehydrates text using a per-request mapper.
- `gateway/app/anonymization/mapper.py` — Maintains the bidirectional mapping between real entity values and their per-request pseudonyms, supporting assignment, counts, and reverse lookup.
- `gateway/app/anonymization/middleware.py` — Request/response anonymization middleware that pseudonymizes outbound chat payloads and rehydrates model responses, including a streaming rehydrator for SSE.
- `gateway/app/anonymization/recognizers/__init__.py` — Python source file at `gateway/app/anonymization/recognizers/__init__.py`.
- `gateway/app/anonymization/recognizers/case_number.py` — Custom Presidio recognizer that detects legal case-number patterns so they can be pseudonymized before leaving the gateway.
- `gateway/app/anonymization/recognizers/matter_number.py` — Custom Presidio recognizer that detects firm matter-number patterns for anonymization.
- `gateway/app/api/__init__.py` — Package barrel wiring the gateway admin and inference API routers.
- `gateway/app/api/admin.py` — Admin API exposing provider health, usage, tier policy, anonymization config, and full CRUD over model aliases against the live mutable config.
- `gateway/app/api/dependencies.py` — FastAPI dependency factory that builds the gateway-key authentication guard from the resolved required key.
- `gateway/app/api/inference.py` — Primary inference API implementing OpenAI-compatible chat completions and embeddings with skill-prompt assembly, anonymization, provider fallback, SSE streaming, and routing-log writes.

### scripts Source

Files grouped under scripts source for repository navigation.

- `scripts/.gitkeep` — Unknown source file at `scripts/.gitkeep`.
- `scripts/backfill_normalized_content.py` — Python source file at `scripts/backfill_normalized_content.py` with 2 functions, 2 exports.

### slack-bridge Source

Files grouped under slack-bridge source for repository navigation.

- `slack-bridge/app/__init__.py` — Python source file at `slack-bridge/app/__init__.py`.
- `slack-bridge/app/config.py` — Python source file at `slack-bridge/app/config.py` with 1 functions, 1 classes, 2 exports.
- `slack-bridge/app/main.py` — Python source file at `slack-bridge/app/main.py` with 1 functions, 1 exports.
- `slack-bridge/app/oauth.py` — Python source file at `slack-bridge/app/oauth.py` with 3 functions, 3 exports.
- `slack-bridge/app/observability.py` — Python source file at `slack-bridge/app/observability.py` with 1 functions, 1 exports.
- `slack-bridge/app/signing.py` — Python source file at `slack-bridge/app/signing.py` with 1 functions, 1 exports.

### teams-bridge Source

Files grouped under teams-bridge source for repository navigation.

- `teams-bridge/app/__init__.py` — Python source file at `teams-bridge/app/__init__.py`.
- `teams-bridge/app/config.py` — Python source file at `teams-bridge/app/config.py` with 1 functions, 1 classes, 2 exports.
- `teams-bridge/app/main.py` — Python source file at `teams-bridge/app/main.py` with 1 functions, 1 exports.
- `teams-bridge/app/oauth.py` — Python source file at `teams-bridge/app/oauth.py` with 5 functions, 5 exports.
- `teams-bridge/app/observability.py` — Python source file at `teams-bridge/app/observability.py` with 1 functions, 1 exports.

### word-addin Source

Files grouped under word-addin source for repository navigation.

- `word-addin/src/commands/commands.html` — Html source file at `word-addin/src/commands/commands.html`.
- `word-addin/src/commands/commands.ts` — Typescript source file at `word-addin/src/commands/commands.ts` with 1 functions.
- `word-addin/src/global.d.ts` — Typescript source file at `word-addin/src/global.d.ts`.
- `word-addin/src/taskpane/auth.ts` — Client-side session and OAuth token store for the Word add-in: persists the login, refreshes access tokens, and wraps fetch with bearer auth and retry-on-401.
- `word-addin/src/taskpane/components/App.tsx` — Root React component for the add-in taskpane that wires version gating, sign-in gate, header, tab strip, and deep-link cards into the main UI shell.
- `word-addin/src/taskpane/components/DeepLinkCard.tsx` — Presentational card component rendering a titled deep link that opens the main LQ.AI web app for a given task.
- `word-addin/src/taskpane/components/Header.tsx` — Taskpane header component showing the deployment origin and signed-in user with a sign-out control.
- `word-addin/src/taskpane/components/SignInGate.tsx` — Gate component that blocks the add-in until the user completes OAuth sign-in via the popup dialog, then signals completion to the parent.
- `word-addin/src/taskpane/components/TabStrip.tsx` — Controlled tab navigation strip that renders the available taskpane tabs and reports selection changes upward.
- `word-addin/src/taskpane/components/UpdateNeededOverlay.tsx` — Blocking overlay shown when the installed add-in version is below the minimum supported build, prompting the user to update.
- `word-addin/src/taskpane/dialog.ts` — Opens and manages the Office dialog-API OAuth popup, relaying the auth callback message back to the taskpane to complete sign-in.
- `word-addin/src/taskpane/taskpane.css` — Css source file at `word-addin/src/taskpane/taskpane.css`.

## Guided Tour

### 1. Project Overview

Start with `README.md` to understand this part of the project map.

### 2. API Entry Point

Start with `api/app/main.py` to understand this part of the project map.

### 3. .github Source

Files grouped under .github source for repository navigation.

### 4. .understand-anything Source

Files grouped under .understand-anything source for repository navigation.

### 5. Configuration and Operations

Files grouped under configuration and operations for repository navigation.

### 6. Documentation

Files grouped under documentation for repository navigation.

### 7. Root Source

Files grouped under root source for repository navigation.

### 8. Tests

Files grouped under tests for repository navigation.
