# Central Operating Layer -- Organisational Memory and Knowledge System

An organisational memory system. It ingests a company's Slack messages, email and uploaded documents, extracts structured facts from them with an LLM, scores each fact with a critic before storing it, and makes the result queryable in plain English with the source cited.

The design question behind it is what a system has to do before an extracted fact can be treated as organisational knowledge rather than as model output. Extraction alone is not enough, so the pipeline routes uncertain and contradictory facts to a human instead of storing them.

Single-tenant by design. Each deployment runs its own database, its own graph store and its own process, with no shared infrastructure between organisations.

---

## Architecture Overview

```
Data Sources (Slack, Gmail, CSV, Documents)
        │
        ▼
  Pre-filter (noise removal)
        │
        ▼
  Extractor (LLM)
        │
        ▼
  Critic Agent (confidence scoring)
        │
   ┌────┴────┐
   │         │
score ≥ 0.7  0.5–0.69       < 0.5
   │         │               │
Auto-approve  Human queue   Auto-reject
   │
   ▼
Three-layer memory:
  ├── Episodic  (PostgreSQL + pgvector)  — semantic search
  ├── Semantic  (Kuzu graph DB)          — entity relationships
  └── Procedural (BusinessProfile)       — org-level config & rules
```

---

## Evaluation

Extraction quality was iterated against a hand-labelled set of 150 Slack messages, improving precision from 79% to 88%.

That figure is a **development-set number**. The same 150 messages drove every prompt and threshold change, there is no held-out split, and the labels were written by one person. It is evidence that the iteration worked on the cases it was tuned on, and it is not an estimate of performance on a new corpus.

The repo carries the machinery for ongoing evaluation, which is separate from the above:

- `models/golden_evals.py` stores question and answer pairs per org with scores.
- `services/evaluator.py` runs them.
- `POST /context/evals/{org_id}` adds a pair, `POST /context/evals/{org_id}/run` runs the set.
- `_run_all_evals` runs monthly against every org.

Recall and the critic's own calibration are unmeasured. The critic decides what enters memory, so whether its confidence scores are calibrated is the measurement that matters most and it has not been made.

## Confidence thresholds

The two routing thresholds are the most consequential numbers in the system.

| Score | Route |
|---|---|
| ≥ 0.7 | auto-approve, store |
| 0.5 to 0.69 | human review queue |
| < 0.5 | auto-reject, logged |

TODO: state where 0.7 and 0.5 came from. If they were chosen against the 150-message set, say so, because that is the same development-set problem as above. If they were chosen by judgement, say that instead. They are currently presented as given, and a reader will ask.

Per-entity-type overrides live in `BusinessProfile.approval_rules`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| API | FastAPI |
| Database | PostgreSQL + pgvector extension |
| Graph DB | Kuzu (embedded, per-org) |
| ORM | SQLAlchemy |
| Pipeline orchestration | LangGraph |
| AI model (chat, agent) | gpt-4o via OpenAI-compatible API |
| AI model (extraction, critic, briefing) | gpt-4o-mini |
| Embeddings | text-embedding-ada-002, 1536 dimensions |
| Scheduler | APScheduler |
| Slack integration | Slack Bot Token + Nango OAuth |
| Gmail integration | Google OAuth 2.0 (BYOK) |
| Email inbound | Mailgun BCC webhook |
| Frontend | Vanilla JS dashboard (single HTML file) |
| Production supervisor | systemd |
| Monitoring | UptimeRobot (external ping) + internal dead man's switch |

---

## Directory Structure

