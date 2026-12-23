# Teras Data Postgres Platform

![Teras Data workspace home](assets/home.png)

A PostgreSQL connection manager, read-only schema and data viewer, and group-approved asynchronous SQL migration platform. Built with Go and Next.js.

## Stack and processes

- **Go API** (`cmd/web`, default port `8080`) handles sessions, CSRF protection, RBAC, platform administration, the read-only viewer, migration definitions and reviews, job enqueueing, and execution history. It runs with `APIOnly` enabled.
- **Go worker** (`cmd/worker`) polls a persistent PostgreSQL job queue, acquires target session advisory locks, runs standard or batched transactions, writes checkpoints, retries transient failures, and reconciles commit evidence.
- **Next.js SPA** (`frontend`, default port `3000`) uses Next 16, React 19, TypeScript, Tailwind CSS v4, and TanStack Query, backed by the Go API.
- **PostgreSQL** stores platform metadata, sessions, and the job queue in the platform database, while each target database holds application data alongside execution history, checkpoints, and proof records.
- Account passwords use bcrypt, and target database credentials are encrypted with AES-256-GCM. Both the API and worker emit structured JSON logs and export OpenTelemetry spans to the console.

Prerequisites are Go matching [`go.mod`](go.mod), Node.js 24 or newer, npm, PostgreSQL 16 or newer, and Python 3 for browser fixture checks. You can also use Docker Desktop to start the entire stack with one command.

## Running with Docker Compose

Make sure Docker Desktop is running, then run this command from the repository root.

```bash
docker compose up --build -d
```

Open `http://localhost:3000/login` and sign in with the seeded admin account (`admin` with password `admin12345`). The PostgreSQL 16 container initializes the platform database (`platform_demo`), three demo target databases (`target_demo_a`, `target_demo_b`, `target_demo_m1`), and the `platform_app` (`demo_app_password_2026`) and `platform_readonly` (`demo_ro_password_2026`) roles.

To follow JSON logs and OpenTelemetry spans from the API and worker, run the command below.

```bash
docker compose logs -f web worker
```

## Local development

Run these steps from the repository root. Prepare an empty platform database with a role allowed to create tables and schemas, plus separate target databases whose role can run SQL migrations and manage `if3110_platform` metadata.

```bash
cp .env.example .env
cp frontend/.env.example frontend/.env.local
openssl rand -hex 32
openssl rand -hex 32
```

Fill `.env` with your local configuration, using the two `openssl` outputs as distinct 64-character hex keys.

```dotenv
PORT=8080
APP_ENV=development
FRONTEND_ORIGIN=http://localhost:3000
PLATFORM_DATABASE_URL=postgres://platform_app:YOUR_PASSWORD@localhost:5432/platform_dev?sslmode=disable
SECURE_COOKIES=false
CSRF_AUTH_KEY=<64-hex-chars>
DATABASE_CREDENTIAL_KEY=<different-64-hex-chars>
INITIAL_ADMIN_USERNAME=admin
INITIAL_ADMIN_PASSWORD=<local-password-at-least-8-chars>
```

Keep `GO_API_ORIGIN=http://127.0.0.1:8080` in `frontend/.env.local`. Process environment variables take precedence over `.env`, and `.env` files, session cookies, passwords, and encryption keys should never be committed or shared.

```bash
go mod download
make frontend-install
make migrate
```

Start the API, worker, and frontend in three separate terminals from the repository root.

```bash
# Terminal 1 - API
make run
```

```bash
# Terminal 2 - Worker
make worker
```

```bash
# Terminal 3 - Frontend SPA
make frontend-dev
```

Open `http://localhost:3000/login` in your browser (port `8080` only serves the Go API). The API creates the initial admin user only when the users table is empty. Both the API and worker run the checksum-verified migration runner under an advisory lock on startup, while `make migrate` lets you apply and inspect schema upgrades ahead of time.

## Production build

```bash
# API rewrite targets are baked into the Next.js build.
GO_API_ORIGIN=http://127.0.0.1:8080 make frontend-build
make frontend-start
go build ./...
```

`frontend-start` serves the Next.js build and still requires the Go API and worker running alongside it. There is no standalone static export. Run `cmd/web` and `cmd/worker` as separate services, keeping in mind that `.env` is loaded relative to each process working directory.

For HTTPS deployments, set `APP_ENV=production`, `SECURE_COOKIES=true`, and `FRONTEND_ORIGIN` to your public origin (`https://your-domain.example` without a trailing path). Route browser traffic to Next.js behind an HTTPS reverse proxy so `/api/*` requests forward internally to Go. Rebuild the Next.js app whenever `GO_API_ORIGIN` changes, and keep a consistent public hostname so session and CSRF cookies survive reloads and deep links. Because `GO_API_ORIGIN` stays on the Next.js server, backend credentials and keys are never exposed in `NEXT_PUBLIC_*` variables. Note that HTTPS deployment has only been checked against a local proxy setup rather than a full production audit.

