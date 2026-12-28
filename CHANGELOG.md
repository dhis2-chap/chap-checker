# Changelog

All notable changes to **chap-checker** are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Versions before 1.0 are alpha — breaking changes can land in any minor release; patch releases are bug fixes and docs only.

## [Unreleased]

## [1.3.0] — 2026-12-28

### Changed

- **The TUI moves to sokkel-tui 0.46.0.** The side panel uses the full height
  of the window, and you can resize it: drag its edge, or move to the edge
  with Tab and use Left and Right. In a window below 120 columns (90 before),
  the panel covers the page, takes focus, and closes when you click outside
  it. The command palette shows each key as you type it (`r`, `g then o`).

### Security

- Replace `chrono`, which is unmaintained (RUSTSEC-2026-0543), with `jiff`.
  Timestamps in the JSON output, the API and the state file keep their form.
- Update `serde_json` to 1.0.157 and `url` to 2.5.9. The new versions correct
  RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659 and
  RUSTSEC-2026-0592. All other dependencies also move to their latest
  compatible versions.

## [1.2.0] — 2026-11-19

### Changed

- **The TUI's overview leads with what is wrong.** Failing instances come
  first in the instances table, then those with warnings (Instance, Status
  and Latency sort from their headings). The failing-checks tile names the
  first failure, and the header says how many instances are down.

- **Status in the TUI's headers and side panel**, as sokkel says a status:
  the overview's header shows the fleet's health, an instance's page its
  worst check's, and the side panel the check's, each with its dot and word.
- **Keyboard focus in the TUI**: Tab moves between the rail, the page's
  table and the side panel's *Refresh now* and *Close*, with sokkel's focus
  mark; Enter presses a focused button, and closing the panel puts focus back
  on the checks. Left and Right still go back and forward from a table. On
  a daemon that never answered, *Retry* has focus, so Enter retries.
- **The TUI's sign-in prompt waits for the daemon**: after Enter it shows
  *Submitting* until the daemon answers, closes on a good token, and says
  "Not accepted: check the token." in the prompt for a bad one, keeping it to
  correct. *Sign in* is off while the field is empty.
- **The TUI's rail gives way** to the tables: in a window too narrow for both,
  the rail narrows and then folds to its icons before a table turns into
  cards. A width you drag at the rail's edge still wins.

### Fixed

- The TUI counted an instance with only a warning as down. It is now up but
  flagged: "Instances up" turns amber and its note says "1 with warnings",
  and an instance's "Checks OK" tile is amber for a warning and red only for
  a failure.
- Long instance names are cut in the middle in the TUI's rail and instances
  table ("Chap Core master…Niamey region"), so the end that tells instances
  apart stays visible.
- The TUI's summary tiles no longer show notes such as "all up" while the
  first refresh is still loading.
- The TUI's side panel wraps long values, such as an instance's URL, instead
  of cutting them.
- The TUI's instances table gives the instance name more room than the
  platform and version, so names are cut later in narrow windows.

## [1.1.0] — 2026-11-18

### Added

- **Back and forward in the TUI**: Left goes back a page and Right forward
  again (while no control on the page has focus), and *Back* / *Forward*
  are in the command palette.
- **A "Go to" group in the TUI's command palette**: the overview (`g` then
  `o`) and every instance with its platform, version and status in its
  colour; *Refresh now* and *Reload the config* show their keys.

### Changed

- The README and the docs say that chap-checker is mostly an internal tool
  for the Chap team, and how to move an install pinned to an exact version
  (`uv tool install chap-checker@latest`; `uv tool upgrade` keeps the pin).

### Fixed

- The TUI's rail is as wide as its longest instance name (up to 45 columns),
  so names that differ only at the end, such as "Chap Core master,
  climate-demo" and "Chap Core master, climate-demo-niger", no longer read
  the same. A name still cut short shows in full in the status line while
  its entry has focus, and a width you drag at the rail's edge is kept
  across runs.
- The TUI's command palette is as wide as its longest command (up to 60% of
  the window), so long instance names are no longer cut.
- The TUI's count tiles read "3 of 3" on one line, with a note under them
  ("all passing", "2 down") instead of the total on a line of its own.

## [1.0.0] — 2026-11-18

chap-checker is now a single Rust binary, organised as an uptime monitor with
a plugin per kind of server. It still installs from PyPI with
`uvx chap-checker` / `uv tool install chap-checker` (now as a wheel per
platform), reads the same `chap-checker.toml` and state file, and `verify`,
alerts and `serve` behave as before: on the production fleet's config,
`verify --json` prints the same document as 0.12.0, and the `serve` API
answers every route with the same status and JSON.

### Added

- **Three new instance kinds**, each a plugin with its own checks:
  `kind = "chap"` (chap-core reached directly: `chap_health`,
  `chap_system_info`), `kind = "caps"` (CAPS: `caps_system_info`, and
  `caps_chap` / `caps_dhis2` for its links to chap-core and DHIS2), and
  `kind = "http"` (any URL: `http_expect`, with `expect_status`,
  `body_contains`, `json_path` / `json_equals` and `headers` in the config).
  These replace the workaround of `kind = "ogs"` limited to `http_2xx`.
- **`chap-checker plugins list`** (and `--json`): every kind with its checks
  and a copy-paste `[instances.<key>]` table.
- **`chap-checker tui --kiosk`**: start full screen, without the rail and the
  top bar, for a wall display.
- **A side panel in the TUI**: Enter or a click on a check on an instance's
  page opens it beside the page, with its full message, status and instance,
  and *Refresh now*.
- **Check search in the TUI's command palette**: what you type also finds
  every instance's checks by name and message; choosing one opens it in the
  side panel.
- **Wheels for Linux (x86_64 and aarch64, glibc and musl), macOS (Intel and
  Apple silicon) and Windows**; no Python needed at run time.