```
private_operating_layer/
├── api/
│   ├── main.py                  # FastAPI app, scheduler, /health endpoint
│   └── routes/
│       ├── agent.py             # POST /agent/run
│       ├── auth.py              # POST /auth/register, /auth/login
│       ├── chat.py              # POST /chat/ask
│       ├── context.py           # GET /context/{org_id}, evals, pending queue
│       ├── email.py             # POST /email/inbound (Mailgun webhook)
│       ├── ingest.py            # Memory CRUD, approval queue, briefing
│       ├── integrations.py      # Slack, Gmail, CSV, document upload, status
│       └── onboarding.py        # POST /onboarding/create, briefing focus
│
├── ingestion/
│   ├── pipeline.py              # LangGraph pipeline: extract → critic → store
│   ├── extractor.py             # LLM extraction — entities + relationships
│   ├── critic.py                # Confidence scoring per entity
│   ├── pre_filter.py            # Noise removal before LLM call
│   ├── raw_indexer.py           # Stores raw source before processing
│   └── parsers/
│       ├── router.py            # Routes uploaded files to correct parser
│       ├── pdf_parser.py
│       ├── docx_parser.py
│       └── excel_parser.py
│
├── agent/
│   ├── runner.py                # LangGraph agent: load_memory → check_limits → execute
│   ├── tools.py                 # search_memory_tool, draft_content_tool, flag_contradiction_tool
│   └── limits.py                # Belief-based action guardrails
│
├── services/
│   ├── briefing.py              # Daily briefing generation, cached
│   ├── chat.py                  # Chat with memory retrieval + citation
│   ├── compile_context.py       # Assembles full context snapshot for an org
│   ├── heartbeat.py             # Dead man's switch — beat() and check_all()
│   ├── embeddings.py            # OpenAI text-embedding-ada-002
│   ├── evaluator.py             # Golden eval runner
│   ├── graph.py                 # Kuzu read/write — entity nodes + relationships
│   ├── slack_backfill.py        # Historical Slack ingestion
│   ├── slack_fetcher.py         # Live Slack message fetching
│   ├── slack_health.py          # Slack connection health check
│   ├── gmail_fetcher.py         # Gmail OAuth token refresh + email fetch
│   ├── backfill_processor.py    # Batch processor for backfill queue
│   ├── token_tracker.py         # Per-org token usage tracking + budget cap
│   ├── csv_import.py            # CSV → entity pipeline
│   ├── entity_mapper.py         # HubSpot-specific field mapping
│   └── nango.py                 # Nango OAuth helper (Slack)
│
├── models/
│   ├── business_profile.py      # Org config, procedural memory, briefing focus
│   ├── entities.py              # Core memory table (pgvector embeddings)
│   ├── pending_entities.py      # Human review queue
│   ├── sources.py               # Raw ingested content
│   ├── session_logs.py          # Chat logs, briefings, pipeline events
│   ├── token_usage.py           # Monthly token counters per org
│   ├── golden_evals.py          # Q&A eval pairs + scores
│   ├── oauth_integrations.py    # Gmail OAuth tokens per org
│   ├── process_heartbeat.py     # Dead man's switch — process last-seen timestamps
│   ├── channel_memberships.py   # Slack channel membership cache
│   └── users.py                 # Auth — email/password per org
│
├── core/
│   ├── config.py                # Pydantic settings — reads from .env
│   └── database.py              # SQLAlchemy engine + session factory
│
├── scripts/
│   └── watchdog.py              # Standalone dead man's switch checker (systemd timer)
│
├── deploy/
│   ├── earlyecho-watchdog.service
│   └── earlyecho-watchdog.timer
│
└── static/
    └── index.html               # Dashboard
```

---

## Three-Layer Memory System

### 1. Episodic Memory — PostgreSQL + pgvector
Stores every verified fact as a vector embedding. Queried via cosine similarity search.

Table: `entities`
- `entity_type`: Belief, Decision, Process, Client, Project, Person
- `content`: the fact in plain text
- `embedding`: 1536-dimension vector (text-embedding-ada-002)
- `status`: active | superseded
- `superseded_by_id`: points to the newer entity if this one has been replaced

### 2. Semantic Memory — Kuzu (graph)
Stores relationships between entities. One Kuzu database per org, stored at `kuzu_data/{org_id}/`.

Example: `TechFlow (Client) —[works_with]→ Alice (Person)`

Used when the chat agent needs to understand connections, not just facts.

### 3. Procedural Memory — BusinessProfile
Org-level configuration stored in PostgreSQL.
- `team_members`: JSON array of people, roles, expertise
- `workflows`: JSON array of named processes
- `approval_rules`: per-entity-type confidence thresholds
- `briefing_focus`: client-defined instructions for the morning briefing
- `slack_workspace_domain`: used to construct Slack permalink URLs

---

## Ingestion Pipeline (LangGraph)

Every piece of content, whether a Slack message, an email, a CSV row or an uploaded document, goes through the same three-node pipeline.

### Node 1: Extract
Calls the fast model with the raw content. Returns a list of structured entities (type, name, content) and relationships (from, to, type).

