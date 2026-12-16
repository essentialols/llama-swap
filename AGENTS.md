## About this copy (essentialols/llama-swap)

This repository is a fork of `mostlygeek/llama-swap`, kept on the owner's account to carry a set of changes for single-box, memory-constrained hosts (one GPU or an AMD APU/iGPU with shared memory). It is not the upstream project. The Go module path is still `github.com/mostlygeek/llama-swap`, and upstream's `README.md`, `docs/configuration.md`, `config.example.yaml` and `LICENSE.md` (MIT) apply to everything not listed in this section.

The section below the divider ("Project Description" onward) is upstream's own AGENTS.md, kept unchanged. `CLAUDE.md` only includes this file.

### What the fork changes on `main`

`main` is upstream as of 2026-06-29 (last upstream commit: `internal/logmon: decouple log broadcast from Write (#878)`) plus ten commits by the owner, 2026-06-29 to 2026-07-05. They add:

- **sysfs GPU memory backend for amdgpu** (`internal/perf/monitor_unix.go`). Reads `mem_info_*` and `gpu_busy_percent` under `/sys/class/drm/cardN/device/` and reports memory as VRAM + GTT. When a card looks like an APU carveout (`gtt_total >= 2 * vram_total`), sysfs is chosen ahead of LACT and rocm-smi. `ReadLiveGpuMemUsedMB` gives a fresh synchronous read; it is implemented only for non-darwin unix (`internal/perf/live_other.go` is the stub elsewhere). `internal/perf/hostmem.go` adds `ReadHostMemAvailableMB`.
- **GPU memory budget gate** (`internal/router/memgate.go`), called from `baseRouter.doSwap` before a model is launched. It evicts least-recently-used models to keep live GPU memory plus reservations plus the incoming model's estimate under a budget. It is off unless `performance.gpuBudgetMB` is above 0 and the performance monitor is enabled. Related keys: `performance.gpuStrictAdmission` (reject with 503 and `Retry-After` instead of loading anyway), `performance.admissionMaxWait`, `performance.hostMemFloorMB`, and per-model `vramEstimateMB`.
- **Runtime red-line watchdog** (`internal/router/redline.go`): a one-second loop that evicts idle LRU models (sparing the most recently used) when usage exceeds `performance.gpuRedlineMB` or host available memory drops below `performance.hostMemFloorMB`, and evicts any model, active or leased, above `performance.gpuHardlineMB` or when host available memory falls below half the floor. It acts only on fresh sysfs reads, so it does nothing where those are unavailable.
- **In-flight eviction protection and optional global serialization**: the gate skips models with active requests (except on the hard line), and `performance.serializeInference: true` allows one upstream inference at a time across all local models (`internal/router/serialize_gate.go`).
- **Model leases** (`internal/router/lease.go`, `lease_api.go`, `internal/server/leases.go`): a client-held, TTL-bound claim that makes a competing load fail with 503 and a `blocked_by` body instead of evicting the leased model. Endpoints: `POST /leases`, `GET /leases`, `DELETE /leases/{id}`, `POST /leases/{id}/extend`, `POST /leases/kill`, `GET /leases/can-load/{model}`. Optional request header `X-Llama-Swap-Lease`. Config keys `performance.maxLeaseDuration` and `performance.leaseStatePath`. Client: `scripts/model_lease.py` (Python standard library only). Full description, including the locking rules, is in `docs/model-leases.md`.
- Three lines in the `README.md` feature list pointing at the lease docs. Nothing else in upstream's README was changed.

To support this, the fork also widened some upstream interfaces: `process.Process` gained `LastUse()`, `scheduler.Scheduler` gained `InFlight()`, `scheduler.Effects` gained `TryClaimEviction()`, `router.LocalRouter` gained the lease methods and `CanLoad()`, and `router.NewGroup` / `router.NewMatrix` take the perf monitor as an extra argument. Any fake or new implementation of these must provide them.

### Branches

- `main`: default branch, described above.
- `feat/sysfs-gtt-amd-monitor-v240`: by its commit list, the same ten commits replayed on a later upstream state (upstream commits up to 2026-07-15), plus one newer owner commit (2026-07-30) in `internal/server/apigroup.go`, `log.go` and `log_test.go` that counts dropped SSE messages instead of logging them and adds an upstream-log file sink read from the environment variable `LLAMA_SWAP_UPSTREAM_LOG_FILE`. It has diverged from `main` (30 commits ahead, 10 behind) and holds the newest work. That commit and that variable are not on `main`. Ask the owner which branch a change belongs on before starting.
- `coderabbitai/chat/2dcab2b` and `coderabbitai/utg/6cf1317`: bot-authored commits on top of older upstream history. No owner work.

### Working in this copy