### Changed

- **Rewritten in Rust** (**breaking** for anyone importing it: there is no
  longer a `chap_checker` Python module, and `uv add chap-checker` no longer
  gives you one). The command line, the config, the state file, `verify
  --json`, alerts and the `serve` API are unchanged.
- **The terminal dashboard is redesigned** on sokkel-tui: a rail of instances
  with their status, an overview with summary tiles and an instances table,
  and a page per instance with its checks, uptime and latency. `Ctrl+K` opens
  the command palette (was `Ctrl+P`), `Ctrl+Q` quits (was `q`). In
  `--connect` mode a lost daemon keeps the last data on screen, marked stale,
  under a banner. The `[ui] theme` values are unchanged; the TUI shows them as
  sokkel's `phosphor`, `phosphor-bright` (`high`), `amber`, `tokyo` and `tray`
  (`dhis2`), and a theme picked in its settings is kept between runs.
- **The TUI's command palette** drops *Open GitHub repository* / *Open
  documentation* and gains *Open &lt;instance&gt;* for each instance.
- **Transport error messages** name the error kind themselves
  (`ConnectError (/api/me): ...`, `ReadTimeout (...)`), not Python's
  exception classes.
- **Requests send a `chap-checker/<version>` User-Agent.**
- **A config with several type errors reports the first one**; other config
  errors read as before.

### Removed

- **The Python package and the Textual TUI**, with the `scripts/capture_dashboard.py`
  and `scripts/capture_token_modal.py` capture scripts
  (`scripts/capture_docs_tui.sh` and `scripts/capture_tui_rs.sh` replace them).

## [0.12.0] — 2026-11-17

### Changed

- **Open Climate Service is now Open Geo Service, identifiers included** (**breaking**). `kind = "ocs"` is now `kind = "ogs"`, and the `ocs_health` / `ocs_info` checks are `ogs_health` / `ogs_info`. The old names are rejected at config load and by `--check`, so update `[instances.<key>]` blocks and any `checks = [...]` lists. State-file entries for the old check names are no longer matched, so an Open Geo Service outage that spans the upgrade gets no recovery message. Help text, check messages, docs and the dashboard tile label (`OGS 0.1.0`) use the new name too.

## [0.11.0] — 2026-11-17

### Added

- **`scripts/capture_browser.py` gains `--states`, `--palette`, `--suffix` and `--color-scheme`.** `--states` captures the loading, unreachable, reconnecting, stale (disconnected) and stale (stalled daemon) states by intercepting `/api/state` in the browser, and checks that the page recovers to live. `--suffix=-dhis2` names the dhis2-theme captures.

### Changed

- **State file gains a `receivers` key** holding each alerter's open alerts. Existing state files load unchanged; on the first run each alerter's open alerts are rebuilt from the stored statuses, so outages in progress at upgrade time are neither re-announced nor left without a recovery. Older versions ignore the new key.
- **Opting an instance into an alerter (or adding a new alerter) during an ongoing outage now announces it.** Previously the alerter stayed silent and later sent a recovery for a failure it had never reported.

### Fixed

