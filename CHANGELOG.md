# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.3] - 2026-12-17

### Security

- Update rustls-webpki to 0.103.17 and url to 2.5.9.
- Update h2 to 0.4.16.

## [0.6.2] - 2026-12-08

### Changed

- HTTPS mirroring uses the aws-lc-rs crypto provider instead of ring, which rustls deprecated for lacking post-quantum key exchange.
- Release builds use Rust 1.100.

## [0.6.1] - 2026-11-27

### Changed

- Release builds train profile-guided optimization on SPOE requests for AMD64, ARM64 and ARMv7.
- The mirror client no longer follows HTTP redirects.

- Development and releases moved to GitHub (`https://github.com/haproxy-haptic/haproxy-spoa-hub-plugin-mirror`); GitLab is a read-only mirror.

## [0.6.0] - 2026-07-25

### Changed

- **Single static `mirror` message now fans out to every target.** The SPOE message contract changed from one target per message (`arg_target`/`arg_scheme`/`arg_timeout_ms`/`arg_retries`) to a `;`-delimited `arg_targets` list, each entry `scheme|host:port|timeout_ms|retries`, sharing one set of request-line/body args. `process()` dispatches one fire-and-forget request per parsed entry. This lets the chart use a single, static `spoe-message mirror` + `spoe-group mirror-group`: adding or removing a mirror target only changes the HAProxy frontend (which appends its entry to `txn.gw_mirror_targets`), never `spoe.conf` or the hub TOML — so mirror-target changes no longer trigger a hub config reload. Empty entries and entries without a target are skipped; per-target `timeout_ms`/`retries` keep the same semantics (empty/`0`ms → fall back to plugin defaults, `retries=0` → explicit no-retries). Pinned by `request::tests::targets_list_*`.

### Compatibility

- A message that carries no `arg_targets` falls back to the legacy single-target `arg_target` contract, so an older chart keeps working against this plugin. New chart configs emit only `arg_targets`. Pinned by `request::tests::absent_targets_falls_back_to_single_target_contract`.

## [0.5.0] - 2026-05-26

### Added

- **Per-dispatch `arg_timeout_ms` and `arg_retries` SPOE args.** The host SPOE message can now carry per-message overrides for the HTTP-roundtrip timeout and the retry budget. When present, they win over the plugin-config defaults; when absent, the plugin falls back to the `[plugins.params]` values (`timeout_ms`, `retries`). The chart side (`charts/haptic`) populates these from the primary backend's `timeout server` / `retries` so a mirror dispatch waits as long as a normal backend request would — a tight uniform default silently dropped mirrors against in-cluster Services that were still cold-starting (DNS / kube-proxy propagation race), and the failure was invisible to operators because dispatch is fire-and-forget. Pinned by `request::tests::timeout_and_retries_present_override_defaults` + `_absent_yield_none` + the per-dispatch boundary tests below.
- **Retry-on-connection-error.** When `retries > 0`, the dispatcher attempts `retries + 1` times total, waiting 100 ms between attempts. Only retries on errors that `reqwest::Error::is_connect()` or `is_timeout()` returns true for — HTTP-layer 4xx/5xx never enter this path (they come back as `Ok(resp)`). Retry sleep happens inside the background tokio task, so it never adds latency to the user-facing request that triggered the mirror. End-to-end test: `tests::retries_on_connection_error_until_budget_exhausted` (verifies (N+1) attempts and minimum elapsed for 2 retries × 100 ms backoff). Counter test: `tests::arg_retries_zero_makes_single_attempt` (pins that `Some(0)` is distinct from `None` so a misconfigured chart that explicitly disables retries doesn't accidentally inherit a non-zero plugin-config default).

### Changed

- **Default `timeout_ms` raised from 200 ms → 60 000 ms.** The previous 200 ms default reproduced as `HTTPRouteRequestMultipleMirrors` and `HTTPRouteRequestPercentageMirror` conformance flakes in haproxy-haptic CI (the failing mirror dispatch metrics showed all attempts hitting exactly the 200 ms boundary against backend Services created seconds before the test fired). The generous new default gives kube-proxy iptables propagation and CoreDNS record propagation enough headroom to be a non-issue in practice; the chart's per-dispatch `arg_timeout_ms` (derived from the primary backend's `timeout server`) tightens this when an operator actually wants a tight bound for a specific route. Mirror dispatch is fire-and-forget at the SPOE layer (the hub ACKs back to HAProxy long before this timeout fires), so a long failure tail doesn't add latency to user-facing requests — it only delays the in-flight gauge returning to zero on a genuinely unreachable target.

### Notes for operators

