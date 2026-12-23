# docinbff

Web BFF for the Docin PWA: server-side sessions, CSRF protection, SSE question relay and
document administration routes proxied to the API gateway. OAuth tokens never reach the browser.

## Table of contents

- [Installation and usage](#installation-and-usage)
- [Routes](#routes)
- [Sessions](#sessions)
- [Question stream](#question-stream)
- [Configuration](#configuration)
- [Development](#development)

## Installation and usage

Python >= 3.12. Install the package with its development extras, provide the mandatory `_DOCINBFF`
variables (see [Configuration](#configuration)), then start the service:

```bash
python -m venv .venv && .venv/bin/pip install -e '.[dev]'
.venv/bin/uvicorn docinbff.app:app --host 0.0.0.0 --port 8000
```

The `Dockerfile` runs the same command. The service needs Redis, PostgreSQL (apply
`migrations/001_session_recovery.sql`), the OIDC provider and the API gateway; the browser only talks to
the BFF.

## Routes

| Route | Purpose |
|-------|---------|
| `GET /auth/login`, `GET /auth/callback` | Authorization Code + PKCE login; sets the `__Host-docin_session` cookie (`Secure`, `HttpOnly`, configured `SameSite`) |
| `GET /auth/session` | Session status and CSRF token |
| `POST /auth/logout` | Global logout (needs CSRF) |
| `POST /v1/questions:stream` | SSE relay with an enforced total deadline |
| `/v1/capabilities`, `/v1/documents[/{id}]`, `/v1/web-imports`, `/v1/withdrawals/{id}`, `/v1/audit-events` | Document administration through the gateway; only the session bearer token is forwarded |

## Sessions

- Redis (shared across replicas) holds the session with application-encrypted tokens; idle timeout 1800 s,
  absolute timeout 43200 s, TTL capped by both and by the refresh-token expiry.
- PostgreSQL (`migrations/001_session_recovery.sql`) holds the recovery epoch, the durable revoked-session
  ledger, the per-user revocation revision and refresh fences. Any uncertainty (Redis, PostgreSQL, ambiguous
  refresh) fails closed; an invalidated session is never recreated.
- Unsafe methods require `X-CSRF-Token` and, when present, an `Origin` equal to `ALLOWED_ORIGIN`. A CSRF
  failure rejects only that request.

## Question stream

`QUESTION_TOTAL_TIMEOUT_S` is mandatory, positive and finite (45 is only a reference). The BFF generates
`X-Docin-Deadline` from receipt, ignores caller values, relays frames in order with `Cache-Control: no-store`,
and ends with `AnswerFailed`/`DeadlineExceeded` on expiry or `Incomplete` when no terminal event arrives.
Client disconnection closes the upstream within `QUESTION_CANCEL_BOUND_S`.

## Configuration

All variables carry the `_DOCINBFF` suffix; see `specs/001-document-knowledge/contracts/configuration.md`
in `speckit-docinknow`. There are no implicit defaults.

## Development

```bash
.venv/bin/python -m pytest
.venv/bin/ruff check src tests && .venv/bin/mypy src
```