- **`dhis2_chap_system_info` works against chap-core 1.1.x - 1.2.0.** Those releases serve system info at `/system-info`; `/system/info` only arrived in 1.3.0, so the check failed with a 404. It now retries the legacy path on a 404, and reports chap-core's `auth_required` flag in `details`.
- **`ocs_info` asks for JSON explicitly.** The service's `GET /` content-negotiates and serves an HTML landing page to clients that prefer HTML; the check now sends `Accept: application/json` instead of relying on the HTTP client's default.
- **Daemon refreshes no longer race each other.** The background loop, `POST /api/refresh` and the TUI's local tick now share one lock in `DashboardServer.refresh_once()`: a refresh requested while another is in flight joins it instead of starting a parallel run. A slow older run can no longer finish after a newer one and overwrite a fresh FAIL with a stale OK, and repeated `/api/refresh` calls can no longer multiply the `concurrency` limit.
- **Config reload no longer mixes old and new config.** A refresh that was checking targets when `POST /api/reload` (or `Ctrl+R` in the local TUI) swapped the config now discards its results instead of applying them, and dispatching alerts, against the new target list. An instance whose `url`, `kind` or `checks` list changes on reload starts with fresh ping counters and an empty uptime strip instead of showing the old server's history; renaming it or rotating credentials keeps history.
- **Dashboard timestamps are now UTC with an explicit offset.** `last_refresh` in `/api/state` (overall and per tile) and in the `POST /api/refresh` response was a naive local time, so browsers and `tui --connect` clients in a different time zone showed wrong "updated N ago" ages. The TUI still accepts naive timestamps from older daemons and reads them as local time.
- **TUI config reload no longer crashes the app on a bad credential.** `Ctrl+R` now builds the whole replacement (parsed config plus every runtime target, which resolves `password_env` / `token_env`) before swapping anything in. An unset variable shows the "Reload failed" notification and the previous config keeps running.
- **`tui --connect` manual refresh now re-runs the checks.** Pressing `r` (or *Refresh now*) POSTs `/api/refresh` on the daemon with the bearer token, then fetches `/api/state`; before, it only re-read the daemon's cached snapshot. The periodic tick still only reads `/api/state`. A 401 goes through the usual token prompt / auth-rejected banner, and other failures show a "Refresh failed" notification.
- **`--token-env` / `--password-env` no longer conflict with an exported env var.** With `DHIS2_TOKEN` (or `CHAP_CHECKER_TOKEN` for `tui --connect`) or `DHIS2_PASSWORD` exported, `verify --token-env OTHER` / `--password-env OTHER` was rejected as "not both". The CLI now uses the parameter source, so an explicit flag beats the ambient env fallback and only two flags typed on the command line conflict.
- **`dhis2_chap_ping` now validates the response body.** Any 2xx used to count as healthy, so an SSO or reverse proxy returning a 200 HTML login page passed. The check now requires chap-core's JSON health payload (`{"status": "success", ...}`); a non-JSON body, malformed JSON, an unexpected shape, or a `status` other than `success` is `FAIL`. The OK message reads `chap-core healthy (status 200).`, and `details` carries `health_status` / `health_message`.
- **`notify_on` filters no longer swallow outages.** A change between two non-OK statuses was always skipped, so with `notify_on = ["fail"]` the sequence OK → WARN → FAIL → OK never announced the FAIL but still sent a recovery for it. Alerting is now tracked per alerter: a failure is sent whenever the status enters that alerter's `notify_on` set without an alert already open (from OK or from a non-selected status such as WARN), and a recovery is sent only when the check returns to OK after a failure was sent to that alerter. Leaving the set for another non-OK status (FAIL → WARN with only `fail` selected) is silent and keeps the alert open until OK. Slack and webhook alerters with different `notify_on` no longer share one transition pass. Rules documented in `docs/guides/alerts.md#transition-semantics`.
- **Webhook and Slack alerters treat `3xx` as a delivery failure.** Redirects are not followed, so a `301` / `302` / `307` / `308` reply used to be counted as delivered, the state was saved and the alert was lost. Only `2xx` now counts as delivered; anything else is logged with the `Location` header and retried on the next run.
- **A state file that isn't valid UTF-8 no longer aborts alert dispatch.** It is handled like any other unreadable state file: a warning is logged and the prior state is treated as empty.
- **Browser dashboard no longer shows stale data as fresh.** The "last refresh" and per-tile "updated" times came from a browser timer that reset every 8 seconds whether or not a poll succeeded, and failed polls silently kept the previous snapshot, so a dashboard that lost its daemon after an all-green response stayed green with a recent timestamp forever. Freshness now comes from the daemon's `last_refresh` timestamps (offset-bearing or naive ISO, corrected for browser/daemon clock skew via the response `Date` header) and the time of the last successful poll. A header chip shows `LIVE` / `RECONNECTING` / `DISCONNECTED` / `STALE`, a banner explains failed polls, and tiles are dimmed once the data is stale (no successful poll for `max(4 x poll, 30s)`, or the daemon's last check run older than `2 x --interval + 30s`). The page recovers on its own when polls succeed again; a `401` still opens the login modal. Documented in `docs/guides/serve.md#connection-and-freshness-browser`.
- **Browser dashboard no longer shows demonstration instances before the first response.** It shows a "connecting" (or "cannot reach the daemon") panel instead. The sample tiles and the fake uptime history are only rendered in explicit demo mode (`/?demo=1`), labelled `DEMO DATA`.
- **Alerting docs no longer show alerter blocks that fail to load.** The alerts guide and the docs home page used `[alerts.ops-webhook]` / `[alerts.slack-ops]`-style blocks, but only `[alerts.slack]` and `[alerts.webhook]` are accepted. The examples now use the real names, and the guide explains how to split alerts across Slack and the generic webhook.

### Security

- **An empty `[auth]` token no longer disables `serve` auth.** Previously, `token_env` pointing at a set-but-empty env var resolved to `""`, and `Authorization: Bearer ` (no token) then authenticated. The `[auth]` token must now be non-empty printable ASCII with no spaces or surrounding whitespace. A literal `token` that breaks this fails config validation; an unset, empty or invalid `token_env` makes `serve` exit at startup and makes `POST /api/reload` return 400 with the previous token kept. The bearer check also rejects an empty provided token outright and compares bytes, so a non-ASCII `Authorization` header now gets 401 instead of a 500, and a non-ASCII configured token can no longer break every request.
- **Config errors no longer echo secrets.** `POST /api/reload`, the TUI reload toast and the CLI printed pydantic's raw `ValidationError` text, which includes the rejected `input_value` (passwords, tokens, webhook URLs). They now print only each error's field location and message. New helper `chap_checker.config.format_config_error`.
- **Credentials in URLs are rejected** (**breaking** for configs that used them). An instance `url`, `[alerts.slack].webhook_url` or `[alerts.webhook].url` (and their `*_env` values) with a `user[:pass]@` part is now an error, because the URL is copied verbatim into `verify --json`, `/api/state` and alert payloads. Use `username` / `password` / `token` for DHIS2 and `headers` for webhook auth. Secrets in a webhook URL's path or query string are still accepted.
- **Empty `*_env` secrets are rejected.** `password_env`, `token_env`, `webhook_url_env` and `url_env` pointing at an empty or whitespace-only env var now fail with a clear error naming the variable, and literal `password = ""` / `token = ""` on an instance fail validation.
- Lockfile bumps for vulnerable transitive dependencies: `opentelemetry-api` 1.45.0 -> 1.45.2 (CVE-2026-114603, CVE-2026-126360) and `certifi` 2026.7.22 -> 2026.10.23.
- CI workflow now runs with a read-only `GITHUB_TOKEN` (`permissions: contents: read`).

## [0.10.0] — 2026-10-01

### Added

