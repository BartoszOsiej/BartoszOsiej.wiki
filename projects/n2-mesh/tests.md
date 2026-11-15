# Tests — Meshcore

Latest run: **2026-08-13** (Node 22). **22/22 unit tests pass** (`npm test`,
`node:test`). The logic is extracted into `core.js`, so the suite runs with no
browser, no network and no dependencies.

## Results

| Group | Tests | Coverage | Result |
|---|---|---|---|
| Bytes | 2 | UTF-8 round-trips, plain arrays | ✅ |
| IDs & dedup | 5 | `newMid` uniqueness; `isNewMid` first-sight, expiry and cap; empty IDs | ✅ |
| Room parsing | 3 | hash normalization, 48-character cap, `lobby` fallback, leading-slash stripping | ✅ |
| Nick colors | 1 | stable and deterministic | ✅ |
| MQTT packets | 11 | single/multi-byte remaining length, empty body, PINGREQ, PUBLISH round-trips, QoS>0 packet ID, CONNECT header, SUB/UNSUB structure | ✅ |

## Bug found during the sweep

`mqttParsePublish` checked the **DUP flag** (`0x08`) instead of the **QoS
level** (`0x06`) when skipping packet IDs, so QoS-1 PUBLISH payloads were
parsed incorrectly. Fixed.

## Reproduce

```bash
npm test
npm run check
```
