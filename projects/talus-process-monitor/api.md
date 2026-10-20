# Talus — License API

The HTTP license API served by the activation server at
`https://lic.hartwell-labs.pl`. All endpoints are JSON: `POST` requests take
`application/json` bodies and return JSON responses. Authentication and seat
limits are enforced server-side; keys are Ed25519-signed and the signing key
never leaves the owner's machine.

## Endpoints

### `POST /api/v1/checkout-session`

Create a Stripe Checkout Session. Parameters:

- `tier` — `"single"` or `"fleet"`
- `currency` — `"pln"` or `"usd"`
- `nodes` — number of machines (fleet tier, minimum 10)

Returns:

```json
{ "id": "cs_...", "url": "https://checkout.stripe.com/..." }
```

Redirect the customer to `url`.

### `POST /api/v1/activate`

Bind a license key to a machine. Body:

- `license_key` — the key string from the purchase email
- `machine_id` — local fingerprint (see `machine-id` CLI)

Returns:

```json
{ "token": "...", "tier": "enterprise", "expires_at": "...", "org": "..." }
```

### `POST /api/v1/deactivate`

Free a seat. Body: `license_key`, `machine_id`. Returns `{ "ok": true }`.
Moving a machine is `deactivate` on the old host, then `activate` on the new one.

### `POST /api/v1/redeem`

Redeem a pre-paid batch key. Body: `license_key`.

### `GET /api/v1/checkout-session/{id}`

Poll a checkout session status (`checkout.session.completed`,
`async_payment_succeeded`, `async_payment_failed`).

### `POST /api/v1/webhook/stripe`

Stripe webhook. Listens for:

- `checkout.session.completed`
- `checkout.session.async_payment_succeeded`
- `checkout.session.async_payment_failed`
- `charge.refunded`

The signing secret (`whsec_...`) is stored as a Worker secret and verified on
every call.

### `GET /api/v1/resolve`

Resolve the best available activation endpoint (primary then failover).

### Admin

- `POST /api/v1/redeem-lookup` — batch key metadata
- `GET /api/v1/admin/stats` — seat usage (owner-only, 2FA)
- `GET /api/v1/admin/orders` — orders (owner-only)
- `GET /api/v1/admin/activations` — seat map (owner-only)

## CLI mapping

| Web API | `talus` CLI |
|---|---|
| `POST /api/v1/activate` | `talus license activate <KEY>` |
| `POST /api/v1/deactivate` | `talus license deactivate` |
| `GET /api/v1/resolve` | `talus license show` |
| `POST /api/v1/redeem` | `talus license redeem` (batch keys) |

See also: [Quickstart](quickstart.md) · [Fleet & licensing](fleet.md).

[← Talus Process Monitor overview](https://hartwell-labs.pl/talus-process-monitor/)
· Documentation: [https://wiki.hartwell-labs.pl/projects/talus-process-monitor/](https://wiki.hartwell-labs.pl/projects/talus-process-monitor/)
