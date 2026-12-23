# docingw

DocinKnow gateway: 
- Resolve identity, scope and rights (verified principal, membership,
policy are always resolved server side); nothing is taken from the request body.
- Enforces organization isolation.
- Force row-level security on PostgreSQL.
taken from the request body.
- Admits documents for ingestion;
- Admits questions for retrieval;
- Withdraw documents and purge them after a 24 h deadline;

## Table of contents

- [1. Architecture](#1-architecture)
- [2. HTTP interface](#2-http-interface)
- [3. Layout](#3-layout)
  - [3.1 Composition root](#31-composition-root)
- [4. Setup](#4-setup)
- [5. Checks and tests](#5-checks-and-tests)
  - [5.1 Static checks](#51-static-checks)
  - [5.2 Unit and integration tests](#52-unit-and-integration-tests)
  - [5.3 e2e tests](#53-e2e-tests)
- [6. Document lifecycle](#6-document-lifecycle)
- [7. Withdrawal and purge](#7-withdrawal-and-purge)
- [8. Istio service-mesh acceptance (K3s)](#8-istio-service-mesh-acceptance-k3s)
- [9. Authorization and organization isolation](#9-authorization-and-organization-isolation)
- [10. Limits](#10-limits)

## 1. Architecture

Runtime view (callers, use cases, persistence, object store, streams). Source:
[`doc/architecture.md`](doc/architecture.md).

```mermaid
flowchart LR
 subgraph callers["Callers (APISIX-reconstructed identity)"]
        UI["docinbff / UI<br>questions, documents"]
  end
 subgraph USECASES["Use Cases"]
        QUC(["Question admission<br>scope + rights, deadline"])
        DUC(["Document admission<br>validation, idempotency, capacity, cursors"])
        WID(["<b>Withdrawal</b>"])
        ID(["<b>Identity</b><br>identity, membership, policy"])
  end
 subgraph DRIVENADAPTERS["<b>Driven Adapters</b>"]
        MSG["Messaging adapter<br>question / response streams"]
        REPO["Persistence adapters<br>identity, documents, outbox"]
        SNAP["Source snapshot writer (port)<br>private object store"]
  end
 subgraph DRIVINGADAPTERS["<b>DrivING Adapters</b>"]
        HTTP["HTTP adapters (FastAPI)<br>/v1/questions:stream, /v1/documents, /v1/capabilities"]
  end
 subgraph pod["<b>DocinGW POD</b>"]
        DRIVINGADAPTERS
        USECASES
        DRIVENADAPTERS
  end
 subgraph deps["<b>Runtime dependencies</b>"]
        PG[("PostgreSQL<br>authoritative state")]
        RD[("Redis<br>streams")]
        OBJ[("MinIO<br>immutable source copies")]
  end
 subgraph workers["<b>Consumers</b>"]
        PARSER["<b>docinparser</b><br>ingestion worker"]
        AGENT["<b>docinagent</b><br>retrieval agent"]
  end
    UI --> HTTP
    HTTP -- is served by --> QUC & DUC & WID & ID
    QUC --> MSG
    DUC --> REPO & SNAP
    WID --> REPO
    ID -- policy--> REPO
    REPO --> PG
    SNAP --> OBJ
    MSG --> RD
    PG -. outbox relay (messaging/outbox_relay.py) .-> RD
    RD -- event is consumed by --> PARSER & AGENT

    UI@{ shape: hex}
    MSG@{ shape: rounded}
    REPO@{ shape: rounded}
    SNAP@{ shape: rounded}
    HTTP@{ shape: rounded}
    PARSER@{ shape: hex}
    AGENT@{ shape: hex}
    style UI fill:#FFF9C4
    style PARSER fill:#FFF9C4
    style AGENT fill:#FFF9C4
```

## 2. HTTP interface

| Route | Purpose |
|-------|---------|
| `POST /v1/questions:stream` | Admit a question and stream the answer (SSE). Requires the BFF `X-Docin-Deadline`; the budget is that deadline minus a 1 s clock-skew bound, never extended. Expiry cancels downstream work (idempotent `QuestionCancelled`) and ends with `AnswerFailed`/`DeadlineExceeded`; an out-of-order or foreign event closes the stream without a terminal event (BFF maps it to `Incomplete`) |
| `GET /v1/capabilities` | Effective admission limits (members and public administrators) |
| `POST /v1/documents` | Upload a document (multipart, `Idempotency-Key` UUID); durable `202` |
| `GET /v1/documents` | Page of documents (`scope_kind`, `page_size` 1..100, signed `cursor`) |
| `GET /v1/documents/{document_id}` | Document status; metadata-free `404` when unavailable |
| `DELETE /v1/documents/{document_id}` | Withdraw (organization or public administrator); idempotent `202` receipt |
| `GET /v1/withdrawals/{document_id}` | Purge status (`purge_state`, `purge_due_at`, `purge_overdue`); no source metadata |
| `GET /healthz` | Liveness; no dependency, no authentication (see section 3.1) |
| `GET /readyz` | Readiness: `200` when PostgreSQL answers within `HEALTH_CHECK_TIMEOUT_S_DOCINGW`, otherwise `503` |

Errors are `application/problem+json` (`type`, `title`, `status`, `code`, `trace_id`). 

Contract:
`contracts/openapi.json` in `speckit-docinknow` repository.

## 3. Layout

| Path | Purpose |
|------|---------|
| `src/docingw/` | Application code (`domain/`, `adapters/`); `app.py` is the composition root (see section 3.1) |
| `src/docingw/domain/model/` | Immutable models (`identity`, `document`) |
| `src/docingw/domain/ports/driven/` | Ports (identity, documents, source snapshot writer) |
| `src/docingw/domain/use_cases/` | `question`, `document_admission` |
| `src/docingw/adapters/driven/persistence/` | SQLAlchemy repositories and SQL migrations (`migrations/`) |
| `src/docingw/adapters/driving/http/` | FastAPI routers (`questions`, `documents`) |
| `doc/` | [Architecture](doc/architecture.md), K3s acceptance diagrams: [components](doc/e2e-k3s-components.md), [sequences](doc/e2e-k3s-sequences.md) |
| `scripts/` | `ci_check.sh` (CI checks), `run_k3s_e2e_test.sh` (K3s acceptance), `clean_k3s_e2e.sh` (cleanup) |
| `tests/unit/` | Isolated tests with injected doubles (`tests/mocks/`) |
| `tests/integration/` | Tests on in-memory SQLite or real services (opt-in); `test_app_composition.py` covers the composition root |
| `tests/e2e/` | K3s acceptance in the Istio mesh: pytest module, manifests (`k3s/`), pod code (`pod/`), evidence |

### 3.1 Composition root

`create_app()` in `src/docingw/app.py` is the only place where the service is assembled. 

At startup it validates the settings, opens the `PostgreSQL` pool and the `Redis` question streams, builds
the repositories, use cases and `RouteAuthorizer`, then mounts the documents, withdrawals and
questions routers. 

Startup fails closed: invalid settings, or a `/v1/` route missing from
`ROUTE_REQUIREMENTS`, stop the application and no business route is served. 

Shutdown closes the `PostgreSQL` pool and the `Redis` client. Besides the business routes it serves `GET /healthz` (liveness, no dependency) and `GET /readyz` (`SELECT 1` on `PostgreSQL` within `HEALTH_CHECK_TIMEOUT_S_DOCINGW`,
`503` otherwise).

Besides the database and Redis settings, the composition requires, with no default value:

| Variable (suffix `_DOCINGW`) | Meaning |
|------------------------------|---------|
| `PUBLIC_BASE_ID` | Identifier of the public knowledge scope |
| `GATEWAY_SPIFFE_IDS` | Comma-separated SPIFFE IDs allowed to call (APISIX); each starts with `spiffe://` |
| `CURSOR_SECRET` | Secret signing pagination cursors (32 characters minimum) |
| `MAX_SOURCE_BYTES`, `MAX_MULTIPART_REQUEST_BYTES` | Source and request size bounds; the request bound covers the source bound |
| `MAX_PDF_PAGES`, `MAX_EXTRACTED_CHARACTERS`, `MAX_OCR_PAGE_PIXELS` | Extraction bounds |
| `MAX_QUESTION_CHARACTERS` (≤ 4000), `MAX_URL_CHARACTERS` (≤ 2048) | Input bounds |
| `MAX_INPUT_TITLE_CHARACTERS`, `MAX_FILENAME_CHARACTERS` | Metadata bounds |
| `MAX_ACTIVE_DOCUMENTS`, `MAX_PAGE_SIZE` (≤ 100), `CURSOR_TTL_S` | Quota and pagination |
| `WEB_MAX_REDIRECTS`, `WEB_TOTAL_TIMEOUT_S` | Web import bounds |
| `MINIO_ENDPOINT_URL` | Credential-free `http(s)://` endpoint of MinIO (`http` is acceptable inside the mesh, where the sidecar's strict mTLS encrypts the link) |
| `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY` | MinIO credentials (secrets) |
| `MINIO_CA_BUNDLE` | Absolute path of the CA bundle verifying an `https` MinIO certificate (unused over `http`) |
| `MINIO_BUCKET_PREFIX` | Bucket prefix (lowercase, ≤ 20 characters); buckets are `{prefix}-org-{uuid}` and `{prefix}-public-{uuid}` |
| `MINIO_TIMEOUT_S` | Connection and read timeout of the object store |

Source snapshots are written by `MinioSnapshotWriter` (`adapters/driven/storage`) to the scope's
private bucket under `documents/{document_id}/versions/{version}/source`. The digest and the size
bound are checked before any write, an existing object is never overwritten (identical content is
an idempotent replay, different content is refused), and the returned `bucket|key|version_id`
reference is internal: no object URL is built.

`tests/integration/test_app_composition.py` exercises the real `create_app()` with stub
dependencies.

## 4. Setup
```bash
source .venv/bin/activate
```

Python 3.12+ with [uv](https://docs.astral.sh/uv/). `agent-contracts` is resolved from the
sibling `../docincontracts` repository.

```bash
uv sync --extra dev
```

## 5. Checks and tests

### 5.1 Static checks

```bash
uv run --extra dev ruff check .
uv run --extra dev mypy src
```

All checks (static, unit and integration, e2e excluded) in one command, as in CI:

```bash
scripts/ci_check.sh                      # ruff check, ruff format --check, mypy, pytest tests/unit tests/integration
```

```bash
scripts/ci_check.sh --pg-dsn DSN         # also runs the forced-RLS tests on a real PostgreSQL (superuser DSN)
```

### 5.2 Unit and integration tests

```bash
uv run --extra dev pytest              # unit + integration (e2e is skipped without E2E_K3S=1)
```
```bash
uv run --extra dev pytest tests/unit
```
```bash
uv run --extra dev pytest tests/integration
```

| Module (`tests/integration/`) | Covers |
|-------------------------------|--------|
| `test_document_ingestion.py` | Upload admission, idempotent replay, limits, roles, atomic audit and outbox |
| `test_audit_events.py` | Audit consultation (`GET /v1/audit-events`), rejection events, atomic 503 `AuditUnavailable`, 90-day retention job |
| `test_withdrawal_and_purge.py` | Withdrawal (immediate denial, 24 h deadline, idempotence, concurrency), purge states and attestations |
| `test_identity_repositories.py` | Identity, membership, policy and scope repositories |
| `test_untrusted_instruction_authorization.py` | Caller text and body fields never alter identity, roles or scope |
| `test_organization_isolation.py` | Two organizations, Admin/Reader roles, revoked membership, no credential, forged identity headers, identical `404` for foreign and unknown ids, privacy-safe logs |
| `test_rls_postgres.py` | Forced row-level security on a real PostgreSQL (opt-in: set `DOCINGW_PG_TEST_DSN`, or `scripts/ci_check.sh --pg-dsn DSN`) |
| `test_question_stream_atomicity.py` | Question streams on a real Redis (opt-in, see below) |

Tests needing Redis run only with `DOCINKNOW_T012_REDIS_TESTS` set and approved isolated Redis access;
otherwise they are skipped, and **a skip is never evidence**.

Repository tests use in-memory `SQLite` with simplified tables, so SQL must stay portable with
`PostgreSQL`;
the real schema is `migrations/0001_scope_persistence.sql`, `0002_document_lifecycle.sql`
`0003_withdrawal_purge.sql` then `0004_force_scope_rls.sql`. 

The e2e below exercises these migrations on a real PostgreSQL.

### 5.3 e2e tests

`tests/e2e/test_withdrawal_k3s.py` runs only with `E2E_K3S=1` and is meant to be launched through
`scripts/run_k3s_e2e_test.sh`, which prepares the cluster side. 

`scripts/run_k3s_e2e_test.sh --help`
prints (in French) the ordered list of what the test does, the options, variables and exit codes.

See section 8 for the scenarios and prerequisites. Diagrams of what the test deploys and runs:
[components](doc/e2e-k3s-components.md) and [sequences](doc/e2e-k3s-sequences.md).

```bash
scripts/run_k3s_e2e_test.sh [--keep]    # build, deploy, run the Job, judge, clean up
```
```bash
scripts/clean_k3s_e2e.sh [--images] [--dry-run]
```

**`scripts/run_k3s_e2e_test.sh` options**

| Option | Effect |
|--------|--------|
| *(none)* | Full run; every test resource is removed at the end, even on failure |
| `--keep` | Keeps the Jobs, the `docingw-e2e` and `gw-postgres` pods, the Secret and the ConfigMap for debugging (`kubectl -n gw get pods`, `kubectl -n gw logs job/NAME -c client`); clean up later with `clean_k3s_e2e.sh` |
| `-h`, `--help` | Prints what the test does step by step, the options, the variables and the exit codes, then exits without touching the cluster |

The script accepts only these two options; any other argument exits with code 2. Everything else
is tuned through the environment variables below, which are given on the command line:

```bash
scripts/run_k3s_e2e_test.sh       # full run, everything cleaned up afterwards
```
```bash
scripts/run_k3s_e2e_test.sh --keep    # keep the resources to debug a failure
```
```bash
SKIP_BUILD=1 scripts/run_k3s_e2e_test.sh     # reuse the :e2e image already built
```
```bash
E2E_TRUST_DOMAIN=my.trust.domain scripts/run_k3s_e2e_test.sh
```
```bash
TRANSCRIPT_FILE= scripts/run_k3s_e2e_test.sh         # do not write any JSONL transcript
```

**Environment variables**

| Variable | Default | Effect |
|----------|---------|--------|
| `KUBECONFIG` | `docinmesh/environments/local-k3s/.kubeconfig` | Cluster to use |
| `E2E_NAMESPACE` | `gw` | Namespace of the test; must be the one covered by the docinmesh rules |
| `E2E_TRUST_DOMAIN` | `docinknow.local-k3s.test` | SPIFFE trust domain of the mesh; the server accepts only `spiffe://<domain>/ns/<namespace>/sa/apisix` as caller |
| `POSTGRES_IMAGE_SOURCE` | `postgres:16` | PostgreSQL image mirrored in the local (Docker) registry |
| `SKIP_BUILD=1` | unset | Reuses `localhost:5000/docinknow/docingw:e2e` instead of rebuilding the image |
| `TRANSCRIPT_FILE` | `tests/e2e/evidence/phase-6/k3s-withdrawal-transcript.jsonl` | JSONL results; an empty value disables it |

**Exit codes values**: 
| Code | Meaning |
|------|--------|
| 0 | success |
| 1 | test failure |
| 2 | usage |
| 3 | missing prerequisite |
| 4 | build or deploy failure |

**`scripts/clean_k3s_e2e.sh` options** (use after `--keep` or an interrupted run)

| Option | Effect |
|--------|--------|
| *(none)* | Removes the test resources from the namespace; the docinmesh rules and the `docingw` and `apisix` workloads stay intact |
| `--images` | Also removes the local Docker tag `localhost:5000/docinknow/docingw:e2e` and prunes orphan layers (`postgres:16` is kept) |
| `--dry-run` | Prints the commands without running them |
| `-h`, `--help` | Prints this information |

Exit codes: 0 success, 2 usage, 3 missing prerequisite. `scripts/ci_check.sh` (section 5.1) takes `--pg-dsn DSN` and `-h`, and never runs the e2e tests.

## 6. Document lifecycle

`Pending` → `In Progress` → `Ready` or `Failed`; withdrawal always wins. 

Acceptance writes the document, operation, idempotency record, outbox event and audit event in one transaction.

Workers change state only through the per-operation lease (generation, owner, expiry), and `Ready` is
published only while the lease is current. 

Readers see only `Ready` documents.

## 7. Withdrawal and purge

`DELETE` flips `withdrawal_status`, bumps the document generation, and writes the `Purge`
operation, the `withdrawal` row, a `PurgeRequested` outbox event and the audit record in one
transaction: readers and administrators get `404` on the very next request, and a late worker is
fenced by generation. 

Repeating the call returns the same receipt. 

`purge_due_at` is `withdrawn_at + 24 h`, enforced by a `CHECK` and a trigger, and no retry moves it. 

The purge goes `Pending` → `In Progress` → `Failed` | `Completed`; `Completed` requires an attestation covering
every managed-copy category (content-free: category, technical reference, result, time).

Migration: `0003_withdrawal_purge.sql`.

## 8. Istio service-mesh acceptance (K3s)

`scripts/run_k3s_e2e_test.sh` runs `DocinGW` inside the `docinmesh` Istio mesh (sidecars, strict mTLS,
SPIFFE identities), modelled on the DocinParser acceptance. 

**Diagrams:**
[`doc/e2e-k3s-components.md`](doc/e2e-k3s-components.md) and
[`doc/e2e-k3s-sequences.md`](doc/e2e-k3s-sequences.md).

```bash
docinmesh/scripts/prepare_e2e.sh        # once per cluster, idempotent (also run for DocinParser): mesh rules, workloads
                                        # docingw-e2e and gw-postgres, shared MinIO (namespace storage)
```
```bash
scripts/run_k3s_e2e_test.sh [--keep]    # SKIP_BUILD=1 reuses the :e2e image
```
```bash
scripts/clean_k3s_e2e.sh [--images]     # removes the test resources
```

- **Deployed** in namespace `gw`: 
  - `PostgreSQL` (`gw-postgres`, migrations 0001 to 0004 applied for real) and a
    test server `docingw-e2e` (real routers and repositories; the existing `docingw` and `apisix` workloads are
    untouched). 
  - Test-only shortcuts: the Job plays APISIX and sets `X-Docin-Issuer` / `X-Docin-Subject` itself,
    and source snapshots are in memory (no IdP, no MinIO). 
  - The calling workload is read from the sidecar's
    `X-Forwarded-Client-Cert` (gateway identity `spiffe://<trust domain>/ns/<namespace>/sa/apisix`).
- **Client**: 
  - a Job with the **APISIX identity**, the only caller the mesh allows towards `DocinGW`. 
  - It prints one JSON line per scenario: SPIFFE identity, upload, replay and conflict, role checks, withdrawal
    (immediate 404, 24 h deadline, idempotence, status without sensitive fields), database guard against moving
    the deadline, concurrent withdrawals, organization isolation (identical `404` for a foreign and an unknown id,
    revoked membership, foreign withdrawal), trusted identity (forged headers and query refused, spoofed
    client-cert header replaced by the sidecar, anonymous and partial identity refused) and forced
    row-level security (runtime role, no row without scope context).
- **Mesh rules probed**: only APISIX reaches the server and only the server reaches `PostgreSQL` (`bff` is refused
  on both), plaintext from outside the mesh is refused, PODs carry the `istio-proxy` sidecar.
- **Prerequisites**: 
    - K3s mesh with the `docinmesh` values applied, `k3s-local-registry`, docker, kubectl, envsubst,
      uv, the docincontracts 1.1.0 wheel. 
    - Exit codes: 
      | Code | Meaning |
      |------|--------|
      | 0 | success |
      | 1 | test failure |
      | 2 | usage |
      | 3 | missing prerequisite |
      | 4 | build or deploy failure. |

 The transcript is written to `tests/e2e/evidence/phase-6/k3s-withdrawal-transcript.jsonl`.

## 9. Authorization and organization isolation

- **Route authorizer**: every router obtains its principal (= authenticated caller identity) from `RouteAuthorizer`. It reads :
  - the calling workload from the sidecar's `X-Forwarded-Client-Cert` (this is the caller identity, namely, `APISIX`; it must equal a configured gateway SPIFFE identity), 
  - the user from `X-Docin-Issuer` / `X-Docin-Subject` ( this peer are together the user identity, it is forged bu APISIX from the caller's JWT), and
  - refuses caller-supplied identity, role or organization values (headers or query), and 
  - refuses any route missing from its requirements table.
  - Anonymous access exists only on public routes (questions, passages, original) with both identity headers (`X-Docin-Issuer` / `X-Docin-Subject`) absent. The workload identity remain required. 
- **Roles**: Admin includes Reader inside its own organization only; public-base administration is a
  separate authority; reading the public base is open to every authenticated actor.
- **Forced row-level security**: migration `0004_force_scope_rls.sql` creates the runtime role
  `docingw_runtime` and forces policies on the private tables; every transaction sets its scope with
  `SET LOCAL` (`persistence/rls.py`). No context means no visible row.
    - **Responses**: 
      | Code | Meaning |
      |------|--------|
      | 404 | missing, foreign, withdrawn or unauthorized document |
      | 403 | in-scope role denial |
      | 401 | untrusted identity |
      | 503 | unavailable dependency |
    
      - Logger `docingw.access` records only the reason code (`resource_unavailable`, `role_denied`,
        `identity_untrusted`, `verification_unavailable`), status, operation and trace id.
- **Design and diagrams:** 
  - [`doc/architecture.md`](doc/architecture.md) section 3 and
  - [`doc/e2e-k3s-sequences.md`](doc/e2e-k3s-sequences.md) section 3.4.

## 10. Limits

- The outbox relay (`adapters/driven/messaging/outbox_relay.py`) publishes `IngestionRequested` and `PurgeRequested` events to the job stream in order, at least once: an event leaves the outbox only once published, a replay after a crash is a no-op per `event_id` (idempotency marker in Redis, 7 days), and failures are retried with exponential backoff. Consumers must still deduplicate on `event_id`. Its Redis script is covered by stub tests only, not yet by a run against a real Redis. The buckets must already exist with versioning enabled: the writer never creates them. On the local K3s they are provisioned by `docinmesh/scripts/deploy_storage.sh` (public bucket always, organisation buckets through `ORGANISATION_IDS`), i.e. by `docinmesh/scripts/prepare_e2e.sh`; the K3s acceptance of §8 does not exercise MinIO yet.
- Internal operation-keyed paths use an internal context set only by repository code, and the identity tables have no row-level security. 
- By convention, a Public-scope job event carries the `scope_id` in `organisation_id` (a public scope has no owning organisation). The relay now publishes them, but DocinParser does not consume them yet (no job intake). When it does, each worker must confirm the scope kind and identifier of the document against PostgreSQL instead of trusting the event alone.
