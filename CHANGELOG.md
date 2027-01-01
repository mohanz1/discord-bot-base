# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **`host/`, for running several bots on one VM** ([Hosting](docs/hosting.md)).
  `install.sh` sets up the machine. Every bot then runs under one shared, hardened
  `compose.yaml` (read-only, no capabilities, a memory limit), and `add-bot`
  registers a bot.
  - `deploy` pulls the image, snapshots the DB, restarts the bot and checks that it
    logs in to Discord. CI runs it as an SSH forced command, so each bot's key can only
    redeploy that bot.
  - `botctl` wraps `docker compose` for one bot, and `backup` + `bot-backup@.timer`
    take nightly SQLite backups to object storage.
  - `host-check` pings the whole host's disk, memory and Docker health to healthchecks.io.
- Template: `release.yml` builds and pushes the image after CI passes on `main` and
  deploys it through `host/`. The `Dockerfile` runs as uid 10001 and makes only
  `/app/data` writable.
- Documentation site — getting started, architecture,
  configuration, extension guide, recipes, CLI, deployment, and an auto-generated
  API reference. Built with `--strict` in CI and deployed to GitHub Pages on
  push to `main`.
- `CLAUDE.md` — repository guidance for AI agents.
- `botbase run | sync | ext list` take `--settings module:Class`, and otherwise read
  `[tool.botbase] settings` from `./pyproject.toml` (the template sets it). Previously
  they always used the base `Settings`, so `botbase sync` in a generated project pushed
  a tree without the project's own commands — removing them from Discord. `sync` and
  `ext list` also take `--env-file`.
- `discover_extensions(skip=, on_error=)` and `botbase.database.migrations` `url=`.

### Fixed

- Template: the generated `ci.yml` wasn't valid YAML (a `{% raw -%}` stripped the
  indentation of `cache-suffix:`), so a new bot's CI never ran. `nox -s template` now
  runs `actionlint` on the rendered workflows.
- `copier copy gh:mohanz1/discord-bot-base` now actually uses the template: `copier.yml`
  moved to the repo root with `_subdirectory: template` (copier only reads it from the
  root, so it was copying the repository itself).
- Generated projects now include `.env.example`. `template/.env.example.jinja` was
  matched by the template's own `.env.*` ignore rule and never committed, so the
  documented `cp .env.example .env` failed. The template smoke test now checks for it.
- `auto_create` now runs after extensions load. It ran before, when the bot's models —
  imported by its extensions — weren't registered yet, so no tables were created.
- Alembic `env.py` (base + template) resolves the URL through `Settings` instead of
  `os.environ`, so a URL set in `.env` is honoured; startup migrations
  (`run_migrations`) are handed the bot's exact URL. Previously migrations could run
  against a different database than the bot's.
- Template projects with `use_database` enable the database by default instead of
  raising "Database not configured" when `BOT_DATABASE__URL` isn't set.
- `botbase db revision -m "..."` works as documented (the message was positional-only;
  that form is still accepted).
- A sub-package `__init__` that fails to import no longer aborts startup with
  `strict_extension_loading = false`: it's logged and recorded on `load_report.failed`.
  A disabled sub-package is skipped without being imported.
- The global error handlers (`BotTree.on_error` + the `errors` extension's
  `on_command_error`) step aside when the command or cog has its own error handler,
  as discord.py's defaults do, instead of replying and logging a second time.
- `alembic.ini` (base + template) uses `path_separator` instead of the deprecated
  `version_path_separator`, silencing a `DeprecationWarning` on every Alembic command.
  The `[db]` extra now needs `alembic>=1.16`.

- `host/`: `deploy`'s health check could report a healthy bot as failed when `grep -m1`
  exited before `docker logs` finished writing (SIGPIPE under `pipefail`).
  `install.sh`'s swap check had the same race.

### Changed

- The documentation site is built with Zensical instead of mkdocs-material, which reaches
  end of life on 2027-05-05. It reads the same `mkdocs.yml`.
- Bumped `ruff` to 0.17.8, `ty` to 1.5.0 (its first stable series), `setup-uv` to
  v10.4.2 and `uv-pre-commit` to 0.14.0 (repo + template), and refreshed the lockfile.
- `/dev` is now `guild_only`. Discord ignores `default_permissions` in DMs, so it
  was listed for everyone who DMed the bot (non-owners were still refused).
- Bumped `ruff` to 0.17.4 and `ty` to 0.0.101 (repo + template) and refreshed the
  lockfile. Dropped the `BotTree.on_error` `ty: ignore` — ty no longer flags it.