- Requirements as declared: Go (`go.mod` says `go 1.26.1`) and Node.js for the UI (CI uses Node 24).
- Commands that exist in the `Makefile`: `make test-dev` (`go test -short ./...`, then `staticcheck` with its exit status ignored), `make test` (`go test -short -count=1 ./internal/...`), `make test-all` (`go test -race -count=1 ./internal/...`, what CI runs), `make test-ui` (`npm ci`, `npm run check`, `npm test` in `ui-svelte/`), `make ui`, `make mac`, `make linux`, `make linux-amd64`, `make linux-arm64`, `make windows`, `make simple-responder`, `make wol-proxy`, `make clean`. The platform targets build with `-tags embed_ui` into `build/`.
- CI also fails on unformatted Go (`gofmt -l .`).
- Upstream's text below mentions a `proxy/` directory. It no longer exists. Go code lives in `internal/` and `cmd/`, and the entry point is `llama-swap.go`.
- The Docker images, Homebrew tap, release binaries and `scripts/install.sh` named in the README all deliver upstream builds, which do not contain the changes above. To run this fork's code, build it from this repository.
- The fork's code is mostly in new files, with small hooks in upstream files (`internal/router/base.go`, `group.go`, `matrix.go`, `router.go`, `scheduler/fifo.go`, `scheduler/scheduler.go`, `internal/server/server.go`, `internal/process/process.go`, `process_command.go`, `internal/config/performance.go`, `model_config.go`). The feature branch shows these commits being replayed onto newer upstream, so keep edits to upstream files small.
- Tests for the fork's code: `internal/router/memgate_test.go`, `memgate_strict_test.go`, `redline_test.go`, `phase1_test.go`, `lease_test.go`, `lease_integration_test.go`, `internal/server/leases_test.go`, `internal/perf/monitor_unix_test.go` (sysfs tests point the package variable `drmClassPath` at a temporary fixture), and additions in `internal/router/scheduler/fifo_test.go` and `internal/server/server_test.go`. Names follow `TestMemGate_*`, `TestLeaseTable_*`, `TestLeaseAPI_*`, `TestBaseRouter_*`, `TestReadSysfs_*`, `TestSysfsHasApuCarveout_*`.
- Lock order is `memGate.mu` then `leaseTable.mu`, never the reverse, and nothing that waits on the router run loop may run under `leaseTable.mu`. Read the "For maintainers" part of `docs/model-leases.md` before touching eviction or lease code.

### Gotchas found by reading

- The fork's config keys are not in `config-schema.json`, `config.example.yaml` or `docs/configuration.md`. The schema's `performance` object sets `additionalProperties: false`, so a config using `gpuBudgetMB`, `gpuStrictAdmission`, `admissionMaxWait`, `hostMemFloorMB`, `gpuRedlineMB`, `gpuHardlineMB`, `serializeInference`, `maxLeaseDuration` or `leaseStatePath` fails schema validation in an editor even though the Go loader accepts it. If any of these keys is added to `config.example.yaml`, add it to the schema in the same change: `TestConfig_ExampleMatchesSchema` and the `config-schema.yml` workflow validate one against the other.
- `docs/model-leases.md` covers `serializeInference`, `maxLeaseDuration` and `leaseStatePath`. The GPU budget, strict admission, host floor, red-line and hard-line keys and `vramEstimateMB` are documented only in the comments of `internal/config/performance.go` and `internal/config/model_config.go`.
- Validation in `performance.go`: `gpuStrictAdmission` requires `gpuBudgetMB > 0`; `gpuRedlineMB` must be at least `gpuBudgetMB`; `gpuHardlineMB` requires `gpuRedlineMB` and must be at least as large. In strict mode a model without `vramEstimateMB` is rejected.
- `llama-swap-lease`, used in the README and `docs/model-leases.md`, is only the program name set inside `scripts/model_lease.py`. Nothing in this repository installs a command by that name; the file is run directly. It reads `LLAMA_SWAP_URL` and `LLAMA_SWAP_API_KEY`.
- The comment on `LeaseStatePath` in `performance.go` says surviving leases are "marked so clients re-acquire" after a restart. `loadAndReconcile` in `lease.go` only drops expired and pending entries and keeps the rest as they were.
- Lease persistence writes `<leaseStatePath>.tmp` and renames it; write failures are silent by design.

### Do not do without the owner

- Do not push tags or run `make release` (it creates the next `v<N>` tag). Any pushed tag starts `.github/workflows/release.yml`, which runs GoReleaser and then dispatches to upstream's Homebrew tap repository using a repository secret.
- Do not manually trigger the inherited workflows. `containers.yml` and `unified-docker.yml` build and push container images to `ghcr.io`, and `closeinactive.yml` closes stale issues.
- Do not open pull requests against upstream, sync or rebase onto upstream, or merge the feature branch into `main`.
- Do not call `POST /leases/kill`, `GET /unload` or change `leaseStatePath` on a running instance: they drop protection from models that may be mid-batch.
- Do not commit a real `config.yaml`, `.env`, API keys or a lease state file. The `sk-...` strings in `config.example.yaml` and `docs/configuration.md` are upstream's documentation examples.

---

## Project Description:

llama-swap is a light weight, transparent proxy server that provides automatic model swapping to llama.cpp's server.

## Tech stack

- golang
- typescript, vite and svelte 5 for UI (located in ui-svelte/)

## Workflow Tasks

- when summarizing changes only include details that require further action
- Rules for creating pull requests:
  - keep them short and focused on changes
  - skip the test plan
  - write the summary using the same style rules as commit message

## Testing

- Follow test naming conventions like `TestProxyManager_<test name>`, `TestProcessGroup_<test name>`, etc.
- Use `go test -v -run <name pattern for new tests>` to run any new tests you've written.
- Run `gofmt -w <file>` before committing to fix any formatting
- Build go binaries into the ./build/ subdirectory
- Use `make test-dev` after running new tests for a quick over all test run. This runs `go test` and `staticcheck`. Fix any static checking errors. Use this only when changes are made to any code under the `proxy/` directory
- Use `make test-all` before completing work. This includes long running concurrency tests.
- Use `make test-ui` after making changes to the UI in ui-svelte/

### Commit message example format:

```
internal/server: add new feature

Add new feature that implements functionality X and Y.

- key change 1
- key change 2
- key change 3

fixes #123
```

## Code Reviews

- use three levels High, Medium, Low severity
- label each discovered issue with a label like H1, M2, L3 respectively
- High severity are must fix issues (security, race conditions, critical bugs)
- Medium severity are recommended improvements (coding style, missing functionality, inconsistencies)
- Low severity are nice to have changes and nits
- Include a suggestion with each discovered item
- Limit your code review to three items with the highest priority first
- Double check your discovered items and recommended remediations
