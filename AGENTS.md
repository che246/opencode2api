# Repository Guidelines

Go HTTP gateway (`opencode2api`) that proxies OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages to OpenCode upstreams. Single binary; no codegen.

## Project Structure

- `cmd/opencode2api/main.go`: thin entrypoint only (imports `time/tzdata`, calls `app.Run`).
- `internal/app/`: everything runtime-related in one package — `server.go` (flags, mux, lifecycle), `chat.go`, `responses*.go`, `claude*.go`, `anthropic*.go`, `opencode*.go`, `fingerprint_*.go` (free-tier OpenCode 2.x shaping), `launch*.go`, `admin*.go`, `config.go`, `auth.go`, `keypool.go`, `httpclient.go`.
- `internal/app/main.go`: type aliases re-exporting `internal/domain`; add wire fields to `internal/domain/types.go`, not here.
- `internal/config/`: read-only config snapshot (`config.Get()` / `config.Update()`); keep snapshot maps/slices replaced, not mutated.
- `internal/modelsdev/`, `internal/stats/`, `internal/logging/`, `internal/util/`, `internal/random/`: supporting packages.
- Embedded assets: `internal/app/web/` (`admin.html`, `login.html`, `i18n.js`) and `internal/app/fingerprint/` (prompt + tool manifest) are compiled in via `//go:embed`; edits need a rebuild.
- `docs/` and `scripts/`: keep `docs/API.md`, `docs/CONFIGURATION.md`, `docs/DEPLOYMENT.md` in sync with behavior changes.

## Build, Format, Test

- Toolchain is **Go 1.26.0** (`go.mod`); CI uses `go-version-file: go.mod`.
- `make fmt` runs `gofmt -w ./cmd ./internal` **only**. CI (`gofmt -l .`) also checks `scripts/mock-upstream.go`, so run `gofmt -l .` yourself before finishing.
- `make test` / `go test ./...`; focused: `go test ./internal/app -run TestName -v`.
- `make vet`, `make build` (CGO_ENABLED=0, version/commit/date via `-ldflags -X .../internal/app.{version,commit,date}`).
- Pre-push order in CI (`ci.yml`): `gofmt -l .` → `go test ./...` → `go vet ./...` → `go build`.
- Local release archives: `make release-snapshot VERSION=vX.Y.Z` → `dist/` via `scripts/build-release.sh`; installers are `scripts/install.sh` / `scripts/install.ps1`.
- Live/load scripts (`scripts/e2e-test.sh`, `scripts/run-test.sh`, `scripts/test-inference-routes.sh`, `scripts/benchmark-ttfb.sh`) are manual, require `ab`/`bc`/`jq`/network, and are not part of `go test`.

## Testing Gotchas

- `internal/app/testmain_test.go` installs a transport blocker: any accidental real models.dev fetch fails the test. Use `modelsdev.SetModalitiesForTest(...)` for modality data, or point models.dev at an `httptest` server. If a test calls `modelsdev.ResetForTest()`, call `blockModelsDevTransport(t)` to reinstall the blocker.
- Prefer table-driven tests; follow `Test<Area>_<Case>` naming (see `protocol_regression_test.go`, `request_compatibility_test.go`).
- Every Chat/Responses/Anthropic mapping or SSE streaming change needs a regression test asserting event order and the `[DONE]` sentinel where applicable.
- Tests live beside code; `internal/stats` has platform-specific lock files (`stats_lock_windows.go` / `stats_lock_unix.go`), and `launch_platform_*.go` / `container_*.go` are build-tagged — keep cross-platform builds compiling.

## Architecture Notes

- HTTP routes: canonical `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, `/v1/messages/count_tokens`, `/v1/systemone`, `/v1/models`, plus OpenCode Console aliases under `/inference/openai/v1/...`, `/inference/anthropic/v1/...`, `/inference/v1/models`; health is `/health`.
- Admin routes (`/`, `/login`, `/api/config`, `/api/stats`, `/api/reload`, ...) are registered only when `adminAPIEnabled()`. `launch <claude|codex>` runs the proxy read-only (never saves `config.json`), binds localhost with a random port by default, and leaves admin disabled.
- Auth-key prefixes drive upstream tier routing: no key/`public` → free tier; plain key → Zen with auto Go fallback; `zen:` → Zen; `go:` → Go. Preserve this in `auth.go` / `keypool.go` / routing paths.
- Upstream request shaping (system prompt, tool manifest, headers, fingerprint) lives in `fingerprint_*.go` and `opencode_fingerprint.go`. Protocol fixes belong in the matching converter (`name_compat.go`, `responses_to_anthropic.go`, `chat_to_anthropic.go`, `chat_to_responses_upstream.go`, `raw_tool_calls.go`), not `server.go`.
- Config path resolution honors `OPENCODE2API_CONFIG`, explicit `-config`, then `./config.json`; container mode (`OPENCODE2API_CONTAINER=1`) defaults to `/data/config.json`, bootstraps config/ownership, and drops to UID/GID 65532 (image is `FROM scratch`, no shell).

## CI / Release Reality

- Actual workflows: `.github/workflows/ci.yml` (gofmt/test/vet/build on push to `main`, PRs, manual dispatch) and `.github/workflows/docker.yml` (multi-arch GHCR image on `v*` tags or manual dispatch). There is **no** `release.yml`; binary archives are built locally with `make release-snapshot` and uploaded to GitHub Releases manually. Keep `docs/RELEASE.md`, `README.md`, and `README.zh-CN.md` in sync with this.
- Docker image tags: `v*` tag → `<tag>` and `latest`, platforms `linux/amd64,linux/arm64`.

## Conventions

- Tabs, `gofmt`-clean. Exported symbols `CamelCase`, locals short but clear, no single-letter globals.
- Conventional Commits: `feat(scope):`, `fix(scope):`, `chore:`, `docs:`, `ci:`; release chores (`chore: prepare vX.Y.Z`) stay separate.
- PRs: describe behavior change, list tests run, include SSE/JSON samples or admin screenshots for protocol/UI changes.
- Never commit `config.json`, `stats.json`, `modelsdev_cache.json`, `*.log*`, `bin/`, or `dist/` (see `.gitignore`). Use `config.example.json` as template; `config.test.json` is a fixture for manual scripts.
- After touching `auth.go`, `config.go`, or admin handlers, validate auth, CSRF, admin, and key-pool paths against `auth_test.go`, `auth_security_test.go`, and `admin_*_test.go`.
- Keep `Dockerfile` and `deploy/compose/` in sync when changing ports, paths, or env vars.