- **Open Climate Service (OCS) instances.** A new optional `kind` field on `[instances.<key>]` picks the server type: `"dhis2"` (the default, so existing configs are unchanged) or `"ocs"` for [Open Climate Service](https://github.com/dhis2/open-climate-service) deployments such as `https://ocs-demo-nepal.dhis2.org`. An OCS instance takes only the shared fields (`name`, `url`, `timeout_s`, `verify_tls`, `checks`, `alerts`). OCS has no auth, so credentials on it are a validation error, and `[retry]` / `retry_policy` don't apply. Each instance runs only the checks for its kind; `checks = [...]` naming a check for another kind is rejected at config load. Documented in `docs/guides/configuration.md#instance-kinds`; `chap-checker.toml.example` and the `init` template gain an OCS block.
- **New built-in checks `ocs_health` and `ocs_info`.** `ocs_health` reads `GET /health` (`healthy` is OK, `degraded` WARN, anything else FAIL). It is liveness only, because OCS's own `/health` does not probe storage. `ocs_info` (requires `ocs_health`) reads `/info` and the openEO capabilities at `/` and reports the service version, openEO API version, backend id and read-only flag. `http_2xx` now applies to both kinds.
- **`kinds` attribute on checks.** Custom checks can declare `kinds: ClassVar[frozenset[str]]`; without it a check stays DHIS2-only, so existing custom checks keep working. `chap-checker checks list` gains a *Kinds* column (`kinds` in `--json`).
- **`target_kind` in run reports** (`verify --json`, `/api/state`), and a per-tile `platform` label in the TUI and browser dashboard (`DHIS2 2.42.3`, `OCS 0.1.0`). OCS tiles count `ocs_health` toward ping and uptime and take their version from `ocs_info`.

### Changed

- **`--check` across mixed instance kinds.** Names that don't apply to an instance's kind are ignored for it. An instance left with no checks is skipped with a note on stderr instead of reporting an empty run.
- **`InstanceConfig` is now a discriminated union** of `Dhis2InstanceConfig` and `OcsInstanceConfig`. Code that constructed `InstanceConfig(...)` directly must use `Dhis2InstanceConfig(...)`. Loading TOML is unaffected.
- **`CheckContext.target` is typed `BaseTarget`** (`Dhis2Target` or `OcsTarget`), and `Check.run`'s `client` parameter is now `Any`. DHIS2 checks still receive a `Dhis2Client`; OCS checks receive an `httpx2.AsyncClient`.
- **The generic 404 message from `diagnose_status` no longer says "unexpected on DHIS2"**, since it is shared across kinds.

## [0.9.0] — 2026-10-01

### Added

- **New built-in check `http_2xx`** — unauthenticated `GET` on the instance's configured `url`, follows redirects up to five hops, reports `OK` when the final response is `2xx`. Sends no credentials and runs before `dhis2_ping` (`order = 5`), with no `requires` so it stays decoupled from the DHIS2-specific chain. Distinguishes a TLS / reverse-proxy / load-balancer outage (`http_2xx` FAIL, `dhis2_ping` ERROR) from an auth or DHIS2-level failure (`http_2xx` OK, `dhis2_ping` FAIL). Implemented in `src/chap_checker/checks/http_2xx.py` using a stand-alone `httpx.AsyncClient` instead of routing through `Dhis2Client`. Docs and the README built-in-checks list updated; tests in `tests/test_http_2xx.py`.
- **Optional `name` field on `[instances.<key>]`** — sets a human-readable label shown in the TUI tile header, browser dashboard card, `verify` Rich-table heading, and the Slack alert body. The TOML section key remains the stable identifier (state-file dedup keys off it, so renaming `name` later doesn't reset the instance's transition history). The JSON surfaces (`verify --json`, `/api/state`, the webhook envelope) expose both `target_name` (key) and `target_display_name` (label). New field threaded through `InstanceConfig` → `TargetEntry.display_name` → `RunReport.target_display_name` → `TileModel.display_name` → `Transition.target_display_name`, and through `_state.js`'s `/api/state` → view-model mapping so the browser card receives it. Tests in `tests/test_display_name.py`.

### Fixed

- **CLI flag-source detection no longer silently no-ops under typer 0.26.** typer 0.26 vendors its own copy of click (`typer._click`), so `Context.get_parameter_source()` now returns a `typer._click.core.ParameterSource` enum that is never equal to the public `click.core.ParameterSource`. Every `== click.core.ParameterSource.COMMANDLINE` comparison in `cli.py` had quietly become always-False, disabling the `verify` auth-flag mutex (`--password`/`--token`/...) and the `tui --connect` conflict checks (`--config`/`--state`/`--alerts`/`--token`). Comparisons now match on the enum *name* via a `_from_commandline()` helper, independent of which click each value comes from.

### Changed

- **Bumped dependencies to current releases.** Direct deps now declare `typer>=0.27.2`, `pydantic>=2.13.5`, `textual>=8.2.8`, `fastapi>=0.142.2`, `starlette>=1.7.0`, `uvicorn[standard]>=0.54.0`, and `dhis2w-client>=1.30.1` (was `>=0.22.0`; the 1.x line moved its HTTP layer to `httpx2`); dev tooling moves to `pytest>=9.1.1`, `pytest-asyncio>=1.4.0`, `ruff>=0.16.9`, `mypy>=2.3.1`, `pyright>=1.1.414`, `playwright>=1.63.0`, `mkdocs-material>=9.7.7`, and `coverage>=7.16.2`; `mkdocs` is capped at `<2` because MkDocs 2.0 removes the plugin and theming system mkdocs-material relies on. Lockfile refreshed across all transitive packages.
- **Switched from `httpx` to `httpx2`** (**breaking** for custom checks / alerters that catch `httpx` exceptions). `httpx2>=2.13.1` replaces `httpx` as a runtime dependency and every module imports it as `import httpx2 as httpx`, so the API is unchanged. Plain `httpx` is no longer installed at all, which keeps exception types consistent with dhis2w-client 1.x: an out-of-tree check doing `except httpx.TimeoutException` against a `Dhis2Client` call must import `httpx2` instead.
- **Dependabot now uses the `uv` ecosystem.** The `pip` ecosystem only read `pyproject.toml`'s `>=` floors, which the newest releases always satisfy, so it never proposed an update and `uv.lock` went months without a refresh.

### Security

- **Lockfile refresh clears known advisories.** Runtime: `anyio` 4.14.0 -> 4.15.1 (CVE-2026-63374, CVE-2026-64847, CVE-2026-63349). Dev/docs only: `httpx2` / `httpcore2` 2.4.0 -> 2.13.1, `urllib3` 2.7.0 -> 2.8.0, `pymdown-extensions` 10.21.3 -> 12.1, `mkdocs-material` 9.7.6 -> 9.7.7. `pip-audit` against the new lock reports no known vulnerabilities.

## [0.8.3] — 2026-05-27

### Changed

- **Bumped `fastapi` and `starlette` floors.** `fastapi>=0.136.3` (was `>=0.115.0`) and a new explicit `starlette>=1.0.1` direct dep alongside it. Lock now resolves to fastapi 0.136.3 and starlette 1.1.0 (was 0.136.1 and 1.0.0). Brings the API surface in line with the rest of the chap stack.
- **Docs and CLI help text generalised from "Slack alerts" to "Slack/webhook/custom alerters".** The site's landing page, the cron-deployment guide, the alerts opt-in example, and the typer help strings (which drive `docs/cli-reference.md`) all predated the generic webhook alerter and were misleading new readers into thinking Slack was the only supported transport. Surface behaviour is unchanged; only wording and the regenerated CLI reference move.
- **Alerts guide now documents the state-file concurrency lock.** The behaviour shipped in 0.8.1 (`alert_state_lock` around the full *load → compute → dispatch → save* cycle, 30s timeout, POSIX-only) was only described in the CHANGELOG until now. `docs/guides/alerts.md` § *State file* gains a *Concurrency lock* subsection covering acquisition, timeout behaviour, sidecar `<state>.lock` footprint, and the Windows-no-op caveat with the recommended single-dispatch-process pattern. The § *Delivery failure retry* paragraph also generalises away from Slack-only language and notes that retry is per-batch rather than per-alerter.
- **Alerts guide restructured with Slack and Generic webhook as sibling `## Transports` subsections.** Previously the Slack content was 15 lines bolted on after 150 lines of webhook envelope/examples, which left the most-common transport less documented than the more-obscure one. Slack now gets its own *Setup*, *TOML options* table mirroring the webhook one, ASCII mock of the rendered Block Kit message, *Per-channel routing* recipe (two `[alerts.slack-*]` blocks fanning to different channels), *Failure modes* table (404/429/5xx/transport), and a *Rate limits* paragraph linking Slack's docs. The webhook half keeps the JSON envelope, transition object, three worked examples, and the local-receiver recipe. Inbound anchor links (`#testing-the-wiring`, `#transition-semantics`) preserved.
- **Releasing guide rewritten to match the actual cut-a-release recipe.** The old `docs/guides/releasing.md` told operators to `pip install chap-checker --upgrade` to verify (violates the uv-only project rule) and shrugged off the changelog with "if you keep one (none yet, but tag annotations work as a starting point)" — both predated the CHANGELOG and the uv-only rule in CLAUDE.md. New version walks through the full bump → tag → push recipe with explicit steps to (a) move `[Unreleased]` into a dated `[X.Y.Z]` block + update the compare-link, (b) bump `SECURITY.md`'s "Supported versions" on minor/major, and (c) verify with `uv tool upgrade chap-checker`.
- **Development guide's repo-layout block aligned with the actual `src/chap_checker/` tree.** Removed the stale `web` subcommand mention (it's `serve` since 0.4), added the `webhook.py` alerter, added `__init__.py` entries for `alerts/` and `checks/` (registration-on-import is load-bearing — worth showing), and added the `web_ui/` subtree that ships in the wheel. Also surfaces `state_store.alert_state_lock` since it's now a documented public API.
- **README's "Built-in checks" link label retitled to "Checks"** to match the renamed mkdocs nav entry.

