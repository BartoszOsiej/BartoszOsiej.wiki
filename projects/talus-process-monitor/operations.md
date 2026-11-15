# Talus License Server — Ops Runbook

Where everything runs, how to restore it, and how to test failover. Secrets
are **never** in this file — only pointers to `~/.secrets/talus/`.

## Topology (as of 2026-09-18)

```text
                       ┌──────────────────────────────┐
  talus binary  ──●──► │ PRIMARY                      │
   (failover list     │ talus-license-server         │──┐
    in license.rs)    │ Cloudflare Worker (free)     │  │   ┌─────────────────────────┐
                       └──────────────────────────────┘  ├──►│ TURSO (libSQL, free)    │
                       ┌──────────────────────────────┐  │   │ talus-licenses          │
  talus binary  ──●──► │ FAILOVER                     │──┘   │ aws-eu-west-1 (Ireland) │
   (second entry      │ talus-license-failover       │      └─────────────────────────┘
    in the list)      │ Cloudflare Worker (free)     │
                       └──────────────────────────────┘
                       ┌──────────────────────────────┐
                       │ D1  talus-licenses           │  FROZEN SNAPSHOT (backup,
                       │ 77c07193-…-616a25ad9fb9      │  does not serve traffic)
                       └──────────────────────────────┘
```

| Component | URL / location | Storage | Role |
|---|---|---|---|
| Primary | `https://talus-license-server.metaforicmail.workers.dev` | Turso (shared) | production traffic |
| Failover | `https://talus-license-failover.metaforicmail.workers.dev` | Turso (shared) | automatic fallback |
| Database | `https://talus-licenses-bartoszosiej.aws-eu-west-1.turso.io` | — | single source of truth |
| D1 snapshot | Cloudflare D1 `talus-licenses` (id `77c07193-9bc8-44e5-a31f-616a25ad9fb9`) | — | frozen copy from 2026-09-18 |
| Signing key | `~/.secrets/talus/license-keys/signing_key.json` (0600) | — | **never** leaves the machine |

Both servers run the **same code** (`license-server/src/`) — storage is chosen
in `src/db.js`: a `DB` binding selects D1; `TURSO_*` selects Turso over HTTP.
Failover has no D1 binding (`wrangler.failover.toml`), and primary currently
has it commented out in `wrangler.toml`, so both use Turso.

## Secrets (all 0600, outside the repo)

| File | Where it is used |
|---|---|
| `~/.secrets/talus/admin_token` | primary + failover (`ADMIN_TOKEN`), issue/revoke scripts |
| `~/.secrets/talus/totp_secret` | primary + failover (`TOTP_SECRET`) — same seed, both panels must work |
| `~/.secrets/talus/turso_platform_token` | Platform API (turso.tech) — database management |
| `~/.secrets/talus/turso_db_token` | RW token for `talus-licenses` (1-year expiry) → `TURSO_AUTH_TOKEN` on both workers |

Change a secret on a worker:

```bash
cd license-server
export CLOUDFLARE_API_TOKEN=$(cat ~/.cloudflare_token)
export CLOUDFLARE_ACCOUNT_ID=$(cat ~/.cloudflare_account | head -1)
npx wrangler secret put ADMIN_TOKEN                       # primary
npx wrangler secret put ADMIN_TOKEN -c wrangler.failover.toml
```

## Key commands

```bash
cd license-server
export CLOUDFLARE_API_TOKEN=$(cat ~/.cloudflare_token)
export CLOUDFLARE_ACCOUNT_ID=$(cat ~/.cloudflare_account | head -1)

# deploy both servers (same code, different configs)
npx wrangler deploy
npx wrangler deploy -c wrangler.failover.toml

# health / status
curl https://talus-license-server.metaforicmail.workers.dev/api/v1/health
curl https://talus-license-failover.metaforicmail.workers.dev/api/v1/health
curl -H "Authorization: Bearer $(cat ~/.secrets/talus/admin_token)" \
  https://talus-license-server.metaforicmail.workers.dev/api/v1/admin/stats
```

