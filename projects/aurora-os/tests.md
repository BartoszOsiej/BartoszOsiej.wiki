# Tests — Aurora

Latest run: **2026-08-13** (Node 22, Linux). **56/56 core assertions passed,
0 failed** · TypeScript typecheck clean.

## Results

| Check | Result |
|---|---|
| Core logic (`npm test`, Node harness) | ✅ 56/56 assertions |
| State tests (`tests/aurora-state.test.mjs`) | ✅ all passing |
| TypeScript (`tsc -p tsconfig.json --noEmit`) | ✅ 0 errors |

## Covered modules

- `core/EventBus` — publish/subscribe, `once`, history and error isolation
- `fs/FileSystem` — path resolution, file and directory operations, persistence
- `term/commands` — tokenization, redirection, `find`, usage and error paths
- `core/AuroraState` — state setup and SHA-256 helpers

The suite runs on a plain Node harness with no DOM and no test framework.

## Reproduce

```bash
npm test
npx tsc -p tsconfig.json --noEmit
```