## [0.8.2] — 2026-05-16

### Fixed

- **Browser *Reload config* now works on auth-enabled deployments.** `app.jsx`'s reload command was `POST /api/reload` without an `Authorization` header. `/api/reload` is auth-protected since 0.7.0, so signed-in operators got 401 every time they hit the palette entry. The command now forwards the stored bearer token via a new `window.CK_AUTH.headers()` helper exposed on the public bus.
- **Browser *Refresh now* / `r` key now triggers a real server-side run.** Previously the command and the `r` keybinding only updated local timestamps and mock-data jitter — the `/api/state` poll loop only fired on mount, on the configured `interval_s` tick, and on `token-set`. The docs at `docs/guides/dashboard.md` already promised "re-run every check immediately". Adds a new `POST /api/refresh` endpoint (auth-protected, calls `server.refresh_once()`) and wires `app.jsx`'s `refresh` action to POST to it then emit a new `'refresh-now'` event that the state hook subscribes to for an immediate refetch.

### Added

- **`POST /api/refresh`** — auth-protected (when `[auth]` is configured). Drives an immediate run on the daemon, returns `{status, instance_count, last_refresh}`. Both the browser dashboard and any future `tui --connect` refresh-now wiring consume it. Two regression tests in `tests/test_serve.py`.
- **`window.CK_AUTH.headers()`** — public helper that returns `{ Authorization: 'Bearer <token>' }` if a token is stored, else `{}`. Saves duplicating the localStorage read across every fetch in the artifact.

### Changed

