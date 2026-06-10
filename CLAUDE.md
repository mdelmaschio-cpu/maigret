# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is Maigret

Maigret is an OSINT tool that collects information about a person by username, searching across thousands of social networks and websites. It supports multiple identifier types (not just usernames), recursive cross-platform search, and can generate reports in many formats (HTML, PDF, CSV, JSON, XMind, Markdown, graph). Version 0.6.0, supports Python 3.10–3.14.

## Commands

**Install dependencies:**
```sh
poetry install          # production deps only
poetry install --with dev  # include dev/test deps
```

**Run:**
```sh
poetry run maigret <username>
python3 -m maigret <username>
```

**Run tests:**
```sh
make test                        # full suite with coverage report (≥60% required)
pytest tests/test_checking.py    # single test file
pytest tests/test_checking.py::test_checking_by_status_code  # single test
pytest --lf -vv                  # rerun only last failures
```

**Lint and format:**
```sh
make lint    # flake8 (syntax/undefined names + warnings) + mypy --check-untyped-defs
make format  # black --skip-string-normalization
```

**Pre-commit hook** (runs automatically on `git commit`):
Regenerates `sites.md` and `db_meta.json` from the database JSON, then stages them. Activate with:
```sh
git config core.hooksPath .githooks
```

**Web interface:**
```sh
poetry run maigret --web          # starts Flask on port 5000
poetry run maigret --web 8080     # custom port
```

**DB self-check:**
```sh
poetry run maigret --self-check --auto-disable --diagnose
```

**AI analysis** (requires OpenAI-compatible API key):
```sh
OPENAI_API_KEY=sk-... poetry run maigret <username> --ai
```

## Architecture

### Core search pipeline

1. **`maigret/maigret.py`** — CLI entry point and orchestration. `main()` parses args, loads `Settings`, loads `MaigretDatabase`, then calls `maigret()` (the search function) in a loop for each username. Handles recursive search by extracting new IDs from results and feeding them back into the queue.

2. **`maigret/checking.py`** — The actual checking engine. The top-level `maigret()` coroutine creates checker objects, sets up an `AsyncioQueueGeneratorExecutor`, and dispatches `check_site_for_username()` for each site in parallel. Result classification logic is in `process_site_result()` — it handles three check types:
   - `status_code`: HTTP 2xx = found
   - `message`: presence/absence string matching in response body
   - `response_url`: redirect behavior + presence strings
   - Each check records elapsed time via `time.monotonic()` into `MaigretCheckResult.query_time`.

3. **`maigret/executors.py`** — Async concurrency. `AsyncioQueueGeneratorExecutor` (the one in active use) is an async generator that yields results as they complete using `asyncio.Semaphore` for connection limiting. The other executor classes (`AsyncExecutor`, `AsyncioSimpleExecutor`, `AsyncioProgressbarExecutor`) are deprecated.

4. **`maigret/sites.py`** — Data model. `MaigretSite` represents one site entry with all its check configuration. `MaigretDatabase` loads/saves `data.json` and provides filtering methods like `ranked_sites_dict()` (filter by top N Alexa rank, tags, ID type, disabled status). CamelCase JSON keys are converted to snake_case via `CaseConverter.camel_to_snake()` in `MaigretSite.__init__`.

5. **`maigret/result.py`** — `MaigretCheckResult` and `MaigretCheckStatus` enum (CLAIMED/AVAILABLE/UNKNOWN/ILLEGAL). `MaigretCheckResult.query_time` holds elapsed seconds per check.

### Checker abstraction

`checking.py` defines multiple `CheckerBase` subclasses selected per-site:
- `SimpleAiohttpChecker` — default async HTTP client (aiohttp)
- `ProxiedAiohttpChecker` — SOCKS proxy support via aiohttp-socks
- `CurlCffiChecker` — browser TLS fingerprint impersonation (used when site has `"tls_fingerprint"` in its `protection` field, requires `curl-cffi`)
- `AiodnsDomainResolver` — DNS-only check for domain sites
- `CheckerMock` — no-op placeholder when a protocol checker isn't needed

### Sites database (`maigret/resources/data.json`)

The canonical database is a JSON file (~1.2MB, 3,157 sites) with three top-level keys: `sites`, `engines`, and `tags`. Each site entry uses camelCase keys (converted to snake_case internally by `MaigretSite.__init__`). Key fields per site:
- `checkType`: `"message"`, `"status_code"`, or `"response_url"`
- `presenseStrs` / `absenceStrs`: substrings that indicate profile exists/doesn't exist
- `usernameClaimed` / `usernameUnclaimed`: test accounts used by `--self-check`
- `tags`: categories, also used for filtering (`--tags`, `--exclude-tags`)
- `disabled`: skipped unless `--use-disabled-sites`
- `protection`: list of protection mechanisms, e.g. `["tls_fingerprint"]`
- `engine`: reference to a shared engine configuration in the `engines` dict

The database auto-updates on startup (unless `--no-autoupdate`). The cached copy lives in `~/.maigret/data.json`; the bundled fallback is `maigret/resources/data.json`. Update logic is in `maigret/db_updater.py`.

### Settings

`Settings` loads from three paths in order (later paths override earlier): bundled `maigret/resources/settings.json` → `~/.maigret/settings.json` → `./settings.json`. All settings can be overridden from CLI args.

### Public API (`maigret/__init__.py`)

For library use, the package exports:
- `maigret.search` — the core async `maigret()` coroutine from `checking.py`
- `maigret.cli` — `main()` from `maigret.py`
- `MaigretSite`, `MaigretEngine`, `MaigretDatabase` from `sites.py`
- `Notifier` (`QueryNotifyPrint`) from `notify.py`

### Web interface (`maigret/web/`)

