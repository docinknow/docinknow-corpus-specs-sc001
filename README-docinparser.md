# docinparser

DocinKnow ingestion worker: reads an accepted source snapshot, extracts text (PDF, HTML, Markdown,
plain text, local OCR), builds validated citable passages and publishes them to the search index
before marking the document `Ready`.

## Table of contents

- [1. Architecture](#1-architecture)
- [2. Layout](#2-layout)
- [3. Setup](#3-setup)
- [4. Checks and tests](#4-checks-and-tests)
- [5. K3s acceptance (ingestion in a pod)](#5-k3s-acceptance-ingestion-in-a-pod)
  - [5.1 Running](#51-running)
  - [5.2 Expected result](#52-expected-result)
  - [5.3 Exit codes, options and evidence](#53-exit-codes-options-and-evidence)
  - [5.4 Cleanup](#54-cleanup)
  - [5.5 Limits of the acceptance](#55-limits-of-the-acceptance)
- [6. Processing rules](#6-processing-rules)
- [7. Withdrawal and purge](#7-withdrawal-and-purge)
- [8. Limits](#8-limits)

## 1. Architecture

Runtime view (job intake, fenced worker, extraction, artifacts, index). Source:
[`doc/architecture.md`](doc/architecture.md).
Detailed execution flow (workflows, sequence diagrams, failure paths, coverage):
[`docs/EXECUTION_FLOW.md`](docs/EXECUTION_FLOW.md).

```mermaid
---
config:
  theme: base
---
flowchart LR
 subgraph in["Inputs"]
        RD[("Redis<br>document-jobs stream")]
        PG[("PostgreSQL<br>operation, lease, document state")]
  end
 subgraph pod["DocinParser pod"]
        JOBS["Job adapter<br>IngestionRequested"]
        W["IngestionWorker<br>fencing, barrier"]
        EXT["Extractors<br>PDF, HTML, Markdown, text"]
        OCR["Local OCR<br>pypdfium2 + tesseract"]
        CH["Chunking + passage validation<br>JSONL, manifest digest"]
        IDX["OpenSearch indexer<br>verified bulk"]
  end
 subgraph out["Outputs"]
        OBJ[("MinIO<br>source, passages.jsonl, manifest.json")]
        OS[("OpenSearch<br>passages")]
  end
    RD --> JOBS --> W
    W <-- lease, state --> PG
    W -- read source --> OBJ
    W --> EXT
    EXT --> OCR
    EXT --> CH
    CH -- immutable artifacts --> OBJ
    CH --> IDX --> OS
    W -- publish Ready --> PG
```

## 2. Layout

| Path | Purpose |
|------|---------|
| `src/docinparser/` | Application code (`domain/`, `adapters/`, `app.py`) |
| `src/docinparser/domain/model/` | `source_snapshot`, `web_provenance`, `extraction_manifest`, `document_passage`, `scope` |
| `src/docinparser/domain/ports/driven/` | Ports (extraction, storage, search, ingestion state) |
| `src/docinparser/domain/use_cases/` | `ingestion_worker` |
| `src/docinparser/domain/chunking.py` | Normalisation and passage windows |
| `src/docinparser/adapters/driven/extraction/` | PDF, text, Markdown, HTML extractors and `ocr_adapter` |
| `src/docinparser/adapters/driven/storage/` | Private immutable object store (MinIO) |
| `src/docinparser/adapters/driven/search/` | OpenSearch indexer |
| `src/docinparser/adapters/driving/messaging/` | Redis job intake |
| `doc/` | Architecture diagram and K3s acceptance diagrams (`e2e-k3s-*.md`) |
| `scripts/` | `ci_check.sh` (CI checks), `run_k3s_e2e_test.sh` (K3s acceptance), `clean_k3s_e2e.sh` (cleanup) |
| `tests/unit/` | Isolated tests (`tests/mocks/`), including the HTML extractor |
| `tests/integration/` | Worker tests with in-memory doubles |
| `tests/e2e/` | K3s acceptance: pytest driver, in-pod scenarios (`pod/`), manifests (`k3s/`) |
| `tests/e2e/evidence/phase-4/` | Sanitized transcript of the last acceptance run |

## 3. Setup

Python 3.12+ with [uv](https://docs.astral.sh/uv/). `agent-contracts` is resolved from the
sibling `../docincontracts` repository. OCR needs the `tesseract` binary at runtime (not required
for the tests, which inject a fake runner).

```bash
uv sync --extra dev
```

## 4. Checks and tests

The CI chain runs one script: ruff (lint, then format check), mypy and the unit and integration
tests (`tests/e2e` excluded: it needs a cluster). It stops at the first failure.

```bash
scripts/ci_check.sh
```

Exit codes: 0 success; 1 a check failed; 2 usage; 3 `uv` missing. Equivalent commands:

```bash
uv run --extra dev ruff check src tests
uv run --extra dev ruff format --check src tests
uv run --extra dev mypy src
uv run --extra dev pytest tests/unit tests/integration --ignore=tests/e2e
```

## 5. K3s acceptance (ingestion in a pod)

Runs the real worker in a pod of the image under test on the local K3s cluster, against the shared MinIO
(namespace `storage`, owned by docinmesh) and a real OpenSearch deployed in the namespace `parser` of the docinmesh Istio mesh
(sidecars, strict mTLS, SPIFFE identity `docinparser`; only DocinParser and DocinGW may call MinIO, only DocinParser OpenSearch).
Components: [component diagram](doc/e2e-k3s-components.md); flow:
[sequence diagrams](doc/e2e-k3s-sequences.md).

### 5.1 Running

```bash
export KUBECONFIG=<repo-parent>/docinmesh/environments/local-k3s/.kubeconfig   # script default
scripts/run_k3s_e2e_test.sh [--keep]
```
The script `run_k3s_e2e_test.sh` : 
- mirrors the OpenSearch image, 
- builds the DocinParser image (extra `e2e`, tesseract included), deploys the backends,
- publishes the scenario code as a ConfigMap and 
- runs `tests/e2e/test_ingestion_k3s.py`, which launches one Job per scenario set.

Check the prerequisites below. 

**Prerequisite**: once per cluster (idempotent, shared by every e2e of the repositories): 
- `docinmesh/scripts/prepare_e2e.sh`. It applies the mesh values (`local_k3s.sh deploy`: namespace `parser`, workloads, authorization and network rules) and deploys
the shared MinIO (`deploy_storage.sh`, which creates the secrets `parser/docinparser-minio-credentials` and
`parser/docinparser-e2e-seed-credentials`). 
- **Other prerequisites** the followings packages mus be installed: 
  - `docker`, `kubectl`, `envsubst`, `uv`, the local registry `k3s-local-registry` (port 5000), and the `docincontracts` 1.1.0 wheel. The script fails (code 3) when the shared MinIO or its secrets are missing. 


### 5.2 Expected result

**Expected end**: `17 passed` and `run_k3s_e2e_test: succès`. Cases: text, PDF page locators,
Markdown, inert HTML, scanned PDF through local OCR, rejected sources (protected, corrupt,
oversized), withdrawn document, lost lease, OpenSearch outage then recovery, plus the mesh checks: the
Job pod carries a sidecar and the SPIFFE identity `docinparser`, the backend pods are meshed, another
mesh identity (`app/bff`) and a non-mesh pod (`mesh-probe/outside`) are refused.

### 5.3 Exit codes, options and evidence

Exit codes: 0 success; 1 test failure; 2 usage; 3 missing prerequisite; 4 build or deployment
failure. `--keep` leaves the test resources, DocinParser Job pods included, for inspection (`kubectl -n parser get pods`); the
transcript is `tests/e2e/evidence/phase-4/k3s-ingestion-transcript.jsonl` (override with
`TRANSCRIPT_FILE`, empty disables it). Optional variables: `E2E_NAMESPACE`, `OPENSEARCH_VERSION`,
`OPENSEARCH_IMAGE_SOURCE`, `SKIP_BUILD=1`.

### 5.4 Cleanup

`scripts/clean_k3s_e2e.sh` removes the test resources from the `parser` namespace (Jobs,
OpenSearch, ConfigMap); the namespace, the mesh rules and the shared MinIO (`storage`, with its buckets and secrets) stay (docinmesh). 
- `--images` also removes the local Docker tags of the test (`--shared-images` adds the OpenSearch tag shared with
DocinAgent), 
- `--node` the copies in the K3s node cache (`sudo k3s ctr`), 
- `--dry-run` only lists the actions. The local registry is left untouched (shared, deletion disabled).

### 5.5 Limits of the acceptance

The ingestion state is in memory (no PostgreSQL adapter), jobs are not read from Redis,
OpenSearch runs without its security plugin, and the embedder is a deterministic hash embedder.

## 6. Processing rules

- Limits: `MAX_PDF_PAGES=20`, `MAX_EXTRACTED_CHARACTERS=200000`, `MAX_OCR_PAGE_PIXELS=20000000`,
  `OCR_DPI=150`, 1200-character passages with 150 overlap, indexing batches of 32.
- Encrypted, corrupt, empty, unsupported or over-limit sources fail the document with the matching
  code and publish no artifact.
- HTML is reduced to inert visible text: no script execution, no resource fetching.
- Passages are strict (`extra=forbid`): consecutive ordinals from 0, NFC text with matching
  `text_sha256`, `Page` or `Text` locator, offsets spanning exactly the text.
- A stale lease, withdrawn document or finished operation is ignored; transient dependency errors
  are raised for redelivery.

## 7. Withdrawal and purge

- Worker guard: before each write (passages artifact, manifest, indexing batches, publication) the
  worker renews its lease and re-reads the document; a withdrawal or a changed generation stops it
  with `FENCED` and its index projection is discarded.
- `PurgeDocument` inventories every managed copy, purges what is not absent, then re-inventories.
  Purgers: MinIO (all versions, delete markers and multipart uploads under `documents/{id}/`),
  OpenSearch (all versions, refresh then count), Redis streams plus replica confirmation (`WAIT`),
  temporary files (path confined to its root) and retention sweeps (backups, exports, recovery
  journals). A failed or unreachable check is `Uncertain`, never absent.
- `PurgeScheduler` claims due purges in bounded batches with bounded concurrency, retries with a
  capped exponential backoff pulled before `purge_due_at` when possible, and raises content-free
  alerts (`PurgeFailed`, `PurgeOverdue`). It never changes `purge_due_at`.

## 8. Limits

Implemented (T177): the job intake (`adapters/driving/messaging/job_intake.py`) and the PostgreSQL
adapters of the ingestion state, `PurgeStatePort`, the job scope check and the processed-event
registry (`adapters/driven/persistence/`, migrations applied after those of DocinGW). The intake
verifies the scope kind and identifier against PostgreSQL (a Public event carries the base
identifier in `organisation_id`), rejects a mismatch with an acknowledgement and no side effect,
deduplicates on `event_id` and acknowledges only after the event is durably recorded. The PostgreSQL
tests (`tests/integration/test_job_intake_scope_verification.py`) run only on an approved isolated
server (`DOCINKNOW_T177_PG_TESTS=approved`, `DOCINPARSER_PG_TEST_DSN`); a skip is not evidence.

Implemented (T180): `app.py` is the composition root. At startup it builds, from validated settings,
the PostgreSQL `Database`, the Redis `DocumentJobs`, the MinIO client (`S3ObjectClient`, boto3, versioned
private buckets `<prefix>-<org|public>-<scope_id>` as written by DocinGW), the OpenSearch HTTP client
(index `<prefix>-<org|public>-<scope_id>`, created with the vector mapping before its first write), the
OpenAI-compatible embedding client, the `IngestionWorker`, the purgers, `PurgeScheduler`, the log alert
sink (`PurgeFailed`, `PurgeOverdue`: code, document id and deadline, never content) and the `JobIntake`;
the intake and the purge scheduler then run as background tasks. Startup fails closed: a missing or
invalid setting (`MINIO_*`, `OPENSEARCH_*`, `EMBEDDING_*`, `REDIS_EXPECTED_REPLICAS`,
`TEMPORARY_ARTIFACT_ROOT`, all suffixed `_DOCINPARSER` and without default; the extraction limits keep
the reference defaults of section 6) stops the application before any job is consumed. Tests:
`tests/integration/test_app_composition.py` and `tests/unit/adapters/test_backend_clients.py`.

Not implemented yet: the managed-copy inventory of backups, exports and recovery journals. It is a
deployment approval that is not recorded, so `UnprovenRetentionSweep` reports those copies `Uncertain`:
a purge is never attested complete, is retried and raises `PurgeFailed`/`PurgeOverdue` until an approved
sweep replaces it. The composition has not been run against real MinIO, OpenSearch, Redis or PostgreSQL
services (the K3s acceptance of section 5 still uses an in-memory state and a hash embedder). The
service login role must be a member of `docingw_runtime`.