### Node 2: Critic
For each entity, calls the fast model again to score confidence from 0.0 to 1.0 and verify the extraction makes sense in context. Routing is by the thresholds above.

### Node 3: Store
For auto-approved entities:
1. Deduplication check. If the same name and type already exists as active, skip.
2. Generate embedding and store in `entities`.
3. Write entity node to Kuzu.
4. Run contradiction check against existing memory. If a conflict is found, surface it as a reviewable item in the pending queue.

Pending entities are written to `pending_entities` with `review_type="standard"`. Contradictions use `review_type="contradiction"`.

Queue cap: if the pending queue reaches 20 items, the pipeline pauses and logs a warning.

---

## Agent (LangGraph)

The agent acts only on verified memory and is blocked by active company beliefs.

**Node 1, Load Memory.** Searches pgvector for relevant facts. If no memory is found, it blocks immediately, because the agent cannot act without verified context.

**Node 2, Check Limits.** Reads active Beliefs from memory. If the requested task conflicts with a stored belief, the action is blocked with an explanation.

**Node 3, Execute.** Runs the task. `draft` drafts content using memory context, `flag` checks for contradictions in the provided statement.

---

## Background Jobs (APScheduler)

All jobs run inside the FastAPI process. Each calls `beat()` on completion so the dead man's switch can track it.

| Job | Schedule | What it does |
|---|---|---|
| `run_daily_ingestion` | Daily 7:00am | Fetches last 24h of Slack messages per org, 5-min gap between orgs |
| `run_daily_briefings` | Daily 8:00am | Generates and caches morning briefing per org |
| `run_micro_batch` | Every 30 min | Fetches last 30 min of Slack messages |
| `_process_backfill_batch` | Every 2 min | Processes queued historical Slack backfill sources |
| `_run_all_evals` | 1st of month, 6:00am | Runs golden evals against all orgs |
| `_run_all_health_checks` | Daily 6:30am | Checks Slack connection health per org |

---

## Dead Man's Switch

Every background job calls `services/heartbeat.beat(process_name)` on completion, writing a timestamp to `process_heartbeats`.

`scripts/watchdog.py` runs every 5 minutes via systemd timer, calls `check_all()`, and alerts if any process has not reported within 1.5 times its expected interval.

`/health` returns live heartbeat status for all processes alongside database connectivity. This is what UptimeRobot watches from outside.

To add real alerting, fill in `alert()` in `scripts/watchdog.py` with a Slack webhook or Mailgun call.

---

## API Endpoints

### Auth
| Method | Path | Description |
|---|---|---|
| POST | `/auth/register` | Create user + org in one step |
| POST | `/auth/login` | Returns org_id on success |

### Memory
| Method | Path | Description |
|---|---|---|
| POST | `/memory/ingest` | Manually add content to memory |
| GET | `/memory/list/{org_id}` | List entities (supports `entity_type`, `limit`, `offset`) |
| GET | `/memory/briefing/{org_id}` | Load cached daily briefing |
| GET | `/memory/contradictions/{org_id}` | List contradiction flags |
| POST | `/memory/queue/{id}/approve` | Approve a pending item |
| DELETE | `/memory/queue/{id}/reject` | Reject a pending item |
| POST | `/memory/queue/bulk-approve/{org_id}` | Approve all pending items |
| DELETE | `/memory/queue/bulk-reject/{org_id}` | Reject all pending items |

### Chat & Agent
| Method | Path | Description |
|---|---|---|
| POST | `/chat/ask` | Ask a question, returns answer with cited source |
| POST | `/agent/run` | Run an agent task (draft / flag) |

### Context & Evals
| Method | Path | Description |
|---|---|---|
| GET | `/context/{org_id}` | Full context snapshot |
| GET | `/context/usage/{org_id}` | Token usage summary |
| GET | `/context/pending/{org_id}` | Pending queue items |
| POST | `/context/evals/{org_id}` | Add a golden eval pair |
| POST | `/context/evals/{org_id}/run` | Run evals manually |
| GET | `/context/entities/{org_id}` | List entities (with status filter) |
| POST | `/context/entities/{org_id}/supersede` | Mark entity as superseded |