## Usage workflow

1. An admin creates users, groups, memberships, and group leaders on the **Users and Groups** page. Every group leader must belong to that group, so assign a replacement before removing a leader's membership.
2. From **Connections**, the admin registers a target PostgreSQL database, tests connectivity, and grants groups either **View Only** or **View + Edit** access. Platform admins do not receive target access automatically, and users belonging to multiple groups inherit the highest grant.
3. Users select a database to inspect schemas, tables, columns, constraints, indexes, and paginated read-only rows (up to 50 rows per page). The schema diff view can also draft SQL statements, though irreversible changes require a written reason when no down script is provided.
4. The migration editor saves `up` and `down` SQL (or marks a migration irreversible with a justification), compatibility notes, and an execution mode (`NORMAL` or `BATCH`). Built-in checks are static, so group leaders still review application impact before approving.
5. Submitting a review requires approval from the leader of **every group with access to that target**, including View Only groups. Requesters never auto-approve their own submissions, and leaders of multiple groups cast a separate vote per group.
6. Once approved, the requester enqueues the operation. The API responds with `202` and a job ID while the worker executes the SQL. The job page streams live progress and attempt details without blocking navigation across the SPA.
7. Execution history lists committed runs only. Enabling **Hide rollback** pairs each original run with its successful rollback by execution ID and hides both. Failed attempts remain visible on the job detail page. Rollbacks apply only to the latest reversible head, while forward fixes run the original `up` SQL through a new review and job.

SQL that has already entered an execution attempt becomes immutable, so any fix goes through a new migration. Policy, leader, grant, or connection credential updates can mark older approvals stale and require a fresh review. Renaming a connection preserves its revision, whereas rotating credentials or TLS settings increments it, and changing host, port, or database is blocked while active requests, jobs, or execution gates depend on it.

Batch mode supports single-`UPDATE` templates over a unique, immutable integer key with configurable schema, table, key column, scope, and batch size from 1 to 10,000 rows. The target scope is frozen before execution, and each batch commits in its own transaction with an atomic checkpoint. Statuses such as `PARTIAL`, `PARTIALLY_REVERTED`, or `UNKNOWN` block further migrations on that target until recovery finishes.

## Routes and API

### Frontend routes

- `/login` and `/` handle sign-in and list accessible databases.
- `/platform/users`, `/platform/groups`, and `/platform/groups/{id}` cover user, group, membership, leader, and grant administration.
- `/connections` handles connection CRUD and connectivity tests for admins.
- `/databases/{id}` and `/databases/{id}/schema-diff` provide the read-only viewer and schema diff tool.
- `/databases/{id}/migrations`, `/databases/{id}/migrations/new`, and `/databases/{id}/migrations/{migrationId}` handle migration drafts, validation, and review submissions.
- `/operation-requests/{id}` and `/jobs/{id}` manage approvals, enqueueing, live progress, attempts, and recovery.
- `/databases/{id}/history` and `/activity` show committed history and active reviews or jobs.

### API endpoints

All API routes sit under `/api/v1`, use cookie sessions with a `data` or `error` JSON envelope, and serialize IDs as strings. `GET /api/v1/csrf` issues `data.csrf_token`, and mutating JSON requests (including login) require the `X-CSRF-Token` header. Successful logout returns `204` with no body.

- `POST /auth/login`, `GET /auth/me`, and `POST /auth/logout` manage authentication.
- `/users`, `/groups`, and `/groups/{id}/...` handle platform administration.
- `/connections`, `/connections/{id}`, and `POST /connections/{id}/test` manage target connections with write-only passwords.
- `GET /databases` and `GET /databases/{id}/{schemas,tables,table,data,schema-diff}` serve granted targets and the read-only viewer.
- `/databases/{id}/migrations`, `.../{migrationId}`, and `POST .../{migrationId}/validate` handle definitions, revisions, and validation.
- `/databases/{id}/operation-requests`, `/operation-requests/{id}`, and `POST .../{id}/approvals` handle group-wide reviews.
- `POST /operation-requests/{id}/enqueue` publishes a job using a stable `Idempotency-Key`.
- `GET /jobs/{id}`, `GET /jobs/{id}/attempts`, and `GET /databases/{id}/jobs` return jobs and attempts (default 25 per page, limit 1 to 100).
- `GET /databases/{id}/history?hide_rollback=true` returns committed history (default 50 per page, limit 1 to 100) using an opaque cursor.

Pass `next_cursor` unmodified and reset it whenever filters change. SQL text is readable only by users with a grant on that target, and the API never exposes passwords, lease tokens, idempotency keys, or job trace carriers. Revoked or expired sessions return `401`, and unauthorized target access returns `403`. Legacy HTML routes are disabled in this runtime.

## Backend configuration

