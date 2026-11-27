# NLP Doc Agent — Folio

**Folio** is a local document research workspace built around three agent roles:
**Retriever → Analyst → Answer**. Upload documents, ask questions, inspect the
supporting passages, and follow the actual processing steps in the browser.

The backend combines hybrid retrieval, deterministic analysis tools, grounded
answer generation, provider fallback, and verified-answer caching. The frontend
uses Next.js, React, and TypeScript; the backend uses FastAPI and Python.

If you are replacing your local checkout, follow [Backup and restore](#backup-and-restore)
before deleting it. For an empty installation, start with the [Quick start](#quick-start).

## Features

- **Document ingestion:** PDF, DOCX, TXT, and Markdown, with background indexing,
  job status, duplicate-upload detection, reindexing, and deletion.
- **Voice queries:** record a question in the browser and review its transcription
  before submitting it through the same document chat pipeline.
- **Image OCR:** upload PNG, JPEG, and WebP images containing text. The worker
  extracts and indexes the text with source references to the original image.
- **PDF reports:** export a completed answer, analysis results, and citations.
  A report agent chooses typography and layout from optional design instructions.
- **Infrastructure as code:** plan a future AWS host, network, and storage for
  the Compose stack. The Task 6 verifier runs the plan locally with sample inputs.
- **PDF extraction:** scientific text, source locations, structured tables, and
  aligned-layout fallback for partially ruled tables. Adjacent captions stay
  with their tables.
- **Retrieval:** local BGE embeddings plus BM25, Qdrant hybrid search, metadata
  filters, cross-encoder reranking, and context selection within a token budget.
- **Analysis tools:** source-backed calculator, table extraction, document
  comparison, and statistical analysis. Missing evidence drives bounded retrieval
  retries rather than unsupported answers.
- **Grounding:** structured responses, exact source excerpts, citation checks,
  explicit word-limit checks, and a separate LLM grounding review.
- **Live activity:** server-sent events show processing progress, repeated steps,
  provider waits, and the tools actually used. The final answer appears after review.
- **Provider fallback:** Groq models first, then optional OpenRouter models when
  Groq is rate limited. The example configuration uses free OpenRouter routing.
- **Answer caching:** Redis exact matches and guarded Qdrant semantic matches,
  current-source validation, expiration, and duplicate-request coordination.
- **Workspace:** document selection, source excerpts, tool outputs, cache-status
  badges, saved conversations, Markdown export, and light/dark themes.

## Architecture

```mermaid
flowchart TD
    Files[PDF / DOCX / TXT / Markdown / images] --> Worker[Celery ingestion worker]
    Worker --> SQL[(SQLite: documents and chunks)]
    Worker --> Vectors[(Qdrant: document vectors)]
    User[Folio / API client] --> Cache{Verified answer cache}
    Mic[Microphone] --> Transcript[Groq transcription and editable draft]
    Transcript -->|User sends draft| Cache
    Cache -->|valid exact or semantic hit| Reuse[Check current sources and reuse answer]
    Cache -->|miss or bypass| Retriever[Retriever: rewrite, search, rerank]
    Vectors --> Retriever
    Retriever --> Analyst[Analyst: evidence sufficiency and tools]
    Analyst -->|missing evidence| Retriever
    Analyst --> Answer[Answer: draft, citation checks, grounding review]
    Answer -->|approved| Save[Save verified answer in cache]
    Save --> Result[Answer with citations and activity]
    Reuse --> Result
    Result -->|Export a cited answer| Report[Report Agent and ReportLab]
    Report --> PDF[Downloadable PDF]
```

The orchestrator is a bounded Python state machine. Verification is part of the
Answer role, although the activity UI displays it as a separate visible stage.
The grounding review is a separate model call; deterministic citation checks are
not. Three agent roles do not imply a fixed number of model calls.

### Task 5 voice queries, image OCR, and PDF reports

| Feature | Workspace action | FastAPI endpoint |
| --- | --- | --- |
| Voice query | Select the microphone in the composer, record, stop, review the transcript, and send. | `POST /voice/transcribe` accepts multipart `file` and returns `{ "text": "..." }`. Send the transcript to `/chat` or `/chat/stream`. |
| Image OCR | Choose **Add sources**, upload an image, and wait for its status to become **Ready**. Select the image when asking a question about it. | `POST /documents` accepts the image. `GET /jobs/{job_id}` tracks indexing. |
| PDF report | Select **PDF report** below a cited answer, enter a title and optional design instructions, and download. | `POST /reports/pdf` takes a title, design brief, question, answer, sources, and optional tool results. It returns an `application/pdf` attachment. |

The microphone requires browser permission and either localhost or HTTPS. The
browser records up to 45 seconds. FastAPI accepts audio files up to 10 MiB and
sends them to Groq for transcription. `TRANSCRIPTION_MODEL` defaults to
`whisper-large-v3-turbo` and uses the configured `GROQ_API_KEY`.
If the permission prompt is missing, check the site controls beside the
browser address bar and allow microphone access for the workspace. The
microphone button cancels a pending request, and Folio returns to the composer
with guidance after 20 seconds if the browser leaves the request pending.

The worker uses Pillow to read and prepare still PNG, JPEG, and WebP images.
Folio checks the format, dimensions, and frame count before passing the image
to Tesseract. The image limit is 20 million pixels and the default OCR
language is English (`OCR_LANGUAGES=eng`). Install additional Tesseract
language packs in the worker before configuring another language. Source
excerpts identify the origin as **Image text (OCR)**.

The PDF button exports the specific completed, cited answer you select. The
report includes its question, available tool outputs, and cited excerpts. The
report endpoint calls the Report Agent for layout choices after chat. The agent
receives design instructions and content counts and returns settings such as
fonts, colors, page size, margins, columns, and section order. Pydantic validates
the settings and ReportLab renders the PDF. If the design request fails or the
settings are invalid, Folio uses the standard layout and shows a notice.

| Component                  | Responsibility                                                          |
| -------------------------- | ----------------------------------------------------------------------- |
| Next.js frontend           | Browser workspace and same-origin backend proxy                         |
| FastAPI backend            | Chat, retrieval, analysis, verification, cache coordination             |
| Celery worker              | Parsing, cleaning, chunking, embedding, indexing                        |
| SQLite                     | Document metadata, chunks, jobs, and backend conversation records       |
| Qdrant                     | Document vectors and a separate semantic-cache pointer collection       |
| Redis                      | Celery broker/results, exact answer entries, and renewable query leases |
| Groq / optional OpenRouter | Remote language-model inference                                         |

## Quick start

### Prerequisites

- Git and Docker Engine or Docker Desktop with the `docker compose` command.
  On Windows, start Docker Desktop in Linux-container mode.
- Internet access for the initial image, build dependency, and model downloads.
  Chat, transcription, and custom report design also use remote providers.
- A Groq API key. OpenRouter is optional and requires its own key.
- For development outside Docker: Python **3.12**, `uv`, and Node.js **22+**.
- For CUDA: a compatible NVIDIA GPU and Docker GPU support. On Windows, use
  Docker Desktop with the WSL2 backend and a compatible NVIDIA driver.
  [Docker Desktop GPU setup](https://docs.docker.com/desktop/features/gpu/)

### 1. Clone the repository

Run these commands from the parent directory where you want the new checkout.

```powershell
git clone --branch main https://github.com/M7mdNassar/nlp-doc-agent.git
Set-Location .\nlp-doc-agent
```

Use the branch that contains your saved README and any other changes you want
to recover. Use `--branch feature/Task-8-updates` if you saved them there.
Run the remaining Compose commands from the repository root. The explicit
`-f` arguments select the Compose files without loading the development override.

### 2. Restore or create the root environment file

For an existing installation, restore `.env` next to `docker-compose.yml`.
Replace the path below with the location of your backup.

```powershell
Copy-Item -LiteralPath 'C:\path\to\Folio-backup\folio.env' -Destination .env
```

For a new setup, create `.env` as UTF-8 text and replace the Groq placeholder.
On Windows, check that the filename is `.env` before starting Compose. The
backend, worker, and migration service read this file.

```dotenv
GROQ_API_KEY=replace-with-your-groq-key
LLM_MODEL=openai/gpt-oss-120b
LLM_FALLBACK_MODELS=["openai/gpt-oss-20b","qwen/qwen3.8-27b"]

# Optional: tried after all configured Groq models are rate limited.
OPENROUTER_API_KEY=
OPENROUTER_FALLBACK_MODELS=["openrouter/free"]

TRANSCRIPTION_MODEL=whisper-large-v3-turbo
OCR_LANGUAGES=eng

QDRANT_URL=http://qdrant:6333
REDIS_URL=redis://redis:6379/0
DATABASE_URL=sqlite+aiosqlite:///./data/app.db
DATA_DIR=/app/data

EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
RERANKER_MODEL=BAAI/bge-reranker-base
EMBEDDING_BATCH_SIZE=4
RERANKER_BATCH_SIZE=4
LOG_LEVEL=info
```

`GROQ_API_KEY` is the only value you need to supply for the default chat and
voice setup. Keep valid JSON arrays for the fallback lists. To enable the free
OpenRouter fallback, enter an `OPENROUTER_API_KEY` and keep
`OPENROUTER_FALLBACK_MODELS=["openrouter/free"]`. Check model availability and
quotas in your provider account if a restored list stops working.

The database URLs use Compose service names. Keep the SQLite and upload paths
shown above when restoring the standard Docker volumes. Use the original
embedding model to reuse existing vectors. See [cache settings](#verified-answer-caching)
and [backend configuration](backend/src/core/config.py) for other optional values.

Keep provider keys in the backend `.env`. The Docker frontend already has
`BACKEND_URL=http://backend:8000`. For direct Next.js development, copy
[the frontend example](frontend/.env.example) to `frontend/.env.local`.
Keep your keys out of Git and frontend `NEXT_PUBLIC_*` variables.

### 3. Build and start the stack

If restoring a backup, [restore the volumes](#restore-the-docker-volumes)
before the first start. If the volumes survived your cleanup, use the original
Compose project name to reuse them. These commands use `nlp-doc-agent`.

For CPU, omit the device variables or set `EMBEDDING_DEVICE=cpu` and
`RERANKER_DEVICE=cpu` in `.env`.

```powershell
docker compose -p nlp-doc-agent -f docker-compose.yml up -d --build
```

For NVIDIA CUDA, use both Compose files.

```powershell
docker compose -p nlp-doc-agent -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

The GPU override defaults embeddings and reranking to CUDA and shares a model
cache. If an existing `.env` sets `EMBEDDING_DEVICE=cpu` or
`RERANKER_DEVICE=cpu`, remove those overrides or change them to `cuda` to use the
GPU. For limited VRAM, reduce the batch sizes; the GPU worker uses one process.

PDF parsing, BM25, databases, and web services remain on CPU. Groq/OpenRouter
inference runs remotely; local CUDA does not increase their quotas.

### 4. Check the clean start

```powershell
docker compose -p nlp-doc-agent -f docker-compose.yml ps -a
Invoke-RestMethod http://localhost:8000/health
```

For GPU, include `-f docker-compose.gpu.yml` after the base file in Compose
commands. A successful startup shows Qdrant and Redis healthy, backend,
worker, and frontend running, and `migrate` exited with code `0`.

| Service           | Local URL                         |
| ----------------- | --------------------------------- |
| Folio             | <http://localhost:3000>           |
| API documentation | <http://localhost:8000/docs>      |
| Dependency health | <http://localhost:8000/health>    |
| Qdrant dashboard  | <http://localhost:6333/dashboard> |

The migration service upgrades SQLite before the API and worker start. Initial
startup can take longer while local models download and load. Health reports
SQLite, Redis, and Qdrant connectivity; it does not validate LLM credentials or quota.

To check Task 5, upload a PNG containing legible text such as
`Median latency is 18.6 ms.` Wait for **Ready** and select the image. Use the mic
to ask for that value, review the transcript, and send it. The reply should
cite **Image text (OCR)**. Open **PDF report** under that reply and download
the answer and source excerpt. This also checks your Groq key.

When updating an existing installation, run the migration service with the new
backend image before restarting the API and worker. The November 2026 QA fixes
add an ingestion-claim table without rewriting existing records. Keep your
existing data volumes; do not use `down -v`. The Qdrant client is constrained to
`>=1.12,<1.14` for the Compose server version.

If only the frontend needs to be added to an existing backend:

```sh
docker compose -f docker-compose.yml up -d --build --no-deps frontend
```

## Backup and restore

Save backups outside the repository and Docker Desktop before deleting either.
Ordinary container or image removal preserves named volumes. Removing volumes
or resetting Docker Desktop can erase them. A fresh clone restores the tracked
source files. Your credentials, app data, and local-only files need separate
backups.

### Save files Git does not carry

Run `git status --short --untracked-files=all` before deleting the checkout.
Save local commits and edits on the branch you will clone, or copy them outside
the checkout. In particular, save any presentation, study guide, and other
exports under `output/` that you want to keep. Run `git status --short --ignored`
to check for additional ignored files you created.

| Path or pattern | What to keep |
| --- | --- |
| Root `.env` and `frontend/.env.local` | Save your real values privately. Restore the root `.env` for Docker and the frontend file if you use direct development. |
| `/docs/` and `/logs/` | Tracked docs come back with Git. New files under these directories are ignored. Save your own notes and logs separately. |
| `.diagnostics/`, `data/`, `*.db`, and SQLite files | Save needed diagnostic captures or host-side data from runs outside Docker. Diagnostics can contain questions and document excerpts. Back up Docker data separately below. |
| `.venv/`, `node_modules/`, `.next/`, and build/test caches | The normal dependency install and image build recreate these. |
| Terraform `.terraform/`, `*.tfplan`, `*.tfstate*`, deployment `*.tfvars`, and overrides | The provider lock file and `examples/offline.tfvars` come back with Git. Back up any real deployment state and private inputs separately. The offline verifier uses temporary files. |

Keep these exclusions in place. Docker also excludes the root `.env` and
`.diagnostics/` from the build context.
[Git ignore rules](.gitignore) · [Docker build exclusions](.dockerignore) ·
[Terraform ignore rules](infrastructure/terraform/.gitignore)

Keep your original documents if you want to re-upload them into an empty
installation. To retain Folio's visible conversation list and preferences, use
the same browser profile and `http://localhost:3000`. If you also plan to clear
browser site data, export important conversations as Markdown first. Restoring
SQLite brings back backend history. The browser keeps its own conversation list.

### Back up the Docker volumes

Folio stores uploads in `data_uploads`, documents and conversation records in
`data_sqlite`, vectors in `qdrant_data`, and queue and cache data in `redis_data`.
Back up all four together with Folio stopped. Docker can download the GPU
model cache again. If you configured an external database or storage path,
back that up separately.

Keep the commit ID from `git rev-parse HEAD` with your backup. Start with that
version when restoring to keep the application and storage formats aligned.

Run this in PowerShell from the existing checkout with Docker Desktop running.
Set `$folioProject` to the original Compose project name if you used a custom
name. Finish active ingestion jobs before stopping the stack.

```powershell
$ErrorActionPreference = 'Stop'
$folioProject = 'nlp-doc-agent'
$volumeNames = @('data_sqlite', 'data_uploads', 'qdrant_data', 'redis_data')
$backup = Join-Path $env:USERPROFILE ('Folio-backup-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
$archives = (New-Item -ItemType Directory -Path (Join-Path $backup 'volumes') -Force).FullName
Copy-Item -LiteralPath .env -Destination (Join-Path $backup 'folio.env')

foreach ($name in $volumeNames) {
    $volume = '{0}_{1}' -f $folioProject, $name
    docker volume inspect $volume | Out-Null
    if ($LASTEXITCODE -ne 0) { throw "Missing volume: $volume" }
}

docker compose -p $folioProject -f docker-compose.yml stop --timeout 60
if ($LASTEXITCODE -ne 0) { throw 'Could not stop Folio.' }

foreach ($name in $volumeNames) {
    $volume = '{0}_{1}' -f $folioProject, $name
    docker run --rm --network none `
        --mount "type=volume,source=$volume,target=/volume,readonly" `
        --mount "type=bind,source=$archives,target=/backup" `
        --entrypoint /bin/sh redis:7.2-alpine `
        -ec 'tar -czf /backup/$1.tar.gz -C /volume . && tar -tzf /backup/$1.tar.gz >/dev/null' folio-backup $name
    if ($LASTEXITCODE -ne 0) { throw "Backup failed for $volume" }
}

Get-ChildItem -LiteralPath $archives -File | Select-Object Name,Length
Write-Output "Backup location: $backup"
```

Confirm that the backup directory contains `folio.env` and all four archives
before deleting your checkout or volumes. Keep the backup private. It can
contain API keys, uploaded files, and conversations.
[Docker volume backups](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes)

### Restore the Docker volumes

Clone the repo and restore `folio.env` as `.env` as described in the quick start.
Run the following in PowerShell from the new repository root **before starting
Folio**. Set `$backup` to the backup folder printed above. Use the same Compose
project name for creating, restoring, and starting the stack.

```powershell
$ErrorActionPreference = 'Stop'
$backup = 'C:\path\to\Folio-backup'
$folioProject = 'nlp-doc-agent'
$composeFiles = @('-f', 'docker-compose.yml')
# For GPU, uncomment the next line before creating the containers.
# $composeFiles += @('-f', 'docker-compose.gpu.yml')
$volumeNames = @('data_sqlite', 'data_uploads', 'qdrant_data', 'redis_data')
$archives = (Resolve-Path -LiteralPath (Join-Path $backup 'volumes')).Path

$existing = @(docker volume ls --format '{{.Name}}')
if ($LASTEXITCODE -ne 0) { throw 'Could not list Docker volumes.' }

foreach ($name in $volumeNames) {
    $volume = '{0}_{1}' -f $folioProject, $name
    if ($volume -in $existing) { throw "Volume $volume already exists. Check whether the old data survived." }
    if (-not (Test-Path -LiteralPath (Join-Path $archives "$name.tar.gz") -PathType Leaf)) {
        throw "Missing backup: $name.tar.gz"
    }
}

docker compose -p $folioProject @composeFiles create --build
if ($LASTEXITCODE -ne 0) { throw 'Could not build and create the Folio containers.' }

foreach ($name in $volumeNames) {
    $volume = '{0}_{1}' -f $folioProject, $name
    docker volume inspect $volume | Out-Null
    if ($LASTEXITCODE -ne 0) { throw "Missing volume: $volume" }
    docker run --rm --network none `
        --mount "type=volume,source=$volume,target=/volume" `
        --mount "type=bind,source=$archives,target=/backup,readonly" `
        --entrypoint /bin/sh redis:7.2-alpine `
        -ec 'tar -xzf /backup/$1.tar.gz -C /volume' folio-restore $name
    if ($LASTEXITCODE -ne 0) { throw "Restore failed for $volume" }
}

docker compose -p $folioProject @composeFiles up -d
if ($LASTEXITCODE -ne 0) { throw 'Could not start the restored Folio stack.' }
```

Check health, open the restored documents, and ask a question about one of them.
Cached answers keep their original expiry times. If the old volumes are already
present, use [the normal startup command](#3-build-and-start-the-stack) with
their original project name. To start with an empty workspace, skip the volume
restore and re-upload your documents.

## Using Folio

1. Upload a supported document. The default maximum is **50 MiB per file**.
2. Wait for indexing to finish. New documents cannot be queried before they are ready.
3. Choose the documents to search, or use the default scope. An explicit empty
   selection never silently expands to all documents.
4. Ask a question. Filenames and supported page/chapter/section constraints can
   narrow the request further; they cannot widen an explicit document selection.
5. Follow the live activity, then inspect citations, source excerpts, tool results,
   and cache status on the completed response.

Standalone questions avoid an unnecessary LLM rewrite. Follow-ups use bounded
conversation history to resolve context. The backend supports up to three
retrieval rounds and three answer/review attempts. Invalid structured output has
bounded correction attempts; source validation is not relaxed during correction.
If another retrieval round returns the same selected chunks, the backend stops
instead of asking the Analyst to evaluate identical evidence again.

The Analyst decides whether evidence is sufficient and executes deterministic
tools when needed. The Answer Agent selects source excerpt IDs; the backend
copies their quotes verbatim. A separate review checks factual support, retained
qualifications, and unsupported additions before an answer is accepted.
The reviewer also receives the question and checks the requested metric, subject,
comparison, constraints, and output format.

Numeric tools preserve complete signed, grouped, and scientific-notation source
numbers and use bounded Decimal arithmetic. Corrupt table grids and ambiguous
selected column names are rejected. The permanent tool suite includes the
adversarial cases from [the tool audit](TOOLS_AUDIT_2026-11-14.md).

Reindexing keeps the current published document available while new chunks and
vectors are prepared. New SQL chunks become visible together after vector staging
succeeds; a failed replacement keeps the previous working index. One ingestion
claim per document prevents concurrent reindex requests from queuing duplicates.

Conversation messages are persisted in SQLite, while the browser stores the
workspace's conversation list and UI state. Browser history is not synchronized
between devices; the backend currently has no conversation-list endpoint.
If simultaneous questions try to save the same conversation, one receives
`CONVERSATION_CHANGED` (HTTP 409). Retrying loads the latest history rather than
overwriting the other turn.

## Verified-answer caching

Lookup order is **exact cache → eligible semantic cache → normal processing**.
Only successful, reviewed answers are stored. Errors and insufficient-evidence
responses are not cached as successful answers.

| Badge / `cache.status`                | Meaning                                                     |
| ------------------------------------- | ----------------------------------------------------------- |
| Cache miss / `miss`                   | No reusable answer was found; normal processing ran.        |
| Cache hit · Exact / `exact_hit`       | A verified answer matched the question and request scope.   |
| Cache hit · Semantic / `semantic_hit` | A guarded paraphrase matched an approved answer.            |
| Cache bypassed / `bypass`             | Caching was disabled or unavailable; normal processing ran. |

Exact keys preserve case, punctuation, and internal whitespace, trimming only the
outside of the question. Scope includes effective filters, the bounded history,
the corpus fingerprint, and backend/model version information.

Semantic matching is deliberately narrow. For standalone questions beginning with
`What is`, `What are`, `Explain`, `Describe`, `Define`, or `Tell me about`, the
remaining ordered, case-sensitive subject and constraints must match after removing final
question/period punctuation. Quoted or multiline requests are ineligible, and
requests with conversation history use exact matching only. Eligible candidates
also require cosine similarity of at least **0.94**. Arbitrary similar wording is
not sufficient, and many valid paraphrases intentionally miss.

For example, after a verified answer has been cached for:

```text
What is scaled dot-product attention?
```

this request is eligible for semantic reuse:

```text
Explain scaled dot-product attention.
```

Use fresh conversations, the same document selection, and unchanged documents
when testing. Changing `median latency` to `P95 latency` requests a different fact
and must not reuse the old answer merely because most words are identical.

Redis holds the answer; the separate `verified_answers_v1` Qdrant collection holds
embeddings and lookup pointers. Hits check current source metadata/quotes and
reuse the original grounding approval without a fresh LLM review. Consequently,
an answer-cache hit makes **zero model-provider requests**. Provider-reported
`cached_input_tokens` is a different mechanism and does not prove an answer hit.

The backend also retains up to 128 exact query embeddings in process memory for
the current model instance. A semantic-cache miss can reuse that vector during
normal retrieval. This avoids duplicate local inference; it does not reuse an
answer or skip verification, and it does not change the answer-cache badge.
Changing the query text produces a separate embedding entry. The search component
is warmed during startup and reused across requests; database sessions and
conversation state remain specific to each request.

Document additions, changes, deletions, and reindexing invalidate old scopes.
Invalidated entries become unreachable and expire by TTL; they are not all erased
immediately. Identical concurrent requests share a renewable Redis lease. If the
wait budget expires, `ANSWER_IN_PROGRESS` prevents a duplicate generation.

| Setting                             | Default | Purpose                                                                  |
| ----------------------------------- | ------- | ------------------------------------------------------------------------ |
| `ANSWER_CACHE_ENABLED`              | `true`  | Enable answer caching.                                                   |
| `ANSWER_CACHE_SEMANTIC_ENABLED`     | `true`  | Enable guarded semantic lookup after exact misses.                       |
| `ANSWER_CACHE_TTL_SECONDS`          | `86400` | Entry lifetime, in seconds.                                              |
| `ANSWER_CACHE_SIMILARITY_THRESHOLD` | `0.94`  | Minimum eligible semantic similarity.                                    |
| `ANSWER_CACHE_WAIT_SECONDS`         | `300`   | Maximum wait for an identical in-flight request.                         |
| `ANSWER_CACHE_VERSION`              | `1`     | Increment to invalidate approvals after an external policy/model change. |

## Provider fallback and live responses

Each logical model call tries the Groq primary, then `LLM_FALLBACK_MODELS`, then
`OPENROUTER_FALLBACK_MODELS` when configured with a key. Rate limits and known
cooldowns advance the chain. A token-limit-truncated completion is discarded and
can try a configured alternative. One bounded cooldown recovery may revisit
earlier rate-limited models, without replaying the provider that truncated or
increasing its token budget. A second truncation stops recovery. Authentication,
configuration, refusal and other invalid-output errors do not switch providers.
OpenRouter completion calls have a 60-second wall-clock limit, including response
body waits. A timed-out call uses the same bounded alternative-model recovery
instead of being replayed by the transport retry loop. The overall question
deadline and grounding requirements still apply.

Retrieved document excerpts and answer drafts are sent to the selected provider
for analysis, generation, and review. Local embeddings and CUDA support do not
make the complete application offline.

For normal generation, exhaustion can trigger one bounded cooldown wait and one
retry pass for the current call. `LLM_FALLBACK_MAX_WAIT_SECONDS` defaults to **60**
seconds shared across the question's planned waits; `0` disables that wait.
Unknown resets, excessive delays, and repeated exhaustion surface as provider
errors. A failed provider call is not presented as missing document evidence.

`QUESTION_TIMEOUT_SECONDS` defaults to **180** (allowed range: 1–600) and bounds
the question use case, including cache waits and provider work. Expiry returns
`QUESTION_TIMEOUT` (HTTP 504). Incomplete/empty provider output returns
`LLM_OUTPUT_INVALID`; malformed answer/review output returns
`ANSWER_OUTPUT_INVALID` (HTTP 503). These are distinct from a valid negative
evidence verdict. Incomplete output is not retried as a transport failure.

`openrouter/free` selects an available free model; selection, quality and quotas
can vary. Adding paid model IDs can incur charges. The same citation and grounding
checks apply regardless of provider. See [provider and CUDA details](docs/gpu-and-model-fallback.md).

Structured agent calls request JSON-object output from OpenRouter. For a stage
budget of at least 1,024 tokens, the request allows up to that budget for reasoning
and an equal amount of additional response headroom. The provider's total output
ceiling is therefore twice the stage budget. Actual usage and the wire ceiling
remain visible in diagnostics. Groq budgets and plain-text rewriting retain their
existing behavior; truncated output is still rejected. This can increase the
maximum tokens used by a fallback call while avoiding reasoning-only completions.

Folio uses `POST /chat/stream`. Its SSE events carry real `progress`, followed by
`result` or `error`. This streams activity, not unreviewed answer tokens. An HTTP
200 stream can still contain an error event. Disconnecting cancels pending work,
although a save that already completed cannot be undone by cancellation.

## API

| Method | Path                          | Purpose                                               |
| ------ | ----------------------------- | ----------------------------------------------------- |
| GET    | `/health`                     | Dependency health                                     |
| GET    | `/documents`                  | List documents and indexing status                    |
| POST   | `/documents`                  | Upload a file as multipart field `file`               |
| POST   | `/documents/{doc_id}/reindex` | Reindex the existing upload                           |
| DELETE | `/documents/{doc_id}`         | Delete the document and its indexed content           |
| GET    | `/jobs/{job_id}`              | Poll ingestion status and errors                      |
| POST   | `/chat`                       | Return a complete JSON response                       |
| POST   | `/chat/stream`                | Stream processing activity and the final result/error |
| POST   | `/voice/transcribe`           | Accept microphone audio and return an editable transcript |
| POST   | `/reports/pdf`                | Render a PDF from an answer, citations, and available tool results |

Chat accepts `message`, optional `conversation_id`, and optional `filters`.
Filters support document IDs/name, `page`/`pages`, chapter, `section`/`sections`,
author, date, and file type. For example, `{"pages":[2,3],"sections":["4","5"]}`
searches either listed page and either listed section, intersected with the other
filters. Natural questions also support numbered lists and bounded ranges such
as "pages 2 and 3" or "sections 4–5". Lists/ranges are limited to 50 values;
conflicting constraints and explicit empty lists never expand the search scope.
Omit `conversation_id` for a fresh conversation.

Example in PowerShell, after uploading and indexing `attention.pdf`:

```powershell
$doc = (Invoke-RestMethod http://localhost:8000/documents).items |
    Where-Object name -eq "attention.pdf"
if (-not $doc) { throw "Upload and index attention.pdf first." }

$body = @{
    message = "What is scaled dot-product attention?"
    filters = @{ doc_ids = @($doc.id) }
} | ConvertTo-Json -Depth 5

$reply = Invoke-RestMethod http://localhost:8000/chat `
    -Method Post -ContentType "application/json" -Body $body
$reply.cache
$reply.usage | Select-Object llm_calls, provider_requests, total_tokens
```

Repeating this request can produce an exact hit. The response includes the answer,
source excerpts, tool outputs, conversation ID, activity, tools used, cache status,
question ID, and current-request usage. Provider usage may be incomplete; inspect
`usage_complete` rather than assuming missing usage is zero.

## Development and checks

Backend, from `backend/`:

```sh
uv sync --frozen --all-extras
uv run --no-sync ruff check .
uv run --no-sync mypy src
uv run --no-sync pytest -q
```

Frontend, from `frontend/` with Node.js 22+:

```sh
npm ci
npm run lint
npm run typecheck
npm run build
npx playwright install --with-deps chromium
npm test
```

On Windows, use `npm.cmd` and `npx.cmd` if PowerShell blocks the `.ps1` wrappers.
Run `npm run dev` for local frontend development; set server-only `BACKEND_URL`
in `frontend/.env.local` if the backend is not at `http://127.0.0.1:8000`.

The automated suites use isolated databases/vector stores and mocked model/API
responses. They cover ingestion, filters, tools, grounding failures, cache scopes,
invalidation, concurrency, streaming, persistence, mobile layout, and accessibility.
They do not require real provider keys. Live provider checks are separate and use
provider quota; the synthetic [backend smoke script](infrastructure/scripts/smoke_backend.py)
avoids reading the application's documents or modifying its database.

## Task 6 infrastructure plan

The [Terraform project](infrastructure/terraform/README.md) plans a future AWS
deployment for the Folio Compose stack. It defines one Linux EC2 instance,
networking with SSH restricted to one administrator IP, and encrypted OS and
data disks. The demo uses fictional inputs and requires no AWS account.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\infrastructure\terraform\verify.ps1
```

The script runs `terraform init`, `terraform validate`, and `terraform plan`.
Look for `Plan: 13 to add, 0 to change, 0 to destroy.` Initialization downloads
the public tooling. The plan runs with networking disabled and stops before
provisioning.

## Operations and diagnostics

Recreate containers after `.env` changes; a plain restart does not reload their
environment. To update an existing GPU installation's application services:

```sh
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build --no-deps backend worker frontend
```

Use the base Compose file alone for a CPU installation. Named volumes retain
uploads, SQLite, Qdrant, Redis data and, with the GPU override, downloaded models.
Do not use `docker compose down -v` or `make reset` for a normal update: they remove
persistent volumes. Parser/embedding changes may require reindexing affected
documents; frontend, cache, provider-routing, or device-only changes do not.

Use the same Compose file arguments used at startup when inspecting services:

```sh
docker compose -f docker-compose.yml -f docker-compose.gpu.yml logs --tail=100 backend worker
```

Normal logs record question IDs, stages, model/provider usage, waits and validation
categories without raw prompts or document text. Opt-in question captures include
source excerpts and replies and are stored under Git-ignored `.diagnostics/`.

The [PowerShell attention diagnostic](infrastructure/scripts/diagnose-attention.ps1)
uses the existing indexed `attention.pdf`, pauses/restores the backend for GPU
memory, and makes real provider calls without saving a conversation. It calls the
orchestrator directly, so it does not exercise answer-cache lookup. See the
[diagnostic guide](docs/question-diagnostic.md) and [usage/logging reference](docs/observability.md).

## Limitations

- This is a local, single-user application. Authentication and production tenant
  isolation are not implemented; backend documents are shared by the installation.
- OCR runs on uploaded still images. Add searchable text to image-only PDFs
  before uploading them.
- Aligned-layout tables preserve evidence but do not claim a reliable numeric cell
  grid; automatic column statistics require structured rows and columns.
- Grounding review is model-based and can be wrong. A valid citation alone does
  not prove that every claim follows from it.
- Semantic-cache guards intentionally favor misses. There is no separate Redis
  embedding-result cache, and the current corpus fingerprint scans SQL content;
  a larger deployment should use transactional corpus revisions.
- DOCX/TXT/Markdown citations use native block/line locations. The source drawer
  shows excerpts, not an original-document preview.
- Document deletion removes database/index records and attempts to remove the
  uploaded file; a filesystem removal failure is logged.
- Reindexing retains retired/staged vector points but excludes them from search
  using the published SQL chunk IDs. Full document deletion removes its vectors;
  automatic garbage collection of retired points is not implemented.
- Provider/model availability and quotas can prevent completion despite fallback.

See [cache design](docs/decisions/caching.md),
[historical Task-7 implementation notes](docs/task7-implementation.md), and the
[configuration source](backend/src/core/config.py) for further detail.
