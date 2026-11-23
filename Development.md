# Development

torq is a Go backend (`net/http`, SQLite via `modernc.org/sqlite`, queries generated with sqlc) with a React + TypeScript frontend (Vite, Tailwind CSS, TanStack Query), embedded into a single binary.

## Requirements

- Go 1.26+
- Node.js 22
- golangci-lint v2
- sqlc, only after editing `internal/store/queries`

## Commands

```bash
make setup     # go mod download + npm ci
make dev       # Go API on :8080 (data in ./.data) + Vite on :5173 (proxies /api)
make check     # go vet, golangci-lint, sqlc diff, tsc, eslint, i18n key and error-code check
make test      # go test + vitest
make e2e       # builds bin/torq and runs the Playwright suite against it (run the whole suite)
make build     # bin/torq with the frontend embedded
make docker    # production image
make generate  # sqlc generate
```

Local settings for `make dev`, such as the auto-fill keys, go into a `.env` file in the repository root; copy [`.env.example`](https://github.com/app-torq/torq/blob/main/.env.example). `make check` needs `make build-web` first, because the binary embeds `web/dist`.

> [!NOTE]
> The Makefile exports `.env` to every target, including `make e2e`. With the auto-fill keys set, the spec-sources test fails because it expects the feature to be off. Run `make build && npm run e2e --prefix web` instead, or leave the keys out of `.env` while testing.

## Demo data

```bash
make build
TORQ_ENABLE_SEED=true TORQ_DATA_DIR=./.data ./bin/torq seed-demo
```

This creates the user `demo` / `password123` (as long as the instance has no users yet), a car with a year of history, and showcase vehicles for the newer features: a JDM car in cm³ and PS, a US car in miles, a tractor tracked by hours, a motorcycle with its spec sheet, and projects with priorities and tags. `--vehicles 10 --years 5` adds bulk data.

## Layout

| Path | Contents |
|---|---|
| `cmd/torq` | Server entry point, `healthcheck` and `seed-demo` commands |
| `cmd/catalog-sync` | Maintainer tool that builds the bundled vehicle catalog |
| `internal/httpapi` | HTTP handlers, routing, middleware |
| `internal/store` | sqlc-generated queries (`queries/*.sql` is the source) |
| `internal/db/migrations` | Forward-only SQL migrations, applied at startup |
| `internal/catalog` | Vehicle catalog import and lookups; `catalogsync` builds it, `chassis.txt` maps chassis codes, `motorcycles.txt` corrects motorcycle names |
| `internal/specfill` | Spec sheet auto-fill (Tavily + Gemini) |
| `internal/notify` | Webhooks, presets and digests |
| `web/src` | Frontend; translations in `web/src/i18n/locales/{en,de}` |
| `web/e2e` | Playwright end-to-end tests |
| `openapi.yaml` | The API contract, checked against the server by the Go tests |

## Conventions

- Every user-facing string goes through i18n, in English and German. `make check` fails on missing keys.
- Schema changes need a new migration; migrations never change after release.
- Values are stored and sent in metric units. Convert only where a value is shown or typed: `web/src/lib/units.ts` and `format.ts` in the web app (a vehicle's distances use its `odometer_unit`), `i18n.Locale.Distance` for webhook text. See [Units and formats](Units-and-Formats).
- The API is additive within `/api/v1`: change `openapi.yaml` with the handler, and raise `APIVersion` and `info.version` in a release that adds something. See [API and apps](API-and-Apps).

## Updating the bundled catalog

Maintainers rebuild `internal/catalog/data/catalog_seed.json.gz` from downloaded source files. The RDW motorcycle data is a query result rather than a file, so it's downloaded in a separate step; the build itself stays offline:

```bash
go run ./cmd/catalog-sync --fetch-rdw ./rdw    # writes rdw-aggregate.csv and rdw-fuel.csv
make catalog FZ6=fz6_2024.xlsx GOR3A=all.json GOR3A_SHA=<commit> RDW=./rdw RETRIEVED=YYYY-MM-DD
```

The report lists how many generations got a chassis code per make, the top motorcycle models of the main makes, and motorcycle names that look like type codes. Before adding a correction to `motorcycles.txt`, check the register: only merge names that share a type approval, or a code with its registered full name. Update [`NOTICE.md`](https://github.com/app-torq/torq/blob/main/internal/catalog/data/NOTICE.md) and the README with the new retrieval date and commit.
