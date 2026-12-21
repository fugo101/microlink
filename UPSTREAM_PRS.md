# Upstream PR absorption record

Tracks which open PRs against [CamM2325/microlink](https://github.com/CamM2325/microlink) have
been cherry-picked into this fork, and why the rest were skipped. Exists so a future revival of
upstream (or a future `update.sh` run) doesn't double-apply what's already here, and so the
reasoning for skipping the rest doesn't have to be rediscovered.

> **Superseded by the 2026-12 sync (see the last section).** The fork is now rebased on upstream
> `ebfd26a`; the table rows below keep the pre-sync commit ids (`5d8369c`, `1314bab`, ...) for
> history, and those commits no longer exist in the rebased history.

**Upstream status as of 2026-08-14:** last commit `216da33` on 2026-03-17 (~5 months). Six PRs open,
zero maintainer comments or reviews on any of them. All six are based on exactly `216da33` — the
commit our own compat work (`fce0875` onward) also sits on top of.

## Absorbed

| Upstream PR | Author | Upstream commit | Our commit | Merged | Notes |
|---|---|---|---|---|---|
| [#21](https://github.com/CamM2325/microlink/pull/21) | snowpaper | `da55beb7` | `5d8369c` (PR [#4](https://github.com/fudio101/microlink/pull/4)) | 2026-08-14 | Verbatim cherry-pick. Fixes [#18](https://github.com/CamM2325/microlink/issues/18) — CGNAT peers got a one-way tunnel because an unvalidated advertised endpoint was installed at peer-add. |
| [#20](https://github.com/CamM2325/microlink/pull/20) | snowpaper | `e74be464` | `1314bab` (PR [#5](https://github.com/fudio101/microlink/pull/5)) | 2026-08-14 | Verbatim cherry-pick + a docs commit (`be5c0e3`) updating `components/wireguard_lwip/README.md`'s divergence record. Fixes [#17](https://github.com/CamM2325/microlink/issues/17) — RX path called `ip_input()` directly instead of via `netif->input`, racing `tcpip_thread`. |
| [#23](https://github.com/CamM2325/microlink/pull/23) | letalvoj | `4cc3dded` | `82e5518` (PR [#6](https://github.com/fudio101/microlink/pull/6)) | 2026-08-14 | Verbatim cherry-pick. Logs `RegisterResponse.Error` instead of failing silently into a misleading downstream "node not found". |
| [#22](https://github.com/CamM2325/microlink/pull/22) (partial) | multiple | `125b5294`, `fcdc8d95`, `ae3d4386`, `8367c1ed`+`9ef10bbb` | PR [#44](https://github.com/fugo101/microlink/pull/44) | in review | **Bugfix/hardening subset only** — adapted, not cherry-picked (base diverged too far). DERP: mbedTLS-context leak on failed connect (already landed as the first commit on this PR, sourced from `cplewes/microlink` — see `FORK_PRS.md` #1/issue #14), region fallback when HomeDERP isn't in the DERPMap, TLS 1.2 pin (Let's Encrypt ECDSA cert / TLS 1.3 OID issue), return-code checking on mbedTLS setup calls, blocking-recv BIO rework. Coord: Hostinfo `OS` field corrected to `"esp32"` (was `"linux"`), new `ML_STATE_AUTH_FAILED` state (registration `Error`/`MachineAuthorized` now actually fails registration instead of silently "succeeding" into a broken state), `state_cb` now fires on the `RECONNECTING` transition and doesn't get clobbered by it while `AUTH_FAILED`. The 3 headscale/custom-control-plane feature commits (`CONFIG_ML_CTRL_HOST`+TLS transport, `ctrl_host`/`ctrl_noise_pubkey`, `streaming_map_fetch`, new `ml_coord_tls.c`) and the already-duplicate `netif->input` fix (`5c8d60c3`, functionally identical to already-absorbed PR #20) are **not** included — see the "Deliberately skipped" row below, now scoped to just those. |

All three verbatim cherry-picks were done via `git fetch upstream refs/pull/N/head` + `git
cherry-pick -x`, which preserves the original author; we appear only as committer. Each carries an
`Upstream-PR:` / `Upstream-Issue:` trailer. PR #22's absorption above is different — the base has
diverged too far for a literal cherry-pick, so it's a hand-adapted equivalent with an `Adapted
from` trailer instead.

## Deliberately skipped (for now)

| Upstream PR | Why skipped | Revisit when |
|---|---|---|
| [#24](https://github.com/CamM2325/microlink/pull/24) — peer `online` from real `Node.Online` | The only one of the four small PRs that conflicts against this fork (one line at `ml_wg_mgr.c` where our `strncpy`→`memcpy` compat change sits on the same hunk). Its entire payload is the `microlink_peer_info_t.online` field delivered via the peer callback — the downstream consumer we checked (ZenClock) never registers a peer callback and never calls `microlink_get_peer_info()`/`get_peer_count()`, so the fix is currently unobservable. Correct fix, just no consumer yet. | The day any downstream project registers a `peer_cb` and reads `.online`. |
| [#22](https://github.com/CamM2325/microlink/pull/22) — custom (non-Tailscale) control planes: TLS control, streaming map-poll | The 3 headscale/Ionscale-specific feature commits only: build-time `CONFIG_ML_CTRL_HOST`+TLS control transport (new `ml_coord_tls.c`), runtime `ctrl_host`/`ctrl_noise_pubkey`, and `streaming_map_fetch` for controllers that ignore `Stream=false`. We run Tailscale's own SaaS control plane, so none of this applies. Everything else in #22 (DERP hardening, Hostinfo OS string, `ML_STATE_AUTH_FAILED`, the reconnect-state-callback fixes) **was absorbed** — see the "Absorbed" table above (PR #22, partial). | If a downstream project needs a non-Tailscale control plane. |
| [#25](https://github.com/CamM2325/microlink/pull/25) — optional TLS for the control-plane transport | Overlaps/superseded in scope by #22 (same non-Tailscale-SaaS use case), and its diff includes a stray committed clangd index binary (`examples/eth_connect/.cache/clangd/index/...`) that shouldn't be merged as-is regardless. | Same trigger as #22. |
| [#14](https://github.com/CamM2325/microlink/pull/14) (closed, not merged) — cross-network web access / thread safety | Closed by upstream without merging; not re-evaluated here. | — |
| [#3](https://github.com/CamM2325/microlink/pull/3) (closed, not merged) — DISCO PONG rate-limit | Author closed it themselves: "Created against wrong repo." | — |

## Double-apply protection

Two layers, since a patch-id compare alone won't catch the adapted subset above:

```bash
# Catches the 3 verbatim cherry-picks (matches by patch content)
git cherry -v upstream/main main

# Catches all of them by commit trailer
git log --grep="cherry picked from"
```

If upstream ever revives and merges #20/#21/#23 themselves, a future `git fetch upstream && git
merge upstream/main` will conflict on those hunks — that's expected; resolve by keeping our side,
since it's the same change.

## `update.sh` — removed

Used to rebase a branch named `esp-idf-6x-compat` onto `upstream/main` and force-push it. That
branch was already merged into `main` (`fce0875`) and hadn't moved since; `main` also carries two
more commits (`f377a70`, `2bc586e`) that only ever existed there, not on `esp-idf-6x-compat`.
Running the script as written would have rebased the wrong, stale branch and could have shipped a
`main` missing those two commits. Removed rather than fixed — `.github/workflows/upstream-drift.yml`
covers the "is upstream ahead of us" question the script existed for, without the force-push risk.
See [ESP_IDF_6X_COMPAT.md](ESP_IDF_6X_COMPAT.md)'s Maintenance section for the manual cherry-pick
recipe that replaces it.

## 2026-12 upstream sync

In December 2026 the fork was rebased onto `CamM2325/microlink` `ebfd26a` (upstream was 210 commits
ahead; the fork carried 61 non-merge commits plus 7 merge commits on the old merge-base `216da33`).
`upstream/main` is now an ancestor of the fork's `main`, so GitHub reports 0 commits behind. The
merge commits were flattened. Where upstream fixed the same problem, upstream's mechanism won and
the fork commit was dropped (or reduced to the missing remainder).

### Fork commits dropped as duplicates

| Fork commit | What it did | Upstream evidence |
|---|---|---|
| `5d8369c` (PR #4, upstream PR #21) | don't pre-install unvalidated peer endpoints | same patch as upstream `da55beb` (`git cherry` marks it `-`) |
| `1314bab` (PR #5, upstream PR #20) | deliver decrypted RX through `netif->input` | upstream `5c8d60c` (Kentaro Kuribayashi, "deliver decrypted RX packets via netif->input, not ip_input"); the file was the vendored `wireguardif.c`, and wireguard-lwip 2.0.0 carries it too |
| `be5c0e3` | docs note in the vendored wireguard README | the vendored copy is gone (the `components/wireguard_lwip` submodule replaces it) |
| `82e5518` (PR #6, upstream PR #23) | log `RegisterResponse.Error` | upstream `ml_coord.c` logs "Registration rejected by control plane: %s" (upstream `ae3d438` adds `ML_STATE_AUTH_FAILED`) |
| `ea9237a` (PR #9) | `REQUIRES esp_driver_uart/esp_driver_gpio` for the cellular build | upstream lists both unconditionally |
| `47b1ed0` (PR #53, rows 7 and 9) | `wg_udp_output_cb` thread safety, RX queue depth, MTU 1280, handshake gating | upstream `0de347e` + `08b0cf1` (thread safety), `b6e0954` (silent RX drops), `2748d1c` (1280 MTU), `a476b46` (stuck-on-DERP handshake gating) |
| `7e52ba3` (PR #54, row 13) | retry the initial direct handshake | upstream `a476b46` (`last_hs_kick_ms`, `MAX_TIMER_HANDSHAKES`) and `787cf01` (rate-limited pong-triggered kicks) |
| `00f168d` (PR #58) | stream-liveness watchdog for dead mapSessions | upstream `1329861` (`stream5_heard` bookkeeping in `ml_coord.c`) |
| `2f7c469` (PR #67) | add an ESP-IDF v6.1 CI cell | upstream `ci.yml` already builds v6.1.1; the fork job it edited is gone |

### Fork commits kept in reduced form

The rest of each commit was dropped because upstream already has it; only the listed remainder stays.

| Fork commit | What stays |
|---|---|
| `fce0875` (ESP-IDF 6.x compat) | `microlink_has_stored_credentials()`, `ESP_IDF_6X_COMPAT.md`, CLAUDE.md; the `netif->state` guard around the link-flag change moved into `wg_netif_bring_up_in_tcpip()` and now also wraps upstream's teardown (`wg_netif_remove_in_tcpip()`, `netif_set_down_in_tcpip()`) |
| `2aedd0a` (PR #22 subset) | `ML_HOSTINFO_OS` Kconfig, default `"esp32"` (upstream reports `"linux"`) |
| `6a7d8c5` (liveness bitmask) | public `microlink_reap_orphans()` as a thin wrapper over upstream's `ml_reap_orphans()` |
| `5475faa` (`ML_CONFIG_HTTPD`) | the toggle, plus `ML_PEER_UPDATE_QUEUE_DEPTH` (default 400, upstream's value; the fork's 3.x value was 32) |
| `e46aa5e` (DISCO starvation) | 60 s trust duration and the `data_flowing` gate; the NAT-rebind hunk was dropped |
| `1757ef4` (DERP backpressure) | 300-retry write budget, `TCP_NODELAY`, coalesced single write; the hot-spin pacing was dropped for upstream's `derp_idle_wait()` |
| `2694ec0` (peer sweep) | only the richer "DISCO decrypt failed (from X via DERP/direct, disco_key=...)" log |
| `802944c` (H2 buffers) | nothing but the FORK_PRS update; upstream's `ML_JSON_BUFFER_SIZE_KB` returns and the free-heap clamp is gone (CLAUDE.md PSRAM paragraph updated) |
| `f3c2128` (fallback peer) | re-implemented on wireguard-lwip 2.0: `wg_add_fallback_route()` installs 0.0.0.0/0 next to the peer's /32 through `wireguardif_add_allowed_ip()` |

### What the fork still carries (not in upstream)

Handshake-timestamp persistence (`ml_wg_ts_nvs.c`, GHSA-7grw-r329-8g8c; `ML_WG_TS_PERSIST`,
`ML_WG_TS_FLUSH_INTERVAL_S`, `microlink_clear_handshake_timestamps()`); the tailnet fallback peer
(`microlink_set_exit_node()`, `microlink_get_netif_impl()`); DERP retry-forever with an RX watchdog,
write backpressure budget, `TCP_NODELAY`, coalesced writes and TLS session resumption; the persisted
VPN IP; captive-portal backoff; the DISCO PONG rate limit, per-peer probe yield, 60 s trust with the
`data_flowing` gate, and the direct handshake gated on DISCO trust; SPIRAM TX pbufs on the byte-buffer
fallback path; temp-sensor gating on `CONFIG_SOC_TEMP_SENSOR_SUPPORTED`;
`microlink_has_stored_credentials()`, `microlink_reap_orphans()`, `ML_CONFIG_HTTPD`,
`ML_PEER_UPDATE_QUEUE_DEPTH`, `ML_HOSTINFO_OS` default `"esp32"`; the `components/wireguard_lwip`
submodule (`fugo101/wireguard-lwip` 2.0.0) instead of upstream's vendored copy; release-please
publishing to the `fugo101` registry namespace.

### Accepted upstream defaults (breaking for 3.x users)

ACL enforcement (`ML_PACKET_FILTER_ENFORCE`), DERP certificate verification (`ML_DERP_VERIFY_CERT`),
config web server Basic auth and tailnet-only access, `microlink_send()` returning
`ESP_ERR_NOT_SUPPORTED`, `ML_STOP_TIMEOUT_MS` 30 s. Together with `wireguard_lwip` 2.0.0 these make
the release `4.0.0`.

### Candidate PRs to offer CamM2325

1. **ESP-IDF 6 `esp_netif_lwip.c` reads `netif->state` as `esp_netif_t *`.** In
   `netif_callback_fn()` (ESP-IDF 6.1, `components/esp_netif/lwip/esp_netif_lwip.c`),
   `lwip_get_esp_netif()` returns `(esp_netif_t *)netif->state` when `LWIP_ESP_NETIF_DATA` is off (PPP
   and bridge support both disabled), and the callback then writes `esp_netif->last_status_up` on every
   link or admin status change. For the WireGuard netif that pointer is a `struct wireguard_device`,
   so the write lands inside it. Upstream's vendored `wireguardif.c` no longer hides `netif->state`
   around the link-flag change, and upstream's own teardown in `ml_wg_mgr.c`
   (`wg_netif_remove_in_tcpip()`: `netif_set_link_down()`, `netif_set_down()`, `netif_remove()`;
   `netif_set_down_in_tcpip()` for a leaked netif) runs with `netif->state` = the device as well, so
   every `microlink_stop()`/`microlink_destroy()` hits it. The fork's fix has three parts: hide
   `netif->state` (NULL, restore after) around the link change inside wireguard-lwip 2.0.0, plus a
   registry there for other tasks to find the device; hide it around `netif_set_up()`/
   `netif_set_link_up()` at bring-up; and hide it around the teardown calls above. Found while reading
   the sources during the sync; not reproduced on hardware (conformance CI runs ESP-IDF 5.5, which
   has no such callback).
2. **`wireguardif`: peer `valid` flag set without the state lock** in `peer_init` (upstream
   `wireguardif.c` around line 1280).
3. **`wireguardif`: IPv6 output does not call `tx_note`** (`wireguardif_output_ip6`), so the filter's
   connection tracking misses outbound IPv6.
4. Every fork-only fix above that upstream lacks, one scoped PR each: handshake-timestamp
   persistence (security), DERP retry-forever + RX watchdog, DERP write backpressure/`TCP_NODELAY`/
   coalescing, persisted `vpn_ip` (with `parse_self_node_from_map()` no longer skipping
   `Node.Addresses` once `vpn_ip` is set: upstream's `vpn_ip == 0` guard never mattered there, but
   with a restored IP it would lose the IPv6 address and keep a stale IPv4 one), captive-portal backoff, DISCO PONG rate limit, the DISCO trust
   gate for direct handshakes, SPIRAM TX pbufs, DERP TLS session resumption, per-peer DISCO yield,
   60 s trust with the `data_flowing` gate, temp-sensor gating, `microlink_has_stored_credentials()`,
   and the tailnet fallback peer.

Open question before offering the DISCO PONG rate limit: a 5 s limit against a 3 s ping cadence means
the remote gets a PONG about every 6 s, close to Tailscale's 6.5 s trust window. It has not been
seen to matter in the field.

### Verification at the time of the sync

`examples/basic_connect` builds for esp32s3 on ESP-IDF 6.1 (and on the 5.3.6 container for the
config-httpd/`ML_WG_TS_PERSIST` variant) against `fugo101/wireguard-lwip` v2.0.0, also with
`CONFIG_ML_MAX_PEERS=64` / `CONFIG_WIREGUARD_MAX_PEERS=64`, and with `CONFIG_ML_LOG_LEVEL_WARN=y`
(`-DLOG_LOCAL_LEVEL=2` reaches `wireguardif.c`). The host tests pass, 8/8 under ASan/UBSan, run the
way CI's host-tests job runs them (gcc on `ubuntu:24.04`, lwIP `STABLE-2_2_0`, cJSON v1.7.18).
There was no hardware validation.

### Follow-ups

- Stop/start (and `ml_net_switch` failover) on ESP-IDF 6.x with neither PPP nor bridge support, on
  hardware or QEMU, to confirm the teardown `netif->state` guard; CI's conformance job runs 5.5.
- `fugo101/wireguard-lwip`: the `WIREGUARD_LOG_LEVEL` help shows
  `idf_component_get_property(wg_lib wireguard_lwip ...)`, which fails for a registry consumer (the
  component is `fugo101__wireguard_lwip` there); microlink looks the name up in `BUILD_COMPONENTS`.
  That repo also has no CodeQL workflow; microlink's CodeQL job now checks the submodule out.

