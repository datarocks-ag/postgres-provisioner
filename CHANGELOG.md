# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Tested against PostgreSQL 19** — the integration tests now also run against PostgreSQL 19 in CI.
- **`docker-compose.yaml` uses PostgreSQL 19** — the volume is now mounted at `/var/lib/postgresql`, as the images from 18 on expect (`PGDATA` is `/var/lib/postgresql/<major>/docker`). An existing `pgdata` volume from 16 is not upgraded; recreate it with `docker compose down -v`.
- **CI tokens are read-only by default** — workflow jobs get a read-only `GITHUB_TOKEN`; only GoReleaser and a new coverage-badge job on `develop` can write. Jobs running third-party actions (Codecov, Trivy) can no longer push. `.golangci.yml` drops the v1-only `issues.exclude-dirs`, so `golangci-lint config verify` passes. CI only; the binary and image are unchanged.

## [2.1.0] - 2026-11-15

Adds `--validate` and a lock that keeps runs from overlapping, warns about unencrypted connections and misnamed migration files, and fixes schema owners under `strategy: create` and role attributes that a non-superuser admin could not re-apply. No breaking changes.

### Added

- **`--validate`** — validates the config and every migrations directory (naming, empty files, duplicate versions), then exits with `0` or `1` without connecting. Needs no `POSTGRES_*` variables, so it can run in CI before a deploy. With `--migrations=false`, migration directories aren't checked.
- **Runs no longer overlap** — a run takes a session-level advisory lock after connecting. A second run against the same `POSTGRES_DB` logs `Waiting for another provisioner run to finish` and starts when the first one ends, instead of racing it on role creation or migrations. `SIGTERM` still stops a waiting run, and a killed run's lock is released with its session.
- **Warning for unencrypted connections** — when `POSTGRES_SSLMODE` is left at its default `disable` and the host isn't `localhost`, a loopback address or a socket directory, the run logs a warning before connecting. Setting `POSTGRES_SSLMODE` explicitly, even to `disable`, silences it. The default itself is unchanged.
- **Tested against PostgreSQL 16, 17 and 18** — the integration tests run against each version in CI (previously only 16). `POSTGRES_IMAGE` selects the image for a local run, e.g. `POSTGRES_IMAGE=postgres:18-alpine make test-integration`.
- **Warning for misnamed migration files** — a `.sql` file in a migrations directory whose name doesn't match `V<n>__<description>.sql` or `R<n>__<description>.sql` (e.g. a single underscore) is still skipped, but now logged as a warning instead of silently.

### Changed

- **Go 1.27** — CI and release binaries are now built with Go 1.27, like the Docker image already was (Go 1.25 is no longer supported upstream). Building from source requires Go 1.26 or later.
- **Go dependencies updated** — `github.com/testcontainers/testcontainers-go` and `/modules/postgres` 0.44.0 → 0.45.0 (integration tests only; not part of the binary).
- **golangci-lint 2.11.4 → 2.15.0** — 2.11.4 panics while analyzing Go 1.27's standard library on Linux (`buildir: unexpected expr: *ast.KeyValueExpr`). Development tool only; the binary's dependencies are unchanged. The `go-header`/`sloglint` pins from 1.1.0 are no longer needed (`sloglint` moves to 0.12.0).
- **Documentation reviewed against the code** — the FAQ and the how-to guides were checked claim by claim and corrected: an empty `${VAR:-}` default is rejected for passwords, default privileges cover a schema owner only when one is configured, `pg_stat_statements` must live in the database the exporter connects to (the `postgres` database is reserved), and example configs now declare every role they reference. Every how-to now has a verification step and pitfalls, and the FAQ gained answers on configuration errors, migration naming and checksums, expiring access and dropping roles. New how-tos: connecting over TLS, separating the migration owner from the application role, group roles, and role and database defaults.

### Fixed