- **Docs**: `docs/guides/dashboard.md` no longer talks about a `web` subcommand / daemon (renamed to `serve` in 0.4.0).
- **Docs**: `docs/guides/configuration.md` no longer claims there is a `chap-checker reload` CLI command — reload is in-process only (TUI `Ctrl+R`, the browser's command palette, or `POST /api/reload` directly).
- **Docs**: `docs/index.md`'s "moving pieces" bullet list now includes the climate app alongside the modeling app — both are monitored by default and documented in the checks guide.

## [0.8.1] — 2026-05-16

### Fixed

- **Alert dispatch is now serialised via a file lock around load -> compute -> dispatch -> save.** Previously `dispatch_alerts_async()` did a plain `load_state -> compute_transitions -> alerter.notify -> save_state` cycle. Only the final `save_state` was atomic (via `os.replace`); the load-through-save window itself was unguarded. Two concurrent runs - overlapping cron + a manual `chap-checker verify`, or `tui` and `serve` sharing one state file - could each read the same prior state and re-emit the same transition, duplicating alerts to Slack / webhook receivers. New `alert_state_lock(state_path, timeout_s=30.0)` async context manager in `state_store.py` uses `fcntl.flock` on a sidecar `<state>.lock` file. POSIX-only; Windows operators should keep alert dispatch single-process (the lock is a no-op there). Lock contention beyond the timeout raises `StateLockTimeout`; the dispatch function logs + skips this tick instead of crashing the background refresh loop. Two new regression tests in `tests/test_state_store.py` (serialisation + timeout).

### Changed

- **`dhis2_chap_ping` and `dhis2_chap_system_info` now produce the same structured failure shape as the other DHIS2 checks.** Both used to return a generic `"Unexpected status 401 from /api/routes/..."` line with no `details`; they now go through `diagnose_status()` like the rest, so 401 / 403 / 404 messages explain the credential / authority / endpoint cause and every failure carries `http_status` + `path` in `details`. Easier to route on for alert receivers and the JSON-API tooling. The 502 special case (chap-core didn't respond) keeps its message but also gains structured `http_status: 502`. Four new regression tests in `tests/test_check_response_guards.py`.

## [0.8.0] — 2026-05-16

### Fixed

- **Permission advisory now catches every inline secret in the TOML.** Before, the `mode 0644` warning only fired for instance `password` / `token` and `[alerts.slack].webhook_url`. It now also covers `[alerts.webhook].url`, any `[alerts.webhook].headers` (typical home for `Authorization: Bearer ...` / API keys), and `[auth].token`. Env-var indirections (`*_env`) are still skipped — they don't make the file itself sensitive. New parametrised regression test in `tests/test_config.py`.
- **`dhis2_chap_modeling_app` / `dhis2_chap_climate_app` now FAIL cleanly on malformed `/api/apps` entries.** Previously, a dict entry whose values pydantic couldn't coerce raised an uncaught `ValidationError` out of the check, surfacing as a generic `ERROR / Crashed` tile in the runner. Both checks now wrap `Dhis2App.model_validate(...)` and convert the failure to a check-specific `FAIL` with the pydantic message attached. Two new regression tests.

### Changed

- **Docs**: `docs/guides/checks.md` no longer claims the modeling- and climate-app checks depend on `dhis2_ping` — they require `dhis2_chap_route` (which transitively pulls `dhis2_ping`). Matches the code at `src/chap_checker/checks/dhis2_chap_modeling_app.py:50` and `src/chap_checker/checks/dhis2_chap_climate_app.py:34`.
- **Docs**: `docs/guides/configuration.md` no longer says `[alerts.*]` is "only slack today" — `webhook` has shipped since 0.5.
- **Docs**: `docs/guides/alerts.md`'s "alerts test" section now mentions the `--kind` flag and the actual default (`failure`, an OK→FAIL transition; the previous text said FAIL→OK which is the `recovery` kind).
- **Docs**: regenerated `docs/cli-reference.md` after rephrasing two CLI docstrings whose `[instances.NAME]` text was being eaten by the typer doc generator (the rendered file had `Drops a single working \`\` block ...` and `Every \`\` block runs ...`).

## [0.7.4] — 2026-05-16

### Fixed

- **`POST /api/reload` now applies a new `[auth]` block.** Previously the FastAPI auth dependency closed over the bearer token at app-build time, so adding / removing / changing the `[auth]` block in the TOML and reloading left the prior protection in place until the daemon restarted. The dependency now reads `server.resolved_auth_token` at request time, and `reload()` re-resolves the token from the new config (failing the reload with 400 if `auth.token_env` references a missing env var, which leaves the prior auth state intact). Three regression tests cover add / remove / rotate.

### Added

- **TUI guide now shows the dhis2-themed dashboard and both auth-modal variants.** The `dashboard-dhis2.svg` artifact existed but was never referenced from the prose; the new `tui-token-modal-{phosphor,dhis2}.svg` pair gives the modal the same theme parity the browser screenshots already had. Naming follows the existing `dashboard.svg` / `dashboard-dhis2.svg` convention (default name = phosphor, `-dhis2` suffix = DHIS2 theme).

## [0.7.3] — 2026-05-16

### Fixed

- **TUI theme race on `tui --connect URL`.** `TokenPromptScreen` was painting in the default phosphor theme before the daemon's `[ui].theme` was known, briefly flashing green-on-black before snapping to the right palette once `/api/state` returned. `DashboardApp.on_mount` now `awaits` a one-shot `_probe_remote_theme()` call against `/api/auth` and sets `self.theme` *before* anything paints. Same fix shape as the browser modal's pre-paint apply, just on the TUI side.

### Added

- **`scripts/capture_token_modal.py`** — committed Textual capture script that drives `DashboardApp(connect_url=URL)` through to the auth-token modal and saves an SVG via `app.save_screenshot()`. Used to verify the theme-race fix and any future modal change.
- **`scripts/capture_browser.py`** — committed Playwright async-API capture script that drives the browser dashboard end-to-end (login modal → signed-in dashboard → sign-out) and writes three PNGs. Replaces ad-hoc Playwright MCP runs for repeatable visual checks.
- **`playwright`** added to the `dev` dependency group (chromium binary installed via `uv run playwright install chromium`).
- **CLAUDE.md rule 6**: any UI-affecting change (TUI or browser) must be visually verified against a rendered artifact before review — `scripts/` covers the common flows.

## [0.7.2] — 2026-05-16

### Changed

- **Token prompt is now an in-TUI Textual modal** instead of a typer one-liner at the CLI before the dashboard starts. `chap-checker tui --connect URL` (no token) launches the TUI, hits its first 401, and pops a centred `TokenPromptScreen` with an `Input` for the token. Submit (or Enter) rebuilds the httpx client with the bearer header and refreshes; cancel (Escape) paints the auth-rejected banner. UX matches the browser modal — same surface, same flow.

### Added

- `TokenPromptScreen` — reusable `ModalScreen[str | None]` in `chap_checker.dashboard` for custom checks / future flows that need a quick masked-input prompt.
- Three Textual-pilot tests covering: 401 with no token shows the modal; submitting sets the bearer header + re-fetches; Escape paints the banner and doesn't re-prompt on subsequent ticks.

### Removed

- CLI-level `typer.prompt("Token", hide_input=True)` fallback for `tui --connect`. The TUI modal supersedes it; non-TTY invocations still fall through cleanly to the auth-rejected banner.

## [0.7.1] — 2026-05-16

### Fixed

- **Browser theme race after sign-in.** The login modal's pre-paint apply wrote CSS variables to `:root` and raced with the artifact's `applyTheme()`, leaving `--header-bg` unset on first sign-in (the DHIS2 blue header bar was missing until a manual reload). The modal now renders with literal inline colours pulled from its own self-contained palette — no `:root` writes — and the artifact owns theme variables end-to-end.
- **Immediate refetch on sign-in.** The auth-bus wrapper hack in `_auth.js` recorded subscribers in a separate dict that `_state.js`'s polling `pull` never reached, so the dashboard waited a full poll tick (~5s) after sign-in before appearing. `_state.js` now exposes `emit` on the public bus; `_auth.js` calls it directly. Dashboard renders in the next render cycle.

### Added

- **Sign-out button in the top-right header** of the browser dashboard (visible when a token is stored). Replaces the previous "reload config" pill — reload still available via Ctrl+K → "Reload config".
- **DHIS2 blue accent on the dhis2 theme's login modal** — title heading + Sign in button now use `#1f4d75`, matching the signed-in dashboard's header strip.
- **Theme-aware modal palette**: each theme (phosphor / amber / high / tokyo / dhis2) has its own `titleInk` / `inputBorder` / `btnBg` / `btnInk` / `btnBorder` so the modal feels native everywhere.
- **`tui --connect URL` interactive token prompt**: if neither `--token` nor `--token-env` is given on a TTY, the TUI probes `/api/auth` and prompts for the token interactively (hidden input). Same UX as `verify --url --token`. Non-TTY runs silently fall through to the "auth rejected" banner.
- **Heads-up for `tui` local mode** when `[auth]` is configured: prints a one-line note explaining that `[auth]` only gates `chap-checker serve` (the HTTP daemon), not local TUI mode which runs in the terminal and isn't network-reachable.
- **Login modal screenshot** in the Server guide (`web-dashboard-login-dhis2.png`).

### Changed

- **All browser screenshots regenerated** to include the new sign-out button + auth-enabled deployment.
- **Docs**: `chap-checker.toml.example` + `DEFAULT_INIT_TEMPLATE` clarify that `[auth]` is `serve`-only.

## [0.7.0] — 2026-05-16

### Added

- **Bearer-token auth on `chap-checker serve`**. Optional `[auth]` block in the TOML (`token` / `token_env`) protects `/api/state` and `/api/reload`. Server-side comparison is constant-time (`hmac.compare_digest`). Off by default for backwards compatibility — without the block, the daemon behaves like 0.6.x.
- **Login modal in the browser dashboard**. When auth is on, the SPA gets a 401 on first load, renders a token-entry modal, stores the value in `localStorage`, and retries. A new **Sign out** entry in the Ctrl+K / ⌘K command palette clears the stored token. Lives in `_auth.js` alongside `_state.js`, outside the designer-replaceable `src/` tree.
- **`chap-checker tui --connect URL --token-env NAME` / `--token VALUE`**. Sends the bearer header on every fetch. A 401 paints a distinct `"auth rejected by ..."` banner instead of a generic disconnect message.
- **`GET /api/auth`** — unprotected probe returning `{"required": true|false}` so clients (the SPA, scrapers) can detect whether to attach a header without parsing 401 responses.
- **Startup warning** when `serve --host 0.0.0.0` is launched without `[auth]` configured. Non-fatal — operators on hardened LANs or behind reverse proxies can ignore it.

### Changed

- README: dropped the **PyPI downloads** badge (upstream rate-limits it on shields.io) and the **Conventional Commits** badge (a contributor convention; lives in CONTRIBUTING.md). Five badges down from seven.
- `config.py`: extracted a single `_resolve_value_or_env()` helper for the "literal or env-var" pattern; new alerters / auth blocks use it instead of reimplementing the dance.

## [0.6.0] — 2026-05-16

### Added

- **Generic `webhook` alerter**. POSTs a canonical JSON envelope (`checker_version`, `summary`, `transitions[]`) to any URL that accepts `application/json`. Configure with `[alerts.webhook]` (`url` / `url_env`, `headers`, `notify_on`, `timeout_s`). Use it for PagerDuty Events, OpsGenie, an internal incident bus, n8n / Make automations, or any custom receiver.
- **`chap-checker alerts test --kind {failure|recovery|both}`**. Lets operators exercise both transition directions (or both at once) when verifying an alert pipeline.
- **Rich result table** in `alerts test` output. One row per alerter with a coloured status cell.
- **`chap-checker alerts list`** now registry-driven (no `--config` required). Renders one Rich panel per alerter with a copy-paste-ready TOML snippet and per-field comments. Each alerter ships its own `toml_example` ClassVar.

### Changed

- **`SlackAlerter` now subclasses `WebhookAlerter`**. The HTTP transport, timeout, and error contract live in one place; Slack only owns the Block Kit payload shape via `_build_payload`. Wire-level output is identical to 0.5.x.
- **`alerts/__init__.py` auto-imports `slack` and `webhook` modules** so every `@register_alerter` decorator fires at import. Mirrors the pattern in `checks/__init__.py`.
- **`chap-checker alerts test` docstring** generalised — no longer Slack-specific.
- **README quick-start** rewritten for the current shape (init flow, both alert transports, TUI-vs-server roles clarified).

### Removed

- **`RELEASE.md`** at repo root. It was a redirect stub; the operator playbook lives at `docs/guides/releasing.md`.

## [0.5.1] — 2026-05-16

### Added

- **Endpoint-specific permission diagnostics** for `/api/system/info`, `/api/routes`, and `/api/apps`. 401 / 403 / 404 now produce distinct, actionable messages (credentials / missing authority / endpoint absent) with structured `details` carrying `http_status`, `path`, and an optional `required_authority` (e.g. `M_dhis-web-app-management`, `F_ROUTE_READ_PRIVATE`).
- New `diagnose_status()` helper in `chap_checker.checks.base` for custom checks.

## [0.5.0] — 2026-05-16

### Added

- **`CheckContext`** threaded through every `Check.run(client, ctx)`. Carries `dhis2_version: Dhis2 | None` (populated by `dhis2_system_info`) and `prior_results` so later checks can pick a v41/v42/v43-typed payload parser while still using `client.get_response()` for status-aware probes.
- **`[retry]` policy block** mapping to `dhis2w_client.RetryPolicy`. Top-level default, optional per-instance override. Off by default — health checkers usually want to observe flakes.
- **`Dhis2Target.open(version=...)`** to open a version-pinned typed client when a check needs typed accessors.

### Changed (**breaking**)

- **`Check.run` signature** gains a `ctx: CheckContext` parameter. Any custom check needs a one-line update.

## [0.4.1] — 2026-05-16

### Fixed

- Empty `Request failed: ` error messages on `httpx.TimeoutException`. New `format_request_error()` helper always carries the exception type and falls back to `"(no message)"`.
- Chap-app checks (`dhis2_chap_modeling_app`, `dhis2_chap_climate_app`) gate on `dhis2_chap_route` rather than `dhis2_ping`. Plain DHIS2 instances now SKIP the chap probes cleanly instead of FAIL-ing on every poll.
- `docs/guides/custom-checks.md` example: switched to `client.get_response(path)`; `client.get(path, model=...)` is the typed alternative.
- README missing `dhis2_chap_climate_app`; development docs referenced removed `web.py`.

## [0.4.0] — 2026-05-15

### Added

- **`chap-checker tui --connect URL`**. Makes the TUI a thin client of a remote `chap-checker serve`. Polls `/api/state` each tick; disconnect surfaces as a red banner. Solves cross-machine drift between a TV and a laptop.
- **Shared `DashboardServer` daemon** in `chap_checker.daemon`. Both surfaces (TUI, browser) consume it. `DashboardServer` / `TileTracker` converted from `@dataclass` to `pydantic.BaseModel` to match the project rule.
- **`AccessLogMiddleware`** for `serve`: one `chap_checker.serve.access` log line per HTTP request (`client "METHOD path HTTP/1.1" status bytes Xms ua="..."`). Per-refresh info line from the daemon. Uvicorn's chatter routes through the same handler.
- **`--no-ui`** flag on `serve` for headless API-only deployments.
- **systemd unit + launchd plist** in `docs/guides/serve.md`.

### Changed (**breaking**)

- **`chap-checker dashboard` → `chap-checker tui`**. `dashboard` was ambiguous since both surfaces are dashboards.
- **`chap-checker web` → `chap-checker serve`**. The command starts a long-running daemon; `serve` matches the role.

## [0.3.1] — 2026-05-15

### Fixed

- The init template now scopes `[instances.play]` to `checks = ["dhis2_ping", "dhis2_system_info"]`. The DHIS2 play instance doesn't ship the chap-core integration, so the previous "run every check" default reported the demo as FAIL.
- `chap-checker init` writes the file `0600` on POSIX (template carries an inline password).
- Generated template expanded with commented reference blocks (env-var auth, token auth, `[alerts.slack]`).

## [0.3.0] — 2026-05-15

### Added

- **`chap-checker init`**. Drops a minimal `chap-checker.toml` in the working directory pointed at the public DHIS2 demo so a fresh install can `chap-checker verify` immediately.

## Earlier

For 0.1.x / 0.2.x release notes, see the [GitHub Releases page](https://github.com/dhis2-chap/chap-checker/releases).

[Unreleased]: https://github.com/dhis2-chap/chap-checker/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/dhis2-chap/chap-checker/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/dhis2-chap/chap-checker/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/dhis2-chap/chap-checker/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/dhis2-chap/chap-checker/compare/v0.12.0...v1.0.0
[0.12.0]: https://github.com/dhis2-chap/chap-checker/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.11.0
[0.10.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.10.0
[0.9.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.9.0
[0.8.3]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.8.3
[0.8.2]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.8.2
[0.8.1]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.8.1
[0.8.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.8.0
[0.7.4]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.7.4
[0.7.3]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.7.3
[0.7.2]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.7.2
[0.7.1]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.7.1
[0.7.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.7.0
[0.6.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.6.0
[0.5.1]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.5.1
[0.5.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.5.0
[0.4.1]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.4.1
[0.4.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.4.0
[0.3.1]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.3.1
[0.3.0]: https://github.com/dhis2-chap/chap-checker/releases/tag/v0.3.0