## Failover test (end-to-end, run 2026-09-18 — OK)

```bash
# 1. issue a test key
TALUS_KEYGEN_DIR=$HOME/.secrets/talus/license-keys \
  license-keygen/target/release/talus-keygen issue \
  --tier enterprise --organization "Hartwell Labs Test" --seats 1 --json

# 2. activate with a deliberately dead primary — the binary must fall back
TALUS_LICENSE_SERVER="https://127.0.0.1:1" \
TALUS_LICENSE_SERVER_FAILOVER="https://talus-license-failover.metaforicmail.workers.dev" \
  ./target/debug/process-monitor license activate "<KEY>"
# expected: "[talus] activation server ... unreachable; trying failover"
#           "[talus] ✓ license activated successfully"

# 3. proof of shared storage: the activation is visible on PRIMARY (a different worker!)
scripts/revoke-license.sh   # revoke from primary
curl -H "Authorization: Bearer $(cat ~/.secrets/talus/admin_token)" ... /admin/stats

# 4. cleanup: deactivate with the binary, revoke the key, optionally unregister
```

## Disaster recovery

**Primary worker is down** → do nothing: the binary automatically falls back
to failover (built into its server list).

**The Cloudflare account is down (both workers)** → run the same code anywhere
else (Deno Deploy / Vercel / a second Cloudflare account):

1. import `license-server/src/index.js` (Web-standard fetch, no dependencies),
2. env: `TURSO_DATABASE_URL`; secrets: `TURSO_AUTH_TOKEN`, `ADMIN_TOKEN`,
   `TOTP_SECRET`, `LICENSE_PUBLIC_KEY_HEX` (the value is in `wrangler.toml`),
3. done — the database lives in Turso, and workers are replaceable.

**Turso is down** → restore from the D1 snapshot (data newer than 2026-09-18
may exist only in Turso — hence the weekly export!):

```bash
# export the current Turso state (weekly — cron)
npx wrangler d1 export talus-licenses --remote --output=backup.sql  # old D1 tool
# for Turso: turso db shell talus-licenses .dump > backup.sql
# restore: schema.sql + backup.sql through /v2/pipeline (same as migration)
```

**Roll primary back to D1** (Turso outage, using the frozen snapshot):

1. uncomment `[[d1_databases]]` in `wrangler.toml` and remove the `[vars]
   TURSO_DATABASE_URL` entry,
2. delete the `TURSO_AUTH_TOKEN` secret from the primary worker,
3. run `npx wrangler deploy` — primary reads D1 again (state at snapshot time),
4. clients: `TALUS_LICENSE_SERVER_FAILOVER=""` disables failover so they do not
   switch to a server with different state.

## Free-tier limits (2026-09)

| Service | Limit | Risk |
|---|---|---|
| Cloudflare Workers free | 100k requests/day | fine at 100+ active licenses; attacks are absorbed by the rate limiter (5 per 5 min per machine) |
| Turso free | 500 databases, 5 GB storage, 1B row reads/month | huge headroom for the license server; token expires in one year → **set a rotation reminder for ~2027-09** |
| Turso locations | only six AWS locations (including Ireland) | no WAW region — acceptable |
| Deno Deploy free | 1M requests/day | unused (failover runs on Cloudflare); emergency option |

## Known trade-offs and risks

1. **Primary and failover share one Cloudflare account** — this survives a
   D1/runtime failure, not an account failure. Moving to a second account means
   deploying `wrangler.failover.toml` with another token and re-entering the
   secrets (about 5 minutes).
2. **Turso `batch()` is not atomic** (D1 is) — it is used only for admin actions
   (revoke/unrevoke/fulfill); statement order is preserved and the operations
   are idempotent.
3. **One shared admin token/TOTP seed on both servers** — a trade-off for an
   identical panel UX; rotation means two `wrangler secret put` calls.
4. **The Turso token expires after one year** — rotate before 2027-09-18.