- `arg_timeout_ms = 0` is treated as "absent" (fallback to plugin-config default) — protects against a misconfigured chart that emits a literal 0 from creating a "0ms timeout" footgun. `arg_retries = 0` is treated as an explicit "disable retries" override (distinguishable from "not set"). See `request::tests::timeout_zero_is_rejected_at_boundary` + `retries_zero_is_explicit_override`.
- Existing operators with `timeout_ms` set explicitly in `[plugins.params]` see no change — their override still wins over the new 60 s default. The chart's `params:` block in `values.yaml` currently passes `timeout_ms = 200` explicitly; that chart-side override is removed in the corresponding `haproxy-haptic` change so the new generous default takes effect.

## [0.4.0] - 2026-05-24

### Added

- **`drain()` override** for the v3 plugin-API drain phase introduced in `haproxy-spoa-hub` v0.7.0 (`haproxy-spoa-hub#3`). Spin-waits on the internal in-flight dispatch counter reaching zero with the supplied timeout (5ms poll interval). Returns `true` on clean drain, `false` if the timeout elapsed with dispatches still in flight — the hub increments `spoa_hub_config_reload_drain_forced_total{plugin="mirror"}` on the latter and proceeds with `shutdown_all`. Before this release, hub reloads cancelled fire-and-forget `runtime.spawn`'d HTTP dispatches mid-flight (the `runtime.Drop` path), so mirror requests already ACK'd to HAProxy never landed at their destinations. With v0.4.0 on a v0.7.0+ hub the in-flight HTTP exchanges complete before the runtime is torn down.
- New `MirrorClient::in_flight() -> i64` accessor. Reads the same `Arc<AtomicI64>` counter the `in_flight` gauge already used at metric-emission time; the new accessor is what the `drain()` override spins on. Marked `pub` so test code and the plugin's own drain body can read it without going through the gauge sampler.

### Changed

- Plugin-API dep `^0.6` → `^0.7` to pick up the v3 vtable. Vtable evolution is append-only — this plugin's v0.4.0 `.so` still loads on v0.6.x and v0.5.x hubs (those hubs ignore the appended `drain` field, no behavioural change for them — the cancel-mid-flight bug remains on those hubs, which is their existing behaviour, not a regression introduced here).

### Notes for operators

- On hubs older than v0.7.0: this release behaves identically to v0.3.0 — drain is never called. No reason to upgrade unless you're also upgrading the hub.
- On hub v0.7.0+: the cancel-mid-flight regression that surfaced as `HTTPRouteRequestMultipleMirrors` gateway-conformance flakes in haproxy-haptic CI is eliminated end-to-end. The default drain budget derives from `max(plugin.timeout_ms) * 1.5` clamped to `[1000ms, 30_000ms]`; override via `[hub] reload_drain_timeout_ms` if mirror dispatches occasionally take longer than that.

## [0.3.0] - 2026-05-15

### Added

- **Prometheus metrics**. The plugin now emits counters / gauges / histograms through the hub's `/metrics` endpoint (haproxy-spoa-hub v0.6.0+ required for the hub-side dispatcher to install the recorder; the plugin loads against older hubs but emissions are silent no-ops there).
- New metric set (names appear in Prometheus with the `plugin_mirror_` prefix the hub adds):

  | metric                          | kind      | labels                                |
  |---------------------------------|-----------|---------------------------------------|
  | `dispatches_total`              | counter   | `target`, `scheme`                    |
  | `dispatch_dropped_total`        | counter   | `target`, `reason`                    |
  | `dispatch_outcomes_total`       | counter   | `target`, `outcome`, `status_class`   |
  | `dispatch_duration_seconds`     | histogram | `target`, `scheme`                    |
  | `in_flight`                     | gauge     | _(no labels)_                         |

  `reason` ∈ `{saturation, invalid_method}`; `outcome` ∈ `{ok, error}`; `status_class` ∈ `{1xx, 2xx, 3xx, 4xx, 5xx, other, none}` (the `none` value applies when the dispatch errored before getting a response).

- Operationally this closes the longstanding gap where the only signal a mirror was failing was `kubectl logs` on the backend. The saturation rate (`dispatch_dropped_total{reason="saturation"} / dispatches_total`) is the metric to alert on when sizing `request_concurrency` for a workload; the duration histogram is the right input for tuning `timeout_ms`.

### Changed

- Plugin-API dep bumped from `^0.5` to `^0.6` to pick up the `MetricRecorder` helper and the `metrics_static` macro arm. The vtable change is append-only (see hub v0.6.0 CHANGELOG): v0.3.0 plugin .so files still load on v0.5.x hubs; the v1 hub silently skips the metric-recorder install and the plugin's emissions are no-ops.

## [0.2.1] - 2026-05-15

### Changed

