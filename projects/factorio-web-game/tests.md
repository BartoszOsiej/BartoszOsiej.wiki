# Tests — Novactorio

Latest run: **2026-08-13** (Node 22). Novactorio has no unit-test harness;
the quality gates are typecheck, production build and lint.

## Quality gates

| Gate | Command | Result |
|---|---|---|
| Typecheck | `tsc --noEmit -p tsconfig.app.json` | ✅ 0 errors |
| Production build | `vite build` | ✅ built in ~4 s |
| Lint | `eslint .` | ✅ 0 errors (7 react-hooks style warnings remain) |

## Fixes landed during the sweep

- Weather transitions crashed on a missing `lerped config.color` — fixed
- Light alpha read out of bounds (`cfg[5]` of a 5-tuple) — fixed
- Player walk animation stayed frozen because `PlayerState.prevX/prevY` never
  existed — now tracked by the renderer
- Missing `removeBuilding` import; dead weather/glow caches removed
- `SaveData` typed; `totalPollutionGenerated` and `worldSeed` are now persisted

## Reproduce

```bash
npm run typecheck
npm run build
npm run lint
```