- `/dev` is now a single command that opens an ephemeral owner-only panel
  (**Reload / Load / Unload / Exec / Sync — server / Sync — global** buttons)
  instead of the `/dev reload|load|unload|sync|exec` subcommands. It carries
  `default_permissions()`, so Discord's command picker hides it from non-admins.
- Bumped GitHub Actions to current majors (`checkout` v7, `setup-uv` v10,
  `upload-artifact` v7, `download-artifact` v8, `action-gh-release` v3,
  `docker/*` v4/v7) and `pre-commit-hooks` to v6.
- Expanded `.gitignore` with the common Python defaults.
- Template CI now pins the interpreter via `setup-uv` so the 3.13/3.14 matrix
  actually tests both.
- `run()` now passes uvloop / winloop to `asyncio.run(loop_factory=...)` instead
  of calling `uvloop.install()`, which sets a global event-loop policy (deprecated
  in Python 3.14, removed in 3.16).
- `load_extensions(strict=True)` chains every failure onto `ExtensionLoadError` as
  an `ExceptionGroup` `__cause__`, so each extension's traceback is printed.
- `reload_all` reports the root cause of a failed reload (unwrapping
  `ExtensionFailed`), matching `load_extensions`.
- Updated the lockfile (pydantic 2.14, pydantic-settings 2.16, SQLAlchemy 2.1,
  SQLModel 0.0.48, Alembic 1.20, uvloop 0.23, pytest 9.2, ...); `ruff` 0.17.3,
  `ty` 0.0.95, `setup-uv` v10.3.3, `uv-pre-commit` 0.13.6 (base and template).
- pytest config moved to the native `[tool.pytest]` table with `strict = true`
  (requires pytest ≥ 9.0), in the base and the template.
- Template `Dockerfile` now builds on Debian trixie (`*-trixie-slim`).

### Fixed

- The SIGINT/SIGTERM shutdown task is now kept referenced so it can't be
  garbage-collected before `Bot.close()` finishes.

## [0.1.0] - 2026-09-05

### Added

- `Bot` (`commands.Bot` subclass) wired from env-first `Settings`
  (`pydantic-settings`, `BOT_` prefix, `SecretStr` token).
- Dynamic extension discovery/loading (`discover_extensions`, `load_extensions`,
  `reload_all`) that works installed, editable, or zipped.
- `BaseCog` with `settings` / `db` / namespaced logger.
- Built-in extensions:
  - `meta` — `/ping` (gateway + REST + event-loop-lag with a bar meter),
    `/about` (versions/uptime/latency publicly; host + reach stats owner-only,
    with a live Refresh button), `/uptime`.
  - `help` — `/help [command]` generated from the command tree (grouped by cog,
    autocomplete, per-parameter detail); hides commands the caller cannot use.
  - `errors` — global slash + prefix error handling; ignores stale
    `CommandNotFound`.
  - `admin` — `/dev` group: `reload` (argument or a select-menu picker), `load`,
    `unload`, `sync`, and `exec` (Python eval with a multi-line modal). Visible to
    all, runnable only by `is_owner` (a cog `interaction_check`); `BaseCog.owner_only`
    tells `/help` to hide it from everyone else.
- Optional async database *machinery* behind the `[db]` extra: SQLModel +
  SQLAlchemy 2 + `aiosqlite` + reusable async Alembic `env.py`
  (`render_as_batch` for SQLite). No models shipped — bots bring their own.
- CLI: `botbase run | version | sync | ext list | db {upgrade,downgrade,revision,current}`.
- `Settings.owner_ids` (`BOT_OWNER_IDS`) and `Settings.message_commands`
  (default off → slash-only, no privileged message-content intent needed).
- Structured logging (`text` / `rich` / `json`).
- Graceful `SIGINT` / `SIGTERM` shutdown in `run()` (instant container stop).
- Tooling: `ruff` (lint + format), `ty`, `slotscheck`, `codespell`, `pytest`
  (branch coverage gate at 90%), `nox`, `pre-commit`, least-privilege GitHub
  Actions (lint / types / test matrix 3.13 + 3.14 / copier-template smoke) and a
  PyPI Trusted Publishing release workflow.
- Community health: `CONTRIBUTING.md`, `SECURITY.md`, issue / PR templates,
  `CODEOWNERS`, `.gitattributes`.
- `copier` template in `template/` that scaffolds a **full bot project** —
  cogs, models, `Dockerfile` (uv, non-root, OCI labels), Alembic migrations, and
  CI — verified end to end by the template smoke test.

[Unreleased]: https://github.com/mohanz1/discord-bot-base/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/mohanz1/discord-bot-base/releases/tag/v0.1.0
