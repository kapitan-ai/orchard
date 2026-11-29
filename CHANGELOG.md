# Changelog

All notable changes to Orchard are documented here. Entries are grouped by the
date the change landed on `main`.

## 2026-11-29

### Breaking changes

- gRPC unary calls now stop at their configured timeout, as one absolute deadline, after the upgrade to grpc 1.1.0; earlier releases waited up to about twice as long. This halves the effective wait for the Node Agent's `LoadModel` call to the MLX Worker over its Unix socket, which uses gRPC on every Runtime Endpoint transport, and for the Controller's `EnsureModelLoaded` call on the gRPC compatibility path, both 120 seconds by default; the BEAM Controller client already enforced exactly 120 seconds. Short gRPC probe timeouts halve the same way. A cold model load that used to succeed after its configured timeout now fails as `load_timeout` and counts toward the placement breaker. **Required action:** if cold model loads on your hardware take longer than 120 seconds, raise `ORCHARD_WORKER_LOAD_TIMEOUT_MS` on Nodes and `ORCHARD_MODEL_LOAD_TIMEOUT_MS` on the Controller. ([#596](https://github.com/kapitan-ai/orchard/pull/596))

### Features

_None this week._

### Bug fixes

_None this week._

### Improvements

- The gRPC stack now uses grpc, grpc_core, and grpc_server 1.1.0 with Gun 2.7.0 and Cowlib 2.21.0, fixing published advisories for unbounded streaming request bodies, Erlpack terms decompressed before size checks, truncated streaming messages that spin a scheduler, refused calls that drain the connection window, and skipped transcoding path bindings; Orchard defines no client- or bidirectional-streaming RPCs and uses no transcoding. On the gRPC compatibility path, connection-level transport errors and calls on a dead connection now arrive as `UNAVAILABLE`, which the Controller classifies as `node_unavailable` instead of an internal RPC error; before a Request is accepted, that failure is retryable once on another Node and counts toward the Node breaker. The Node Agent still reports a Worker whose stream drops mid-generation as unavailable rather than as a runtime stream error. gRPC server streams now pause for a client that stops reading once about 8.5 MiB of replies are buffered, and the client reads at most 1 MiB ahead. Plug 1.20.4 fixes multipart length accounting, which Orchard's JSON and form parsers do not reach. Cowboy, Cowlib, db_connection, Phoenix, Phoenix LiveView, and idna advisories remain open. ([#595](https://github.com/kapitan-ai/orchard/pull/595), [#596](https://github.com/kapitan-ai/orchard/pull/596), [#597](https://github.com/kapitan-ai/orchard/pull/597))

## 2026-11-15

### Breaking changes

- Native packages and protocol tooling now require Python 3.14.10 instead of 3.11.16, picking up the CPython gh-155752 fix; `mise.toml` pins both `python` and `UV_PYTHON` to 3.14.10, and the tokenizer, MLX Worker, and proto tooling require `>=3.14`. **Required action:** run `mise install`, then `mise exec -- uv sync --locked --directory native/orchard_tokenizer` and `mise exec -- uv sync --locked --directory native/orchard_worker_mlx` (or `make setup-native`), adding `--extra mlx` for the MLX Worker on Apple Silicon hosts that run real inference; stale 3.11 environments fail. Locked dependency versions and the MLX-LM revision are unchanged, but runtime dependency changes still require model requalification. Python 3.14.10 carries CVE-2026-119170, which affects only FIPS-mode OpenSSL hosts. ([#586](https://github.com/kapitan-ai/orchard/pull/586))
- The frozen, default-off TensorFold Worker experiment has been removed, including its native package, source-development configuration, Controller and Node projection paths, and the `SPEC.md` §7.2.9 permission. **Required action:** remove `ORCHARD_WORKER_BACKEND=tensorfold` and the `ORCHARD_TENSORFOLD_CONTROLLER_PROFILE_FILE`, `ORCHARD_TENSORFOLD_NODE_PROFILE_FILE`, and `ORCHARD_TENSORFOLD_WORKER_PROFILE_FILE` settings from source-development environments; there is no replacement, and the stock MLX-LM Worker remains the runtime direction. The removed protocol fields are reserved, ADR 0038 keeps the benchmark evidence, and supported configurations are unaffected. ([#590](https://github.com/kapitan-ai/orchard/pull/590))

### Features

- The Operator API now serves `GET /ops/v1/cluster`, `GET /ops/v1/nodes`, and `GET /ops/v1/nodes/:node_id` to API tokens whose client holds a cluster-scoped `operator` or `admin` role, with the same shapes as `orchardctl cluster` and `orchardctl nodes` JSON output. Cluster status answers on any Controller, including a Standby, while Node reads require the Active Controller and otherwise return `503 controller_standby` or `503 controller_leadership_unproven`; unknown Nodes return `404 node_not_found`. Memory-budget probes for these reads no longer record Node observations. Controller listing, Request inspection, write routes, and moving the CLI onto HTTP are not included. ([#559](https://github.com/kapitan-ai/orchard/pull/559))
- Source development (`bin/dev` and `bin/dev-controller`) now honors `ORCHARD_CONSOLE_ENABLED`, defaulting to on, with the same strict boolean parser as the production release. Setting it to a false value returns `404` for `/console` and refuses LiveView mounts, so Console-disabled routing can be tried locally. An invalid or empty value now stops boot, and a previously exported false value now really disables the Console. This is not a Headless Deployment or production credential posture; the Developer Portal still requires `reverse_proxy` transport. ([#578](https://github.com/kapitan-ai/orchard/pull/578), [#581](https://github.com/kapitan-ai/orchard/pull/581))

### Bug fixes

- `orchardctl nodes list` now reports database failures instead of showing an empty inventory: JSON mode returns error code `database_unavailable`, and text mode prints `Error: database is unavailable`, both with exit status 1. Healthy empty output is unchanged; scripts that relied on exit status 0 during a database outage will now see a failure. ([#559](https://github.com/kapitan-ai/orchard/pull/559), [#566](https://github.com/kapitan-ai/orchard/pull/566))
- On experimental Linux Nodes, Worker launch identity now uses the effective UID from `/proc/<pid>/status` and start ticks since boot, instead of `/proc/<pid>` ownership and `ps lstart`, so stepping the wall clock no longer makes a running Worker look replaced; this resolves [#545](https://github.com/kapitan-ai/orchard/issues/545) and [#546](https://github.com/kapitan-ai/orchard/issues/546). Recovery reset now shares one 3-second deadline across settling and custody on all platforms, while graceful shutdown keeps its 10-second settling allowance. Older Linux custody tokens cannot prove PID reuse and still need nonexistence or host-boot proof, and an older reader treats new tokens as unknown custody after rollback. A stalled reaper can still exceed the reset bound. ([#564](https://github.com/kapitan-ai/orchard/pull/564))
- Worker shutdown and failed-launch cleanup now send TERM or tree-wide KILL only when the PID still matches the Worker's recorded launch identity, instead of trusting an open port. When identity cannot be read, the Node Agent waits for exit without signalling, returns `worker_custody_unconfirmed` on timeout, and keeps the model's capacity held rather than admitting a replacement. A Worker that exits during launch now reports its own exit status instead of `identity_unavailable` when its process is proven gone, waiting at most 100 ms for the status. Unconfirmed custody does not survive a Node Agent restart. ([#575](https://github.com/kapitan-ai/orchard/pull/575), [#580](https://github.com/kapitan-ai/orchard/pull/580))
- The Node Agent's mutual-TLS runtime gRPC listener and recovery control listener now accept only TLS 1.3, as `SPEC.md` §10.6 requires, and refuse TLS 1.2 handshakes; Orchard's Controller already negotiates TLS 1.3, and plaintext gRPC compatibility mode is unaffected. A Request cancelled after preparation but before execution now ends with the existing non-retryable `cancelled` terminal over both BEAM and gRPC instead of `request_not_prepared`; retry and breaker policy are unchanged. ([#592](https://github.com/kapitan-ai/orchard/pull/592))
- Chat-template rendering now exposes `dict` only as a constructor with `fromkeys`, not as the Python type, and `namespace` rejects underscore-prefixed names at construction and assignment, in both plain and marker-aware rendering. Templates using such namespace names now fail to render; ordinary mapping keys and the rendered output of the repository's templates are unchanged. Template calls can now pass `self`, `context`, and `obj` as keyword arguments, which previously collided with the renderer's own parameters, and those values still pass caller-provenance checks. Template trust policy and model qualification are unchanged. ([#583](https://github.com/kapitan-ai/orchard/pull/583), [#584](https://github.com/kapitan-ai/orchard/pull/584))

### Improvements

- Controller request-time and validation chat-template renders now run the tokenizer helper with a cleared, allow-listed environment and a fresh private working directory instead of inheriting the Controller's environment and current directory, per accepted ADR 0045. The source-development `uv` fallback no longer sees user `uv` configuration, `UV_INDEX_URL`, `UV_OFFLINE`, or `UV_CACHE_DIR`, so provision the tokenizer environment with `uv sync` first; timeouts and output caps are unchanged. This is not OS containment: template code that escapes the renderer still runs as the Controller's user. ([#593](https://github.com/kapitan-ai/orchard/pull/593))
- `SPEC.md` §§2.3 and 7.1 now define a Headless Deployment: the standard production Controller release with the Console disabled, managed remotely only through the Operator and Admin APIs with cluster `operator` or `admin` API tokens, never Console, Portal, or Public Inference credentials. `docs/headless-mode.md` inventories which capabilities are remotely available and which still need Controller-host `orchardctl`, and records accepted follow-up direction that is not yet implemented. This is a contract and test change, not an installation or support claim. ([#562](https://github.com/kapitan-ai/orchard/pull/562), [#574](https://github.com/kapitan-ai/orchard/pull/574), [#576](https://github.com/kapitan-ai/orchard/pull/576))
- The accepted read-only cluster role contract (ADR 0042) defines a cluster-scoped `cluster_reader` role for API Clients that admits eight bounded Operator API inspection reads (health, cluster, Nodes, worker recovery, scheduler explanations, and circuit breakers) and refuses all mutations, Admin reads, `/metrics`, and Request content. This is contract-only: the role is not implemented or active, and existing role behavior is unchanged. ([#577](https://github.com/kapitan-ai/orchard/pull/577), [#579](https://github.com/kapitan-ai/orchard/pull/579))
- The accepted Peer Grant Store contract now separates confirmed lock contention (`beam_peer_grant_store_busy`) and lock-helper failure before an operation (`beam_peer_grant_lock_unavailable`) from terminal `beam_peer_grant_store_invalid`, with no automatic store retries. This is contract-only: the runtime still reports these failures as `store_invalid` until implementation. ([#573](https://github.com/kapitan-ai/orchard/pull/573))
- The accepted CPU inference test-lane contract (`SPEC.md` §1.5, ADR 0041) permits separately selected, default-off, CPU-only Worker backends to produce implementation evidence on hosts without an accelerator, specifying a llama.cpp lane and leaving a vLLM CPU lane as design direction. This is contract-only: no lane code or CI lane exists yet, and it grants no runtime-provider, platform, or model support. ([#558](https://github.com/kapitan-ai/orchard/pull/558), [#591](https://github.com/kapitan-ai/orchard/pull/591))
- The accepted distribution contract no longer requires a specific commercial service for DMG assembly, notarization submission, or delivery, while Developer ID signing, Apple notarization, stapling, fail-closed tooling capability checks, and mounted-DMG verification remain mandatory (ADR 0043). Release governance now uses the `internal`, `trial`, and `release` channels, payload staging rejects `ORCHARD_BUILD_CHANNEL=pilot`, and no GitHub release record may carry installable bytes until a further accepted change permits it (ADR 0044). Native distribution remains paused, and no delivery surface is selected. ([#556](https://github.com/kapitan-ai/orchard/pull/556), [#587](https://github.com/kapitan-ai/orchard/pull/587))
- Source-development documentation now explains that all-in-one `make dev` with `ORCHARD_RUNTIME_CLIENT_TARGETS` rejects every Request on the remote compatibility target with `worker_recovery_evidence_unavailable`, because that target never reports a recovery epoch; running models on a remote Node requires split roles with an enrolled, admitted Node and recovery control in both directions. Behavior is unchanged. ([#588](https://github.com/kapitan-ai/orchard/pull/588))
- Hex dependencies were patched for published advisories: Bandit 1.14.1 for Orchard's HTTP server, Ecto 3.14.3 for unbounded query-cache growth, Plug.Crypto 2.2.1, Protobuf 0.17.1, Decimal 3.1.2, Phoenix HTML 4.4.0, and development-only Tidewave 0.9.2, along with the retained but unused Hackney client stack, including ssl_verify_fun 1.1.9, Certifi, and QUIC. Protobuf JSON nested deeper than its recursion limit (default 100) is now rejected, and Phoenix HTML raises for invalid string attribute names. Cowlib, Cowboy, Gun, and grpc_server advisories remain open. ([#561](https://github.com/kapitan-ai/orchard/pull/561), [#565](https://github.com/kapitan-ai/orchard/pull/565), [#571](https://github.com/kapitan-ai/orchard/pull/571), [#572](https://github.com/kapitan-ai/orchard/pull/572))
- The tokenizer and MLX Worker environments now resolve filelock 4.2.7, fixing lock-path race and soft-lock advisories with no 3.x backport; repository tooling resolves Zod 4.6.7 and setuptools 84.2.1 in the protocol generator environment. Python requirements, generated bindings, and model runtime tuples are unchanged. ([#567](https://github.com/kapitan-ai/orchard/pull/567), [#568](https://github.com/kapitan-ai/orchard/pull/568), [#570](https://github.com/kapitan-ai/orchard/pull/570))
- Repository validation now runs on Ubuntu 26.04 runners: Dialyzer PLT caches are keyed to the runner image, the mise-bootstrap write-failure test no longer passes vacuously under uutils coreutils, and Node Agent probe tests find GNU `timeout` at `/usr/bin/gnutimeout`; the production Linux probe path is unchanged. CI also updates `actions/upload-artifact` to 7.0.2 and `erlef/mix-dependency-submission` to 1.3.5, and recovery TLS rejection, prepared-cancellation, and Peer Grant lock-race tests no longer depend on timing. These changes do not alter runtime behavior. ([#557](https://github.com/kapitan-ai/orchard/pull/557), [#560](https://github.com/kapitan-ai/orchard/pull/560), [#563](https://github.com/kapitan-ai/orchard/pull/563), [#582](https://github.com/kapitan-ai/orchard/pull/582), [#585](https://github.com/kapitan-ai/orchard/pull/585))

## 2026-11-01

### Breaking changes

- Worker recovery now requires authoritative checkpoint evidence before model residency or scheduling. **Required action:** upgrade the Controller before its Node Agents and coordinate the Node rollout; older Nodes without recovery evidence are ineligible, while new Nodes cannot finish boot hydration against a Controller without the checkpoint-listing RPC. For split-role source development, configure Controller HTTPS and Node trust, redeem Node enrollment, and configure authenticated recovery control in both directions as described in [Worker recovery control](docs/local-dev.md#worker-recovery-control); shared BEAM cookies alone no longer suffice for model loads. All-in-one `make dev` uses in-process control and needs no Node enrollment. ([#444](https://github.com/kapitan-ai/orchard/pull/444), [#544](https://github.com/kapitan-ai/orchard/pull/544))

### Features

- The Node Agent now restores crashed model residency with per-Node, exact-model-version restart delays of 1, 2, 4, 8, 16, then at most 30 seconds, opening a non-expiring placement breaker on the fifth qualifying crash within ten minutes. Recovery state is checkpointed in Postgres, and authenticated Operator API inspection and fenced `clear`, non-forced `unload`, and forced `reload` commands provide explicit recovery. Ten continuous loaded minutes reset crash history; interrupted or history-bearing placements require operator recovery after Node state loss. Residency recovery never replays an inference Request or clears the separate Controller breaker, and an ordinary unload does not reset crash state. Two-host recovery and live mTLS activation remain unproven. ([#444](https://github.com/kapitan-ai/orchard/pull/444))

### Bug fixes

- Restarted Node Agents now hydrate stored nonclean checkpoints before publishing their recovery epoch, preventing open or recovery-required placements from appearing cold and eligible. Listing or read failures withhold the epoch and keep the Node unschedulable; retries re-list unreadable keys rather than retaining a stale list indefinitely. ([#544](https://github.com/kapitan-ai/orchard/pull/544))
- Runtime custody now records a launch-identity digest, allowing explicit recovery to prove that a prior runtime ended when its PID has been reused without requiring a host reboot. Identity checks no longer depend on the reader's timezone or locale, and missing or unreadable evidence still fails closed. Operator recovery also reaches admitted Nodes before activation instead of returning 503 solely because they are not yet active. Linux identity sourcing and in-lifetime checks remained open follow-ups ([#545](https://github.com/kapitan-ai/orchard/issues/545), [#546](https://github.com/kapitan-ai/orchard/issues/546)). ([#544](https://github.com/kapitan-ai/orchard/pull/544))
- A repair migration removes obsolete checkpoint foreign keys and the old catalog `model_id` column from development databases that ran a pre-merge recovery schema. Run normal database migrations to restore checkpoint writes for all-in-one Nodes without inventory rows and prevent catalog deletion from erasing recovery state; databases created from the current schema are unchanged. ([#542](https://github.com/kapitan-ai/orchard/pull/542))
- All-in-one `make dev` now inspects its own cold placements in-process instead of refusing them for a missing Controller certificate, restoring normal cold model admission without an operator-forced reload. Blocked recovery states still refuse admission, and other Nodes retain certificate-bound inspection. ([#553](https://github.com/kapitan-ai/orchard/pull/553))

### Improvements

- The accepted public final-only reasoning contract now defines a future `reasoning.enabled` boolean selector for Chat Completions and Responses while retaining each endpoint's existing effort field. This is contract-only: both APIs still reject the selector until implementation, per-model discovery, and deployment gates are met, and omitted or effort-only requests retain their current behavior. ([#435](https://github.com/kapitan-ai/orchard/pull/435))
- Regression coverage now characterizes Worker terminal-event delivery before cleanup finishes and the existing object-only tool-parameter admission boundary on both inference APIs. These tests change neither runtime behavior nor JSON Schema semantic validation. ([#437](https://github.com/kapitan-ai/orchard/pull/437), [#439](https://github.com/kapitan-ai/orchard/pull/439))
- Repository validation now includes a path-selected required supply-chain lane with zizmor workflow audits and OSV dependency comparisons, available locally through `make supply-chain`. Scanner failures fail closed, but only newly introduced advisories fail the dependency comparison; `make osv` reports the existing backlog. A separate main-only workflow submits Mix dependencies to GitHub's dependency graph without adding a product runtime dependency. ([#532](https://github.com/kapitan-ai/orchard/pull/532))

## 2026-10-25

### Breaking changes

_None this week._

### Features

_None this week._

### Bug fixes

_None this week._

### Improvements

- Python trust bundles now use certifi 2026.10.19 across the tokenizer, MLX Worker, and frozen TensorFold experiment, removing the compromised emSign G3 root. Repository tooling now pins Node.js 24.22.1 and npm 11.19.1, and test-only castore uses 1.0.22 with affected emSign roots removed. Run `mise install` and sync native environments from their committed locks; endpoints relying only on removed roots will fail TLS verification. Orchard's private cluster CA is unchanged, and these updates do not remediate every tool or host trust store. ([#530](https://github.com/kapitan-ai/orchard/pull/530), [#531](https://github.com/kapitan-ai/orchard/pull/531))
- Asset tooling now resolves source-map-js 1.2.2, fixing the malformed indexed-source-map offset advisory without changing Tailwind or esbuild pins. This update does not clear the separate braces advisory. ([#528](https://github.com/kapitan-ai/orchard/pull/528))
- Tokenizer development tools now resolve Ruff 0.16.10 and iniconfig 2.3.1, leaving product dependencies, tokenization behavior, and MLX runtime tuples unchanged. ([#527](https://github.com/kapitan-ai/orchard/pull/527))

## 2026-10-18

### Breaking changes

- Experimental strict-prefix checkpoint reuse now uses exact per-model settings instead of the spike's `ORCHARD_WORKER_STRICT_PREFIX_*` variables. **Required action:** move settings into the versioned JSON file named by `ORCHARD_WORKER_MODEL_OVERRIDES_FILE`, select `prefix_cache_mode: "strict_prefix"`, `generation_mode: "stream"`, and `memory_budget_mode: "observe"`, and unset the old variables. The Node strips the old enabling variable from Worker launches; a directly launched new Worker that still sees it refuses startup. Remove `strict_prefix` entries before rolling back to an older Worker. Models without overrides retain their existing settings. ([#523](https://github.com/kapitan-ai/orchard/pull/523))

### Features

- The stock MLX Worker now offers opt-in strict-prefix checkpoints for supported hybrid caches, restoring only exact, strictly shorter token prefixes without trimming state. Per-model launch validation, reserved checkpoint budgets, retryable load refusals, and retained/uncertain checkpoint status make the experiment configurable and observable. A loaded strict-prefix model limits the whole Node to one active request, publishes no cache-affinity fingerprints, and remains unqualified; memory checks are per model, not proof that several loaded models fit together. ([#512](https://github.com/kapitan-ai/orchard/pull/512), [#522](https://github.com/kapitan-ai/orchard/pull/522), [#523](https://github.com/kapitan-ai/orchard/pull/523))
- Source development can explicitly select a default-off `vllm_poc` Worker adapter with bounded incremental legacy-blended text, authoritative token-ID prompts, and terminally validated Qwen tool calls. Production configuration refuses the backend. Cancellation permits local reuse only after the request socket closes and its reader settles, while native cessation remains unconfirmed and concurrency stays at one. Historical smoke execution remains disabled; this establishes no current live inference, Linux Node, model, or client qualification. ([#524](https://github.com/kapitan-ai/orchard/pull/524), [#525](https://github.com/kapitan-ai/orchard/pull/525))

### Bug fixes

- Stream-mode MLX prefill now stops a cancelled, timed-out, or disconnected execution at the next intermediate chunk boundary instead of waiting for the whole prompt. A checkpoint captured at that boundary remains reusable, and partial prefill no longer updates the workspace estimate. Cancellation during the last chunk still follows the decode stride, and shared batch behavior is unchanged; this is not an immediate native-cancellation guarantee. ([#521](https://github.com/kapitan-ai/orchard/pull/521))
- Worker loss on an unmanaged Node without an inventory row now preserves the stable `worker_down` outcome, including HTTP 503 for synchronous requests, instead of failing breaker attribution as `orchestration_error` or streaming `internal_error`. Such attempts contribute to neither breaker; managed-Node attribution and other fail-closed breaker errors are unchanged. ([#519](https://github.com/kapitan-ai/orchard/pull/519))

### Improvements

- TensorFold is now explicitly documented as a frozen, unmaintained, default-off experiment outside required CI and `make setup`. Contributors must still test changes to it or its shared dependencies, and a real regression of its existing experiment contract remains a merge blocker; the documented direction is stock MLX-LM with strict-prefix reuse, not a new support claim. ([#520](https://github.com/kapitan-ai/orchard/pull/520))
- The outbound HTTP stack now uses Mint 1.11.0, Finch 0.24.0, and HPAX 1.1.0 to remediate the applicable HTTP framing and resource-exhaustion advisories. The optional MLX environment also updates fsspec to 2026.9.0 to remove the vulnerable ReferenceFileSystem version without changing the MLX-LM pin. ([#493](https://github.com/kapitan-ai/orchard/pull/493), [#494](https://github.com/kapitan-ai/orchard/pull/494))
- Pinned Elixir and Python runtimes were updated to security releases 1.20.4 and 3.11.16. Repository tooling now uses Node.js 24.21.0, npm 11.19.0, OpenSpec CLI 1.13.2, and Ruff 0.16.9; Ranch and development-only Tidewave were refreshed to 2.3.0 and 0.9.1. Contributors should run `mise install` to pick up the new toolchain. ([#498](https://github.com/kapitan-ai/orchard/pull/498), [#496](https://github.com/kapitan-ai/orchard/pull/496), [#495](https://github.com/kapitan-ai/orchard/pull/495), [#497](https://github.com/kapitan-ai/orchard/pull/497))
- Controller identity and Peer Grant tests now issue certificates against the current clock instead of aging fixed dates, and the tiny real-MLX prefill-cancellation fixture now guards token-ID uniqueness before serialization can hide a duplicate. These changes harden validation without changing runtime behavior. ([#518](https://github.com/kapitan-ai/orchard/pull/518), [#526](https://github.com/kapitan-ai/orchard/pull/526))

## 2026-10-11

### Breaking changes

- The default-off TensorFold Worker experiment now requires explicit `native.cache_limit_bytes` and `native.max_prefill_pass_seconds` settings. **Required action:** update experimental Worker profiles with a cache limit from 1 GiB through 2^63 - 1 bytes and a finite positive maximum prefill-pass time for the admitted context and hardware; set `bounds.cancel_seconds` above that time with headroom. Startup refuses missing or incompatible values. The cache limit covers freed buffers only, not total memory, and TensorFold may temporarily raise it to 16 GiB during a fused pass. Ordinary MLX configuration is unchanged. ([#509](https://github.com/kapitan-ai/orchard/pull/509), [#511](https://github.com/kapitan-ai/orchard/pull/511))
- Experimental TensorFold startup now refuses cache custody bounds below the scheduler's per-request copy peak. **Required action:** set `max_cache_leases` to at least `checkpoint_slots + 4` and `total_budget_bytes` to at least `working_bytes + workspace_bytes + (max_cache_leases + 1) × working_bytes`; allow additional leases for distinct extra checkpoint boundaries. These are accounting requirements, not physical-memory qualification. ([#505](https://github.com/kapitan-ai/orchard/pull/505))

### Features

- Chat Completions now accepts request-local `reasoning_effort`, and Responses accepts `reasoning.effort`, through exact artifact/template registrations. Tenant-scoped `GET /v1/models` exposes supported values, native mappings, and informational defaults in `orchard_reasoning_effort`; the initial exact Qwen registration supports `low`, `medium`, and `xhigh`, with `high` as an explicit `xhigh` alias. Omission preserves existing behavior, and selected effort retains legacy blended output without enabling final-only privacy or a reasoning-token budget. ([#491](https://github.com/kapitan-ai/orchard/pull/491))
- Source development can explicitly select a default-off TensorFold Worker through the normal Controller and Node-owned Worker path, with frozen profiles, an eligible Node allowlist, authoritative prompt IDs, and a fresh loaded binding before acceptance. The experiment admits `tool_choice: "auto"` with declared tools and optional Controller token limits, refusing unsupported controls or mismatched profiles without ordinary-Worker fallback. It does not select a supported runtime foundation or establish production qualification. ([#500](https://github.com/kapitan-ai/orchard/pull/500), [#503](https://github.com/kapitan-ai/orchard/pull/503))
- Executing Chat Completions and Responses streams now send `: keepalive` comments during silent periods so failed writes enter the caller-disconnect cancellation path. The interval defaults to five seconds and is configurable with `ORCHARD_SSE_KEEPALIVE_INTERVAL_MS`; comments stop at terminal events and do not affect output commitment, usage, or persistence. Pre-execution waits are not probed, and native cancellation still waits for the runtime's next cancellation check. ([#510](https://github.com/kapitan-ai/orchard/pull/510))

### Bug fixes

- Controller timestamps now use PostgreSQL `timestamptz` with UTC sessions, keeping grant expiry and heartbeat age correct on databases configured with a local timezone. The included migration interprets existing timestamp values as UTC and rebuilds the API-key overlap constraint without shifting stored instants. ([#499](https://github.com/kapitan-ai/orchard/pull/499))
- Tokenizer rendering now preserves valid legacy tool-call history, identifiers, and names, rejects malformed arguments without exposing content, and retains audited provenance through captured and concatenated trims. Unapproved reasoning fields remain outside the legacy allowlist. ([#489](https://github.com/kapitan-ai/orchard/pull/489))
- MLX stream and batch settlement failures now leave the runtime persistently unhealthy with `native_settlement_failed`, refusing reuse or another load even after unload. Node-owned process retirement is required; no automatic replacement is introduced. ([#490](https://github.com/kapitan-ai/orchard/pull/490))
- Nodes now retain Worker process custody and model-slot accounting until process exit is confirmed. Unreadable identity or an unavailable custody check refuses replacement and capacity reuse as `model_capacity_exhausted`, preventing overlap with a runtime that may still be running. ([#514](https://github.com/kapitan-ai/orchard/pull/514))
- Worker quarantine now maps to stable, non-retryable `worker_unavailable` evidence, while retry-eligible Worker and Node loss codes use a closed taxonomy. Synchronous inference requests that lose their Worker now return `503 server_error` with `worker_down` or `worker_unavailable`, matching streaming error codes instead of returning generic `500 internal_error`; Controller retry policy is unchanged. ([#515](https://github.com/kapitan-ai/orchard/pull/515), [#516](https://github.com/kapitan-ai/orchard/pull/516))
- TensorFold request failures now clear retained error frames and exception chains before releasing cache leases, preventing borrowed native arrays from outliving custody accounting. ([#513](https://github.com/kapitan-ai/orchard/pull/513))
- TensorFold prefill now plans chunks at eligible message boundaries using the admitted thinking-on template and refuses startup when message markers cannot be established. Checkpoint reuse remains subject to minimum chunk spacing; no speed or memory-fit claim follows. ([#506](https://github.com/kapitan-ai/orchard/pull/506))
- Worker reaping logs now report the current lifecycle phase and distinguish ordinary shutdown from genuine orphan cleanup instead of warning on normal retirement. ([#501](https://github.com/kapitan-ai/orchard/pull/501))
- Build provenance no longer triggers unnecessary recompilation at UTC midnight; source, channel, and Git identity changes still invalidate the build information. ([#488](https://github.com/kapitan-ai/orchard/pull/488))
- The LiveView 1.2.12 update preserves sensitive Portal reset behavior: secret and revoke forms do not auto-recover after reconnect, and cleared operations require fresh confirmation. ([#487](https://github.com/kapitan-ai/orchard/pull/487))
- Source development now forwards configured automatic Worker concurrency through the launch path and exposes Controller model-load, Worker prefix-cache, and memory-budget overrides rather than leaving them unwired. ([#500](https://github.com/kapitan-ai/orchard/pull/500))

### Improvements

- An offline helper and credential-free OpenCode configuration now document the exact Qwen3.8 medium source pilot, including artifact verification, preload ownership, and explicit request/readiness/load budgets. Unset overrides retain existing defaults; the held qualification record grants no active model or general OpenCode support claim. ([#492](https://github.com/kapitan-ai/orchard/pull/492))
- TensorFold diagnostics now report content-free cache-copy custody reasons, prefix reuse, checkpoints, and bounded request-phase memory observations through a background writer. Unavailable counters remain explicit, and estimates are not physical-memory guarantees or admission authority. ([#504](https://github.com/kapitan-ai/orchard/pull/504), [#507](https://github.com/kapitan-ai/orchard/pull/507))
- Agentic Execution now has a deterministic, model-free corpus across both inference APIs, Controller dispatch, and the native Worker service over Unix-socket gRPC, with replay and negative controls. Known quarantine/drain profile gaps and dependency-blocked final-only cases remain explicit; the corpus is not hardware, named-client, or production qualification. ([#502](https://github.com/kapitan-ai/orchard/pull/502))
- Worker dependencies now pin Transformers 5.14.1 and Safetensors 0.8.0 while retaining the held MLX-LM revision. Prior lifecycle evidence for Transformers 5.12.1 does not qualify the new tuple. Test and CI tooling was refreshed with lazy_html 0.1.13, YAML 2.9.1, and the immutable actions/cache 5.1.0 pin. ([#483](https://github.com/kapitan-ai/orchard/pull/483), [#486](https://github.com/kapitan-ai/orchard/pull/486), [#484](https://github.com/kapitan-ai/orchard/pull/484), [#485](https://github.com/kapitan-ai/orchard/pull/485))

## 2026-10-04

### Breaking changes

- Native `Orchard.app` and DMG distribution is paused: the app, signing, and DMG entrypoints now refuse with exit status 78 before build, credential, image, or network work, while source development remains active. **Required action:** stop automation that invokes `scripts/build-app.sh`, `scripts/sign-app.sh`, or `scripts/build-dmg.sh`, and use the documented source-development path until the accountable product owner explicitly resumes distribution through the committed control. ([#463](https://github.com/kapitan-ai/orchard/pull/463))

### Features

- Experimental Linux Node source development can opt into bounded, expiring CPU, memory, disk, platform, network, NVIDIA, and AMD host observations. The inventory is default-off, volatile, and observation-only: it grants no readiness, scheduling, allocation, custody, or support authority. ([#466](https://github.com/kapitan-ai/orchard/pull/466))
- Console Overview now presents separately scoped Controller readiness and default Runtime Endpoint status, six sourced metrics, browser-local Quickstart guidance, durable Request and Catalog summaries, and reconnect-safe refresh behavior without conflating unavailable evidence with zero. ([#471](https://github.com/kapitan-ai/orchard/pull/471))
- Console Request detail now lets operators select a loaded event or validated attempt and inspect its persisted identity, timing, outcome, and capture-aware retained payload; refresh revalidates the selection instead of showing stale evidence. ([#473](https://github.com/kapitan-ai/orchard/pull/473))
- Authenticated operator health now includes a nullable, schema-versioned runtime diagnostics block with redacted inventory counts, provenance, age, runtime health, and Worker state. The projection performs no additional probe and does not affect readiness or public health. ([#477](https://github.com/kapitan-ai/orchard/pull/477))
- The experimental Ubuntu 24.04 x86_64 Node source path now has opt-in, per-identity-root startup exclusion with fail-closed host and process ownership checks, plus portable Peer Grant store locking through Linux `flock` or macOS `lockf`. This is bounded implementation progress, not Linux Node qualification or support. ([#480](https://github.com/kapitan-ai/orchard/pull/480), [#481](https://github.com/kapitan-ai/orchard/pull/481))

### Bug fixes

- Unknown Worker failure codes and messages no longer pass through public Chat Completions or Responses streams; unrecognized streaming failures now use the generic `internal_error` envelope while documented runtime and tool codes retain their mappings. ([#452](https://github.com/kapitan-ai/orchard/pull/452))
- Interrupted, failed, timed-out, or disconnected attempts now retain the latest validated cumulative output usage as a lower bound, or exact terminal usage when a closed stream proves a buffered completion, without reporting a failed Request as successful or charging discarded retry attempts twice. ([#451](https://github.com/kapitan-ai/orchard/pull/451), [#453](https://github.com/kapitan-ai/orchard/pull/453))
- Nodes Inventory now labels health as last-recorded evidence, shows freshness beside the last authenticated observation time, and keeps Console refreshes from implying a new heartbeat. ([#470](https://github.com/kapitan-ai/orchard/pull/470))
- The recent Requests table now shows stored input and output counts with Exact, Lower bound, or Accuracy unknown classification, and distinguishes active timing from missing or conflicting terminal evidence instead of deriving a misleading token rate. ([#472](https://github.com/kapitan-ai/orchard/pull/472))
- `orchardctl transport enable-local-https` now validates support-root ancestry and private configuration custody before TLS work, generates inside an owner-only stage, serializes publishers, and reports partial or uncertain publication explicitly instead of exposing unfinished local-CA material. ([#474](https://github.com/kapitan-ai/orchard/pull/474))
- Worker-supplied failure text is now excluded from dispatch timing logs, parity-drift telemetry, and Sentry context; only the stable normalized failure code crosses those diagnostic boundaries, while existing full-capture retention remains unchanged. ([#454](https://github.com/kapitan-ai/orchard/pull/454))

### Improvements

- Orchard now defines a provider- and agent-client-neutral Agentic Execution Profile that separates deterministic protocol conformance, immutable-tuple workload qualification, and production activation while keeping tool execution client-owned. ([#450](https://github.com/kapitan-ai/orchard/pull/450))
- The experimental Ubuntu 24.04 x86_64 Node source-development contract is accepted with explicit host, lifecycle, trust, and qualification gates; implementation and qualification remain incomplete, and Apple Silicon macOS remains the only supported platform profile. ([#464](https://github.com/kapitan-ai/orchard/pull/464), [#465](https://github.com/kapitan-ai/orchard/pull/465))
- Negotiated reasoning now has dormant shared protobuf types, generated Elixir and Python bindings, and reciprocal current/N-1 compatibility fixtures. No runtime advertisement, selection, public control, or model support is activated. ([#455](https://github.com/kapitan-ai/orchard/pull/455))
- Erlang/OTP was upgraded from 29.0.2 to 29.1.1, fixing the critical TLS 1.3 server-authentication bypass and other applicable OTP transport advisories. ([#461](https://github.com/kapitan-ai/orchard/pull/461))
- HTTP and MLX worker dependencies were refreshed to remediate applicable Mint, Cowlib, AnyIO, and Click security advisories while preserving Orchard's existing protocol and configuration contracts. ([#458](https://github.com/kapitan-ai/orchard/pull/458), [#459](https://github.com/kapitan-ai/orchard/pull/459))
- Development and CI tooling was refreshed with Dialyxir 1.4.8, mise-action 4.3.0, OpenSpec CLI 1.13.1, Ruff 0.16.8, Sentry 13.5.1, ExSlop 0.4.5, Phoenix Template 1.1.0, and h2 0.12.1. ([#447](https://github.com/kapitan-ai/orchard/pull/447), [#448](https://github.com/kapitan-ai/orchard/pull/448), [#456](https://github.com/kapitan-ai/orchard/pull/456), [#457](https://github.com/kapitan-ai/orchard/pull/457), [#460](https://github.com/kapitan-ai/orchard/pull/460))
- macOS test setup now finds Homebrew's `gtimeout` and `gnubin/timeout` variants, while Linux test fixtures no longer depend on the caller's umask and contributor docs identify the required POSIX ACL tools. ([#468](https://github.com/kapitan-ai/orchard/pull/468), [#469](https://github.com/kapitan-ai/orchard/pull/469))
- Required CI now routes changes under application `lib/` and `test/` trees, plus application `mix.exs` changes, through macOS host validation, retains bounded structured evidence for Linux portable checks, and emits redacted diagnostics when mise bootstrap fails without weakening the original gate. ([#475](https://github.com/kapitan-ai/orchard/pull/475), [#476](https://github.com/kapitan-ai/orchard/pull/476), [#479](https://github.com/kapitan-ai/orchard/pull/479))
- Contributor delivery guidance now records scope, ownership, independent review, exact-head readiness, and protected integration expectations, and CI verifies every mise-action consumer against one reviewed immutable pin. ([#478](https://github.com/kapitan-ai/orchard/pull/478))

## 2026-09-27

### Breaking changes

_None this week._

### Features

- The Responses API now accepts canonical flattened function tools, named tool choices, and ordered function-call/result history, while retaining the nested compatibility form. Successful streams publish correlated function-call lifecycle events after validated completion; tool execution remains client-owned. ([#449](https://github.com/kapitan-ai/orchard/pull/449))
- Nodes Inventory now identifies this machine's Node from its registered local identity and separates current reachability, persisted health, and model-serving evidence across healthy, stale, unavailable, attention, and unknown states. The association grants no trust, admission, dispatch, or serving authority. ([#442](https://github.com/kapitan-ai/orchard/pull/442))

### Bug fixes

- Negotiated reasoning parser and policy conformance failures now return a generic, content-free `internal_error` through synchronous and streaming APIs, remain non-retryable, and omit raw provider codes, messages, control markers, and model output from durable evidence under every capture mode. ([#434](https://github.com/kapitan-ai/orchard/pull/434))

### Improvements

- Generated tool-argument handling now has shared worker-to-Elixir fixtures and regressions for ordered calls, large integers, malformed or truncated blocks, unknown tools, and safe failure after an earlier valid block. ([#438](https://github.com/kapitan-ai/orchard/pull/438))

## 2026-09-20

### Breaking changes

_None this week._

### Features

- Cluster operators can now retry an eligible terminal full-capture Request through `POST /ops/v1/requests/:id/retry`. Retries revalidate current Model access, retain the original timeout duration, narrow capture and routing budgets, and are capped at three descendants per original Request; retained negotiated-reasoning Requests remain ineligible until their reconstruction contract ships. ([#423](https://github.com/kapitan-ai/orchard/pull/423))

### Bug fixes

- Generic Runtime Endpoint status and candidate observations now respect Controller Node-lifecycle write authority: refused observations cannot persist lifecycle evidence or publish positive queue capacity, and may clear only fresh capacity sources safely owned by the original target without waking queued work. ([#443](https://github.com/kapitan-ai/orchard/pull/443))

### Improvements

- Provider-neutral reasoning parsing now has a dormant, chunk-invariant conformance implementation and corpus for tagged-pair and prompt-opened output, including fail-closed malformed, truncation, cancellation, and hidden-reasoning cases; no production parser registration or model support claim is activated. ([#420](https://github.com/kapitan-ai/orchard/pull/420))
- Canonical `low`, `medium`, and `high` reasoning-effort tiers now flow through exact artifact- and template-bound renderer contracts with fail-closed metadata checks and content-free runtime-incompatibility errors. Production registrations and public controls remain unavailable pending qualification and later protocol work. ([#425](https://github.com/kapitan-ai/orchard/pull/425))
- Console Request detail now leads with the logical outcome, adjacent TTFT and total time, a shared-scale attempt timeline, expandable attempt diagnostics, and keyboard-accessible retained-JSON copying without treating missing timing or usage as zero. ([#426](https://github.com/kapitan-ai/orchard/pull/426))
- Mint was upgraded from 1.9.3 to 1.10.0, adding bounded HTTP/1 parsing that remediates the applicable memory- and CPU-exhaustion advisories; unchanged Gun and Cowlib advisory metadata remains outside this update. ([#440](https://github.com/kapitan-ai/orchard/pull/440))
- Contributor guidance now distinguishes private Linear planning from public GitHub intake, review, and release work, requires explicit public-ready approval for private material, and retires the former tracker adapter without changing merge, release, or deployment authority. ([#445](https://github.com/kapitan-ai/orchard/pull/445))
- The tokenizer helper now resolves tokenizers 0.23.2, bringing upstream performance and maintenance improvements while preserving Orchard's existing tokenizer and helper protocol contracts. ([#441](https://github.com/kapitan-ai/orchard/pull/441))

## 2026-09-13

### Breaking changes

- The Support Bundle feature is retired before beta: the `orchardctl support bundle create` command and the planned API, Console, tray, audit, and metrics surfaces are removed, while generic diagnostics and existing archives remain intact. **Required action:** remove automation that invokes `orchardctl support` — the retired namespace now follows the unknown-command path, exits nonzero, and creates no archive. ([#390](https://github.com/kapitan-ai/orchard/pull/390))

### Features

- Models now unifies Catalog, Discover, and Downloads with revision-bound pause, resume, cancel, retry, removal, and explicit activation controls. ([#360](https://github.com/kapitan-ai/orchard/pull/360))
- The Console now separates Node inventory, admission, runtime evidence, diagnostics, and lifecycle actions into task-focused sections with freshness-aware action safety. ([#361](https://github.com/kapitan-ai/orchard/pull/361))
- Workspace Access now shows exact model grants and guides operators through scoped colleague handoff to the Developer Portal without implying invitation delivery or request success. ([#362](https://github.com/kapitan-ai/orchard/pull/362))
- MLX tool calling now validates whole tool-call blocks before publication and preserves safe tool history; the bounded OpenCode round-trip evidence is not an approved general model support claim, and cancellation and Responses API qualification remain unverified. ([#369](https://github.com/kapitan-ai/orchard/pull/369))
- Model artifacts can now admit `tool_calling` from immutable, validated sidecar evidence rather than model names or manifest claims alone. ([#402](https://github.com/kapitan-ai/orchard/pull/402))
- MLX workers now emit bounded cumulative usage updates during generation while preserving exact completed usage and the legacy public usage shape; durable lower-bound accounting remains deferred. ([#418](https://github.com/kapitan-ai/orchard/pull/418))

### Bug fixes

- macOS payload builds now always include the required `support/openssl` directory, including when no OpenSSL libraries need remediation. ([#364](https://github.com/kapitan-ai/orchard/pull/364))
- HTTPS Developer Portal requests now preserve valid loopback client forwarding when every address in the forwarded chain is trusted. ([#365](https://github.com/kapitan-ai/orchard/pull/365))
- macOS packaging now removes release `.dSYM` companions from the runtime payload while retaining source debug symbols, and the Workspace handoff now states its cluster-administration and credential scope boundary. ([#366](https://github.com/kapitan-ai/orchard/pull/366))
- Node Agent worker-readiness polling now honors its deadline instead of waiting beyond the bounded startup budget. ([#368](https://github.com/kapitan-ai/orchard/pull/368))
- Worker socket paths that exceed the macOS or Linux platform limit are now rejected before cleanup or launch with actionable `worker_socket_path_too_long` guidance. ([#382](https://github.com/kapitan-ai/orchard/pull/382))
- Pre-acceptance `model_busy` and `cluster_busy` refusals now retain their original capacity error and cleanly terminate without inventing runtime acceptance or triggering retry and breaker attribution. ([#392](https://github.com/kapitan-ai/orchard/pull/392))
- Negotiated acceptance-proof failures now preserve the closed `pre_acceptance_unavailable` and `runtime_incompatible` evidence pair; an uncommitted failed attempt 2 records `not_retryable`, while cancellation and a proven deadline retain `cancelled` and `retry_exhausted`. ([#405](https://github.com/kapitan-ai/orchard/pull/405))
- Artifact Bundle publication now serializes its short Catalog commit phase, rejects unsafe staged identities, and preserves explicit repair versions across retries and remounts. ([#419](https://github.com/kapitan-ai/orchard/pull/419))
- The Console now distinguishes unreadable Node inventory from an empty effective Runtime Endpoint set, with clearer inventory terminology and navigation links. ([#433](https://github.com/kapitan-ai/orchard/pull/433))

### Improvements

- Local-development guidance now correctly describes BEAM-first admission and identity setup. ([#372](https://github.com/kapitan-ai/orchard/pull/372))
- Hex dependencies were refreshed with patch and minor updates while retaining the existing dependency constraints. ([#373](https://github.com/kapitan-ai/orchard/pull/373))
- Native dependency locks and the OpenSpec CLI were refreshed, including the optional MLX 0.32.2 stack and Ruff 0.16.5. ([#374](https://github.com/kapitan-ai/orchard/pull/374))
- Hackney was upgraded from 1.25.0 to 4.7.4 to clear four transport advisories in the Sentry HTTP path. ([#375](https://github.com/kapitan-ai/orchard/pull/375))
- macOS validation now runs on GitHub-hosted Apple Silicon runners while preserving the existing validation lanes and real-model qualification boundary. ([#376](https://github.com/kapitan-ai/orchard/pull/376))
- Orchard's source-only Apache-2.0 publication policy, contributor terms, third-party notices, and binary-release gates are now documented. ([#377](https://github.com/kapitan-ai/orchard/pull/377))
- The internal Basecamp mapping is now excluded from the source tree without changing product behavior or erasing accepted historical context. ([#378](https://github.com/kapitan-ai/orchard/pull/378))
- CI bootstrap and lifecycle validation are more deterministic through a pinned mise release, semantic expiry ordering, and PID-bound custody synchronization. ([#380](https://github.com/kapitan-ai/orchard/pull/380))
- README guidance now makes Orchard's product scope, supported workflows, examples, setup, and current limitations easier to evaluate. ([#381](https://github.com/kapitan-ai/orchard/pull/381))
- Legacy BEAM smoke tests now isolate their membership identity from other packaged or source-development Nodes. ([#367](https://github.com/kapitan-ai/orchard/pull/367))
- Model availability documentation now reconciles Catalog, activation, grants, qualification, and runtime support boundaries. ([#383](https://github.com/kapitan-ai/orchard/pull/383))
- Audited Node Enrollment recovery is now defined with explicit evidence, custody, rollback, and operator-boundary requirements. ([#384](https://github.com/kapitan-ai/orchard/pull/384))
- The dedicated macOS Node distribution contract is now documented with its packaging, installation, upgrade, and qualification boundaries. ([#385](https://github.com/kapitan-ai/orchard/pull/385))
- The worker crash-loop recovery contract now defines detection, containment, restart, quarantine, and operator-visible evidence. ([#386](https://github.com/kapitan-ai/orchard/pull/386))
- The README now includes a clickable YouTube walkthrough thumbnail. ([#387](https://github.com/kapitan-ai/orchard/pull/387))
- Contributor access, review, merge, and publication authority are now documented explicitly. ([#389](https://github.com/kapitan-ai/orchard/pull/389))
- The cross-surface authorization contract now defines shared Controller-owned management authority across Console, Admin API, and CLI while leaving implementation and cutover as follow-up work. ([#393](https://github.com/kapitan-ai/orchard/pull/393), [#394](https://github.com/kapitan-ai/orchard/pull/394))
- Amp orb setup now uses a compatible precompiled Erlang build and installs the ACL utilities needed by Linux custody tests. ([#397](https://github.com/kapitan-ai/orchard/pull/397))
- Canonical reasoning requests now have a provider-neutral, fail-closed policy and exact render-identity foundation while preserving legacy request serialization and rejecting unsupported public controls. ([#401](https://github.com/kapitan-ai/orchard/pull/401))
- The canonical reasoning-effort tier contract is now defined for future implementation without changing runtime behavior. ([#404](https://github.com/kapitan-ai/orchard/pull/404))
- The repository now has a pull request template for consistent change descriptions and validation evidence. ([#407](https://github.com/kapitan-ai/orchard/pull/407))
- Worker MLX parsing now shares partial-marker scanning and exposes text-first tool consumption for provider-neutral tests and integration paths. ([#410](https://github.com/kapitan-ai/orchard/pull/410))
- The negotiated reasoning runtime encoding contract now records the provider-neutral schema, field ownership, and compatibility boundaries. ([#416](https://github.com/kapitan-ai/orchard/pull/416))
- A nullable, capture-safe `requests.output_usage_status` column and persisted attempt-evidence reader now support future classified usage writers without activating them. ([#421](https://github.com/kapitan-ai/orchard/pull/421))
- MLX compatibility regressions now cover misleading names, cancellation resets, and provider-neutral worker behavior. ([#424](https://github.com/kapitan-ai/orchard/pull/424))
- Partial-prefill peer cancellation now has synthetic worker regression coverage for reset and cleanup behavior. ([#428](https://github.com/kapitan-ai/orchard/pull/428))
- Real MLX partial-prefill cancellation is now qualified through the runtime lifecycle path. ([#429](https://github.com/kapitan-ai/orchard/pull/429))
- The negotiated reasoning schema decision is now recorded as an owner-confirmed OpenSpec decision with verified protobuf allocations and compatibility notes. ([#431](https://github.com/kapitan-ai/orchard/pull/431))

## 2026-09-06

### Breaking changes

_None this week._

### Features

- The Console now provides a guided Node-enrollment flow that creates a short-lived one-time bundle, gives operators the exact `orchardctl node join` handoff, tracks registration, and keeps final admission explicit. ([#359](https://github.com/kapitan-ai/orchard/pull/359))
- Portal-owned API-key and Portal User lifecycle mutations now commit bounded, secret-free audit evidence atomically and with post-commit success telemetry. ([#338](https://github.com/kapitan-ai/orchard/pull/338))
- Organization Console API-token rows now show secret-free mint provenance while preserving tenant isolation and credential-state semantics. ([#349](https://github.com/kapitan-ai/orchard/pull/349))
- Console Portal-invite views now show the current invite context and expiry, with lifecycle-aware refresh and stale-state handling. ([#348](https://github.com/kapitan-ai/orchard/pull/348))

### Bug fixes

- Console Playground readiness and request preparation now use the resolved caller tenant, so models granted only to an explicit nonlegacy tenant no longer fail the readiness gate. ([#318](https://github.com/kapitan-ai/orchard/pull/318))
- Dispatch no longer grants a queued acceptance lease to a caller that died while waiting; dead waiters are skipped and capacity and gate ownership remain reusable. ([#323](https://github.com/kapitan-ai/orchard/pull/323))
- Node Agent model loads now reuse durable verification receipts for unchanged, inventory-matching artifacts while retaining full verification on first, uncertain, forced, or invalidated loads. ([#320](https://github.com/kapitan-ai/orchard/pull/320))

### Improvements

- Worker Runtime capability negotiation is now provider-neutral and diagnostic-only, with versioned capability envelopes, deterministic classification, per-process incarnations, and cross-language binding fixtures. ([#355](https://github.com/kapitan-ai/orchard/pull/355))
- Worker Runtime protocol ownership now lives in a neutral schema/tooling tree with generated-binding drift checks while preserving the existing wire contract and consumer namespace. ([#352](https://github.com/kapitan-ai/orchard/pull/352))
- Orchard now has a staged, rollback-aware deprecation contract for the first-party Node Runtime gRPC compatibility transport; no removal occurs until exact release-floor and mixed-version gates pass. ([#351](https://github.com/kapitan-ai/orchard/pull/351))
- The managed Apple Silicon Node composition is defined as an experimental, fail-closed activation contract with immutable generations, stable-helper custody, and explicit production-readiness gates; it is not yet operator-acquirable. ([#358](https://github.com/kapitan-ai/orchard/pull/358))
- The Console UX testing documentation now aligns personas and journeys with the product's current contracts and operator boundaries. ([#357](https://github.com/kapitan-ai/orchard/pull/357))
- Controller releases no longer load or ship `orchard_cli`; the Controller owns the packaged node-command compatibility boundary while the existing CLI command contract remains unchanged. ([#333](https://github.com/kapitan-ai/orchard/pull/333))
- Source-development Node Agents can now disable only the Runtime Endpoint gRPC listener through an internal seam, enabling listener-free validation without changing supported defaults. ([#341](https://github.com/kapitan-ai/orchard/pull/341))
- Orchard now records listener-free Runtime Endpoint acceptance evidence for the BEAM operation matrix while keeping production defaults and the gRPC compatibility path unchanged. ([#346](https://github.com/kapitan-ai/orchard/pull/346))
- Sentry was upgraded from 12.0.3 to 13.5.0 while preserving Bandit crash capture, request metadata filtering, rate limiting, and fail-closed handler behavior. ([#337](https://github.com/kapitan-ai/orchard/pull/337))
- Development-only Tidewave tooling was upgraded from 0.5.6 to 0.9.0 with its optional toolbar disabled, leaving release and test paths unchanged. ([#335](https://github.com/kapitan-ai/orchard/pull/335))
- OpenSpec CLI and Ruff development locks were refreshed to 1.10.0 and 0.16.4, respectively, without changing runtime dependencies. ([#334](https://github.com/kapitan-ai/orchard/pull/334))
- The esbuild toolchain was upgraded from 0.25.0 to 0.28.2 with synchronized npm and Elixir pins and no intentional bundle-behavior change. ([#336](https://github.com/kapitan-ai/orchard/pull/336))
- API-token mint-attribution copy and its Console presentation contract are now documented alongside the existing provenance distinctions. ([#347](https://github.com/kapitan-ai/orchard/pull/347))
- The accepted Portal lifecycle-audit OpenSpec package is now archived after its implementation and spec synchronization. ([#340](https://github.com/kapitan-ai/orchard/pull/340))
- Orchard now has a mandatory manual qualification policy for local-model support claims, binding each claim to an exact model, runtime, artifact, environment, and tested capability envelope. ([#319](https://github.com/kapitan-ai/orchard/pull/319))
- The reasoning-output contract now separates generation policy from public projection, keeps hidden reasoning ephemeral, and defers public structured-reasoning fields until their wire contracts are accepted. ([#325](https://github.com/kapitan-ai/orchard/pull/325))
- The Portal lifecycle-audit proposal now defines atomic transaction boundaries, actor and target provenance, secret-free payloads, and bounded metrics for owner review. ([#322](https://github.com/kapitan-ai/orchard/pull/322))

## 2026-08-30

### Breaking changes

- Product licensing is removed entirely: license activation, validation, entitlement enforcement, feature gating, Console license status surfaces, Node Agent license checks, licensing telemetry, and the `orchardctl license` command are all gone. Legacy `ORCHARD_LICENSE_*` and `ORCHARD_KEYGEN_*` values become inert (still redacted defensively), and stored license records are left untouched by install, update, and uninstall. **Required action:** remove any automation that invokes `orchardctl license` or reads license status fields — the removed CLI command now follows the unknown-command path and exits nonzero. ([#280](https://github.com/kapitan-ai/orchard/pull/280); contract in [#271](https://github.com/kapitan-ai/orchard/pull/271), originally staged via [#272](https://github.com/kapitan-ai/orchard/pull/272)/[#273](https://github.com/kapitan-ai/orchard/pull/273))
- The native PKG installer and the Managed Node Agent handover program are removed: PKG build/signing/notarization assets, launchd package assets, and managed-handover lifecycle state are deleted, with Orchard.app/DMG payload assembly extracted to `scripts/build-payload.sh`. ADRs 0018–0027 are superseded; the legacy `com.orchard.pkg` receipt blocker is kept so the app cannot silently take over a PKG install. Service lifecycle semantics change with the handover removal: `orchardctl stop` no longer applies persistent launchd job-domain disablement, so a stopped service starts again after a reboot or launchd domain reload, and `orchardctl start` unconditionally enables the job domain — overriding an operator's own `launchctl disable`. **Required action:** distribute via the signed `Orchard.app` DMG — native PKG is no longer a supported channel, and future packaging work needs a fresh OpenSpec proposal. To keep a service down across reboots, use app-owned uninstall or a role change that removes the service — a stopped service returns after reboot while its LaunchDaemon plist remains installed, and `launchctl disable` is not a supported mechanism. ([#281](https://github.com/kapitan-ai/orchard/pull/281))

### Features

- Automatic attempt retry is now implemented end to end: a retryable attempt-1 Node failure runs one attempt 2 on a different Node under the original Request, preserving admission, queue grant, quota reservation, idempotency scope, capture snapshot, and the absolute deadline; attempt 2 records `retry_exhausted` on failure and there is never a third execution. ([#305](https://github.com/kapitan-ai/orchard/pull/305))
- Every unsuccessful started attempt now carries a durable `retry_decision` from a closed, fail-closed `AttemptRetryClassifier`, and caller disconnect maps to HTTP 499 with public code `request_cancelled` on both Chat Completions and Responses. ([#299](https://github.com/kapitan-ai/orchard/pull/299))
- Durable Node and `(node, model)` placement circuit breakers (SPEC §5.10): rolling-window failure evidence, fail-closed scheduler eligibility at snapshot/acquisition/dispatch, and authenticated Operator inspect/clear endpoints under `GET|POST /ops/v1/circuit-breakers/...` with required clear reasons and audit events. Adds `circuit_breakers` and `circuit_breaker_failures` tables (migration included). ([#302](https://github.com/kapitan-ai/orchard/pull/302))
- Schedulers accept a canonical prior-Node exclusion set: attempt 2 hard-excludes attempt 1's durable Node before eligibility and scoring, with a `previous_attempt_node_excluded` explanation and a pre-dispatch identity recheck that fails closed on identity mismatch. ([#301](https://github.com/kapitan-ai/orchard/pull/301))
- New bounded Prometheus series for physical attempts and logical retries: `orchard_inference_attempts_total`, `orchard_inference_attempt_duration_seconds`, and `orchard_inference_retries_total`, projected from durable attempt evidence after terminalization and fail-closed on incomplete or duplicate evidence. ([#307](https://github.com/kapitan-ai/orchard/pull/307))
- Added a project-local `verify-orchard` agent skill with a `control-orchard` helper (bootstrap node trust, launch, doctor, stop, curl) for scripted source-dev Console and health verification with kept proof artifacts. ([#297](https://github.com/kapitan-ai/orchard/pull/297))
- Added `scripts/prepare-mlx-smoke-bundle.sh`, which pins an ungated ~335 MB Qwen3-0.6B-4bit MLX snapshot and builds a manifest-complete local bundle for `scripts/smoke-mlx.sh`, replacing the manual Llama 3.2 copy-paste recipe. ([#298](https://github.com/kapitan-ai/orchard/pull/298))

### Bug fixes

- Streaming requests sending only `Accept: text/event-stream` are no longer rejected with HTTP 406: `POST /v1/chat/completions` and `POST /v1/responses` now accept SSE for `stream: true` requests while unsupported media types still fail closed with an OpenAI-shaped 406. ([#274](https://github.com/kapitan-ai/orchard/pull/274))
- Disabled Portal Users can no longer reactivate by redeeming an invite issued before disablement: disabling atomically deletes outstanding invites, redemption is bound to the route Organization and an eligible `invited` user, and all invalid-token cases return the same generic failure without mutation. ([#284](https://github.com/kapitan-ai/orchard/pull/284))
- Developer Portal feedback stays current: mint and revoke failures own separate dialog state, the 10-key cap message derives from current key state and reconciles concurrent mint races, validation renders inside the active dialog with accessible semantics, and unusable invites get a generic 422 with no password form. ([#303](https://github.com/kapitan-ai/orchard/pull/303))
- Breaker-eligible attempt failures are attributed exactly once to the correct Node or placement breaker, using the post-delivery selected outcome and an idempotent failure identity, with the durable breaker write completing before retry or terminal orchestration. ([#304](https://github.com/kapitan-ai/orchard/pull/304))
- The bounded retry contract is proven end to end through both public APIs in JSON and streaming modes; the tests exposed and fixed accounting gaps, including `reserved_output_tokens` initialization from the admitted sampling limit and central clearing on every terminal Request update. ([#308](https://github.com/kapitan-ai/orchard/pull/308))
- Retry-contract reconciliation: model-load retry decisions use the normalized failure category as sole authority, identity and occupancy failures keep their decline precedence, and caller cancellation can no longer carry stale model-load evidence into an invalid terminal outcome. ([#310](https://github.com/kapitan-ai/orchard/pull/310))
- Node Agent worker shutdown signals are gated on launch-time OS identity (uid + start time): TERM/KILL is refused on missing or mismatched identity so a recycled PID can never kill an unrelated process, while owned socket and lease cleanup still proceeds. ([#290](https://github.com/kapitan-ai/orchard/pull/290))
- The Console Playground no longer renders model reasoning as the answer when a Qwen3-style completion starts inside a think block and closes it with a bare `</think>`: display-only containment drops the reasoning preamble and never yields an empty assistant bubble. ([#313](https://github.com/kapitan-ai/orchard/pull/313))
- Long model identities on the Console request-detail page wrap at the natural `/` and `@` separators instead of arbitrary mid-token positions, keeping the full value selectable and never painting over the neighboring column. ([#314](https://github.com/kapitan-ai/orchard/pull/314))
- The Console Registered Nodes empty state no longer implies a runtime status read registers a Node, and `pending_observed` candidate detail pages gained a read-only Enrollment Guidance card with the real trust → enrollment-bundle → node-join command sequence. ([#289](https://github.com/kapitan-ai/orchard/pull/289))
- Top-level Model Manifest `sha256` is deprecated to optional, non-authoritative compatibility metadata: manifests with or without it are accepted (present null/empty/non-string values still rejected), and the Catalog's `models.artifact_sha256` tree digest remains the sole authority over stored bundles. ([#315](https://github.com/kapitan-ai/orchard/pull/315))
- The test-only node-agent port moved below the Linux ephemeral range (default `50071` → `15071`, CI `50171` → `15171`), so the kernel can no longer hand it to an unrelated client socket mid-run and abort the suite with `:eaddrinuse`; a configured `ORCHARD_TEST_NODE_AGENT_PORT` inside the host's ephemeral range now fails fast with remediation guidance. ([#316](https://github.com/kapitan-ai/orchard/pull/316))
- The opt-in MLX smoke derives its ExUnit timeout from the sum of its own phase budgets instead of racing the unrelated 60-second default during large bundle hashing and model load. ([#309](https://github.com/kapitan-ai/orchard/pull/309))
- The `verify-orchard` workflow is hardened: launches survive the invoking shell with recorded PIDs, Console proofs wait for connected LiveView state, an opt-in Apple Silicon MLX smoke is exposed, and run metadata became versioned data-only `meta.json` that is never executed (legacy `meta.env` fails closed). ([#306](https://github.com/kapitan-ai/orchard/pull/306))

### Improvements

- Elixir gRPC stack upgraded 0.11.5 → 1.0.4 (client/server package split into `grpc` + `grpc_server`, explicit `gun` dependency, `protobuf` 0.17), clearing four advisories including EEF-CVE-2026-48853; client supervision moved into the library and dropped upstream typespecs are re-owned by `Orchard.GRPCTypes`. ([#283](https://github.com/kapitan-ai/orchard/pull/283))
- Grouped patch/minor dependency updates: cowboy 2.18.0 / cowlib 2.19.0 / gun 2.4.1 / ranch 2.2.1 (clearing three cowboy advisories), openspec CLI 1.9.0, and Python lockfile refreshes (huggingface-hub 1.27, grpcio 1.83, and friends). ([#282](https://github.com/kapitan-ai/orchard/pull/282))
- Darwin native helper builds are isolated from the portable compile: `orchard_cli` no longer compiles C helpers on `mix compile`; `scripts/build-macos-native-helpers.sh` is the single explicit builder, with tripwire tests proving portable compilation invokes no Darwin tooling. ([#292](https://github.com/kapitan-ai/orchard/pull/292))
- Required CI fans out into explicit Linux portable-core, provider-neutral conformance, macOS host, MLX provider, packaging, and OpenSpec lanes behind a repository-owned fail-closed changed-path classifier, making Linux validation of the portable control-plane core a required signal. ([#293](https://github.com/kapitan-ai/orchard/pull/293))
- Durable documentation now defines the portable Orchard control-plane core and four qualified profile kinds (Platform, Distribution, Runtime-Provider, Acceptance), and corrects topology support status ahead of the Milestone 8 Linux Controller work. ([#285](https://github.com/kapitan-ai/orchard/pull/285))
- Portal documentation and the accepted OpenSpec capability now describe the shipped Create-then-Copy invitation lifecycle: token issuance on first Copy, one-row hash-only storage, deletion-based invalidation, and the canonical POST redemption route. ([#300](https://github.com/kapitan-ai/orchard/pull/300))
- OpenSpec hygiene: six completed change packages archived with accepted capability specs synced ([#291](https://github.com/kapitan-ai/orchard/pull/291)), and the completed observability packages (metrics floor, circuit-breaker foundation, phase-0 probe) archived and promoted ([#312](https://github.com/kapitan-ai/orchard/pull/312)).

## 2026-08-23

### Breaking changes

- Effective request deadlines are now bounded by a deployment-owned ceiling, `ORCHARD_MAX_REQUEST_DEADLINE_MS` (default `360000`). Saving a routing policy whose effective deadline (`request_timeout_ms + max_queue_wait_ms + max_cold_start_ms` on cold-load paths) exceeds the ceiling is rejected, pre-existing policies above it are capped at request time with a logged warning, and a configured `request_timeout_ms` above the ceiling raises as incoherent configuration whenever the ceiling is resolved (at routing-policy save and request admission — not at Controller startup). **Required action:** if any routing policy legitimately needs a longer effective deadline, set `ORCHARD_MAX_REQUEST_DEADLINE_MS` above it (and raise reverse-proxy response timeouts accordingly — the packaged nginx/Caddy/Traefik examples now use 390s) before upgrading. ([#261](https://github.com/kapitan-ai/orchard/pull/261))

### Features

- Source-dev Controllers can now opt into an operator-managed HTTPS reverse proxy (`reverse_proxy` transport mode), so `public_api_https_enabled` readiness reflects the configured deployment; parsing of bind IPs, public HTTPS URLs, origin checks, and trusted-proxy CIDRs is shared with release configuration, and every non-loopback backend bind requires an explicit trusted-proxy allowlist. Plain loopback HTTP remains the default; `direct_https` stays release-only. ([#264](https://github.com/kapitan-ai/orchard/pull/264), contract in [#263](https://github.com/kapitan-ai/orchard/pull/263))

### Bug fixes

- Public request deadlines are now policy-authoritative: the hardcoded 30s admission default no longer shadows `Inference.request_timeout_ms()` or the resolved routing policy, so `allow_cold_load` policies get `request_timeout_ms + max_queue_wait_ms + max_cold_start_ms` as their persisted deadline and models with cold loads longer than ~30s become servable. Unresolved timeouts now fail closed instead of persisting a default. ([#258](https://github.com/kapitan-ai/orchard/pull/258))
- Cold model-load timeouts are reported to clients as `HTTP 504 load_timeout` instead of `HTTP 500 internal_error`: the durable failure *code* was being fed into a *category* mapper and fell through to `:internal`; a drift-guard test now asserts every durable model-load code maps to its intended category. ([#260](https://github.com/kapitan-ai/orchard/pull/260))
- The Developer Portal works in a real browser: the endpoint now parses `application/x-www-form-urlencoded` bodies so CSRF-protected invite/sign-in/logout POSTs no longer 403, portal templates are included in Tailwind's `@source` so the portal renders styled, and portal controls gained visible focus states plus dialog ARIA semantics. ([#262](https://github.com/kapitan-ai/orchard/pull/262))

### Improvements

- Elixir dependency patch/minor group with security fixes: Phoenix 1.7.24 (CVE-2026-56811, CVE-2026-56812), Bandit 1.12.5 (GHSA-x3gh-xhj4-3vq8, GHSA-xj8g-532w-jv94), and Protobuf 0.16.1 (GHSA-rv48-qqj5-crxg recursion DoS), plus routine bumps. ([#241](https://github.com/kapitan-ai/orchard/pull/241))
- Ecto 3.14 + Decimal 3.x remediate CVE-2026-32686 (unbounded-exponent Decimal DoS); Decimal now defaults to decimal128 context and rejects inputs above 34 digits or |exponent| > 6144. ([#243](https://github.com/kapitan-ai/orchard/pull/243))
- Python tooling lockfile refresh: tokenizers 0.23.1, sentencepiece 0.2.2, pytest 9.1.1, ruff 0.16.3. ([#242](https://github.com/kapitan-ai/orchard/pull/242))
- Tailwind CSS toolchain 4.1.3 → 4.3.3 for console asset builds. ([#240](https://github.com/kapitan-ai/orchard/pull/240))
- Required CI validation migrated from Blacksmith to the Namespace `nscloud-macos-sequoia-stable-arm64-6x14` runner, preserving the Apple Silicon macOS 15 / 6-vCPU contract. ([#245](https://github.com/kapitan-ai/orchard/pull/245))
- Docs-only PRs skip the expensive macOS validation runner via a path-filter gate; branch protection now requires the new "Required Orchard validation gate" check. ([#246](https://github.com/kapitan-ai/orchard/pull/246))
- De-flaked the `ModelHubDownloadCoordinator` crash-log test by scoping the assertion to the test's own task pid/ref and accepting `:killed` or `:noproc`. ([#248](https://github.com/kapitan-ai/orchard/pull/248))
- Defined the Orchard platform portability contract: platform profiles (Apple Silicon macOS remains the sole supported v1 profile), portable-core dependency rules, Controller Host / Node separation, provider-neutral Worker Runtime vocabulary, and Milestone 8 acceptance gates for a future Linux Controller profile; the accepted requirements were promoted into main OpenSpec specs and archived. ([#268](https://github.com/kapitan-ai/orchard/pull/268), [#269](https://github.com/kapitan-ai/orchard/pull/269))

## 2026-08-21

### Breaking changes

- Tenant-to-Model access is now deny-by-default: `GET /v1/models` only lists models with an enabled grant for the caller's Tenant, and `/v1/chat/completions` and `/v1/responses` return `403 model_not_authorized` without one. **Required action:** after upgrading, grant every model each Tenant must reach with `orchardctl models access grant` (including the seeded `legacy` Tenant used by the Console Playground) — the migration creates no grants, so existing deployments stop serving inference until grants exist. Optional routing policies are managed with `orchardctl models routing-policy create|list`, and a null policy resolves to the canonical `AdmissionPolicy` defaults. ([#224](https://github.com/kapitan-ai/orchard/pull/224))

### Features

- Streaming inference events now carry `TokenDelta`: added `Orchard.InferenceEvent.TokenDelta` with validated constructors and bidirectional `V1.TokenDelta` proto mapping, so token-level deltas (including logprobs) survive the Node Agent → controller event path. ([#232](https://github.com/kapitan-ai/orchard/pull/232))

### Bug fixes

- MLX worker OS children are now reaped by a supervised `RuntimeProcessReaper` that takes the lease when the worker port opens, so BEAM shutdown or cancellation during a long `load_model` no longer leaves an orphaned Python subprocess. ([#228](https://github.com/kapitan-ai/orchard/pull/228))
- Model-load dispatch deadlines now match the cold-start stage cap instead of the absolute request deadline, so an abandoned load no longer keeps loading on the Node Agent; gRPC deadline expiry (integer status codes included) surfaces as `load_timeout` (HTTP 504) rather than `internal_error`. ([#230](https://github.com/kapitan-ai/orchard/pull/230))
- Abandoned model loads now clean up fully: timed-out local BEAM calls terminate their wrapper process and drain racing results, and a late successful load no longer retains a worker placement when every non-preload waiter has expired (explicit preloads still own residency). ([#233](https://github.com/kapitan-ai/orchard/pull/233))
- Source-dev orphaned-worker cleanup is scoped to the current checkout, UID, socket directory, and normalized executable identity, treating ambiguous ownership as a skip — `bin/dev` and `bin/dev-node-agent` no longer signal workers belonging to another checkout. ([#234](https://github.com/kapitan-ai/orchard/pull/234))
- The Console Playground catalog diagnostic uses a targeted model lookup instead of enumerating the full catalog, and fails closed on lookup errors. ([#236](https://github.com/kapitan-ai/orchard/pull/236))

### Improvements

- Metrics tests take module-scoped Bootstrap ownership and deterministically restore Orchard telemetry handlers, removing cross-test handler interference. ([#235](https://github.com/kapitan-ai/orchard/pull/235))
- `README.md` is now a product-facing overview: positioning, who it's for, what ships today, `curl`/OpenAI-SDK examples, status/roadmap table, run-from-source steps, and product plus CI badges. ([#227](https://github.com/kapitan-ai/orchard/pull/227))