Flask app (`app.py`) with Jinja2 templates. Search runs in a background thread via `threading.Thread`. Results stored in an in-memory dict keyed by timestamp. Reports written to `/tmp/maigret_reports/`. Host defaults to `127.0.0.1`; override with `FLASK_HOST` env var. Templates: `index.html` (search form), `results.html`, `status.html`, `base.html`.

### Report generation (`maigret/report.py`)

All report formats (HTML, PDF, CSV, JSON/NDJSON, XMind, Markdown, graph) are generated from a `report_context` dict built by `generate_report_context()`. HTML/PDF use Jinja2 templates in `maigret/resources/`. The graph report uses `pyvis`/`networkx`.

### AI analysis (`maigret/ai.py`)

Optional AI-powered analysis of search results via any OpenAI-compatible API. Uses streaming via aiohttp for real-time token display. API key resolved from `settings.openai_api_key` or `OPENAI_API_KEY` env var. System prompt loaded from `maigret/resources/ai_prompt.txt`. Enabled with `--ai` CLI flag; the Markdown report is sent to the model.

### Supported identifier types

Defined in `checking.py::SUPPORTED_IDS`: `username`, `yandex_public_id`, `gaia_id`, `vk_id`, `ok_id`, `wikimapia_uid`, `steam_id`, `uidme_uguid`, `yelp_userid`.

### Other modules

- **`maigret/activation.py`** — Site-specific auth for sites requiring tokens before checking (Twitter X-Guest-Token, Vimeo JWT, OnlyFans cryptographic signing). Selected sites have an `activation` field pointing to a method here.
- **`maigret/submit.py`** — Interactive site addition mode (`--submit <profile_url>`). Guides the user through adding a new entry to `data.json`.
- **`maigret/permutator.py`** — `Permute` class for generating username variants with separators (`""`, `"_"`, `"-"`, `"."`) for broader searches.
- **`maigret/errors.py`** — `CheckError` class, `COMMON_ERRORS` dict for classifying network/protection errors (Cloudflare, DDoS Guard, CAPTCHA, timeouts). Used by `process_site_result()` to set `MaigretCheckStatus.UNKNOWN`.
- **`maigret/notify.py`** — `QueryNotify` base class + `QueryNotifyPrint` for console output with color and progress tracking.
- **`maigret/utils.py`** — `CaseConverter` (camelCase↔snake_case), `URLMatcher`, `get_random_user_agent()`, `ascii_data_display` for tree-printing extracted IDs.
- **`maigret/types.py`** — Type aliases: `QueryDraft = Tuple[Callable, List, Dict]`, `QueryOptions = Dict[str, Any]`, `QueryResultWrapper = Dict[str, Any]`.
- **`maigret/db_updater.py`** — Checks lightweight `db_meta.json` for newer database versions (GitHub raw content). Caches in `~/.maigret/data.json` with a 24-hour update interval.

## Testing conventions

- `pytest.ini` sets `asyncio_mode=auto` — all async tests run without explicit `@pytest.mark.asyncio`.
- Tests that make real network calls are marked `@pytest.mark.slow`.
- `pytest-rerunfailures` is available for flaky network tests.
- CI enforces ≥60% coverage (`coverage report`).
- Test fixtures are in `tests/conftest.py`. Key fixtures:
  - `default_db` — loads the real `maigret/resources/data.json` (session scope)
  - `test_db` — loads `tests/db.json` (function scope)
  - `local_test_db` — loads `tests/local.json` for deterministic checker tests (function scope)
  - `settings` — loads bundled `settings.json` (session scope)
  - `argparser` — pre-built argument parser (session scope)
  - `httpserver_listen_address` — pins `pytest-httpserver` to `localhost:8989`
  - `cookie_test_server` — aiohttp test server on port 8080 for cookie tests
- `tests/local.json` defines fake sites pointing to `localhost:8989` for deterministic checker tests using `pytest-httpserver`.
- Reports created during tests are auto-cleaned by the `reports_autoclean` autouse fixture.

## CI/CD

`.github/workflows/` contains:
- **`python-package.yml`** — Main CI: runs `make test` on Python 3.10–3.14 matrix, fails if coverage <60%
- **`python-publish.yml`** — PyPI release on version tags
- **`codeql-analysis.yml`** — GitHub CodeQL security scanning
- **`build-docker-image.yml`** — CLI and web Docker multi-stage images
- **`pyinstaller.yml`** — Windows EXE via PyInstaller
- **`update-site-data.yml`** — Automated database updates from upstream

## Adding a new site

**Interactive (beginner):** `maigret --submit <profile_url>`

**Manual:** Edit `maigret/resources/data.json` directly. Required fields: `url`, `urlMain`, `checkType`, `usernameClaimed`, `usernameUnclaimed`, and at least one of `presenseStrs`/`absenceStrs` (for `message` type). After editing, run `--self-check` to validate. The pre-commit hook will regenerate `sites.md` and `db_meta.json` automatically.

## Key conventions

- **Async-first:** All I/O uses `asyncio`/`aiohttp`; no blocking calls in the hot path.
- **camelCase→snake_case:** Database JSON uses camelCase; Python code uses snake_case (auto-converted by `CaseConverter`).
- **No string-normalization:** `black --skip-string-normalization` — don't change quote style to satisfy the formatter.
- **Type hints:** Gradual typing throughout; `mypy --check-untyped-defs` is part of `make lint`.
- **No `@pytest.mark.asyncio`:** The `asyncio_mode=auto` setting in `pytest.ini` handles all async tests automatically.
- **Logging:** Use the standard `logging` module; tests capture logs via pytest's log fixtures.
- **`presenseStrs` (sic):** The field name has a typo inherited from the original project. Do not rename it — it must match the JSON database keys.
