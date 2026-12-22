# AGENTS.md

`inventory-service` is the platform's sole authority for stock. It owns
per-warehouse balances, all-or-nothing reservations against a derived
available-to-promise, their lifecycle and the append-only movement ledger.
The catalog and prices belong to `product-service`, order status to
`order-service` and the decision to buy to `checkout-service`. Product's
stock RPCs, read fields and schema were removed, so callers have no fallback
and fail closed. This file holds what is true of this repository; the shared
Go rules live in the [duynhlab plugin](https://github.com/duynhlab/skills)
(`go-*` skills).

## Contract

- **Canonical contract:** [`homelab/docs/api/inventory.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/inventory.md);
  shared rules in [`api.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/api.md).
- This repository implements the contract and does not define it. When the two
  disagree, classify the mismatch with
  [Resolving a mismatch](https://github.com/duynhlab/homelab/blob/main/docs/api/README.md#resolving-a-mismatch)
  before changing either side. An implementation that violates the intended
  contract blocks the release tag; it is fixed in code or explicitly accepted,
  never by rewriting the contract to match what the code happens to do.
- The contract and this code change together, in one change set or a PR pair;
  designed but undeployed behaviour is marked `Planned` in the contract.
- No route, RPC, payload or error inventory belongs here. Manifests, gateway
  routing, NetworkPolicy and database topology live in
  [homelab](https://github.com/duynhlab/homelab).

## Build, test, lint

CI (`go-check`) runs build, test, and lint on every PR.

```bash
go build ./...
go vet ./...
go test -race ./...
go test -tags=integration ./internal/core/repository/...   # needs Docker (testcontainers)
golangci-lint run
```

Run `golangci-lint run` (v2+, `.golangci.yml`, 60+ linters) and fix every
finding before committing. Write tests for new logic (stdlib `testing`,
hand-written mocks, table-driven subtests — no testify/gomock).

Generate the local coverage profile with
`go test -race -coverprofile=coverage.out ./...`.

Sonar new-code coverage must be ≥80%. The shared Sonar workflow excludes
`**/cmd/**`, `**/internal/core/database.go`, `**/db/migrations/**` and mocks;
repository code counts through the merged integration coverage, so a new
repository method needs an integration test.

To build against an unreleased `pkg`, add one commented `replace` line per
`pkg` module, as the trailer in `go.mod` shows.

## Architecture

Three layers, dependencies one way: transport (`internal/grpc/v1/` for
validation, mapping and delegation) → logic (`internal/logic/v1/` for
availability and reservation rules) → core (`internal/core/` for domain
models, the repository interface and the Postgres implementation).

gRPC is the only business surface. The server always runs on `:9090`, and
HTTP `:8080` carries only `/health` and `/ready`. `grpcx.NewServer` supplies
OpenTelemetry interceptors, health and reflection. Errors carry stable
machine-readable reasons via `grpcx.ErrorWithReason`. Observability is wired
through `github.com/duynhlab/pkg/obsx`, and the database pool comes from
`github.com/duynhlab/pkg/dbx` with transaction-pooler-safe settings.

## Invariants

Rules an implementer can violate at the keyboard. They are not restated in the
contract's language; they are the local reasons the contract holds.

- **The ledger is append-only.** Balances are explained by their movements —
  `on_hand == SUM(on_hand_delta)`. Never adjust a balance without writing the
  movement that accounts for it.
- **Never reconstruct a balance from product.** Product's stock numbers have not
  moved since the write cutover and the column is now dropped; copying them back
  would overwrite live stock with a snapshot of cutover day. Recover a missing
  balance inventory-locally: `seed` in development, or an explicit `RECEIVE`
  movement through the normal write path, which keeps the append-only invariant
  true.
- **A retired subcommand stays as an explicit refusal.** `backfill` was retired
  in RFC-0021 phase 4, but its `case` arm remains and calls `Fatal` with the
  reason. Deleting the arm would be worse than useless: `default` falls through
  to serving, so `inventory backfill --apply` would start a full gRPC + HTTP
  server inside a one-shot Job, holding database credentials, with `--apply`
  silently discarded as an unparsed argument and nothing to reap it. A removed
  subcommand has to say it was removed.
- **Fail closed, and let the data gap win.** A storage error is never reported as
  "out of stock". In a mixed result an unknown SKU outranks a shortage, because
  the caller's fail-closed default for an unknown SKU is retryable — the safe
  direction. `CheckAvailability` is advisory; `Reserve` is the correctness gate.
- **Reservation replays are idempotent, not duplicate work.** The reservation id
  is the idempotency key: the same order id returns the committed result, an
  already-released reservation is a no-op success, and a committed one replays.
- **`seed` is development-only** and refuses to run anywhere else — staging and
  unrecognised environments are refused too, not just production. Never wire it
  into `migrate` or the serve path, and never let it share the
  `schema_migrations` version table.
- **Migrations run against the direct database host, never a transaction
  pooler** — DDL through PgBouncer/PgDog is unsafe. They are applied by
  `pkg/migratex` from the `migrate` subcommand, and the init container reuses the
  app image (`args: ["migrate"]`).

## Repository map

- `cmd/main.go` — wires gRPC `:9090` + probes `:8080`, dispatches subcommands, orders graceful shutdown
- `config/config.go` — env-driven configuration and startup validation
- `db/migrations/` — forward-only golang-migrate SQL, embedded via `embed.FS`
- `db/seed/` — development-only demo seed, embedded the same way
- `internal/grpc/v1/` — the `inventory.v1.InventoryService` server and request validation
- `internal/logic/v1/` — availability and reservation rules, metrics, tracing helpers
- `internal/core/domain/` — inventory and reservation models
- `internal/core/repository/` — Postgres implementation and the integration tests
- `middleware/` — tracing for the probe listener

## Gotchas

- The `Unimplemented` symbol in `internal/grpc/v1/server.go` is gRPC's
  forward-compatibility embed, not behaviour. Every RPC is implemented.
- Docs are English only. Diagrams are Mermaid only — never ASCII art.

## Contribution workflow

- **Integrate on `dev`.** Branch from `dev`, open the PR into `dev`, and
  squash-merge it once CI is green. `main` only takes release promotions
  ([branching and release](https://github.com/duynhlab/homelab/blob/main/docs/platform/ci-cd/branching-and-release.md)).
  Never push to `dev` or `main` directly.
- **One logical change per PR.** Branch names are `<type>/<short-desc>`
  with a prefix CI accepts: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `perf/`, `test/`, `ci/`, `build/`.
- **Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**
  with the `@commitlint/config-conventional` types: `build`, `chore`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
  The header is `type(scope): description`: an optional scope, a lower-case
  imperative description, no trailing period, at most 72 characters. Mark a
  breaking change with `!` after the type or scope. The body explains what
  and why, wrapped at 72 characters.
- **Author every commit** as
  `duynhne <108656040+duynhne@users.noreply.github.com>` (pass `--author`;
  agent machines default to the bot) and end the message with exactly one
  trailer, `Co-Authored-By: duynhbot <bot@duynh.me>`. No other attribution
  trailer, issue reference or `@`-mention goes in a commit; put issue links
  in the PR description.
- Agents with the [duynhlab plugin](https://github.com/duynhlab/skills)
  follow its `git-pr` skill and Ship runbook for the rest.
