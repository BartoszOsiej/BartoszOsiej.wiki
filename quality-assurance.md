# QA & Test Reports

Automated test sweep across every project in the registry — whole-project
suites, per-module breakdowns, performance benchmarks and
security/static-analysis checks. Latest runs: NV2 2026-08-14, Talus
2026-09-17, Externum 2026-11-12; the remaining suites are from the
2026-08-13 sweep (Linux, Rust 1.97, Node 22, Python 3).

Legend: ✅ pass · ⚠️ partial (see notes) · ❌ fail

## Overview

| # | Project | Suite | Total | Passed | Failed | Ignored | Status | Tests page |
|---|---------|-------|-------|--------|--------|---------|--------|------------|
| 1 | [NV2 Engine](#nv2-engine-nv2_engine) | `cargo test` | 116 | 115 | 0 | 1 (release bench) | ✅ | [tests](/projects/nv2-engine/tests/) |
| 2 | [CyberForge](#cyberforge-cybersec-tools) | `cargo test --workspace` | 29 | 29 | 0 | 0 | ✅ | [tests](/projects/cybersec-tools/tests/) |
| 3 | [Talus](#talus-talus-process-monitor) | `cargo test` | 95 | 95 | 0 | 0 | ✅ | [tests](/projects/talus-process-monitor/tests/) |
| 4 | [Externum](#externum-externum) | `unittest discover` | 452 | 452 | 0 | 0 | ✅ | [tests](/projects/externum/tests/) |
| 5 | [Aurora](#aurora) | `npm test` + `tsc` | 56 | 56 | 0 | 0 | ✅ | [tests](/projects/aurora-os/tests/) |
| 6 | [Novactorio](#novactorio-factorio-web-game-factorio-web-game) | typecheck + build + lint | — | — | — | — | ✅ | [tests](/projects/factorio-web-game/tests/) |
| 7 | [LinkShort](#linkshort-fastapi-url-shortener-shortlink) | `pytest tests/` | 15 | 15 | 0 | 0 | ✅ | [tests](/projects/fastapi-url/tests/) |
| 8 | [Meshcore](#meshcore-n2-mesh) | `npm test` | 22 | 22 | 0 | 0 | ✅ | [tests](/projects/n2-mesh/tests/) |
| 9 | [TrustNode](#trustnode) | `cargo test --workspace` | 110 | 110 | 0 | 0 | ✅ | [tests](/projects/solana-validator/tests/) |
| 10 | [PQGuard](#pqguard-quantum-shield) | `cargo test --workspace` | 12 | 12 | 0 | 0 | ✅ | [tests](/projects/pqguard/tests/) |
| 11 | [Promptbox](#promptbox) | manual checklist | — | — | — | — | ✅ | [tests](/projects/prompt-inbox/tests/) |
| 12 | [Docs — this wiki](#docs-this-wiki) | `node build.js` | — | — | — | — | ✅ | [tests](/tests/) |

**Σ 907 automated tests · 906 passed · 0 failed** (+ build/lint/typecheck
gates and the Promptbox manual checklist).

> 🧪 Every project has a dedicated tests page with the full breakdown and
> reproduction steps, linked from the table above and from each project's
> overview page.

---

## NV2 Engine (`NV2_ENGINE`)

**116 tests** (115 passed, 1 ignored = release benchmark) · [tests page](/projects/nv2-engine/tests/) · full report:
[`TEST_REPORT.md`](https://github.com/BartoszOsiej/NV2_ENGINE/blob/main/TEST_REPORT.md)

| Suite | Tests | Result |
|---|---|---|
| Whole project | 116 (115 + 1 ignored) | ✅ 115 passed, 0 failed |
| AI / ML modules (ai_generator, memplp, online_trainer, vegetation, biomes) | 34 | ✅ |
| World & terrain (block, world) | 13 | ✅ |
| Gameplay (interaction, crafting, inventory, gameplay) | 54 | ✅ |
| Renderer (camera, mesh, texture_registry, texture_atlas) | 7 | ✅ |
| Shell / misc (commands, assets) | 7 | ✅ |

| Module | Tests | Result |
|---|---|---|
| `world::ai_generator` (AI system, model bundles, datasets, preferences, checkpoints, textures) | 18 | ✅ |
| `world::memplp` (MeMLP core — train/forward, NaN hardening, migration, JSON roundtrip) | 10 | ✅ |
| `interaction` (block break/place incl. AI feedback) | 19 | ✅ |
| `inventory` | 13 | ✅ |
| `gameplay` (day/night, survival stats, enemies, tool wear, achievements) | 16 | ✅ |
| `world::block` (block registry) | 7 | ✅ |
| `commands` (locate/tp + `/ai_export`, `/ai_import`, `/ai_dataset`, `/ai_stats`) | 6 | ✅ |
| `world` (world manager, spawn, raycast, saves) | 6 | ✅ |
| `crafting` | 6 | ✅ |
| `world::vegetation` (AI placement, canopies, tree pass) | 3 | ✅ |
| `renderer::camera` | 3 | ✅ |
| `world::online_trainer` (internet datasets + offline fallback) | 2 | ✅ |
| `renderer::mesh` (chunk meshing + water) | 2 | ✅ |
| `world::biomes` | 1 | ✅ |
| `renderer::texture_registry` | 1 | ✅ |
| `renderer::texture_atlas` (fully procedural atlas) | 1 | ✅ |
| `assets` | 1 | ✅ |

| Check | Result |
|---|---|
| Performance benchmark (release) | ✅ vegetation head ~1.44 M pred/s · training up to ~0.96 M samples/s (this machine) |
| Security: `unsafe` blocks | ✅ 0 in the whole codebase |
| Clippy (`--all-targets`) | ⚠️ 43 warnings, 0 errors (pre-existing style nits; new code warning-free) |

**Bug found & fixed during this sweep — NaN checkpoint corruption:**
background training could explode weights into NaN (unbounded gradient
updates), and serde_json serializes NaN as JSON `null`, which made the whole
checkpoint unloadable. Fixed with three layers of defense: gradient clipping
+ bounded updates in `Mlp::train`, NaN/Inf sanitization on save, and
tolerant loading (`null` weights read back as `0.0`). 4 new regression
tests added — see `Src/world/memplp.rs` and `Src/world/ai_generator.rs`.

**Phase-2 features landed in the same sweep** (each with tests):
community **model sharing** (`/ai_export`, `/ai_import` — portable
`nv2-model-bundle`), **training-dataset import** (`/ai_dataset`), and
**player-preference learning** (per-class counters in the checkpoint,
blended into training targets). 9 new tests total.

Reproduce: `cd Core && cargo test && cargo test --release qa_benchmark_report -- --ignored --nocapture`

---

## CyberForge (`cybersec-tools`)

**29 tests** across the 4 crates — all passing. [Tests page](/projects/cybersec-tools/tests/)

| Crate | Tests | Coverage | Result |
|---|---|---|---|
| hashsleuth | 8 | identify (hex lengths, crypt/Django/LDAP/phpass prefixes) + digest vectors | ✅ |
| netrecon | 8 | service names, ports/ranges, CIDR expansion + rejection | ✅ |
| packeteye | 8 | TCP SYN/SYNACK/FIN, UDP ports, ICMP, ARP, IPv6, garbage safety | ✅ |
| shadowscan | 5 | target normalization incl. ports/queries/schemes | ✅ |

The new tests exposed and fixed a real bug: phpass hash markers (`$P$`/`$H$`)
were compared against the lowercased hash and could never match.

Reproduce: `cargo test --workspace`

---

## Talus (`talus-process-monitor`)

**95 tests** (userspace `process-monitor` crate; last sweep 2026-09-17).
[Tests page](/projects/talus-process-monitor/tests/)

| Check | Result |
|---|---|
| Unit tests (`cargo test`) | ✅ 95 passed, 0 failed — monitor core (36), licensing (30), MeMLP (17), audit (6), sandbox (6) |
| Clippy | ✅ 0 warnings with `-D warnings` |
| `cargo fmt --check` | ✅ clean |
| Licensing E2E | ✅ 18/18 HTTP scenarios green against the production activation server (see [TEST_REPORT_SECURE_LICENSING.md](https://github.com/Hartwell-Labs/talus-process-monitor/blob/master/docs/TEST_REPORT_SECURE_LICENSING.md)) |
| `unsafe` blocks | ⚠️ 52 (eBPF syscall/interop layer — expected and reviewed) |

> The `process-monitor-ebpf` crate targets `bpfel-unknown-none` and cannot be
> built/tested on the host toolchain; `build.sh` handles it explicitly.

Reproduce: `cargo test`

---

## Externum (`externum`)

**452 tests** — pure Python, no dependencies; v4.4.0 "Titan" suite verified
2026-11-12. [Tests page](/projects/externum/tests/)

| Test module | Area | Tests | Result |
|---|---|---|---|
| `test_externum` | Core lexer, parser, compiler, runtime | 113 | ✅ |
| `test_v4` | v4 language surface | 115 | ✅ |
| `test_analysis` | Macros and static analysis | 40 | ✅ |
| `test_extra` | Comprehensions, bitwise, `with`, f-strings | 38 | ✅ |
| `test_v440_features` | Titan VM parity regressions | 33 | ✅ |
| `test_smoke` | End-to-end smoke tests | 32 | ✅ |
| `test_drm` | License keys and tamper detection | 26 | ✅ |
| `test_translate` | Python/Rust → Externum round-trips | 22 | ✅ |
| `test_diagnostics` | Diagnostics and error reporting | 12 | ✅ |
| `test_vm_bytecode` | EXBC compiler and VM | 12 | ✅ |
| `test_genexpr_and_vmclass` | Generator expressions, VM classes | 6 | ✅ |
| `test_differential` | Python vs VM output parity | 3 | ✅ |

Reproduce: `python3 -m unittest discover -s tests`

---

## Aurora

**56/56 core assertions** (EventBus, FileSystem, shell interpreter, state)
· TypeScript typecheck clean. [Tests page](/projects/aurora-os/tests/)

| Area | Tests | Result |
|---|---|---|
| Core logic (`npm test`, Node harness) | 56 | ✅ 56 passed, 0 failed |
| TypeScript (`tsc -p tsconfig.json`) | — | ✅ 0 errors |

---

## Novactorio — Factorio Web Game (`Factorio-web-game`)

No unit-test harness; the quality gates are typecheck, build and lint.
[Tests page](/projects/factorio-web-game/tests/)

| Gate | Result |
|---|---|
| Typecheck (`tsc --noEmit -p tsconfig.app.json`) | ✅ 0 errors |
| Production build (`vite build`) | ✅ built in ~4 s |
| Lint (`eslint .`) | ✅ 0 errors (all 28 `no-explicit-any` removed; 7 react-hooks style warnings remain) |

Fixes landed during the sweep:
- Weather transitions crashed (`lerped config.color` missing) — fixed
- Light alpha read out of bounds (`cfg[5]` of a 5-tuple) — fixed
- Player walk animation permanently frozen (`PlayerState.prevX/prevY`
  never existed) — now tracked by the renderer
- Missing `removeBuilding` import, dead weather/glow caches removed
- **Save format typed** — `SaveData` tuples now typed; the previously
  loaded-but-never-saved `totalPollutionGenerated` / `worldSeed` are now
  persisted

Reproduce: `npm run typecheck && npm run build && npm run lint`

---

## LinkShort — FastAPI URL shortener (`Shortlink`)

**15/15 API tests pass** — `tests/test_api.py` (Python 3.9 venv).
[Tests page](/projects/fastapi-url/tests/)

| Test | Endpoint(s) | Asserts | Result |
|---|---|---|---|
| `test_health` | `GET /health` | 200 | ✅ |
| `test_register_login` | `POST /auth/register`, `/auth/login` | JWT issued | ✅ |
| `test_shorten` | `POST /urls/shorten`, `GET /urls/{code}/stats`, `GET /urls/r/{code}` | 200 + 302 redirect | ✅ |
| `test_login_and_me` | `/auth/login`, `/auth/me` | 200; wrong password → 401; no token → 401/403 | ✅ |
| `test_duplicate_email_rejected` | `POST /auth/register` | duplicate → 400 | ✅ |
| `test_shorten_requires_auth` | `POST /urls/shorten` | no token → 401/403 | ✅ |
| `test_my_urls_lists_only_own_links` | `GET /urls/my` | per-user isolation | ✅ |
| `test_redirect_counts_clicks` | `GET /urls/r/{code}`, stats | 3 hits → `clicks == 3` | ✅ |
| `test_stats_404_for_unknown_code` | `GET /urls/zzzzzz/stats` | 404 | ✅ |
| `test_delete_removes_link` | `DELETE /urls/{code}`, redirect | 204; redirect after delete → 404 | ✅ |
| `test_delete_enforces_ownership` | `DELETE /urls/{code}` (two users) | other user → 404 | ✅ |
| `test_login_unknown_email_rejected` | `POST /auth/login` | unknown email → 401 | ✅ |
| `test_delete_unknown_code_404` | `DELETE /urls/zzzzzz` | 404 | ✅ |
| `test_redirect_unknown_code_404` | `GET /urls/r/zzzzzz` | 404 | ✅ |
| `test_inactive_link_still_resolves` | `GET /urls/r/{code}` | 302 + location header | ✅ |

All 11 Python modules compile clean. Run on **Python 3.9** (the QA
environment's default 3.14 has no prebuilt wheels for the 2024-pinned
`pydantic-core`/`bcrypt`; the Docker image uses 3.12, where the pins
install cleanly).

Reproduce: `python3.9 -m venv venv && venv/bin/pip install -r requirements.txt && venv/bin/pytest tests/ -v`

---

## Meshcore (`n2-mesh`)

**22/22 unit tests pass** (`npm test`, `node:test` on `core.js`) — pure logic
extracted into `core.js` (no browser, no network, no dependencies).
[Tests page](/projects/n2-mesh/tests/)

| Group | Tests | Coverage | Result |
|---|---|---|---|
| Bytes | 2 | utf8 round-trips, plain arrays | ✅ |
| IDs & dedup | 5 | `newMid` uniqueness; `isNewMid` first-sight/expiry/cap; empty IDs | ✅ |
| Room parsing | 3 | hash normalization, 48-char cap, `lobby` fallback, leading-slash stripping | ✅ |
| Nick colors | 1 | stable, deterministic | ✅ |
| MQTT packets | 11 | single/multi-byte remaining length, empty body, PINGREQ, PUBLISH round-trips, QoS>0 packet ID, CONNECT header, SUB/UNSUB structure | ✅ |

The tests caught a real bug: `mqttParsePublish` checked the **DUP flag**
(`0x08`) instead of the **QoS level** (`0x06`) when skipping packet IDs,
misparsing QoS-1 PUBLISH payloads — fixed.

Reproduce: `npm test && npm run check`

---

## TrustNode

**110/110 tests pass** across eight crates: PoH clock (17), accounts (15),
transaction processor (12), consensus (17), Turbine (16), gossip (10), RPC
(6) and program executor (17). [Tests page](/projects/solana-validator/tests/)

Reproduce: `cargo test --workspace`

---

## PQGuard (`quantum-shield`)

**12/12 tests pass** — keygen and key formats, encrypt/decrypt round-trips,
wrong-key rejection, integrity verification, metadata, 1 MB files and
ML-KEM-768 compliance. [Tests page](/projects/pqguard/tests/)

Reproduce: `cargo test --workspace`

---

## Promptbox

No numeric automated suite; the checklist covers page loading, form
submission, GitHub issue pre-fill, mobile layout, the Docker build and the
npm package. [Tests page](/projects/prompt-inbox/tests/)

---

## Docs — this wiki

[Tests page](/tests/)

| Check | Result |
|---|---|
| Production build (`node build.js ../wiki-src`) | ✅ 70 pages generated, 0 errors |
| Internal links | ✅ 0 broken links; all 146 HTML/MD paths return 200 |
| Markdown twins | ✅ 0 relative links, 0 malformed metadata |
| Sidebar | ✅ 0 empty navigation groups |
| Deployment | ✅ `deploy-wiki` workflow and Cloudflare Worker deploy green |

Reproduce: `cd wiki-site && node build.js ../wiki-src`