- **Schema owner under `strategy: create`** — a schema's `owner` (or the database `owner`) was never applied with `strategy: create`, even in a database created in the same run, so the schema stayed with the admin user. It is now set; an existing database is still skipped entirely.
- **Unchanged role attributes are no longer re-sent** — with `strategy: update`, every configured role option was sent in `ALTER ROLE` on every run. PostgreSQL checks the privilege for `REPLICATION`, `SUPERUSER`, `BYPASSRLS`, `CREATEDB` and `CREATEROLE` whenever the clause appears, so a non-superuser admin (e.g. on a managed service) failed every run, not only when the attribute changed. Options are now compared with `pg_roles` first and only differing ones are sent; a configured password is still set on every run.

## [2.0.0] - 2026-11-12

This release makes config loading strict and contains breaking changes; see [Upgrading to 2.0](docs/upgrading-to-2.0.md).

### Added

- **`*_FILE` secret support** — every `${VAR}` reference falls back to the contents of the file named by `VAR_FILE` (Docker secrets / Kubernetes secret volumes; trailing newlines trimmed, max 64 KiB). The provisioner's own environment variables (`POSTGRES_USER`, `POSTGRES_PASSWORD`, …) accept `<NAME>_FILE` as well. Setting both `VAR` and `VAR_FILE` is an error.
- **Default values** — `${VAR:-default}` uses `default` when the variable is unset or empty (POSIX/Docker Compose semantics); `${VAR:-}` marks a value as optional.
- **Escape for a literal `${`** — `$${` yields `${` without expansion or validation (e.g. a password containing `${`).
- **Explicit revokes** — `databases[].revokes` (same shape as grants, `on_database` / `on_schema` targets) removes listed privileges, e.g. `REVOKE CONNECT ON DATABASE ... FROM PUBLIC` to harden a database. `PUBLIC` (case-insensitive) is emitted as the bare keyword and doesn't need to be declared. Revokes run before grants, only revoke privileges the grantee actually holds (checked via `aclexplode`), warn if a privilege survives because another grantor granted it, and support dry-run. Revokes that conflict with a grant or duplicate another revoke are rejected at load time. Declaring a role named `public` in any case is now rejected, since grants and revokes would treat it as the pseudo-role. Revokes never cascade: "dependent privileges exist" (the grantee re-granted a privilege it holds `WITH GRANT OPTION`) fails the run with a hint. In dry-run, revokes on a schema created in the same run are previewed against a new schema's default privileges (owner only).
- **Logical replication publications** — `databases[].publications` creates publications for CDC (`tables: [schema.table, ...]` or `all_tables: true`, optional `publish` operations); listed tables must be tables or partitioned tables, other relation kinds such as views are rejected. They are provisioned after migrations; missing tables follow the `on_tables` rule (an error if this run applied the database's migrations, otherwise a warning and the publication covers the existing tables, or is skipped until one exists). Existing publications are reconciled additively: changed `publish` operations are set and missing tables added, while tables no longer configured are kept with a warning. A warning is logged when the server's `wal_level` isn't `logical`. Replication slots are left to consumers.
- **Table- and column-level grants** — new grant target `on_tables: ["schema.table", ...]` with optional `columns: [...]` (`GRANT SELECT ("id", "email") ON TABLE ...`). Targets may be tables, partitioned tables, views, materialized views or foreign tables; other relation kinds (indexes, sequences, composite types) are rejected. These grants run in a new phase **after migrations**, so they can target tables created by migrations in the same run; a table still missing at that point fails provisioning if this run applied the database's migrations (dry-run only logs it). With migrations disabled (`MIGRATIONS_ENABLED=false`, e.g. the app runs its own) or not configured, missing tables only produce a warning and the grant covers the existing tables, so an init container doesn't deadlock on a fresh database; the next run grants the rest. Table names must be schema-qualified and are used verbatim as quoted identifiers (case-sensitive; pre-quoted names containing `"` are rejected, and a missing table's error suggests a case-insensitive match).
- **Sequence and function grants** — new grant targets `on_sequences_in_schema` (`GRANT ... ON ALL SEQUENCES IN SCHEMA` + `ALTER DEFAULT PRIVILEGES ... ON SEQUENCES`) and `on_functions_in_schema` (`ON ALL ROUTINES`, covering functions and procedures, + default privileges `ON FUNCTIONS`). Like `on_tables_in_schema`, both run transactionally and cover objects created later by the provisioning user and the schema owner. Sequence grants are required for `INSERT` into tables with `serial` columns.
- **Extension options** — `databases[].extensions` entries can be a mapping with `name`, `schema`, `version` and `cascade` (plain names keep working). Missing extensions are created with `SCHEMA` / `VERSION` / `CASCADE`; an installed extension whose pinned `version` differs is updated with `ALTER EXTENSION ... UPDATE TO` (not with `strategy: create`; skipped with a warning when `pg_extension_update_paths` has no path, e.g. a downgrade); a differing `schema` is only warned about, since relocating an extension can break dependent objects (the hint suggests `SET SCHEMA` only for relocatable extensions, otherwise drop and recreate). `cascade` installs dependencies at their default versions, into the extension's configured `schema` if given; list a dependency first to give it its own `schema`/`version`.
- **`shared_preload_libraries` check** — when `pg_stat_statements`, `pg_cron` or `timescaledb` is configured, the server's `shared_preload_libraries` is read once per run, before any extension is created (entries like `$libdir/pg_stat_statements` or `pg_stat_statements.so` are normalized). `pg_cron` and `timescaledb` can't be created without their library preloaded: if one isn't installed yet, the run fails early with an error naming the server flag to add. `pg_stat_statements` installs fine but fails when used (e.g. postgres_exporter's metrics), so it is installed and a warning is logged once per library. If the admin role can't read the setting, the check is skipped and logged at info level.
- **Role and database settings** — `roles[].settings` (`ALTER ROLE ... SET`), `databases[].settings` (`ALTER DATABASE ... SET`) and `databases[].role_settings` (`ALTER ROLE ... IN DATABASE ... SET`) set run-time parameter defaults such as `statement_timeout` or `search_path`. Lists are quoted per element (needed for `search_path`), an explicit `null` resets a setting (an empty value or `~` is rejected), and removing a setting from the config leaves it untouched. Current values are read from `pg_db_role_setting`, so unchanged settings are skipped. Supports dry-run and `${VAR}` expansion in values; `strategy: create` skips role settings for existing roles, and database settings and `role_settings` for existing databases (`role_settings` follow the database's strategy, not the role's). Use canonical parameter names: obsolete aliases such as `sort_mem` are stored as `work_mem` and therefore re-applied on every run.

### Changed

- **BREAKING: unresolved `${VAR}` references now fail config loading.** Previously an unset variable was left in place as literal text, so e.g. a missing `APP_DB_PASSWORD` silently set the role's password to the string `${APP_DB_PASSWORD}`. Loading now fails and reports every unresolved reference with its config path. Migration: for values that are intentionally optional, use `${VAR:-}` or `${VAR:-default}`. Role passwords are the exception, because they must not resolve to empty (see below): either omit the `password` field or provide a value.
- **BREAKING: role passwords that resolve to an empty string are rejected.** A `password` containing a reference that expands to `""` would otherwise provision the role without a password.
- **BREAKING: setting both `<NAME>` and `<NAME>_FILE` for the provisioner's own environment variables is an error.** E.g. a deployment that sets both `POSTGRES_PASSWORD` and `POSTGRES_PASSWORD_FILE` (previously the `_FILE` variable was ignored) now fails at startup. Migration: remove one of the two.
- `$${` in config values now yields a literal `${` (escape) instead of `$` followed by an expanded reference.
- Invalid references such as `${foo bar}` or `${}` are now errors instead of being left as literal text.
- Nested references in defaults (`${A:-${B}}`) are rejected; they are not supported and previously produced wrong values (a literal `${B}` or a stray `}`).
- `roles[].options.valid_until` now supports `${VAR}` expansion.
- **Grant privileges are validated per target** — e.g. `SELECT` with `on_database` or `USAGE` with `on_tables_in_schema` is now rejected when the config is loaded, instead of failing partway through provisioning with `invalid privilege type`. Only configs that could never apply successfully are affected.
- A grant with both an invalid privilege and no (or multiple) targets now reports the target error first, since privileges are validated against the resolved target.
- Null bytes in `on_schema` / `on_tables_in_schema` are now rejected during validation, like all other identifier fields.
- **`ALL` can no longer be combined with other privileges** in the same grant or revoke (e.g. `[ALL, SELECT]`). PostgreSQL rejects such a `GRANT` with a syntax error, so these configs could never apply; they now fail at load time with a path-qualified error.
- **Provisioner sessions ignore risky role/database defaults** — every provisioner connection sets `statement_timeout=0`, `lock_timeout=0`, `idle_in_transaction_session_timeout=0` and `default_transaction_read_only=off` as connection startup options, so settings such as a read-only database default or a short `statement_timeout` can't break schema creation or migrations. `search_path` is not overridden.
- **Duplicate extensions in a database are rejected** at load time, as are unknown keys in an extension mapping (e.g. a misspelled `shema`).
- **Schemas are now provisioned before extensions** (per database), so an extension can be installed into a schema the provisioner creates. `CREATE SCHEMA` never depends on an extension, but an extension without `schema` lands in the first existing schema of the admin connection's `search_path`: with the default `"$user", public`, a provisioned schema named like the admin login role now exists at that point and is chosen over `public`. Set `schema: public` explicitly to keep the previous placement.
- **Documentation restructured** — the README is now an entry point; the documentation moved to `docs/`: a getting-started guide, how it works, how-to guides (monitoring, read-only users, hardening, secrets, application-owned migrations, CDC), deployment (including Kubernetes), a configuration reference, an FAQ and an upgrade guide for 2.0.

## [1.4.0] - 2026-11-12

### Added

- **Role memberships (`member_of`)** — `roles[].member_of` grants a role membership in other roles (`GRANT <group> TO <role>`), including PostgreSQL predefined roles such as `pg_monitor`. This enables a least-privilege, non-superuser account for `postgres_exporter` instead of the admin user. Memberships are applied in a separate pass after all roles are provisioned (config order doesn't matter), already-granted memberships are skipped, nothing is ever revoked, and `strategy: create` skips memberships for pre-existing roles. Circular memberships among declared roles are rejected at validation. Supported in dry-run mode.

## [1.3.0] - 2026-07-16

### Added

- **`bypassrls` role option** — `roles[].options.bypassrls` now emits `BYPASSRLS`/`NOBYPASSRLS` on `CREATE ROLE`/`ALTER ROLE`, allowing a role to bypass row-level security policies.
- **`inherit`, `replication`, and `valid_until` role options** — `roles[].options` now also supports `inherit` (`INHERIT`/`NOINHERIT`), `replication` (`REPLICATION`/`NOREPLICATION`), and `valid_until` (`VALID UNTIL '<timestamp>'`, password expiry), applied on `CREATE ROLE`/`ALTER ROLE`.

## [1.2.0] - 2026-07-12

### Added

- **Per-database create options** ([#32](https://github.com/datarocks-ag/postgres-provisioner/pull/32)) — the `databases[].options` block now supports `encoding`, `locale`, `lc_collate`, `lc_ctype`, and `template`, applied at `CREATE DATABASE` time (e.g. `LC_COLLATE 'C' TEMPLATE template0`, required by collation-sensitive apps like Synapse). Options are create-time only: on an existing database they are ignored and a warning is logged, since Postgres cannot `ALTER` them. `locale` is rejected when combined with `lc_collate`/`lc_ctype`.

### Fixed

- **Connection DSN credentials are now percent-encoded** ([#32](https://github.com/datarocks-ag/postgres-provisioner/pull/32)) — `ConnConfig.DSN()` builds the connection URL via `net/url` instead of raw string concatenation. Admin/user passwords containing URL-special characters (e.g. `@` or `:`) previously corrupted the parsed host/port (`invalid port`), making the provisioner unable to connect. IPv6 hosts are bracketed and the database name is escaped (including `/`) so it round-trips intact.
- **Connection errors no longer leak credentials into logs** ([#32](https://github.com/datarocks-ag/postgres-provisioner/pull/32)) — the connection-retry `WARN` line now passes the driver error through `redactConnError`, which masks the userinfo section of any embedded connection URL and the raw/escaped password value before logging. The escaped-value match uses the same userinfo encoding as the DSN (e.g. a space as `%20`), so it also catches truncated parse errors that don't include the full URL.

## [1.1.0] - 2026-04-25

### Added

- **`--dry-run` mode** ([#24](https://github.com/datarocks-ag/postgres-provisioner/pull/24)) — new CLI flag `--dry-run` and env var `DRY_RUN` that logs every mutation as a preview without executing it. Read-only queries (existence checks, applied-migration lookups) still run so the preview reflects live state.
  - Migrations report their full plan at INFO level (`would apply`, `would re-execute repeatable migration`, `migration already applied — would skip`) without creating the tracking table or applying any files. A missing `_schema_migrations` table (Postgres SQLSTATE `42P01`) is treated as zero applied migrations; any other error from the tracking-table query propagates so a misleading plan can't be produced from a hidden permission or connectivity failure.
  - When dry-run previews a database creation, `Run()` skips the per-database `ConnectToDatabase` step (which would otherwise block on the 5-minute connection-retry timeout) and logs a summary of the extensions/schemas/grants/migrations that would be provisioned. Existing-database dry-runs continue to preview sub-resources via the real connection.
  - `PASSWORD '...'` literals in the logged SQL are redacted to `'***REDACTED***'` (case-insensitive, handles Postgres-style `''` escaping inside string literals).

### Changed

- **`grantOnTablesInSchema` is now transactional** ([#24](https://github.com/datarocks-ag/postgres-provisioner/pull/24)) — the three coupled statements (`GRANT ... ON ALL TABLES IN SCHEMA` plus two `ALTER DEFAULT PRIVILEGES`) run inside a single `BeginTx`/`Commit`. A failure in statement 2 or 3 no longer leaves the schema with grants on existing tables but missing default privileges for newly created ones; the transaction is rolled back instead.
- **Go dependencies updated** ([#23](https://github.com/datarocks-ag/postgres-provisioner/pull/23)) — direct: `github.com/lib/pq` 1.11.2 → 1.12.3, `github.com/testcontainers/testcontainers-go` and `/modules/postgres` 0.40.0 → 0.42.0. Indirect highlights: OpenTelemetry 1.38 → 1.43, golangci-lint tool 2.8.0 → 2.11.4. `denis-tingaikin/go-header` and `go-simpler.org/sloglint` are pinned at the versions golangci-lint v2.11.4 expects (later releases break its source-level imports).
- **GitHub Actions updated** ([#23](https://github.com/datarocks-ag/postgres-provisioner/pull/23)):
  - `codecov/codecov-action` v4 → v6
  - `actions/upload-artifact` v4 → v7
  - `aquasecurity/trivy-action` `@master` → `@v0.36.0` (pinned)
  - `docker/setup-buildx-action` v3 → v4
  - `docker/build-push-action` v6 → v7
  - `docker/login-action` v3 → v4
  - `docker/metadata-action` v5 → v6
  - `goreleaser/goreleaser-action` v6 → v7

### Internal

- Package-level mutators (`createRole`, `alterRole`, `createDatabase`, `alterDatabaseOwner`, `grantOn*`) refactored to methods on `*Provisioner` and routed through a single `execMutation` helper that switches on `Options.DryRun`. Reads remain package-level functions.

## [1.0.0] - 2026-02-20

Initial release.

[Unreleased]: https://github.com/datarocks-ag/postgres-provisioner/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/datarocks-ag/postgres-provisioner/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/datarocks-ag/postgres-provisioner/compare/v1.4.0...v2.0.0
[1.4.0]: https://github.com/datarocks-ag/postgres-provisioner/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/datarocks-ag/postgres-provisioner/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/datarocks-ag/postgres-provisioner/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/datarocks-ag/postgres-provisioner/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/datarocks-ag/postgres-provisioner/releases/tag/v1.0.0
