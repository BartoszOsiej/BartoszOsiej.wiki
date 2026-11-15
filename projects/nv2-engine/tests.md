# Tests — NV2 Engine

Latest run: **2026-08-14** (Linux, Rust 1.97, single-threaded CPU). Full report:
[`TEST_REPORT.md`](https://github.com/BartoszOsiej/NV2_ENGINE/blob/main/TEST_REPORT.md).

**116 tests: 115 passed, 0 failed, 1 ignored** (the ignored test is the
release-only performance benchmark).

## Whole project

| Suite | Tests | Result |
|---|---|---|
| `cargo test` | 115 passed + 1 ignored | ✅ |
| Release benchmark (`qa_benchmark_report`) | 1 ignored by default | ✅ |

## Per-module tests

| Module | Tests | Status |
|---|---|---|
| `world::ai_generator` (AI system, model bundles, datasets, preferences, checkpoints, textures) | 18 | ✅ |
| `world::memplp` (MeMLP core — forward/train, NaN hardening, migration, JSON roundtrip) | 10 | ✅ |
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

## Quality gates

| Check | Result |
|---|---|
| `unsafe` blocks | ✅ 0 in the whole codebase |
| Clippy (`cargo clippy --all-targets`) | ⚠️ 43 pre-existing style warnings, 0 errors |
| NaN/Inf checkpoint poisoning | ✅ blocked by clipping, sanitize-on-save and tolerant loading |
| Procedural texture atlas | ✅ every slot generates without PNG assets |

## Performance benchmark

| Task | Result |
|---|---|
| Vegetation head inference | 1.44 M predictions/s (~694 ns each) |
| Biome head inference | 3.01 M predictions/s |
| Texture head inference | 3.35 M predictions/s |
| Training throughput | 453k–962k samples/s depending on head |

Numbers come from one machine and depend on CPU load — treat them as a floor,
not a spec.

## Reproduce

```bash
cd Core
cargo test
cargo test --release qa_benchmark_report -- --ignored --nocapture
cargo clippy --all-targets
```
