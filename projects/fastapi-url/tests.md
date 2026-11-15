# Tests — LinkShort

Latest run: **2026-08-13** (Python 3.9 venv). **15/15 API tests pass** in
`tests/test_api.py`.

## API tests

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

All 11 Python modules compile clean. Tests run on Python 3.9 because the QA
host's default Python 3.14 has no prebuilt wheels for the pinned
`pydantic-core` / `bcrypt`; the Docker image uses Python 3.12.

## Reproduce

```bash
python3.9 -m venv venv
venv/bin/pip install -r requirements.txt
venv/bin/pytest tests/ -v
```