- `PLATFORM_DATABASE_URL` is required and points to the platform metadata database.
- `CSRF_AUTH_KEY` and `DATABASE_CREDENTIAL_KEY` are required and must be two distinct 64-character hex strings.
- `PORT` defaults to `8080`, and `APP_ENV` defaults to `development` (also accepts `test` or `production`).
- `FRONTEND_ORIGIN` accepts `localhost` and `127.0.0.1` on port `3000` by default in development, and must match the browser origin when using another host or port.
- `SECURE_COOKIES` defaults to `false` and must be `true` in production.
- `INITIAL_ADMIN_USERNAME` and `INITIAL_ADMIN_PASSWORD` are optional bootstrap credentials that must be set as a pair with a password of at least 8 characters.
- `WORKER_ID` defaults to `<hostname>-<pid>`.
- `WORKER_CONCURRENCY` defaults to `2`, and `WORKER_POLL_INTERVAL` defaults to `1s`.
- `JOB_LEASE_DURATION` defaults to `30s`, and `JOB_HEARTBEAT_INTERVAL` defaults to `10s` (keep the heartbeat shorter than the lease).
- `JOB_MAX_RETRIES` defaults to `3` and applies only to transient failures.
- `TARGET_EXECUTION_TIMEOUT` defaults to `10m` per attempt.

## Testing and verification

```bash
# Unit tests explicitly clear integration DSNs so database-backed tests skip here.
make test-unit
go vet ./...
go build ./...

# Frontend checks cover lint, Prettier, TypeScript, 101 Vitest specs, build, and 4 Python tests.
make frontend-check
```

Integration tests run against a **disposable test cluster**, separate from development databases and browser fixtures. Both `scripts/setup-test-dbs.sh` and `scripts/setup-test-dbs.ps1` terminate connections and drop and recreate `platform_test`, `target_test`, `target_test_a`, and `target_test_b`, so inspect those scripts before running them. Configure explicit SCRAM fixture credentials and DSNs as shown in [backend CI](.github/workflows/backend-ci.yml).

```bash
# Run after provisioning a local test cluster and replacing the fixture port or password.
export PLATFORM_TEST_DATABASE_URL='postgres://platform_app:FIXTURE_PASSWORD@127.0.0.1:5432/platform_test?sslmode=disable'
export TEST_PLATFORM_DATABASE_URL="$PLATFORM_TEST_DATABASE_URL"
export TARGET_TEST_DATABASE_URL='postgres://platform_app:FIXTURE_PASSWORD@127.0.0.1:5432/target_test_a?sslmode=disable'
export TARGET_TEST_DATABASE_B_URL='postgres://platform_app:FIXTURE_PASSWORD@127.0.0.1:5432/target_test_b?sslmode=disable'
export BENCHMARK_DATABASE_URL='postgres://platform_app:FIXTURE_PASSWORD@127.0.0.1:5432/target_test?sslmode=disable'
export MIGRATION_READONLY_TEST_DATABASE_URL="$BENCHMARK_DATABASE_URL"
export TELEMETRY_TEST_DATABASE_URL="$PLATFORM_TEST_DATABASE_URL"
make test-integration
```

`MIGRATION_READONLY_TEST_DATABASE_URL` uses a writable role here because the test helper sets up its own fixtures and read-only role. Avoid parallel package execution against shared target metadata (`make test-integration` passes `-p 1`), and verify pass counts directly rather than relying solely on exit codes because CI forbids top-level skips. If you edit `.templ` files, run `make generate` and commit the generated output.

Large benchmarks are kept outside the compact test suite. Setting `RUN_PERF_BENCHMARK=1` enables a dataset of at least one million rows covering full-row updates, batch sizes up to 10,000, three baselines, and failure or resume drills. Use a disposable target URI without embedded passwords (for example via `PGPASSFILE`), and note that these worker benchmarks use custom approval and revalidator fixtures rather than exercising the full HTTP and SPA workflow at scale.

## Milestone 1 cutover

Stop any Milestone 1 writers and back up the target database before importing. Apply the platform schema, then run a dry-run preview before committing changes.

```bash
go run ./cmd/migrate
go run ./cmd/import-m1 --database-id 12
# Inspect the report first, then apply as a platform admin.
go run ./cmd/import-m1 --database-id 12 --actor-id 1 --apply
```

Imports default to dry-run mode, stay idempotent, and do not re-execute Milestone 1 SQL. `APPLIED` entries become immutable baselines with deterministic execution IDs, while `DRAFT` and `FAILED` entries import as drafts with provenance metadata, leaving original Milestone 1 tables untouched.

## Repository layout and contributors

Core packages live under `internal/{api,auth,platform,database,definition,approval,jobs,execution,legacy,telemetry,web}`, alongside `cmd/`, `db/migrations/`, `frontend/`, `observability/`, and `scripts/`. Legacy templates in `internal/{ui,platformui,migration}` and styles in `web/static/` remain for compatibility.

- **Kevin Wirya Valerian** (13524019)
- **Emilio Justin** (13524043)
- **Muhammad Aufar Rizqi Kusuma** (13524061)