- `request_concurrency` is now auto-derived by default. Previously the
  in-flight cap was a static 1024 regardless of how many tokio workers
  the plugin had — a sidecar with 8 workers got the same headroom as a
  sidecar with 2, and the workers above 2 sat idle whenever the cap
  saturated. The new default is `resolved_worker_threads() × 512`,
  clamped to `[1024, 4096]`. The floor of 1024 matches v0.2.0's
  hardcoded default exactly, so a tiny-CPU sidecar (1–2 workers) keeps
  the same permit count; the ceiling of 4096 keeps the in-flight
  buffer memory bounded on big hosts (beyond ~4k concurrent mirrors
  per plugin, body buffers + scheduler tail dominate the dispatch
  benefit — the saturation metric is preferable to unbounded
  allocations). Operators with workloads that genuinely need more can
  still pin `request_concurrency` to a specific value in
  `[plugins.params]`; explicit overrides bypass the clamp.

### Plugin contract update

`request_concurrency` retains its TOML shape (positive integer); only
the default behavior changed. Schema and SPOE message contract are
unchanged. No ABI changes.

## [0.2.0] - 2026-05-14

### Added

- `worker_threads` config option. The plugin's tokio runtime previously
  hardcoded 2 worker threads; on hosts with real cores to spare this
  left the dispatch loop under-provisioned for high-fan-out workloads.
  The new default is auto-derived from
  `std::thread::available_parallelism()` (cgroup-aware on Linux ≥ 5.16
  / glibc ≥ 2.36, so CPU-limited Pods see their limit rather than the
  host's count) with a floor of 2. Operators can pin a specific count
  via the TOML knob for predictable resource accounting. The floor of
  2 matters: on a sidecar with `cpu: 100m` (~0.1 CPU),
  `available_parallelism()` can return 1, which would leave the runtime
  with a single worker shared between reqwest's connection loop and
  per-request dispatch tasks — a recipe for self-deadlock under load.
- `pool_max_idle_per_host` config option (default 32). Bounds the
  per-target idle-connection pool. reqwest's default is `usize::MAX`,
  which is fine for a single hot mirror target but explodes for
  fan-out mirroring across many distinct backends. Setting 0 disables
  idle reuse entirely — useful for setups where pool reuse would mask
  staleness in a churning target set.

### Plugin contract update

`[plugins.params]` grows two new optional fields:

```toml
[plugins.params]
worker_threads = 4            # optional; auto-derived when omitted
pool_max_idle_per_host = 32   # default
```

No breaking changes to the SPOE message contract or the plugin ABI.

## [0.1.0] - 2026-05-13

### Added

- HTTP request mirroring plugin for `haproxy-spoa-hub`, designed for
  Gateway API `HTTPRouteFilter` of type `RequestMirror`.
- Dynamic per-request mirror target via the `arg_target` SPOE arg —
  unlike upstream `haproxytech/spoa-mirror`, the destination is not
  hardcoded at agent startup. This lets one plugin instance serve every
  HTTPRoute in a cluster with its own per-route mirror backend.
- Plain HTTP and HTTPS scheme support via reqwest with `rustls-tls`
  (no OpenSSL dependency). Selected per-request via `arg_scheme`.
- Body mirroring up to a configurable cap (`max_body_bytes`, default
  1 MiB). Bodies larger than the cap are truncated; the mirror request
  is still sent.
- Bounded in-flight concurrency (`request_concurrency`, default 1024).
  When saturated, excess dispatches are dropped (rather than queued) to
  keep the SPOA worker thread responsive under burst load.
- Hop-by-hop headers (RFC 7230 §6.1) stripped before dispatch:
  `Connection`, `Keep-Alive`, `Proxy-Authenticate`, `Proxy-Authorization`,
  `TE`, `Trailers`, `Transfer-Encoding`, `Upgrade`, `Host`.
- TLS verification toggle (`verify_tls`, default `false`) — defaults to
  off so the conformance suite's in-cluster self-signed mirror backends
  work out of the box. Flip to `true` once `BackendTLSPolicy`-style
  trust material is threaded through from the chart.
- Configurable per-request HTTP timeout (`timeout_ms`, default 200 ms).
- Session-aware drop counter accessible via `MirrorClient::dropped()` for
  conformance-test resilience (the percentage sub-cases run 500
  concurrent requests; we need to detect overflow rather than chase
  statistical flakes).
- GitLab CI pipeline (fmt, clippy, test, bench, build, smoke, sign,
  upload, release) matching the sibling fingerprinting plugin's shape.
- Release builds use LTO and single codegen unit; `cargo auditable`
  embeds Cargo.lock for SBOM enumeration; cosign keyless signs every
  artifact via GitLab OIDC.

### Plugin contract

```toml
[[plugins]]
name = "mirror"
library = "libmirror_plugin.so"
messages = ["mirror"]

[plugins.params]
timeout_ms = 200
max_body_bytes = 1048576
request_concurrency = 1024
verify_tls = false
```

### SPOE message contract

```
spoe-message mirror
  args arg_target=str(<host:port>) \
       arg_scheme=str(http|https) \
       arg_method=method \
       arg_path=path \
       arg_query=query \
       arg_ver=req.ver \
       arg_hdrs=req.hdrs_bin \
       arg_body=req.body
  event on-frontend-http-request
```
