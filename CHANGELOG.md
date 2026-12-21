# Changelog

## [4.0.0](https://github.com/fugo101/microlink/compare/v3.2.2...v4.0.0) (2026-12-21)

### Upstream sync

This release rebases the fork onto **[CamM2325/microlink](https://github.com/CamM2325/microlink)** `main` (`ebfd26a`, 210 commits since the old merge-base). The fork is now 0 commits behind upstream, and its own changes sit on top as a thin layer: 52 fork commits were replayed with their authors kept, and 9 were dropped because upstream already fixes the same problem. `UPSTREAM_PRS.md` lists each drop with the upstream commit that replaces it.

New from upstream:

* **Subnet router and exit node**, including IPv6 subnet routes and an IPv6 exit node (NAT66).
* **Tailnet ACLs enforced on the device** (packet filter, on by default).
* **Firmware updates over the tailnet** with automatic rollback.
* **Interactive login** without an auth key.
* **Ethernet support**, plus a QEMU + Headscale conformance test in CI.
* **Custom control planes** (Headscale or another non-Tailscale server over TLS).
* **Event-driven idle** in the DERP, wg_mgr, net_io and coord tasks (lower power; light sleep possible).
* **ESP-IDF 5.3 to 6.x**: mbedTLS 3 and 4 are both supported.
* Upstream's pre-merge audit fixes across coord, DERP, UDP/TCP, zero-copy and WireGuard. They are thread-safety, memory-safety and shutdown fixes.

Kept from the fork on top of upstream:

* Handshake-timestamp persistence across reboots (GHSA-7grw-r329-8g8c). This includes `microlink_clear_handshake_timestamps()`, `ML_WG_TS_PERSIST` and `ML_WG_TS_FLUSH_INTERVAL_S`.
* The tailnet fallback peer: `microlink_set_exit_node()` and `microlink_get_netif_impl()`.
* DERP hardening: the DERP client retries forever with an RX watchdog, has a write backpressure budget, sets `TCP_NODELAY`, coalesces writes and resumes TLS sessions.
* DISCO and path fixes: a persisted VPN IP, captive-portal backoff, the DISCO PONG rate limit, the trust gate for direct handshakes, a per-peer probe yield, and SPIRAM TX pbufs.
* Fork-only APIs and options: `microlink_has_stored_credentials()`, `microlink_reap_orphans()`, `ML_CONFIG_HTTPD`, `ML_PEER_UPDATE_QUEUE_DEPTH`, and `ML_HOSTINFO_OS`, whose default is `"esp32"` (upstream reports `"linux"`).
* WireGuard comes from the [`fugo101/wireguard-lwip`](https://github.com/fugo101/wireguard-lwip) **2.0.0** component (git submodule `components/wireguard_lwip`), not from upstream's vendored copy. 2.0.0 carries upstream's locking and endpoint hardening.
* Fixed during the sync: `netif->state` is hidden around link and up/down changes at bring-up and teardown. Without that, ESP-IDF 6 builds without PPP or bridge support wrote into the WireGuard device. Upstream still has this bug; it is listed as a candidate PR.

**Upgrading from 3.x:**

* Read the breaking changes below. The main ones are:
  * ACLs are enforced by default.
  * DERP certificates are verified.
  * The config web server needs a password.
  * `microlink_send()` is gone; use `microlink_udp_*`/`microlink_tcp_*`.
  * Boards without PSRAM must size `ML_H2_BUFFER_SIZE_KB`/`ML_JSON_BUFFER_SIZE_KB` themselves.
* Registry users: depend on `fugo101/microlink: "^4.0.0"`. It pulls `fugo101/wireguard_lwip` ^2.0.0.
* Git users: clone with `--recurse-submodules`. `main`'s history was rewritten by the rebase, so run `git fetch && git reset --hard origin/main` on an old clone. The `v3.x` tags still point at the old commits.
* NVS data from 3.x is kept: keys, the peer cache and saved handshake timestamps.

Hardware validation was not performed for this release. It was checked by CI: builds on ESP-IDF 5.3, 5.5 and 6.1 across all examples and config variants, host tests under ASan/UBSan, and the QEMU + Headscale conformance test (tunnel ping, exit node).


### ⚠ BREAKING CHANGES

* **deps:** microlink_send() always returns ESP_ERR_NOT_SUPPORTED (use microlink_udp_* / microlink_tcp_*); tailnet ACLs are enforced on inbound traffic by default (ML_PACKET_FILTER_ENFORCE, choose ML_PACKET_FILTER_LOG or ML_PACKET_FILTER_OFF for the old accept-all behaviour); DERP TLS certificates are verified by default (ML_DERP_VERIFY_CERT=y, set it to n for a self-hosted DERP server with a private certificate); the config web server requires HTTP Basic auth (user admin, ML_CONFIG_HTTPD_PASSWORD or the generated password printed once), is reachable from the tailnet only unless ML_CONFIG_HTTPD_ALLOW_LAN is set, must be reached by IP address, and the SIM PIN is Kconfig-only; microlink_stop() waits up to ML_STOP_TIMEOUT_MS (default 30 s, was 10 s); requires fugo101/wireguard_lwip ^2.0.0 (wireguard-lwip 2.0.0 removes wireguard_encrypt_packet(), rejects IPv6 and tunnel-internal endpoints, and stops retrying a peer without a session after about 90 s); the free-heap clamp on the HTTP/2 receive buffer is gone, so a board without PSRAM must set CONFIG_ML_H2_BUFFER_SIZE_KB and CONFIG_ML_JSON_BUFFER_SIZE_KB (e.g. 64) instead of relying on the 512 KB default shrinking to fit; ML_PEER_UPDATE_QUEUE_DEPTH defaults to 400 (3.x used 32, worst case about 100 KB of queued updates); CONFIG_ML_MAX_PEERS above 16 now needs CONFIG_WIREGUARD_MAX_PEERS raised to at least the same value (the build stops with an #error otherwise)

### Bug Fixes

* **deps:** bump wireguard_lwip to 2.0.0 ([f2548fd](https://github.com/fugo101/microlink/commit/f2548fd7d009b6626d1f97ad28fe5d30fae6be5d))

## [3.2.2](https://github.com/fugo101/microlink/compare/v3.2.1...v3.2.2) (2026-11-10)


### Bug Fixes

* persist WireGuard handshake timestamps across reboots ([#93](https://github.com/fugo101/microlink/issues/93)) ([8a91737](https://github.com/fugo101/microlink/commit/8a91737b555ac42bda61dfa205289b4326d1a403))
* **wg:** try the direct handshake only while DISCO trusts the path ([#92](https://github.com/fugo101/microlink/issues/92)) ([c275f8a](https://github.com/fugo101/microlink/commit/c275f8a86763f9ac82b2328eb0a168e20a8f9dd3))

## [3.2.1](https://github.com/fugo101/microlink/compare/v3.2.0...v3.2.1) (2026-11-10)


### Bug Fixes

* **deps:** bump wireguard_lwip to 1.0.4 ([#91](https://github.com/fugo101/microlink/issues/91)) ([7ed4f6e](https://github.com/fugo101/microlink/commit/7ed4f6ea4980d2f5907e2aeb4e726cf504b3b983))


### Documentation

* **fork-prs:** close [#37](https://github.com/fugo101/microlink/issues/37), deprioritized ([#81](https://github.com/fugo101/microlink/issues/81)) ([da157ac](https://github.com/fugo101/microlink/commit/da157ac17f1b7ea61c0ac298b93f4b5937cc1c59))

## [3.2.0](https://github.com/fugo101/microlink/compare/v3.1.2...v3.2.0) (2026-08-19)


### Features

* **coord:** consolidate H2 recv/JSON buffers into one dynamically-sized window ([#75](https://github.com/fugo101/microlink/issues/75)) ([802944c](https://github.com/fugo101/microlink/commit/802944caa0a9d6160ae4d86909ba725c6d8276a0))


### Bug Fixes

* **derp:** retry-forever backoff + RX-liveness watchdog for the DERP task ([#78](https://github.com/fugo101/microlink/issues/78)) ([065940f](https://github.com/fugo101/microlink/commit/065940f2e170ad45b56f3b63c636bf03230cf440))
* **wg:** move magicsock TX pbuf allocation to SPIRAM ([#77](https://github.com/fugo101/microlink/issues/77)) ([0d6b4d5](https://github.com/fugo101/microlink/commit/0d6b4d55afe1cc4e792fad3d45cd03e1aaebbcb3))


### Documentation

* **fork-prs:** mark [#23](https://github.com/fugo101/microlink/issues/23) done, drop resolved conflict notes ([#80](https://github.com/fugo101/microlink/issues/80)) ([1a9261a](https://github.com/fugo101/microlink/commit/1a9261a808014f6068fa2f4fc854675726961cb2))
* **fork-prs:** mark [#39](https://github.com/fugo101/microlink/issues/39) decided-not-to-port ([#79](https://github.com/fugo101/microlink/issues/79)) ([957de74](https://github.com/fugo101/microlink/commit/957de741c4088ea3a14300a46292a30493493e72))

## [3.1.2](https://github.com/fugo101/microlink/compare/v3.1.1...v3.1.2) (2026-08-19)


### Bug Fixes

* **coord:** persist vpn_ip in NVS to survive elided Node.Addresses ([#73](https://github.com/fugo101/microlink/issues/73)) ([61a1264](https://github.com/fugo101/microlink/commit/61a12640900a69ccbde6555f690d45aa836206fd)), closes [#72](https://github.com/fugo101/microlink/issues/72)

## [3.1.1](https://github.com/fugo101/microlink/compare/v3.1.0...v3.1.1) (2026-08-19)


### Bug Fixes

* **kconfig:** make ML_CONFIG_HTTPD properly depend on ML_ENABLE_CONFIG_HTTPD ([#71](https://github.com/fugo101/microlink/issues/71)) ([f9d8630](https://github.com/fugo101/microlink/commit/f9d86303d36036b789aad00bda4476631cd1c95b))


### Documentation

* configure agent skills (issue tracker + domain docs) ([#70](https://github.com/fugo101/microlink/issues/70)) ([1c502b6](https://github.com/fugo101/microlink/commit/1c502b67fdacf74061a27c6249b7e9130999b21f))
* **microlink:** add component-root README for registry publish ([#68](https://github.com/fugo101/microlink/issues/68)) ([29a0af2](https://github.com/fugo101/microlink/commit/29a0af2dc98a5224cfcd310aeef1af7272558233))

## [3.1.0](https://github.com/fugo101/microlink/compare/v3.0.0...v3.1.0) (2026-08-19)


### Features

* **config_httpd:** add CONFIG_ML_CONFIG_HTTPD toggle, fix peer-update queue depth ([#51](https://github.com/fugo101/microlink/issues/51)) ([5475faa](https://github.com/fugo101/microlink/commit/5475faa23d386833d3f404c2bcc802949df815fc))
* **wg:** tailnet-range fallback routing via a designated peer ([#65](https://github.com/fugo101/microlink/issues/65)) ([f3c2128](https://github.com/fugo101/microlink/commit/f3c2128f9a3c29c3aa3b0f506cbb5d1e519a2ed0))


### Bug Fixes

* **config_httpd:** gate temp-sensor code behind CONFIG_SOC_TEMP_SENSOR_SUPPORTED ([#50](https://github.com/fugo101/microlink/issues/50)) ([8e49f6b](https://github.com/fugo101/microlink/commit/8e49f6bbab0d4e63a0b237a8b4fab9abf5c500cd))
* **coord,wg:** authoritative peer sweep + NVS cache removal on peer removal ([#63](https://github.com/fugo101/microlink/issues/63)) ([2694ec0](https://github.com/fugo101/microlink/commit/2694ec0a98531503b3c865bdaf71332cfc90f219))
* **coord:** back off minutes behind a captive portal instead of every 16s ([#48](https://github.com/fugo101/microlink/issues/48)) ([c77ab55](https://github.com/fugo101/microlink/commit/c77ab55a9d4cac4e28da5bf92ba3ffd99f5caa3a))
* **coord:** stream-liveness watchdog for silently-dead mapSessions ([#58](https://github.com/fugo101/microlink/issues/58)) ([00f168d](https://github.com/fugo101/microlink/commit/00f168d7466b3c1e61cc9933a3eeb6aaaa89c1ca))
* **derp,coord:** absorb bugfix/hardening subset of upstream PR [#22](https://github.com/fugo101/microlink/issues/22) ([#44](https://github.com/fugo101/microlink/issues/44)) ([2aedd0a](https://github.com/fugo101/microlink/commit/2aedd0a5d29a749f2eb11e713d1cba3847a2619c))
* **derp:** backpressure retry budget, TCP_NODELAY, coalesced writes, hot-spin loop fix ([#62](https://github.com/fugo101/microlink/issues/62)) ([1757ef4](https://github.com/fugo101/microlink/commit/1757ef4e1fd228b0a6355223e5f2668696e5e890))
* **derp:** DERP TLS session resumption, longer connect timeout, upgrade backoff ([#52](https://github.com/fugo101/microlink/issues/52)) ([e48d8c1](https://github.com/fugo101/microlink/commit/e48d8c1796ec6376da3a9bd8775014d51516aa50))
* **microlink:** worker task liveness bitmask, orphan-parked teardown ([#47](https://github.com/fugo101/microlink/issues/47)) ([6a7d8c5](https://github.com/fugo101/microlink/commit/6a7d8c52cf9b969988bbea67db4aeaea0e3ff795))
* **wg_mgr:** retry the initial direct-path handshake instead of one-shot ([#54](https://github.com/fugo101/microlink/issues/54)) ([7e52ba3](https://github.com/fugo101/microlink/commit/7e52ba37b850cf3dd07fb89f50a09deca5d19303))
* **wg_mgr:** stop DISCO PING starvation from collapsing throughput to DERP ([#55](https://github.com/fugo101/microlink/issues/55)) ([e46aa5e](https://github.com/fugo101/microlink/commit/e46aa5eda10b3efc386a87e778cc936af3f11079))
* **wg_mgr:** wg_udp_output_cb thread safety, standard MTU, handshake gating bug ([#53](https://github.com/fugo101/microlink/issues/53)) ([47b1ed0](https://github.com/fugo101/microlink/commit/47b1ed06b44358e07713b3d123c7116d2dd39a6b))
* **wg_mgr:** yield 1 tick per peer in disco_periodic_probes ([#49](https://github.com/fugo101/microlink/issues/49)) ([dde0925](https://github.com/fugo101/microlink/commit/dde092569b473074fcc15012a5e1eebae90bf639))
* **wg:** rate-limit DISCO PONG replies once a direct path is trusted ([#64](https://github.com/fugo101/microlink/issues/64)) ([ac9e156](https://github.com/fugo101/microlink/commit/ac9e156de30ba428f825d052e4bafa2318060355))


### Documentation

* **fork-prs:** [#34](https://github.com/fugo101/microlink/issues/34)/[#42](https://github.com/fugo101/microlink/issues/42) landed in wireguard_lwip submodule PR, [#31](https://github.com/fugo101/microlink/issues/31) not needed ([#59](https://github.com/fugo101/microlink/issues/59)) ([05385d8](https://github.com/fugo101/microlink/commit/05385d8973f218e2dd6f322cae01d1db67844855))
* **fork-prs:** close [#35](https://github.com/fugo101/microlink/issues/35) — reader/writer split decided not to port ([#66](https://github.com/fugo101/microlink/issues/66)) ([78e70d6](https://github.com/fugo101/microlink/commit/78e70d683a679ee4a18a03865339644d79d75dc8))
* **fork-prs:** mark [#31](https://github.com/fugo101/microlink/issues/31), [#36](https://github.com/fugo101/microlink/issues/36), [#41](https://github.com/fugo101/microlink/issues/41) as decided (no port needed) ([#61](https://github.com/fugo101/microlink/issues/61)) ([48df8f5](https://github.com/fugo101/microlink/commit/48df8f5bfb29871e1d970273f804c580e717bde7))
* **fork-prs:** record investigation findings for issues [#35](https://github.com/fugo101/microlink/issues/35), [#38](https://github.com/fugo101/microlink/issues/38)/[#39](https://github.com/fugo101/microlink/issues/39), [#41](https://github.com/fugo101/microlink/issues/41) ([#56](https://github.com/fugo101/microlink/issues/56)) ([b3260c7](https://github.com/fugo101/microlink/commit/b3260c72f287230339516e510c248c968baa92f6))
* **fork-prs:** resolve issue [#30](https://github.com/fugo101/microlink/issues/30) by verification, no code change needed ([#57](https://github.com/fugo101/microlink/issues/57)) ([465698f](https://github.com/fugo101/microlink/commit/465698f9fd6ba890c28e5fc7c7aad43c9a266d2d))

## [3.0.0](https://github.com/fugo101/microlink/compare/v2.1.0...v3.0.0) (2026-08-14)


### ⚠ BREAKING CHANGES

* ESP-IDF 5.x is no longer supported; 6.0.x is required.

### Features

* add release-please, formalize ESP-IDF 6.x-only as a breaking change ([44c3dd4](https://github.com/fugo101/microlink/commit/44c3dd4ee71c412341c40ce7478aa5233fa1dc60))


### Bug Fixes

* declare esp_driver_uart/esp_driver_gpio for the cellular build ([#9](https://github.com/fugo101/microlink/issues/9)) ([ea9237a](https://github.com/fugo101/microlink/commit/ea9237a8b0f0ef712ee4a6f8661b44d890d48f18))