### Integrations
| Method | Path | Description |
|---|---|---|
| POST | `/integrations/slack/backfill` | Trigger Slack historical backfill |
| GET | `/integrations/slack/health/{org_id}` | Check Slack connection |
| GET | `/integrations/slack/backfill/status/{org_id}` | Backfill progress |
| POST | `/integrations/csv/import` | Upload and ingest CSV |
| POST | `/integrations/document/upload` | Upload PDF, DOCX, or XLSX |
| POST | `/integrations/gmail/credentials/{org_id}` | Save Gmail OAuth credentials |
| GET | `/integrations/gmail/connect/{org_id}` | Start Gmail OAuth flow |
| GET | `/integrations/gmail/callback` | Gmail OAuth callback |
| POST | `/integrations/gmail/backfill/{org_id}` | Ingest Gmail history |
| GET | `/integrations/status/{org_id}` | Gmail, last sync, memory count, queue size |

### Onboarding
| Method | Path | Description |
|---|---|---|
| POST | `/onboarding/create` | Create an org (used internally by /auth/register) |
| GET | `/onboarding/briefing-focus/{org_id}` | Get current briefing focus |
| PATCH | `/onboarding/briefing-focus/{org_id}` | Update briefing focus |

### Health
| Method | Path | Description |
|---|---|---|
| GET | `/health` | DB connectivity + per-process heartbeat status |

---

## Environment Variables (.env)

```env
# Database
DATABASE_URL=postgresql+psycopg2://localhost/earlyecho

# AI (OpenAI-compatible)
AI_API_KEY=your_key
AI_BASE_URL=https://api.openai.com/v1
AI_MODEL=gpt-4o
AI_MODEL_FAST=gpt-4o-mini

# Slack
SLACK_BOT_TOKEN=xoxb-...
NANGO_SECRET_KEY=...

# Gmail inbound (Mailgun)
MAILGUN_SIGNING_KEY=...
MAILGUN_DOMAIN=inbound.yourdomain.com

# App
APP_NAME=EarlyEcho
DEBUG=false
```

---

## Local Setup

```bash
# 1. Clone and create virtual environment
python -m venv venv
source venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create .env from the template above

# 4. Create the database
createdb earlyecho

# 5. Enable pgvector extension
psql earlyecho -c "CREATE EXTENSION IF NOT EXISTS vector;"

# 6. Start the server (tables are auto-created on startup)
uvicorn api.main:app --reload

# 7. Open the dashboard at http://localhost:8000
```

### Adding a column to an existing table

`Base.metadata.create_all()` only creates tables that do not exist yet. For a column added to an existing table, run the `ALTER TABLE` manually:

```bash
psql postgresql://localhost/earlyecho -c \
  "ALTER TABLE table_name ADD COLUMN IF NOT EXISTS column_name TYPE;"
```

---

## Deployment

Each deployment runs on its own host with:

- FastAPI under systemd, auto-restart on crash
- nginx as reverse proxy, HTTPS via certbot
- systemd timer for the watchdog, every 5 minutes
- UptimeRobot watching `/health` from outside

See `deploy/` for the systemd unit files.

---

## Known limitations

Accepted deliberately, not forgotten.

- **The critic's calibration is unmeasured.** It decides what enters memory, and nothing checks whether a 0.72 is meaningfully different from a 0.68. The thresholds that depend on those scores are therefore unvalidated too.
- **Extraction precision is a development-set number.** The same 150 messages drove every change, there is no held-out split, and recall was never measured.
- **Anything below 0.5 is rejected silently.** Nothing surfaces what was dropped, so a systematic extraction failure on a whole class of content would be invisible.
- **Deduplication is exact name and type matching.** Two phrasings of the same fact are stored as two facts.
- **The contradiction check is unspecified.** The pipeline runs one and routes conflicts to review, and the README does not say what counts as a contradiction, which means neither does the spec.
- **The queue cap stops the pipeline.** At 20 pending items ingestion pauses, so a slow reviewer halts intake rather than degrading it.
- **No migrations.** Schema changes on existing tables are manual `ALTER TABLE`, which does not survive more than one deployment.
- **Single annotator.** The 150 labels, the eval pairs and the error analysis are all one person's.

## Planned

- Alembic migrations, replacing manual ALTER TABLE
- Docker and a centralised control panel
- Native integrations for Linear, Jira and Notion
- Meeting transcript ingestion
- Managed API keys, removing the BYOK requirement
