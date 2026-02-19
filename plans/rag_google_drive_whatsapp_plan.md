# RAG System: Google Drive Knowledge Base via WhatsApp — Implementation Plan

**Plan Version:** 1.0.0
**Estimated Atomic Actions:** 318
**Last Updated:** 2026-02-18

---

## Required Reading

- **Primary:** `documentation/general_rag_google_drive_whatsapp_documentation.md`
- **Guidelines:** `documentation/general_plan_crafting_guidelines.md`

---

## Plan Development Status

### Development Passes

| Pass | Focus | Status |
|------|-------|--------|
| Pass 1: Skeleton | Structure + compound actions | Complete |
| Pass 2: Atomicity | Single-verb, single-location actions | Complete |
| Pass 3: Detail Enrichment | Algorithms, rationales, code stubs | Complete |
| Pass 4: Verification | Verification commands | Complete |

### Current State
- **Current Pass:** Complete — Ready for Implementation
- **Next Pass:** N/A
- **Blocking Issues:** None

### Pass Completion Criteria

**Pass 1 (Skeleton):**
- [x] All phases present
- [x] Each objective has success criteria
- [x] Dependencies mapped

**Pass 2 (Atomicity):**
- [x] Every action single verb
- [x] Every action single location
- [x] No compound "and" actions

**Pass 3 (Detail Enrichment):**
- [x] Every new file has boilerplate
- [x] Complex actions have rationale
- [x] Dependencies have prerequisites

**Pass 4 (Verification):**
- [x] 50%+ actions have verification
- [x] Phase checklists complete

---

## Compliance Checklist

- [ ] All file paths are absolute from project root
- [ ] All code snippets are syntactically valid
- [ ] Every objective has 5+ atomic actions
- [ ] Zero instances of "implement", "build", "create" without specifics
- [ ] No forbidden phrases from guidelines Section 9

---

## Phase 0: Pre-Implementation

### 0.1: Environment and Dependency Verification
- **Objective:** Confirm all required tools, services, and credentials are accessible before any code is written.
- **Success Criteria:** All API keys present in `.env`, Qdrant reachable, Python interpreter verified, all pip packages install without error.
- **Dependencies:** None
- **Estimated Actions:** 26
- **Rationale:** Failing fast on missing credentials or unavailable services prevents wasted implementation effort. All five external APIs must be reachable before any code is written — a missing key discovered during Phase III would require re-running large portions of ingestion.
- **Presumption:** Target machine is Ubuntu 22.04 LTS with internet access; VPS has been provisioned prior to this phase.

- **Checklist:**
    - [ ] **Verify Python runtime**: Run `python3 --version` on the target VPS and confirm output is `Python 3.11.x` or higher
        - **Rationale:** `match` statements and `X | Y` union types used throughout require 3.10+; 3.11 chosen for performance improvements to the interpreter.
        - **Verification:** `python3 --version` → expected output starts with `Python 3.11`
    - [ ] **Create `src/` directory**: Run `mkdir -p src/ingestion src/query src/jobs src/webhook src/utils` at the project root
        - **Implementation (bash):**
          ```bash
          mkdir -p src/ingestion src/query src/jobs src/webhook src/utils
          ```
        - **Verification:** `ls src/` → output includes `ingestion  jobs  query  utils  webhook`
    - [ ] **Create `tests/` directory**: Run `mkdir -p tests` at the project root
        - **Verification:** `test -d tests && echo exists`
    - [ ] **Create `scripts/` directory**: Run `mkdir -p scripts` at the project root
        - **Verification:** `test -d scripts && echo exists`
    - [ ] **Create `docs/` directory**: Run `mkdir -p docs` at the project root
    - [ ] **Create `data/` directory**: Run `mkdir -p data` at the project root
        - **Rationale:** `data/` holds `metadata.db`; separating it from source makes it easy to exclude from git and to back up independently.
    - [ ] **Create `.env.example`**: Write file at `.env.example` with all 28 configuration variable names from documentation Section 12 plus `DB_PATH`, `PORT`, `GOOGLE_SERVICE_ACCOUNT_JSON`, `SYSTEM_ENABLED`, `LOG_MAX_BYTES`, `LOG_BACKUP_COUNT`, `METRICS_PORT`, `OTLP_ENDPOINT`
        - **Implementation (text):**
          ```bash
          # .env.example — copy to .env and fill in values
          SYNC_INTERVAL_MINUTES=60
          WATCHED_FOLDER_IDS=1abc...,2def...
          OPENAI_API_KEY=sk-...
          OPENAI_EMBEDDING_MODEL=text-embedding-3-small
          OPENAI_CHAT_MODEL=gpt-4
          QDRANT_URL=http://localhost:6333
          QDRANT_COLLECTION=knowledge_base
          RETRIEVAL_TOP_K=5
          RETRIEVAL_SIMILARITY_THRESHOLD=0.75
          MEM0_API_KEY=m0-...
          SESSION_MEMORY_TURNS=5
          SESSION_RESET_CRON=0 0 * * *
          ALLOWLIST_PHONE_NUMBERS=+1234567890,+0987654321
          WHATSAPP_TOKEN=EAAx...
          WHATSAPP_PHONE_NUMBER_ID=123456789
          WHATSAPP_VERIFY_TOKEN=my-verify-token
          WHATSAPP_APP_SECRET=abc123...
          ALERT_WEBHOOK_URL=https://hooks.slack.com/services/...
          SUPPORT_CONTACT=support@example.com
          INTENT_CLASSIFIER_CONTEXT=We sell home appliances...
          FALLBACK_MESSAGE=I don't have information about that. For further help, please contact our support team.
          GOOGLE_SERVICE_ACCOUNT_JSON=/etc/secrets/service_account.json
          DB_PATH=./data/metadata.db
          PORT=8000
          SYSTEM_ENABLED=true
          LOG_MAX_BYTES=104857600
          LOG_BACKUP_COUNT=5
          METRICS_PORT=9090
          OTLP_ENDPOINT=http://localhost:4317
          ```
    - [ ] **Copy `.env.example` to `.env`**: Run `cp .env.example .env` at the project root
    - [ ] **Populate `GOOGLE_SERVICE_ACCOUNT_JSON`** in `.env` with the path to the service account key JSON file
    - [ ] **Populate `OPENAI_API_KEY`** in `.env` with the OpenAI API key
    - [ ] **Populate `QDRANT_URL`** in `.env` with the Qdrant instance URL (e.g., `http://localhost:6333`)
    - [ ] **Populate `MEM0_API_KEY`** in `.env` with the mem0.ai API key
    - [ ] **Populate `WHATSAPP_TOKEN`** in `.env` with the Meta WhatsApp bearer token
    - [ ] **Populate `WHATSAPP_PHONE_NUMBER_ID`** in `.env` with the Meta phone number ID
    - [ ] **Populate `WHATSAPP_VERIFY_TOKEN`** in `.env` with the chosen webhook verification token string
    - [ ] **Populate `WHATSAPP_APP_SECRET`** in `.env` with the Meta app secret for HMAC verification
    - [ ] **Populate `ALLOWLIST_PHONE_NUMBERS`** in `.env` with at least one E.164 phone number for testing
    - [ ] **Verify Google service account access**:
        - **Implementation (bash):**
          ```bash
          python3 -c "
          from google.oauth2 import service_account
          creds = service_account.Credentials.from_service_account_file(
              '$GOOGLE_SERVICE_ACCOUNT_JSON',
              scopes=['https://www.googleapis.com/auth/drive.readonly']
          )
          print('ok')
          "
          ```
        - **Expected output:** `ok`
    - [ ] **Verify OpenAI API key**:
        - **Implementation (bash):**
          ```bash
          python3 -c "
          from openai import OpenAI
          c = OpenAI(api_key='$OPENAI_API_KEY')
          r = c.embeddings.create(input='test', model='text-embedding-3-small')
          print('ok, dims:', len(r.data[0].embedding))
          "
          ```
        - **Expected output:** `ok, dims: 1536`
    - [ ] **Verify Qdrant reachability**: Run `curl -s $QDRANT_URL/healthz` and confirm HTTP 200 response
    - [ ] **Verify mem0.ai API key**:
        - **Implementation (bash):**
          ```bash
          python3 -c "from mem0 import MemoryClient; c = MemoryClient(api_key='$MEM0_API_KEY'); print('ok')"
          ```
        - **Expected output:** `ok`
    - [ ] **Verify Meta API token**:
        - **Implementation (bash):**
          ```bash
          curl -s -H "Authorization: Bearer $WHATSAPP_TOKEN" \
            "https://graph.facebook.com/v19.0/$WHATSAPP_PHONE_NUMBER_ID"
          ```
        - **Expected output:** JSON object containing `"id"` field matching `WHATSAPP_PHONE_NUMBER_ID`
    - [ ] **Create `requirements.txt`**: Write file at `requirements.txt` with all packages listed with `==` pinned versions
        - **Verification:** `test -f requirements.txt && echo exists`
        - **Implementation (text):**
          ```text
          # requirements.txt
          flask==3.1.0
          google-auth==2.38.0
          google-api-python-client==2.161.0
          openai==1.65.0
          qdrant-client==1.13.3
          mem0ai==0.1.49
          requests==2.32.3
          apscheduler==3.11.0
          python-dotenv==1.0.1
          python-json-logger==3.2.1
          prometheus-client==0.21.1
          opentelemetry-sdk==1.30.0
          opentelemetry-exporter-otlp==1.30.0
          pytest==8.3.5
          pytest-cov==6.0.0
          ```
        - **Rationale:** All versions pinned to `==` for reproducible builds. Ranges (`>=`) are explicitly avoided because silent upgrades can break API contracts (e.g., OpenAI SDK breaking changes between minor versions).
    - [ ] **Create Python virtual environment**: Run `python3 -m venv venv` at the project root
        - **Verification:** `test -f venv/bin/python && echo exists`
    - [ ] **Install packages from `requirements.txt`**: Run `venv/bin/pip install -r requirements.txt` and confirm zero errors
        - **Verification:** `venv/bin/pip check` → expected output `No broken requirements`
    - [ ] **Add `SYSTEM_ENABLED`** to `.env.example` with example value `true`
        - **Rationale:** A kill-switch flag allows disabling the bot without stopping the process — useful during maintenance windows or incident response without disrupting the scheduler.

### 0.2: Qdrant Collection Initialization
- **Objective:** Create and verify the Qdrant vector collection with the correct vector dimension before ingestion begins.
- **Success Criteria:** Collection `knowledge_base` exists in Qdrant with 1536-dimensional vectors (matching `text-embedding-3-small`) and cosine distance metric.
- **Dependencies:** 0.1 (Qdrant reachable, packages installed)
- **Estimated Actions:** 8
- **Rationale:** The collection must exist before any upsert calls; the vector dimension (1536) must match the embedding model output exactly or Qdrant will reject all inserts. Running this as a separate idempotent script means it is safe to re-run on redeploys.
- **Assumption:** Vector dimension is 1536, matching `text-embedding-3-small`. If `OPENAI_EMBEDDING_MODEL` is changed to `text-embedding-3-large`, dimension must be updated to 3072 here.

<details>
<summary><strong>Boilerplate stub — `scripts/init_qdrant.py`</strong></summary>

```python
# scripts/init_qdrant.py
"""One-shot script: create the Qdrant vector collection if it does not exist."""

import os
from dotenv import load_dotenv
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams
from qdrant_client.http.exceptions import UnexpectedResponse

load_dotenv()

VECTOR_SIZE = 1536  # matches text-embedding-3-small

def main() -> None:
    # Implementation stub
    pass

if __name__ == "__main__":
    main()
```

</details>

- **Checklist:**
    - [ ] **Create `scripts/init_qdrant.py`**: Write new file at `scripts/init_qdrant.py` using the boilerplate stub above
    - [ ] **Add `qdrant_client` import** to `scripts/init_qdrant.py`: Add `from qdrant_client import QdrantClient` at line 1
        - **Prerequisite:** `qdrant-client==1.13.3` present in `requirements.txt` (Section 0.1)
    - [ ] **Add `models` import** to `scripts/init_qdrant.py`: Add `from qdrant_client.models import Distance, VectorParams` at line 2
    - [ ] **Add `os` import** to `scripts/init_qdrant.py`: Add `import os` at line 3
    - [ ] **Add client instantiation** to `scripts/init_qdrant.py`: Add `client = QdrantClient(url=os.environ["QDRANT_URL"])` in the `main()` body
        - **Implementation (Python):**
          ```python
          client = QdrantClient(url=os.environ["QDRANT_URL"])
          collection_name = os.environ["QDRANT_COLLECTION"]
          ```
    - [ ] **Add collection existence check** to `scripts/init_qdrant.py`: Wrap `client.get_collection(collection_name)` in try/except `UnexpectedResponse`; print `"already exists"` and return on success
        - **Algorithm:**
          1. Call `client.get_collection(collection_name)`
          2. If it returns without error, the collection exists — print confirmation and return
          3. If `UnexpectedResponse` raised (404), proceed to creation
        - **Implementation (Python):**
          ```python
          try:
              client.get_collection(collection_name)
              print(f"Collection '{collection_name}' already exists.")
              return
          except UnexpectedResponse:
              pass  # collection does not exist — create it
          ```
    - [ ] **Add collection creation call** to `scripts/init_qdrant.py`: Call `client.create_collection(...)` in the except branch
        - **Implementation (Python):**
          ```python
          client.create_collection(
              collection_name=collection_name,
              vectors_config=VectorParams(size=VECTOR_SIZE, distance=Distance.COSINE),
          )
          ```
    - [ ] **Add confirmation print** to `scripts/init_qdrant.py`: Print `f"Collection '{collection_name}' ready (1536 dims, cosine)"` after creation
        - **Verification:** `venv/bin/python scripts/init_qdrant.py` → output contains `ready (1536 dims, cosine)`

### Phase 0 Verification Checklist

```bash
# 1. Python version ≥ 3.11
python3 --version

# 2. All package directories created
ls src/ tests/ scripts/ docs/ data/

# 3. No broken package requirements
venv/bin/pip check

# 4. All required env vars present in .env (check none are empty)
grep -E "^(OPENAI_API_KEY|QDRANT_URL|MEM0_API_KEY|WHATSAPP_TOKEN|GOOGLE_SERVICE_ACCOUNT_JSON)=" .env \
  | grep -v "=$"  # each line must have a value after =

# 5. Qdrant collection exists with correct config
curl -s "$QDRANT_URL/collections/$QDRANT_COLLECTION" | python3 -c \
  "import sys, json; d=json.load(sys.stdin); \
   assert d['result']['config']['params']['vectors']['size'] == 1536, 'wrong dimension'; \
   print('collection OK')"
```

---

## Phase I: Database Layer

### 1.1: Sync Metadata Store
- **Objective:** Create a local SQLite database to persist per-file `modifiedTime` and the global last-sync timestamp, enabling delta sync.
- **Success Criteria:** `metadata.db` created with `sync_state` and `file_records` tables; `last_sync_timestamp` row initialised to epoch-0 string; all CRUD functions importable.
- **Dependencies:** 0.1 (project directories exist, packages installed)
- **Estimated Actions:** 30
- **Rationale:** SQLite is chosen over a hosted database because this metadata is local operational state with no concurrency requirements — the sync job runs as a single background thread. A file-based store eliminates an external dependency and survives VPS reboots without additional setup.
- **Assumption:** `DB_PATH` points to `./data/metadata.db`. The `data/` directory must exist before `initialize_db` is called (created in Phase 0.1).
- **Assumption:** `sqlite3.connect()` creates the file if absent, so no explicit file-creation step is needed.

<details>
<summary><strong>Boilerplate stub — `src/metadata_store.py`</strong></summary>

```python
# src/metadata_store.py
"""SQLite-backed store for Drive sync metadata and per-file modification records."""

import sqlite3
import os
from datetime import timezone

EPOCH_ZERO = "1970-01-01T00:00:00Z"


def get_connection() -> sqlite3.Connection:
    """Open a connection to the metadata SQLite database."""
    # Implementation stub
    pass


def initialize_db() -> None:
    """Create sync_state and file_records tables if they do not exist."""
    # Implementation stub
    pass


def get_last_sync_timestamp() -> str:
    """Return the ISO 8601 timestamp of the last successful sync, or epoch-0."""
    # Implementation stub
    pass


def set_last_sync_timestamp(timestamp: str) -> None:
    """Upsert the last successful sync timestamp."""
    # Implementation stub
    pass


def get_file_record(document_id: str) -> dict | None:
    """Return the stored record for a Drive file, or None if not tracked."""
    # Implementation stub
    pass


def upsert_file_record(
    document_id: str,
    modified_time: str,
    document_title: str,
    drive_url: str,
    last_indexed: str,
) -> None:
    """Insert or replace a Drive file record."""
    # Implementation stub
    pass


def delete_file_record(document_id: str) -> None:
    """Remove the record for a deleted Drive file."""
    # Implementation stub
    pass


def get_all_document_ids() -> list[str]:
    """Return all currently tracked document IDs."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/metadata_store.py`**: Write new file at `src/metadata_store.py` using the boilerplate stub above
        - **Verification:** `test -f src/metadata_store.py && echo exists`
    - [ ] **Add `sqlite3` import** to `src/metadata_store.py`: Add `import sqlite3` at line 1
    - [ ] **Add `os` import** to `src/metadata_store.py`: Add `import os` at line 2
    - [ ] **Add `get_connection` function signature** to `src/metadata_store.py`: Add `def get_connection() -> sqlite3.Connection:`
        - **Implementation (Python):**
          ```python
          def get_connection() -> sqlite3.Connection:
              return sqlite3.connect(os.environ["DB_PATH"])
          ```
    - [ ] **Add `get_connection` body** to `src/metadata_store.py`: Add `return sqlite3.connect(os.environ["DB_PATH"])` inside `get_connection`
    - [ ] **Add `initialize_db` function signature** to `src/metadata_store.py`: Add `def initialize_db() -> None:`
        - **Verification:** `grep "def initialize_db" src/metadata_store.py`
    - [ ] **Add `sync_state` table CREATE statement** to `initialize_db`:
        - **Implementation (Python):**
          ```python
          conn.execute(
              "CREATE TABLE IF NOT EXISTS sync_state (key TEXT PRIMARY KEY, value TEXT)"
          )
          ```
    - [ ] **Add `file_records` table CREATE statement** to `initialize_db`:
        - **Implementation (Python):**
          ```python
          conn.execute(
              "CREATE TABLE IF NOT EXISTS file_records "
              "(document_id TEXT PRIMARY KEY, modified_time TEXT, "
              "document_title TEXT, drive_url TEXT, last_indexed TEXT)"
          )
          ```
    - [ ] **Add `connection.commit()` call** after both CREATE statements in `initialize_db`
    - [ ] **Add `get_last_sync_timestamp` function signature** to `src/metadata_store.py`: Add `def get_last_sync_timestamp() -> str:`
    - [ ] **Add SELECT query** in `get_last_sync_timestamp`: Query `SELECT value FROM sync_state WHERE key = 'last_sync'`
    - [ ] **Add epoch-0 default return** in `get_last_sync_timestamp`: Return `"1970-01-01T00:00:00Z"` if row is absent
    - [ ] **Add `set_last_sync_timestamp` function signature** to `src/metadata_store.py`: Add `def set_last_sync_timestamp(timestamp: str) -> None:`
    - [ ] **Add UPSERT statement** in `set_last_sync_timestamp`: Execute `INSERT OR REPLACE INTO sync_state (key, value) VALUES ('last_sync', ?)`
    - [ ] **Add `connection.commit()` call** after UPSERT in `set_last_sync_timestamp`
    - [ ] **Add `get_file_record` function signature** to `src/metadata_store.py`: Add `def get_file_record(document_id: str) -> dict | None:`
    - [ ] **Add SELECT query** in `get_file_record`: Query `SELECT document_id, modified_time, document_title, drive_url, last_indexed FROM file_records WHERE document_id = ?`
    - [ ] **Add `None` return** in `get_file_record` when row is absent
    - [ ] **Add dict construction return** in `get_file_record` when row is found, mapping column names to values
    - [ ] **Add `upsert_file_record` function signature** to `src/metadata_store.py`: Add `def upsert_file_record(document_id: str, modified_time: str, document_title: str, drive_url: str, last_indexed: str) -> None:`
    - [ ] **Add INSERT OR REPLACE statement** in `upsert_file_record`: Execute with all five parameter values
        - **Implementation (Python):**
          ```python
          conn.execute(
              "INSERT OR REPLACE INTO file_records "
              "(document_id, modified_time, document_title, drive_url, last_indexed) "
              "VALUES (?, ?, ?, ?, ?)",
              (document_id, modified_time, document_title, drive_url, last_indexed),
          )
          conn.commit()
          ```
        - **Rationale:** `INSERT OR REPLACE` (SQLite's UPSERT shorthand) replaces the entire row atomically. Used instead of `INSERT ... ON CONFLICT DO UPDATE` for brevity on SQLite.
    - [ ] **Add `connection.commit()` call** after INSERT OR REPLACE in `upsert_file_record`
    - [ ] **Add `delete_file_record` function signature** to `src/metadata_store.py`: Add `def delete_file_record(document_id: str) -> None:`
    - [ ] **Add DELETE statement** in `delete_file_record`:
        - **Implementation (Python):**
          ```python
          conn.execute("DELETE FROM file_records WHERE document_id = ?", (document_id,))
          conn.commit()
          ```
    - [ ] **Add `connection.commit()` call** after DELETE in `delete_file_record`
    - [ ] **Add `get_all_document_ids` function signature** to `src/metadata_store.py`: Add `def get_all_document_ids() -> list[str]:`
    - [ ] **Add SELECT query** in `get_all_document_ids`: Query `SELECT document_id FROM file_records`
    - [ ] **Add list return** in `get_all_document_ids`: Return `[row[0] for row in cursor.fetchall()]`
        - **Rationale:** Used during delta sync to compute the set of deleted files by diffing Drive IDs against all stored IDs.
    - [ ] **Create `scripts/init_db.py`**: Write new file at `scripts/init_db.py`
        - **Verification:** `test -f scripts/init_db.py && echo exists`
        - **Implementation (Python):**
          ```python
          # scripts/init_db.py
          """One-shot script: initialise the SQLite metadata database."""
          import os
          from dotenv import load_dotenv
          load_dotenv()
          from src.metadata_store import initialize_db

          def main() -> None:
              initialize_db()
              print(f"DB initialised at {os.environ['DB_PATH']}")

          if __name__ == "__main__":
              main()
          ```
        - **Prerequisite:** `src/metadata_store.py` complete (this section)
    - [ ] **Add confirmation print** to `scripts/init_db.py`: Print `"DB initialised at {os.environ['DB_PATH']}"` after `initialize_db()` returns
        - **Verification:** `DB_PATH=./data/test_meta.db venv/bin/python scripts/init_db.py` → output contains `DB initialised at`

### Phase I Verification Checklist

```bash
# 1. Module syntax valid
venv/bin/python -m py_compile src/metadata_store.py && echo "syntax OK"

# 2. All eight functions defined
grep -E "^def " src/metadata_store.py | wc -l
# expected: 8

# 3. Both tables created after running init_db
DB_PATH=./data/test_meta.db venv/bin/python scripts/init_db.py
sqlite3 ./data/test_meta.db ".tables"
# expected output contains: file_records  sync_state

# 4. Epoch-0 default returned before any sync
DB_PATH=./data/test_meta.db venv/bin/python -c \
  "import src.metadata_store as m; print(m.get_last_sync_timestamp())"
# expected: 1970-01-01T00:00:00Z

# 5. Upsert + retrieval round-trip
DB_PATH=./data/test_meta.db venv/bin/python -c "
import src.metadata_store as m
m.upsert_file_record('doc1','2026-01-01T00:00:00Z','Test','https://x.com','2026-01-01T01:00:00Z')
r = m.get_file_record('doc1')
assert r['document_id'] == 'doc1'
print('round-trip OK')
"
```

---

## Phase II: Type Definitions and Contracts

### 2.1: Configuration Types
- **Objective:** Define a typed configuration dataclass that maps all environment variables to Python-typed fields, with validation on startup.
- **Success Criteria:** `AppConfig` dataclass loads all 28 env vars; missing required vars raise `ConfigError` with the variable name; `load_config()` returns a populated `AppConfig` instance.
- **Dependencies:** 0.1 (.env populated, packages installed)
- **Estimated Actions:** 38
- **Rationale:** Centralising all config in one typed object makes it easy to pass to any function as a single argument and allows type-checkers to catch missing field references at development time rather than at runtime.
- **Assumption:** `python-dotenv` is used to load `.env` at startup in `src/main.py` before `load_config()` is called. `src/config.py` itself does not call `load_dotenv()`.

<details>
<summary><strong>Boilerplate stub — `src/config.py`</strong></summary>

```python
# src/config.py
"""Application configuration — loaded once at startup from environment variables."""

import os
from dataclasses import dataclass


class ConfigError(Exception):
    """Raised when a required environment variable is missing."""
    pass


def _require(key: str) -> str:
    """Return env var value or raise ConfigError if absent."""
    # Implementation stub
    pass


@dataclass
class AppConfig:
    sync_interval_minutes: int
    watched_folder_ids: list[str]
    openai_api_key: str
    openai_embedding_model: str
    openai_chat_model: str
    qdrant_url: str
    qdrant_collection: str
    retrieval_top_k: int
    retrieval_similarity_threshold: float
    mem0_api_key: str
    session_memory_turns: int
    session_reset_cron: str
    allowlist_phone_numbers: list[str]
    whatsapp_token: str
    whatsapp_phone_number_id: str
    whatsapp_verify_token: str
    whatsapp_app_secret: str
    alert_webhook_url: str
    support_contact: str
    intent_classifier_context: str
    fallback_message: str
    google_service_account_json: str
    db_path: str
    port: int
    system_enabled: bool
    log_max_bytes: int
    log_backup_count: int
    metrics_port: int
    otlp_endpoint: str


def load_config() -> AppConfig:
    """Read all environment variables and return a validated AppConfig."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/config.py`**: Write new file at `src/config.py` using the boilerplate stub above
        - **Verification:** `test -f src/config.py && echo exists`
    - [ ] **Add `dataclasses` import** to `src/config.py`: Add `from dataclasses import dataclass` at line 1
    - [ ] **Add `os` import** to `src/config.py`: Add `import os` at line 2
    - [ ] **Add `ConfigError` class definition** to `src/config.py`: Add `class ConfigError(Exception): pass`
    - [ ] **Add `_require` helper function** to `src/config.py`:
        - **Implementation (Python):**
          ```python
          def _require(key: str) -> str:
              val = os.environ.get(key)
              if val is None:
                  raise ConfigError(f"Missing required env var: {key}")
              return val
          ```
    - [ ] **Add `@dataclass` decorator** above `AppConfig` class in `src/config.py`
    - [ ] **Add `AppConfig` class definition** to `src/config.py`: Add `class AppConfig:`
    - [ ] **Add `sync_interval_minutes: int` field** to `AppConfig`
    - [ ] **Add `watched_folder_ids: list[str]` field** to `AppConfig`
    - [ ] **Add `openai_api_key: str` field** to `AppConfig`
    - [ ] **Add `openai_embedding_model: str` field** to `AppConfig`
    - [ ] **Add `openai_chat_model: str` field** to `AppConfig`
    - [ ] **Add `qdrant_url: str` field** to `AppConfig`
    - [ ] **Add `qdrant_collection: str` field** to `AppConfig`
    - [ ] **Add `retrieval_top_k: int` field** to `AppConfig`
    - [ ] **Add `retrieval_similarity_threshold: float` field** to `AppConfig`
    - [ ] **Add `mem0_api_key: str` field** to `AppConfig`
    - [ ] **Add `session_memory_turns: int` field** to `AppConfig`
    - [ ] **Add `session_reset_cron: str` field** to `AppConfig`
    - [ ] **Add `allowlist_phone_numbers: list[str]` field** to `AppConfig`
    - [ ] **Add `whatsapp_token: str` field** to `AppConfig`
    - [ ] **Add `whatsapp_phone_number_id: str` field** to `AppConfig`
    - [ ] **Add `whatsapp_verify_token: str` field** to `AppConfig`
    - [ ] **Add `whatsapp_app_secret: str` field** to `AppConfig`
    - [ ] **Add `alert_webhook_url: str` field** to `AppConfig`
    - [ ] **Add `support_contact: str` field** to `AppConfig`
    - [ ] **Add `intent_classifier_context: str` field** to `AppConfig`
    - [ ] **Add `fallback_message: str` field** to `AppConfig`
    - [ ] **Add `google_service_account_json: str` field** to `AppConfig`
    - [ ] **Add `db_path: str` field** to `AppConfig`
    - [ ] **Add `port: int` field** to `AppConfig`
    - [ ] **Add `system_enabled: bool` field** to `AppConfig`
    - [ ] **Add `log_max_bytes: int` field** to `AppConfig`
    - [ ] **Add `log_backup_count: int` field** to `AppConfig`
    - [ ] **Add `metrics_port: int` field** to `AppConfig`
    - [ ] **Add `otlp_endpoint: str` field** to `AppConfig`
    - [ ] **Add `load_config` function signature** to `src/config.py`: Add `def load_config() -> AppConfig:`
        - **Verification:** `grep "def load_config" src/config.py`
    - [ ] **Add `AppConfig` construction** inside `load_config`:
        - **Algorithm:**
          1. For each required field, call `_require("VAR_NAME")` and cast to the correct Python type
          2. For list fields (`watched_folder_ids`, `allowlist_phone_numbers`), split the string value on `","` and strip whitespace from each element
          3. For `system_enabled`, compare the string value to `"true"` (case-insensitive)
          4. Return the constructed `AppConfig` instance
        - **Implementation (Python):**
          ```python
          def load_config() -> AppConfig:
              return AppConfig(
                  sync_interval_minutes=int(_require("SYNC_INTERVAL_MINUTES")),
                  watched_folder_ids=[f.strip() for f in _require("WATCHED_FOLDER_IDS").split(",")],
                  openai_api_key=_require("OPENAI_API_KEY"),
                  openai_embedding_model=_require("OPENAI_EMBEDDING_MODEL"),
                  openai_chat_model=_require("OPENAI_CHAT_MODEL"),
                  qdrant_url=_require("QDRANT_URL"),
                  qdrant_collection=_require("QDRANT_COLLECTION"),
                  retrieval_top_k=int(_require("RETRIEVAL_TOP_K")),
                  retrieval_similarity_threshold=float(_require("RETRIEVAL_SIMILARITY_THRESHOLD")),
                  mem0_api_key=_require("MEM0_API_KEY"),
                  session_memory_turns=int(_require("SESSION_MEMORY_TURNS")),
                  session_reset_cron=_require("SESSION_RESET_CRON"),
                  allowlist_phone_numbers=[p.strip() for p in _require("ALLOWLIST_PHONE_NUMBERS").split(",")],
                  whatsapp_token=_require("WHATSAPP_TOKEN"),
                  whatsapp_phone_number_id=_require("WHATSAPP_PHONE_NUMBER_ID"),
                  whatsapp_verify_token=_require("WHATSAPP_VERIFY_TOKEN"),
                  whatsapp_app_secret=_require("WHATSAPP_APP_SECRET"),
                  alert_webhook_url=_require("ALERT_WEBHOOK_URL"),
                  support_contact=_require("SUPPORT_CONTACT"),
                  intent_classifier_context=_require("INTENT_CLASSIFIER_CONTEXT"),
                  fallback_message=_require("FALLBACK_MESSAGE"),
                  google_service_account_json=_require("GOOGLE_SERVICE_ACCOUNT_JSON"),
                  db_path=_require("DB_PATH"),
                  port=int(os.environ.get("PORT", "8000")),
                  system_enabled=os.environ.get("SYSTEM_ENABLED", "true").lower() == "true",
                  log_max_bytes=int(os.environ.get("LOG_MAX_BYTES", "104857600")),
                  log_backup_count=int(os.environ.get("LOG_BACKUP_COUNT", "5")),
                  metrics_port=int(os.environ.get("METRICS_PORT", "9090")),
                  otlp_endpoint=os.environ.get("OTLP_ENDPOINT", "http://localhost:4317"),
              )
          ```

### 2.2: Domain Data Types
- **Objective:** Define typed dataclasses for all data structures passed between pipeline stages.
- **Success Criteria:** All dataclasses importable from `src.types`; each field has a type annotation; `IntentLabel` enum has exactly two members.
- **Dependencies:** None
- **Estimated Actions:** 40
- **Rationale:** Explicit dataclasses make inter-stage contracts machine-checkable and self-documenting. Using `str, Enum` for `IntentLabel` means JSON serialisation produces the string value directly without extra conversion.
- **Assumption:** `field(default_factory=list)` is used for `session_history` on `QueryContext` so each instance gets its own list rather than sharing a mutable default.

<details>
<summary><strong>Boilerplate stub — `src/types.py`</strong></summary>

```python
# src/types.py
"""Shared data types used across all pipeline stages."""

from dataclasses import dataclass, field
from enum import Enum


@dataclass
class DriveFileRecord:
    document_id: str
    document_title: str
    drive_url: str
    modified_time: str  # ISO 8601


@dataclass
class TextChunk:
    document_id: str
    document_title: str
    drive_url: str
    chunk_index: int
    text: str


@dataclass
class RetrievedChunk:
    document_id: str
    document_title: str
    drive_url: str
    text: str
    similarity_score: float


class IntentLabel(str, Enum):
    PRODUCT_QUESTION = "product_question"
    OTHER = "other"


@dataclass
class ClassificationResult:
    label: IntentLabel
    reason: str


@dataclass
class SessionMessage:
    role: str   # "user" or "assistant"
    content: str


@dataclass
class QueryContext:
    phone_number: str
    message_text: str
    session_history: list[SessionMessage] = field(default_factory=list)


@dataclass
class GenerationResult:
    answer_text: str
    source_document_title: str
    source_drive_url: str


@dataclass
class InteractionLog:
    timestamp: str
    phone_number_hash: str
    intent: str
    top_document_id: str
    similarity_score: float
    latency_ms: int
    answer_length: int
    model_used: str
```

</details>

- **Checklist:**
    - [ ] **Create `src/types.py`**: Write new file at `src/types.py` using the boilerplate stub above
        - **Verification:** `test -f src/types.py && echo exists`
    - [ ] **Add `dataclasses` import** to `src/types.py`: Add `from dataclasses import dataclass` at line 1
    - [ ] **Add `enum` import** to `src/types.py`: Add `from enum import Enum` at line 2
    - [ ] **Add `@dataclass` decorator** above `DriveFileRecord` in `src/types.py`
    - [ ] **Add `DriveFileRecord` class definition** to `src/types.py`: Add `class DriveFileRecord:`
    - [ ] **Add `document_id: str` field** to `DriveFileRecord`
    - [ ] **Add `document_title: str` field** to `DriveFileRecord`
    - [ ] **Add `drive_url: str` field** to `DriveFileRecord`
    - [ ] **Add `modified_time: str` field** to `DriveFileRecord`
    - [ ] **Add `@dataclass` decorator** above `TextChunk` in `src/types.py`
    - [ ] **Add `TextChunk` class definition** to `src/types.py`: Add `class TextChunk:`
    - [ ] **Add `document_id: str` field** to `TextChunk`
    - [ ] **Add `document_title: str` field** to `TextChunk`
    - [ ] **Add `drive_url: str` field** to `TextChunk`
    - [ ] **Add `chunk_index: int` field** to `TextChunk`
    - [ ] **Add `text: str` field** to `TextChunk`
    - [ ] **Add `@dataclass` decorator** above `RetrievedChunk` in `src/types.py`
    - [ ] **Add `RetrievedChunk` class definition** to `src/types.py`: Add `class RetrievedChunk:`
    - [ ] **Add `document_id: str` field** to `RetrievedChunk`
    - [ ] **Add `document_title: str` field** to `RetrievedChunk`
    - [ ] **Add `drive_url: str` field** to `RetrievedChunk`
    - [ ] **Add `text: str` field** to `RetrievedChunk`
    - [ ] **Add `similarity_score: float` field** to `RetrievedChunk`
    - [ ] **Add `IntentLabel` class definition** to `src/types.py`: Add `class IntentLabel(str, Enum):`
    - [ ] **Add `PRODUCT_QUESTION` member** to `IntentLabel`: Add `PRODUCT_QUESTION = "product_question"`
    - [ ] **Add `OTHER` member** to `IntentLabel`: Add `OTHER = "other"`
    - [ ] **Add `@dataclass` decorator** above `ClassificationResult` in `src/types.py`
    - [ ] **Add `ClassificationResult` class definition** to `src/types.py`: Add `class ClassificationResult:`
    - [ ] **Add `label: IntentLabel` field** to `ClassificationResult`
    - [ ] **Add `reason: str` field** to `ClassificationResult`
    - [ ] **Add `@dataclass` decorator** above `SessionMessage` in `src/types.py`
    - [ ] **Add `SessionMessage` class definition** to `src/types.py`: Add `class SessionMessage:`
    - [ ] **Add `role: str` field** to `SessionMessage` (accepted values: `"user"`, `"assistant"`)
    - [ ] **Add `content: str` field** to `SessionMessage`
    - [ ] **Add `@dataclass` decorator** above `QueryContext` in `src/types.py`
    - [ ] **Add `QueryContext` class definition** to `src/types.py`: Add `class QueryContext:`
    - [ ] **Add `phone_number: str` field** to `QueryContext`
    - [ ] **Add `message_text: str` field** to `QueryContext`
    - [ ] **Add `session_history: list[SessionMessage]` field** to `QueryContext` (default empty list)
    - [ ] **Add `@dataclass` decorator** above `GenerationResult` in `src/types.py`
    - [ ] **Add `GenerationResult` class definition** to `src/types.py`: Add `class GenerationResult:`
    - [ ] **Add `answer_text: str` field** to `GenerationResult`
    - [ ] **Add `source_document_title: str` field** to `GenerationResult`
    - [ ] **Add `source_drive_url: str` field** to `GenerationResult`
    - [ ] **Add `@dataclass` decorator** above `InteractionLog` in `src/types.py`
    - [ ] **Add `InteractionLog` class definition** to `src/types.py`: Add `class InteractionLog:`
    - [ ] **Add `timestamp: str` field** to `InteractionLog`
    - [ ] **Add `phone_number_hash: str` field** to `InteractionLog`
    - [ ] **Add `intent: str` field** to `InteractionLog`
    - [ ] **Add `top_document_id: str` field** to `InteractionLog`
    - [ ] **Add `similarity_score: float` field** to `InteractionLog`
    - [ ] **Add `latency_ms: int` field** to `InteractionLog`
    - [ ] **Add `answer_length: int` field** to `InteractionLog`
    - [ ] **Add `model_used: str` field** to `InteractionLog`

### 2.3: Error Code Definitions
- **Objective:** Define a complete set of error codes used by all pipeline stages for consistent error handling and logging.
- **Success Criteria:** All nine error codes defined as string enum members; `ErrorCode` importable from `src.errors`.
- **Dependencies:** None
- **Estimated Actions:** 11
- **Rationale:** String enum values appear directly in JSON log lines, making log queries like `grep QDRANT_UNAVAILABLE app.log` work without mapping codes to integers. Using `str, Enum` gives both enum type-safety and direct string serialisation.

<details>
<summary><strong>Boilerplate stub — `src/errors.py`</strong></summary>

```python
# src/errors.py
"""Error codes used throughout the pipeline for consistent logging."""

from enum import Enum


class ErrorCode(str, Enum):
    DRIVE_AUTH_FAILED = "DRIVE_AUTH_FAILED"
    DRIVE_API_UNAVAILABLE = "DRIVE_API_UNAVAILABLE"
    FILE_EXTRACTION_FAILED = "FILE_EXTRACTION_FAILED"
    QDRANT_UNAVAILABLE = "QDRANT_UNAVAILABLE"
    OPENAI_UNAVAILABLE = "OPENAI_UNAVAILABLE"
    MEM0_UNAVAILABLE = "MEM0_UNAVAILABLE"
    WHATSAPP_SEND_FAILED = "WHATSAPP_SEND_FAILED"
    WEBHOOK_SIGNATURE_INVALID = "WEBHOOK_SIGNATURE_INVALID"
```

</details>

- **Checklist:**
    - [ ] **Create `src/errors.py`**: Write new file at `src/errors.py` using the boilerplate stub above
        - **Verification:** `test -f src/errors.py && echo exists`
    - [ ] **Add `enum` import** to `src/errors.py`: Add `from enum import Enum` at line 1
    - [ ] **Add `ErrorCode` class definition** to `src/errors.py`: Add `class ErrorCode(str, Enum):`
    - [ ] **Add `DRIVE_AUTH_FAILED` member** to `ErrorCode`: Add `DRIVE_AUTH_FAILED = "DRIVE_AUTH_FAILED"`
    - [ ] **Add `DRIVE_API_UNAVAILABLE` member** to `ErrorCode`: Add `DRIVE_API_UNAVAILABLE = "DRIVE_API_UNAVAILABLE"`
    - [ ] **Add `FILE_EXTRACTION_FAILED` member** to `ErrorCode`: Add `FILE_EXTRACTION_FAILED = "FILE_EXTRACTION_FAILED"`
    - [ ] **Add `QDRANT_UNAVAILABLE` member** to `ErrorCode`: Add `QDRANT_UNAVAILABLE = "QDRANT_UNAVAILABLE"`
    - [ ] **Add `OPENAI_UNAVAILABLE` member** to `ErrorCode`: Add `OPENAI_UNAVAILABLE = "OPENAI_UNAVAILABLE"`
    - [ ] **Add `MEM0_UNAVAILABLE` member** to `ErrorCode`: Add `MEM0_UNAVAILABLE = "MEM0_UNAVAILABLE"`
    - [ ] **Add `WHATSAPP_SEND_FAILED` member** to `ErrorCode`: Add `WHATSAPP_SEND_FAILED = "WHATSAPP_SEND_FAILED"`
    - [ ] **Add `WEBHOOK_SIGNATURE_INVALID` member** to `ErrorCode`: Add `WEBHOOK_SIGNATURE_INVALID = "WEBHOOK_SIGNATURE_INVALID"`

### Phase II Verification Checklist

```bash
# 1. All three modules have valid syntax
venv/bin/python -m py_compile src/config.py src/types.py src/errors.py && echo "syntax OK"

# 2. ConfigError raised on missing var
venv/bin/python -c "
from src.config import load_config, ConfigError
import os
saved = os.environ.pop('OPENAI_API_KEY', None)
try:
    load_config()
    print('FAIL: should have raised')
except ConfigError as e:
    print('ConfigError OK:', e)
finally:
    if saved: os.environ['OPENAI_API_KEY'] = saved
"

# 3. load_config returns AppConfig with correct types
venv/bin/python -c "
from src.config import load_config
c = load_config()
assert isinstance(c.retrieval_top_k, int), 'top_k must be int'
assert isinstance(c.retrieval_similarity_threshold, float), 'threshold must be float'
assert isinstance(c.allowlist_phone_numbers, list), 'allowlist must be list'
print('types OK')
"

# 4. IntentLabel has exactly two members
venv/bin/python -c "
from src.types import IntentLabel
assert len(list(IntentLabel)) == 2
assert IntentLabel.PRODUCT_QUESTION.value == 'product_question'
assert IntentLabel.OTHER.value == 'other'
print('IntentLabel OK')
"

# 5. All eight ErrorCode members importable
venv/bin/python -c "
from src.errors import ErrorCode
expected = {'DRIVE_AUTH_FAILED','DRIVE_API_UNAVAILABLE','FILE_EXTRACTION_FAILED',
            'QDRANT_UNAVAILABLE','OPENAI_UNAVAILABLE','MEM0_UNAVAILABLE',
            'WHATSAPP_SEND_FAILED','WEBHOOK_SIGNATURE_INVALID'}
actual = {e.value for e in ErrorCode}
assert actual == expected, f'missing: {expected - actual}'
print('ErrorCode OK')
"

# 6. All dataclasses importable with correct field counts
venv/bin/python -c "
from src.types import DriveFileRecord, TextChunk, RetrievedChunk, ClassificationResult, SessionMessage, QueryContext, GenerationResult, InteractionLog
import dataclasses
assert len(dataclasses.fields(InteractionLog)) == 8, 'InteractionLog needs 8 fields'
assert len(dataclasses.fields(TextChunk)) == 5
print('dataclasses OK')
"
```

---

## Phase III: Backend Implementation

### 3.1: Drive Ingestion Service — `src/ingestion/drive_sync.py`
- **Objective:** Authenticate to Google Drive, list files in watched folders, detect new/modified/deleted files via delta comparison, and dispatch to indexing or deletion accordingly.
- **Success Criteria:** On first run all files ingested; on second identical run zero files re-processed; on file deletion vectors removed from Qdrant; sync failure sends alert and last-sync timestamp is not updated.
- **Dependencies:** 1.1 (metadata store), 2.1 (AppConfig), 3.2 (extractor), 3.3 (embedder), 3.10 (alerting)
- **Estimated Actions:** 26
- **Rationale:** Delta sync by `modifiedTime` avoids re-embedding unchanged documents, which both reduces OpenAI API cost and keeps sync duration proportional to change volume rather than total corpus size.
- **Assumption:** Drive API `modifiedTime` is an ISO 8601 string. String comparison is sufficient because the format is lexicographically ordered.
- **Presumption:** The Google service account JSON file exists at the path given by `GOOGLE_SERVICE_ACCOUNT_JSON` and has been granted `Viewer` access to the watched folders.

<details>
<summary><strong>Boilerplate stub — `src/ingestion/drive_sync.py`</strong></summary>

```python
# src/ingestion/drive_sync.py
"""Delta sync service: reads watched Google Drive folders and indexes changed files."""

import logging
from datetime import datetime, timezone

from google.oauth2 import service_account
from googleapiclient.discovery import build

from src.errors import ErrorCode
import src.metadata_store as metadata_store
from src.ingestion.extractor import build_chunks
from src.ingestion.embedder import index_chunks, delete_document_vectors
from src.utils.alerting import send_alert

logger = logging.getLogger(__name__)

DRIVE_SCOPES = ["https://www.googleapis.com/auth/drive.readonly"]


def build_drive_client(service_account_path: str):
    """Authenticate with a service account and return a Drive API v3 client."""
    # Implementation stub
    pass


def list_folder_files(drive_client, folder_id: str) -> list[dict]:
    """Return all non-trashed files in a Drive folder with required metadata fields."""
    # Implementation stub
    pass


def run_delta_sync(config, metadata_store_module=metadata_store) -> None:
    """Compare Drive folder contents against stored state and index changes."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/ingestion/__init__.py`**: Write empty file at `src/ingestion/__init__.py`
        - **Verification:** `test -f src/ingestion/__init__.py && echo exists`
    - [ ] **Create `src/ingestion/drive_sync.py`**: Write new file at `src/ingestion/drive_sync.py` using the boilerplate stub above
        - **Verification:** `test -f src/ingestion/drive_sync.py && echo exists`
    - [ ] **Add `google.oauth2.service_account` import** to `src/ingestion/drive_sync.py`: Add `from google.oauth2 import service_account`
    - [ ] **Add `googleapiclient.discovery` import** to `src/ingestion/drive_sync.py`: Add `from googleapiclient.discovery import build`
    - [ ] **Add `logging` import** to `src/ingestion/drive_sync.py`: Add `import logging`
    - [ ] **Add `datetime` import** to `src/ingestion/drive_sync.py`: Add `from datetime import datetime, timezone`
    - [ ] **Add `build_drive_client` function signature** to `src/ingestion/drive_sync.py`: Add `def build_drive_client(service_account_path: str):`
        - **Verification:** `grep "def build_drive_client" src/ingestion/drive_sync.py`
    - [ ] **Add credentials construction** in `build_drive_client`: Call `service_account.Credentials.from_service_account_file(service_account_path, scopes=["https://www.googleapis.com/auth/drive.readonly"])`
        - **Verification:** `grep "from_service_account_file" src/ingestion/drive_sync.py`
    - [ ] **Add Drive API client construction** in `build_drive_client`: Call `build("drive", "v3", credentials=creds)` and return the client
        - **Verification:** `grep 'build("drive"' src/ingestion/drive_sync.py`
    - [ ] **Add `list_folder_files` function signature** to `src/ingestion/drive_sync.py`: Add `def list_folder_files(drive_client, folder_id: str) -> list[dict]:`
        - **Verification:** `grep "def list_folder_files" src/ingestion/drive_sync.py`
    - [ ] **Add Drive files.list call** in `list_folder_files`: Call `drive_client.files().list(q=f"'{folder_id}' in parents and trashed=false", fields="files(id, name, modifiedTime, webViewLink, mimeType)").execute()`
        - **Verification:** `grep "trashed=false" src/ingestion/drive_sync.py`
    - [ ] **Add result extraction** in `list_folder_files`: Return `response.get("files", [])`
        - **Verification:** `grep 'response.get("files"' src/ingestion/drive_sync.py`
    - [ ] **Add `run_delta_sync` function signature** to `src/ingestion/drive_sync.py`: Add `def run_delta_sync(config, metadata_store_module) -> None:`
        - **Verification:** `grep "def run_delta_sync" src/ingestion/drive_sync.py`
    - [ ] **Add sync start log** in `run_delta_sync`: Log `INFO` with fields `event="sync_start"`, `folder_count=len(config.watched_folder_ids)`
        - **Verification:** `grep "sync_start" src/ingestion/drive_sync.py`
    - [ ] **Add last-sync timestamp retrieval** in `run_delta_sync`: Call `metadata_store_module.get_last_sync_timestamp()`
    - [ ] **Add Drive client construction** in `run_delta_sync`: Call `build_drive_client(config.google_service_account_json)`
    - [ ] **Add outer loop over `config.watched_folder_ids`** in `run_delta_sync`
    - [ ] **Add `list_folder_files` call** inside the folder loop in `run_delta_sync`
    - [ ] **Add new/modified file detection** inside the folder loop: Compare each file's `modifiedTime` string against the stored `modified_time` from `get_file_record`; flag as new if record absent, modified if `modifiedTime` differs
        - **Algorithm:**
          1. Call `metadata_store_module.get_file_record(file_meta["id"])`
          2. If result is `None` → file is new; add to `to_index` list
          3. If result is not `None` and `result["modified_time"] != file_meta["modifiedTime"]` → file is modified; add to `to_index` list
          4. Otherwise → file is unchanged; skip
        - **Implementation (Python):**
          ```python
          record = metadata_store_module.get_file_record(file_meta["id"])
          if record is None or record["modified_time"] != file_meta["modifiedTime"]:
              to_index.append(file_meta)
          ```
    - [ ] **Add dispatch to `index_file`** for each flagged file (defined in 3.2/3.3): Call `index_file(drive_client, file_meta, config, metadata_store_module)`
        - **Implementation (Python):**
          ```python
          def index_file(drive_client, file_meta: dict, config, store) -> None:
              from datetime import datetime, timezone
              chunks = build_chunks(drive_client, file_meta)
              if chunks:
                  index_chunks(chunks, config)
              store.upsert_file_record(
                  document_id=file_meta["id"],
                  modified_time=file_meta["modifiedTime"],
                  document_title=file_meta["name"],
                  drive_url=file_meta["webViewLink"],
                  last_indexed=datetime.now(timezone.utc).isoformat(),
              )
          ```
        - **Verification:** `grep "def index_file" src/ingestion/drive_sync.py`
    - [ ] **Add per-file exception catch** around `index_file` call: Log `WARNING` with `error_code=FILE_EXTRACTION_FAILED` and continue loop
        - **Rationale:** One bad file must not abort the entire sync run. The file will be retried on the next sync cycle.
        - **Verification:** `grep "FILE_EXTRACTION_FAILED" src/ingestion/drive_sync.py`
    - [ ] **Add Drive ID set construction** after folder loop: Collect all `id` values seen across all folders into `drive_ids: set[str]`
    - [ ] **Add deleted file detection**: Compute `deleted_ids = set(metadata_store_module.get_all_document_ids()) - drive_ids`
        - **Rationale:** Any document ID tracked in SQLite but absent from the Drive listing was deleted from Drive. Diffing sets is O(n) and handles multi-folder deletions correctly.
        - **Verification:** `grep "deleted_ids" src/ingestion/drive_sync.py`
    - [ ] **Add Qdrant vector deletion call** for each id in `deleted_ids`: Call `delete_document_vectors(config, document_id)` from embedder module
        - **Verification:** `grep "delete_document_vectors" src/ingestion/drive_sync.py`
    - [ ] **Add metadata store record deletion** for each id in `deleted_ids`: Call `metadata_store_module.delete_file_record(document_id)`
    - [ ] **Add last-sync timestamp update** at end of successful `run_delta_sync`: Call `metadata_store_module.set_last_sync_timestamp(datetime.now(timezone.utc).isoformat())`
        - **Rationale:** The timestamp is only written after the full sync completes successfully. A failed sync leaves the old timestamp, ensuring the next run re-processes any files that may have been partially synced.
        - **Verification:** `grep "set_last_sync_timestamp" src/ingestion/drive_sync.py`

### 3.2: Text Extraction and Chunking — `src/ingestion/extractor.py`
- **Objective:** Export plain text from Drive files by MIME type, split text into semantic chunks at paragraph and heading boundaries, and tag each chunk with document metadata.
- **Success Criteria:** Google Docs and PDFs produce non-empty chunk lists; unsupported MIME types return empty list with WARNING log; chunks shorter than 20 chars discarded; chunks longer than 4096 chars truncated; `TextChunk.chunk_index` is zero-based and contiguous.
- **Dependencies:** 2.2 (TextChunk type), 2.3 (ErrorCode)
- **Estimated Actions:** 22
- **Rationale:** Paragraph/section splitting preserves semantic coherence better than fixed-size character windows, because a paragraph expressing one idea stays together as a single retrieval unit. The 4096-char cap prevents any single chunk from exceeding WhatsApp message length limits if it were ever returned verbatim.
- **Assumption:** Google Drive's `export` endpoint for Google Docs produces clean UTF-8 plain text. PDFs are also exported via `export` (Drive converts them); image-only PDFs produce empty bytes which triggers the empty-content guard.

<details>
<summary><strong>Boilerplate stub — `src/ingestion/extractor.py`</strong></summary>

```python
# src/ingestion/extractor.py
"""Extract plain text from Drive files and split into indexed TextChunk objects."""

import logging
from src.types import TextChunk
from src.errors import ErrorCode

logger = logging.getLogger(__name__)

# Maps Drive mimeType → export mimeType (None means download directly)
SUPPORTED_MIME_TYPES: dict[str, str | None] = {
    "application/vnd.google-apps.document": "text/plain",
    "application/pdf": "text/plain",
    "text/plain": None,
}

MAX_CHUNK_CHARS = 4096
MIN_CHUNK_CHARS = 20


def extract_text_from_drive_file(drive_client, file_meta: dict) -> str | None:
    """Export/download plain text from a Drive file; return None if impossible."""
    # Implementation stub
    pass


def chunk_text(text: str) -> list[str]:
    """Split text on paragraph and heading boundaries; filter short/whitespace chunks."""
    # Implementation stub
    pass


def build_chunks(drive_client, file_meta: dict) -> list[TextChunk]:
    """Return a list of tagged TextChunk objects for a Drive file."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/ingestion/extractor.py`**: Write new file at `src/ingestion/extractor.py`
        - **Verification:** `test -f src/ingestion/extractor.py && echo exists`
    - [ ] **Add `logging` import** to `src/ingestion/extractor.py`: Add `import logging`
    - [ ] **Add `re` import** to `src/ingestion/extractor.py`: Add `import re`
    - [ ] **Add `TextChunk` import** to `src/ingestion/extractor.py`: Add `from src.types import TextChunk`
    - [ ] **Add `ErrorCode` import** to `src/ingestion/extractor.py`: Add `from src.errors import ErrorCode`
    - [ ] **Add `SUPPORTED_MIME_TYPES` constant** to `src/ingestion/extractor.py`: Add `SUPPORTED_MIME_TYPES = {"application/vnd.google-apps.document": "text/plain", "application/pdf": "text/plain", "text/plain": None}`
        - **Verification:** `grep "SUPPORTED_MIME_TYPES" src/ingestion/extractor.py`
    - [ ] **Add `extract_text_from_drive_file` function signature** to `src/ingestion/extractor.py`: Add `def extract_text_from_drive_file(drive_client, file_meta: dict) -> str | None:`
        - **Verification:** `grep "def extract_text_from_drive_file" src/ingestion/extractor.py`
    - [ ] **Add MIME type lookup** in `extract_text_from_drive_file`: Read `mime_type = file_meta.get("mimeType", "")`
    - [ ] **Add unsupported-type guard** in `extract_text_from_drive_file`: If `mime_type` not in `SUPPORTED_MIME_TYPES`, log `WARNING` with `error_code=FILE_EXTRACTION_FAILED` and return `None`
    - [ ] **Add Google Docs export branch** in `extract_text_from_drive_file`: If export MIME is `text/plain`, call `drive_client.files().export(fileId=..., mimeType="text/plain").execute()` and decode bytes to string
    - [ ] **Add plain text download branch** in `extract_text_from_drive_file`: If export MIME is `None` (plain text files), call `drive_client.files().get_media(fileId=...).execute()` and decode bytes to string
    - [ ] **Add empty-content guard** in `extract_text_from_drive_file`: If extracted string is blank after `.strip()`, log `WARNING` with `document_id` and return `None`
    - [ ] **Add `chunk_text` function signature** to `src/ingestion/extractor.py`: Add `def chunk_text(text: str) -> list[str]:`
        - **Verification:** `grep "def chunk_text" src/ingestion/extractor.py`
    - [ ] **Add heading-normalisation step** in `chunk_text`: Replace `\n# `, `\n## `, `\n### ` with `\n\n# `, `\n\n## `, `\n\n### ` to ensure headings become paragraph boundaries
    - [ ] **Add split on `\n\n`** in `chunk_text`: Call `raw_chunks = text.split("\n\n")`
        - **Verification:** `grep 'split.*\\\\n\\\\n' src/ingestion/extractor.py`
    - [ ] **Add whitespace-only filter** in `chunk_text`: Discard any chunk where `chunk.strip() == ""`
    - [ ] **Add minimum-length filter** in `chunk_text`: Discard any chunk where `len(chunk.strip()) < 20`
        - **Verification:** `grep "MIN_CHUNK_CHARS\|< 20" src/ingestion/extractor.py`
    - [ ] **Add 4096-char truncation** in `chunk_text`: For each chunk where `len(chunk) > 4096`, slice to `chunk[:4096]` and log `WARNING` with chunk length
        - **Verification:** `grep "4096\|MAX_CHUNK_CHARS" src/ingestion/extractor.py`
    - [ ] **Add `build_chunks` function signature** to `src/ingestion/extractor.py`: Add `def build_chunks(drive_client, file_meta: dict) -> list[TextChunk]:`
        - **Verification:** `grep "def build_chunks" src/ingestion/extractor.py`
    - [ ] **Add `extract_text_from_drive_file` call** in `build_chunks`: Assign result to `text`; return `[]` if `text` is `None`
    - [ ] **Add `chunk_text` call** in `build_chunks`: Assign result to `raw_chunks`
    - [ ] **Add `TextChunk` construction loop** in `build_chunks`: For each `(i, chunk_text_str)` in `enumerate(raw_chunks)`, construct `TextChunk(document_id=file_meta["id"], document_title=file_meta["name"], drive_url=file_meta["webViewLink"], chunk_index=i, text=chunk_text_str)`

### 3.3: Embedding and Vector Storage — `src/ingestion/embedder.py`
- **Objective:** Embed text chunks using the configured OpenAI embedding model and upsert them into Qdrant with deterministic point IDs; support deletion of all vectors for a document.
- **Success Criteria:** Point ID is `"{document_id}_{chunk_index}"`; upsert is idempotent; `delete_document_vectors` removes all points matching `document_id` payload field; batch size is 100 chunks per API call.
- **Dependencies:** 2.1 (AppConfig), 2.2 (TextChunk), 2.3 (ErrorCode), 0.2 (collection exists)
- **Rationale:** Using `document_id + chunk_index` as the Qdrant point ID makes upserts idempotent — re-indexing a modified document overwrites its existing vectors in place without leaving stale data or requiring a delete-before-insert. Batching in groups of 100 stays well within OpenAI's rate limit defaults.
- **Assumption:** `text-embedding-3-small` produces 1536-dimensional vectors, matching the collection created in Phase 0.2. If the model is changed, the collection must be recreated.

<details>
<summary><strong>Boilerplate stub — `src/ingestion/embedder.py`</strong></summary>

```python
# src/ingestion/embedder.py
"""Embed TextChunks and upsert/delete vectors in Qdrant."""

import logging
from openai import OpenAI
from qdrant_client import QdrantClient
from qdrant_client.models import PointStruct, Filter, FieldCondition, MatchValue

from src.types import TextChunk
from src.errors import ErrorCode

logger = logging.getLogger(__name__)

BATCH_SIZE = 100


def build_point_id(document_id: str, chunk_index: int) -> str:
    """Return the deterministic Qdrant point ID for a chunk."""
    # Implementation stub
    pass


def embed_text(text: str, config) -> list[float]:
    """Call the OpenAI embeddings API and return the embedding vector."""
    # Implementation stub
    pass


def upsert_chunk(chunk: TextChunk, vector: list[float], config) -> None:
    """Upsert a single chunk vector into Qdrant."""
    # Implementation stub
    pass


def delete_document_vectors(config, document_id: str) -> None:
    """Remove all Qdrant points whose payload document_id matches."""
    # Implementation stub
    pass


def index_chunks(chunks: list[TextChunk], config) -> None:
    """Embed and upsert chunks in batches of BATCH_SIZE."""
    # Implementation stub
    pass
```

</details>
- **Estimated Actions:** 20

- **Checklist:**
    - [ ] **Create `src/ingestion/embedder.py`**: Write new file at `src/ingestion/embedder.py`
        - **Verification:** `test -f src/ingestion/embedder.py && echo exists`
    - [ ] **Add `openai` import** to `src/ingestion/embedder.py`: Add `from openai import OpenAI`
    - [ ] **Add `qdrant_client` import** to `src/ingestion/embedder.py`: Add `from qdrant_client import QdrantClient`
    - [ ] **Add `qdrant_client.models` import** to `src/ingestion/embedder.py`: Add `from qdrant_client.models import PointStruct, Filter, FieldCondition, MatchValue`
    - [ ] **Add `logging` import** to `src/ingestion/embedder.py`: Add `import logging`
    - [ ] **Add `ErrorCode` import** to `src/ingestion/embedder.py`: Add `from src.errors import ErrorCode`
    - [ ] **Add `TextChunk` import** to `src/ingestion/embedder.py`: Add `from src.types import TextChunk`
    - [ ] **Add `build_point_id` function signature** to `src/ingestion/embedder.py`: Add `def build_point_id(document_id: str, chunk_index: int) -> str:`
        - **Verification:** `grep "def build_point_id" src/ingestion/embedder.py`
    - [ ] **Add point ID construction** in `build_point_id`: Return `f"{document_id}_{chunk_index}"`
        - **Verification:** `venv/bin/python -c "from src.ingestion.embedder import build_point_id; assert build_point_id('abc',2) == 'abc_2'; print('OK')"`
    - [ ] **Add `embed_text` function signature** to `src/ingestion/embedder.py`: Add `def embed_text(text: str, config) -> list[float]:`
        - **Verification:** `grep "def embed_text" src/ingestion/embedder.py`
    - [ ] **Add OpenAI client construction** in `embed_text`: Construct `OpenAI(api_key=config.openai_api_key)`
    - [ ] **Add embeddings API call** in `embed_text`: Call `client.embeddings.create(input=text, model=config.openai_embedding_model)`
    - [ ] **Add vector extraction** in `embed_text`: Return `response.data[0].embedding`
    - [ ] **Add `upsert_chunk` function signature** to `src/ingestion/embedder.py`: Add `def upsert_chunk(chunk: TextChunk, vector: list[float], config) -> None:`
        - **Verification:** `grep "def upsert_chunk" src/ingestion/embedder.py`
    - [ ] **Add Qdrant client construction** in `upsert_chunk`: Construct `QdrantClient(url=config.qdrant_url)`
    - [ ] **Add `PointStruct` construction** in `upsert_chunk`: Build `PointStruct(id=build_point_id(chunk.document_id, chunk.chunk_index), vector=vector, payload={"document_id": chunk.document_id, "document_title": chunk.document_title, "drive_url": chunk.drive_url, "chunk_index": chunk.chunk_index, "text": chunk.text})`
        - **Verification:** `grep "PointStruct" src/ingestion/embedder.py`
    - [ ] **Add `upsert` call** in `upsert_chunk`: Call `qdrant_client.upsert(collection_name=config.qdrant_collection, points=[point])`
    - [ ] **Add `delete_document_vectors` function signature** to `src/ingestion/embedder.py`: Add `def delete_document_vectors(config, document_id: str) -> None:`
        - **Verification:** `grep "def delete_document_vectors" src/ingestion/embedder.py`
    - [ ] **Add Qdrant delete call** in `delete_document_vectors`: Call `qdrant_client.delete(collection_name=config.qdrant_collection, points_selector=Filter(must=[FieldCondition(key="document_id", match=MatchValue(value=document_id))]))`
        - **Verification:** `grep "FieldCondition" src/ingestion/embedder.py`
    - [ ] **Add `index_chunks` function signature** to `src/ingestion/embedder.py`: Add `def index_chunks(chunks: list[TextChunk], config) -> None:` that iterates chunks in batches of 100, calling `embed_text` then `upsert_chunk` per chunk
        - **Verification:** `grep "def index_chunks\|BATCH_SIZE" src/ingestion/embedder.py`

### 3.4: WhatsApp Webhook Server — `src/webhook/server.py`
- **Objective:** Expose a Flask HTTP server with GET (webhook verification) and POST (message intake) endpoints; enforce signature verification, allowlist, message-type guards, and whitespace guards before dispatching to the query pipeline.
- **Success Criteria:** GET returns `hub.challenge` on valid token; POST returns HTTP 403 on bad signature; non-allowlisted sender receives rejection reply and POST returns HTTP 200; non-text message receives instruction reply; dispatched processing runs in background thread.
- **Dependencies:** 2.1 (AppConfig), 2.3 (ErrorCode), 3.5 (classifier — imported at call time to avoid circular)
- **Estimated Actions:** 28
- **Rationale:** Flask is chosen over FastAPI because the project has no async I/O requirements in the webhook handler — all downstream calls are synchronous. The background thread pattern lets the webhook return HTTP 200 to Meta immediately (Meta requires a fast response) while processing continues.
- **Assumption:** `config` is bound as a module-level variable when the server module is initialised by `src/main.py`. The `app` Flask instance is created at module level so it can be imported by tests.
- **Rationale (HMAC):** `hmac.compare_digest` is used instead of `==` to prevent timing-based side-channel attacks that could allow an attacker to determine the secret byte-by-byte.

<details>
<summary><strong>Boilerplate stub — `src/webhook/server.py`</strong></summary>

```python
# src/webhook/server.py
"""Flask webhook server for Meta WhatsApp Business API."""

import hmac
import hashlib
import logging
import threading

from flask import Flask, request, jsonify
from src.errors import ErrorCode

logger = logging.getLogger(__name__)
app = Flask(__name__)
_config = None  # set by src/main.py via configure(config)


def configure(config) -> None:
    """Bind the application config to this module."""
    global _config
    _config = config


def verify_signature(raw_body: bytes, signature_header: str, app_secret: str) -> bool:
    """Return True if X-Hub-Signature-256 matches HMAC-SHA256 of raw_body."""
    # Implementation stub
    pass


def is_allowlisted(phone_number: str, config) -> bool:
    """Return True if phone_number is in the config allowlist."""
    # Implementation stub
    pass


@app.route("/webhook", methods=["GET"])
def webhook_verify():
    # Implementation stub
    pass


@app.route("/webhook", methods=["POST"])
def webhook_receive():
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/webhook/__init__.py`**: Write empty file at `src/webhook/__init__.py`
        - **Verification:** `test -f src/webhook/__init__.py && echo exists`
    - [ ] **Create `src/webhook/server.py`**: Write new file at `src/webhook/server.py`
        - **Verification:** `test -f src/webhook/server.py && echo exists`
    - [ ] **Add `Flask` import** to `src/webhook/server.py`: Add `from flask import Flask, request, jsonify`
    - [ ] **Add `hmac` import** to `src/webhook/server.py`: Add `import hmac`
    - [ ] **Add `hashlib` import** to `src/webhook/server.py`: Add `import hashlib`
    - [ ] **Add `threading` import** to `src/webhook/server.py`: Add `import threading`
    - [ ] **Add `logging` import** to `src/webhook/server.py`: Add `import logging`
    - [ ] **Add `ErrorCode` import** to `src/webhook/server.py`: Add `from src.errors import ErrorCode`
    - [ ] **Add `app` Flask instance** to `src/webhook/server.py`: Add `app = Flask(__name__)`
        - **Verification:** `grep "^app = Flask" src/webhook/server.py`
    - [ ] **Add `verify_signature` function signature** to `src/webhook/server.py`: Add `def verify_signature(raw_body: bytes, signature_header: str, app_secret: str) -> bool:`
        - **Verification:** `grep "def verify_signature" src/webhook/server.py`
    - [ ] **Add HMAC computation** in `verify_signature`: Compute `expected = "sha256=" + hmac.new(app_secret.encode(), raw_body, hashlib.sha256).hexdigest()`
        - **Verification:** `grep "hmac.new\|hmac.HMAC" src/webhook/server.py`
    - [ ] **Add constant-time comparison** in `verify_signature`: Return `hmac.compare_digest(expected, signature_header)`
        - **Verification:** `grep "compare_digest" src/webhook/server.py`
    - [ ] **Add `is_allowlisted` function signature** to `src/webhook/server.py`: Add `def is_allowlisted(phone_number: str, config) -> bool:`
        - **Verification:** `grep "def is_allowlisted" src/webhook/server.py`
    - [ ] **Add allowlist membership check** in `is_allowlisted`: Return `phone_number in config.allowlist_phone_numbers`
    - [ ] **Add `GET /webhook` route** to `src/webhook/server.py`: Register `@app.route("/webhook", methods=["GET"])`
        - **Verification:** `grep '"/webhook".*GET' src/webhook/server.py`
    - [ ] **Add verify-token check** in GET handler: Compare `request.args.get("hub.verify_token")` against `config.whatsapp_verify_token`; return `request.args.get("hub.challenge")` on match, HTTP 403 on mismatch
        - **Verification:** `grep "hub.verify_token\|hub.challenge" src/webhook/server.py`
    - [ ] **Add `POST /webhook` route** to `src/webhook/server.py`: Register `@app.route("/webhook", methods=["POST"])`
        - **Verification:** `grep '"/webhook".*POST' src/webhook/server.py`
    - [ ] **Add raw body capture** in POST handler: Capture `raw_body = request.get_data()` before any parsing
        - **Verification:** `grep "get_data" src/webhook/server.py`
    - [ ] **Add signature verification call** in POST handler: Call `verify_signature(raw_body, request.headers.get("X-Hub-Signature-256", ""), config.whatsapp_app_secret)`; return `jsonify({}), 403` and log `ErrorCode.WEBHOOK_SIGNATURE_INVALID` on failure
        - **Verification:** `grep "X-Hub-Signature-256" src/webhook/server.py`
    - [ ] **Add JSON payload parse** in POST handler: Parse `request.get_json(force=True)`
    - [ ] **Add null-message guard** in POST handler: Return `jsonify({}), 200` immediately if `payload["entry"][0]["changes"][0]["value"].get("messages")` is absent or empty
    - [ ] **Add phone number extraction** in POST handler: Extract `phone_number = messages[0]["from"]`
    - [ ] **Add allowlist check** in POST handler: Call `is_allowlisted(phone_number, config)`; if false, call `send_whatsapp_message(phone_number, "Sorry, this service is not available to your number.", config)` and return `jsonify({}), 200`
        - **Verification:** `grep "Sorry, this service is not available" src/webhook/server.py`
    - [ ] **Add message type extraction** in POST handler: Extract `msg_type = messages[0]["type"]`
    - [ ] **Add non-text guard** in POST handler: If `msg_type != "text"`, call `send_whatsapp_message(phone_number, "I can only answer text questions. Please type your question.", config)` and return `jsonify({}), 200`
        - **Verification:** `grep "I can only answer text" src/webhook/server.py`
    - [ ] **Add body extraction** in POST handler: Extract `body = messages[0]["text"]["body"]`
    - [ ] **Add empty/whitespace guard** in POST handler: If `body.strip() == ""`, call `send_whatsapp_message(phone_number, "Please type your question.", config)` and return `jsonify({}), 200`
    - [ ] **Add 4096-char truncation** in POST handler: If `len(body) > 4096`, set `body = body[:4096]` and log `WARNING` with original length
    - [ ] **Add background thread dispatch** in POST handler: Call `threading.Thread(target=route_message, args=(phone_number, body, config), daemon=True).start()`
        - **Verification:** `grep "threading.Thread" src/webhook/server.py`
    - [ ] **Add HTTP 200 return** as final line of POST handler: Return `jsonify({}), 200`

### 3.5: Intent Classification — `src/query/classifier.py`
- **Objective:** Send the customer's message to GPT-4 for intent classification, return a `ClassificationResult`, and generate a contextually appropriate reply for non-product messages.
- **Success Criteria:** JSON-mode GPT-4 call returns `{"label": "product_question"|"other", "reason": "..."}` ; OpenAI failure returns `ClassificationResult(label=OTHER, reason="openai_unavailable")` without raising; `route_message` calls retrieval pipeline only for `PRODUCT_QUESTION` label.
- **Dependencies:** 2.1 (AppConfig), 2.2 (IntentLabel, ClassificationResult), 2.3 (ErrorCode)
- **Rationale:** A dedicated classification step before retrieval avoids wasting embedding calls and Qdrant queries on greetings, out-of-scope messages, and noise. JSON mode guarantees a parseable response structure without brittle regex extraction.
- **Assumption:** The GPT-4 model responds in under 3 seconds for a single short classification prompt, keeping total query latency within the 5-second p95 target (docs Section 9).

<details>
<summary><strong>Boilerplate stub — `src/query/classifier.py`</strong></summary>

```python
# src/query/classifier.py
"""Intent classifier: determines whether a message is a product question."""

import logging
import json
import openai

from src.types import IntentLabel, ClassificationResult
from src.errors import ErrorCode

logger = logging.getLogger(__name__)

CLASSIFICATION_SYSTEM_PROMPT = """
You are an intent classifier for a product support chatbot.
The product context: {context}

Classify the user's message as one of:
- "product_question": a question about the product, its features, usage, or support
- "other": greetings, chitchat, or anything not about the product

Respond with valid JSON only:
{{"label": "<product_question|other>", "reason": "<brief reason>"}}
"""


def classify_message(message_text: str, config) -> ClassificationResult:
    """Classify a customer message; return ClassificationResult."""
    # Implementation stub
    pass


def generate_other_reply(reason: str, config) -> str:
    """Return a contextually appropriate reply for non-product messages."""
    # Implementation stub
    pass


def route_message(phone_number: str, message_text: str, config) -> None:
    """Classify message and dispatch to retrieval pipeline or generate other reply."""
    # Implementation stub
    pass
```

</details>
- **Estimated Actions:** 18

- **Checklist:**
    - [ ] **Create `src/query/__init__.py`**: Write empty file at `src/query/__init__.py`
        - **Verification:** `test -f src/query/__init__.py && echo exists`
    - [ ] **Create `src/query/classifier.py`**: Write new file at `src/query/classifier.py`
        - **Verification:** `test -f src/query/classifier.py && echo exists`
    - [ ] **Add `openai` import** to `src/query/classifier.py`: Add `from openai import OpenAI`
    - [ ] **Add `logging` import** to `src/query/classifier.py`: Add `import logging`
    - [ ] **Add type imports** to `src/query/classifier.py`: Add `from src.types import IntentLabel, ClassificationResult`
    - [ ] **Add `ErrorCode` import** to `src/query/classifier.py`: Add `from src.errors import ErrorCode`
    - [ ] **Add `CLASSIFICATION_SYSTEM_PROMPT` constant** to `src/query/classifier.py`: Write string containing instructions to classify the user message as `product_question` or `other`, with `{context}` placeholder for the deployment-specific product description, and instruction to return JSON `{"label": "...", "reason": "..."}`
        - **Verification:** `grep "CLASSIFICATION_SYSTEM_PROMPT" src/query/classifier.py`
    - [ ] **Add `classify_message` function signature** to `src/query/classifier.py`: Add `def classify_message(message_text: str, config) -> ClassificationResult:`
        - **Verification:** `grep "def classify_message" src/query/classifier.py`
    - [ ] **Add OpenAI client construction** in `classify_message`: Construct `OpenAI(api_key=config.openai_api_key)`
    - [ ] **Add prompt construction** in `classify_message`: Fill `CLASSIFICATION_SYSTEM_PROMPT.format(context=config.intent_classifier_context)`
        - **Verification:** `grep "intent_classifier_context" src/query/classifier.py`
    - [ ] **Add GPT-4 chat completion call** in `classify_message`: Call `client.chat.completions.create(model=config.openai_chat_model, response_format={"type": "json_object"}, messages=[{"role": "system", "content": filled_prompt}, {"role": "user", "content": message_text}])`
        - **Verification:** `grep "json_object" src/query/classifier.py`
    - [ ] **Add JSON response parse** in `classify_message`: Parse `response.choices[0].message.content` as JSON; extract `label` and `reason`
    - [ ] **Add `ClassificationResult` construction** in `classify_message`: Return `ClassificationResult(label=IntentLabel(label), reason=reason)`
    - [ ] **Add OpenAI exception handler** in `classify_message`: Catch `openai.OpenAIError`; log `ERROR` with `error_code=ErrorCode.OPENAI_UNAVAILABLE`; return `ClassificationResult(label=IntentLabel.OTHER, reason="openai_unavailable")`
        - **Verification:** `grep "OPENAI_UNAVAILABLE" src/query/classifier.py`
    - [ ] **Add `generate_other_reply` function signature** to `src/query/classifier.py`: Add `def generate_other_reply(reason: str, config) -> str:`
        - **Verification:** `grep "def generate_other_reply" src/query/classifier.py`
    - [ ] **Add greeting branch** in `generate_other_reply`: If `reason` contains `"greeting"`, return `"Hello! How can I help you with a product question today?"`
    - [ ] **Add out-of-scope branch** in `generate_other_reply`: For all other reasons, return `f"I'm only able to answer product questions. For other help, contact {config.support_contact}."`
    - [ ] **Add `route_message` function signature** to `src/query/classifier.py`: Add `def route_message(phone_number: str, message_text: str, config) -> None:` that calls `classify_message`, then either calls `generate_other_reply` + `send_whatsapp_message` (for `OTHER`) or calls the retrieval pipeline (for `PRODUCT_QUESTION`)
        - **Verification:** `grep "def route_message" src/query/classifier.py`

### 3.6: Retrieval — `src/query/retrieval.py`
- **Objective:** Fetch session context from mem0.ai, build a standalone retrieval query (condensing follow-ups), embed the query, search Qdrant, filter by similarity threshold, and return sorted `RetrievedChunk` list or `None` for no-answer path.
- **Success Criteria:** Empty session history returns raw message as query; non-empty history triggers GPT-4 condensation; all returned chunks have `similarity_score >= RETRIEVAL_SIMILARITY_THRESHOLD`; result sorted descending by score; empty result returns `None`.
- **Dependencies:** 2.1 (AppConfig), 2.2 (QueryContext, RetrievedChunk, SessionMessage), 2.3 (ErrorCode), 3.3 (embed_text)
- **Estimated Actions:** 24
- **Rationale:** Condensing follow-up questions into a standalone query ensures the embedding captures the full intent even when the message is a bare pronoun reference like "What about that?" without session context.
- **Assumption:** mem0.ai `get_all` returns messages in chronological order, newest last. The last `SESSION_MEMORY_TURNS` entries are passed to the condensation prompt.

<details>
<summary><strong>Boilerplate stub — `src/query/retrieval.py`</strong></summary>

```python
# src/query/retrieval.py
"""Retrieval stage: session fetch, query condensation, embedding, Qdrant search."""

import logging
import openai
from mem0 import MemoryClient
from qdrant_client import QdrantClient

from src.types import RetrievedChunk, SessionMessage
from src.errors import ErrorCode
from src.ingestion.embedder import embed_text

logger = logging.getLogger(__name__)


def fetch_session_context(phone_number: str, config) -> list[SessionMessage]:
    """Fetch last SESSION_MEMORY_TURNS messages from mem0.ai; return [] on failure."""
    # Implementation stub
    pass


def build_standalone_query(
    message_text: str, session_history: list[SessionMessage], config
) -> str:
    """Return a standalone query string; condense with GPT-4 if history is non-empty."""
    # Implementation stub
    pass


def retrieve_chunks(query_text: str, config) -> list[RetrievedChunk]:
    """Embed query, search Qdrant, filter by threshold; return [] on Qdrant failure."""
    # Implementation stub
    pass


def run_retrieval(
    phone_number: str, message_text: str, config
) -> list[RetrievedChunk] | None:
    """Orchestrate session fetch → condensation → retrieval; return None if no results."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/query/retrieval.py`**: Write new file at `src/query/retrieval.py`
        - **Verification:** `test -f src/query/retrieval.py && echo exists`
    - [ ] **Add `mem0` import** to `src/query/retrieval.py`: Add `from mem0 import MemoryClient`
    - [ ] **Add `openai` import** to `src/query/retrieval.py`: Add `from openai import OpenAI`
    - [ ] **Add `qdrant_client` import** to `src/query/retrieval.py`: Add `from qdrant_client import QdrantClient`
    - [ ] **Add `logging` import** to `src/query/retrieval.py`: Add `import logging`
    - [ ] **Add type imports** to `src/query/retrieval.py`: Add `from src.types import QueryContext, RetrievedChunk, SessionMessage`
    - [ ] **Add `ErrorCode` import** to `src/query/retrieval.py`: Add `from src.errors import ErrorCode`
    - [ ] **Add `embed_text` import** to `src/query/retrieval.py`: Add `from src.ingestion.embedder import embed_text`
    - [ ] **Add `fetch_session_context` function signature** to `src/query/retrieval.py`: Add `def fetch_session_context(phone_number: str, config) -> list[SessionMessage]:`
        - **Verification:** `grep "def fetch_session_context" src/query/retrieval.py`
    - [ ] **Add mem0 client construction** in `fetch_session_context`: Construct `MemoryClient(api_key=config.mem0_api_key)`
    - [ ] **Add mem0 messages retrieval call** in `fetch_session_context`: Call `client.get_all(user_id=phone_number, limit=config.session_memory_turns)` and map results to `SessionMessage` list
        - **Verification:** `grep "get_all" src/query/retrieval.py`
    - [ ] **Add mem0 exception handler** in `fetch_session_context`: Catch all exceptions; log `WARNING` with `error_code=ErrorCode.MEM0_UNAVAILABLE`; return `[]`
        - **Verification:** `grep "MEM0_UNAVAILABLE" src/query/retrieval.py`
    - [ ] **Add `build_standalone_query` function signature** to `src/query/retrieval.py`: Add `def build_standalone_query(message_text: str, session_history: list[SessionMessage], config) -> str:`
        - **Verification:** `grep "def build_standalone_query" src/query/retrieval.py`
    - [ ] **Add empty-history short-circuit** in `build_standalone_query`: Return `message_text` immediately if `session_history == []`
    - [ ] **Add condensation prompt construction** in `build_standalone_query`: Build messages list from `session_history` plus instruction to rewrite the current question as a standalone query
    - [ ] **Add GPT-4 condensation call** in `build_standalone_query`: Call `client.chat.completions.create(model=config.openai_chat_model, messages=condensation_messages)` and return `response.choices[0].message.content`
    - [ ] **Add OpenAI exception handler** in `build_standalone_query`: Catch `openai.OpenAIError`; log `WARNING`; return `message_text` as fallback
    - [ ] **Add `retrieve_chunks` function signature** to `src/query/retrieval.py`: Add `def retrieve_chunks(query_text: str, config) -> list[RetrievedChunk]:`
        - **Verification:** `grep "def retrieve_chunks" src/query/retrieval.py`
    - [ ] **Add query embedding call** in `retrieve_chunks`: Call `embed_text(query_text, config)`
    - [ ] **Add Qdrant search call** in `retrieve_chunks`: Call `QdrantClient(url=config.qdrant_url).search(collection_name=config.qdrant_collection, query_vector=vector, limit=config.retrieval_top_k, with_payload=True)`
        - **Verification:** `grep "retrieval_top_k" src/query/retrieval.py`
    - [ ] **Add similarity threshold filter** in `retrieve_chunks`: Keep only results where `result.score >= config.retrieval_similarity_threshold`
        - **Verification:** `grep "retrieval_similarity_threshold" src/query/retrieval.py`
    - [ ] **Add `RetrievedChunk` construction** for each passing result in `retrieve_chunks`
    - [ ] **Add Qdrant exception handler** in `retrieve_chunks`: Catch all exceptions; log `ERROR` with `error_code=ErrorCode.QDRANT_UNAVAILABLE`; return `[]`
        - **Verification:** `grep "QDRANT_UNAVAILABLE" src/query/retrieval.py`
    - [ ] **Add `run_retrieval` function signature** to `src/query/retrieval.py`: Add `def run_retrieval(phone_number: str, message_text: str, config) -> list[RetrievedChunk] | None:`
        - **Verification:** `grep "def run_retrieval" src/query/retrieval.py`
    - [ ] **Add orchestration body** in `run_retrieval`: Call `fetch_session_context` → `build_standalone_query` → `retrieve_chunks`; sort result by `similarity_score` descending; return `None` if list is empty, else return sorted list
        - **Verification:** `grep "similarity_score" src/query/retrieval.py`

### 3.7: Answer Generation — `src/query/generator.py`
- **Objective:** Construct a GPT-4 prompt from retrieved chunks and session context, generate a grounded answer, and return a formatted `GenerationResult` with source attribution.
- **Success Criteria:** System prompt instructs model to answer only from context; reply format is `{answer}\n\nSource: {title} — {url}`; primary source is `chunks[0]` (highest similarity); OpenAI failure returns `None`.
- **Dependencies:** 2.1 (AppConfig), 2.2 (QueryContext, RetrievedChunk, GenerationResult), 2.3 (ErrorCode)
- **Estimated Actions:** 16
- **Rationale:** Including retrieved chunks as labelled context blocks in the system prompt (not the user turn) prevents the model from treating them as user input and keeps the grounding instruction authoritative.
- **Assumption:** `chunks` is pre-sorted by `similarity_score` descending by the caller (`run_retrieval`), so `chunks[0]` is always the most relevant source.

<details>
<summary><strong>Boilerplate stub — `src/query/generator.py`</strong></summary>

```python
# src/query/generator.py
"""Answer generation: construct GPT-4 prompt, generate answer, format reply."""

import logging
import openai

from src.types import QueryContext, RetrievedChunk, GenerationResult, SessionMessage
from src.errors import ErrorCode

logger = logging.getLogger(__name__)

GENERATION_SYSTEM_PROMPT = """
You are a product support assistant. Answer the customer's question using ONLY
the context documents provided below. If the answer is not in the context,
say "I don't have enough information about that."
Do NOT invent information. Cite the document title in your answer.

Context documents:
{context_block}
"""


def build_context_block(chunks: list[RetrievedChunk]) -> str:
    """Concatenate chunks into a labelled context string."""
    # Implementation stub
    pass


def build_messages(
    context_block: str, session_history: list[SessionMessage], question: str
) -> list[dict]:
    """Construct the messages list for the GPT-4 chat completion call."""
    # Implementation stub
    pass


def generate_answer(
    context: QueryContext, chunks: list[RetrievedChunk], config
) -> GenerationResult | None:
    """Call GPT-4 and return a formatted GenerationResult, or None on failure."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/query/generator.py`**: Write new file at `src/query/generator.py`
        - **Verification:** `test -f src/query/generator.py && echo exists`
    - [ ] **Add `openai` import** to `src/query/generator.py`: Add `from openai import OpenAI`
    - [ ] **Add `logging` import** to `src/query/generator.py`: Add `import logging`
    - [ ] **Add type imports** to `src/query/generator.py`: Add `from src.types import QueryContext, RetrievedChunk, GenerationResult`
    - [ ] **Add `ErrorCode` import** to `src/query/generator.py`: Add `from src.errors import ErrorCode`
    - [ ] **Add `GENERATION_SYSTEM_PROMPT` constant** to `src/query/generator.py`: Write string instructing the model to answer strictly from the provided context blocks, cite the source document by title, and reply with `"I don't have enough information"` if context is insufficient rather than hallucinating
        - **Verification:** `grep "GENERATION_SYSTEM_PROMPT" src/query/generator.py`
    - [ ] **Add `build_context_block` function signature** to `src/query/generator.py`: Add `def build_context_block(chunks: list[RetrievedChunk]) -> str:`
        - **Verification:** `grep "def build_context_block" src/query/generator.py`
    - [ ] **Add chunk concatenation** in `build_context_block`: Join chunks as `"\n\n---\n\n".join(f"[{c.document_title}]\n{c.text}" for c in chunks)` and return the result
        - **Verification:** `grep "document_title" src/query/generator.py`
    - [ ] **Add `build_messages` function signature** to `src/query/generator.py`: Add `def build_messages(context_block: str, session_history: list, question: str) -> list[dict]:`
        - **Verification:** `grep "def build_messages" src/query/generator.py`
    - [ ] **Add system message** in `build_messages`: Prepend `{"role": "system", "content": GENERATION_SYSTEM_PROMPT + "\n\nContext:\n" + context_block}`
    - [ ] **Add session history messages** in `build_messages`: Append each `SessionMessage` as `{"role": msg.role, "content": msg.content}`
    - [ ] **Add user question message** in `build_messages`: Append `{"role": "user", "content": question}`
    - [ ] **Add `generate_answer` function signature** to `src/query/generator.py`: Add `def generate_answer(context: QueryContext, chunks: list[RetrievedChunk], config) -> GenerationResult | None:`
        - **Verification:** `grep "def generate_answer" src/query/generator.py`
    - [ ] **Add GPT-4 completion call** in `generate_answer`: Call `OpenAI(api_key=config.openai_api_key).chat.completions.create(model=config.openai_chat_model, messages=build_messages(...))`
    - [ ] **Add answer text extraction** in `generate_answer`: Extract `answer_text = response.choices[0].message.content`
    - [ ] **Add primary source selection** in `generate_answer`: Read `primary = chunks[0]` (pre-sorted by caller)
    - [ ] **Add reply formatting** in `generate_answer`: Construct `formatted = f"{answer_text}\n\nSource: {primary.document_title} — {primary.drive_url}"`
        - **Verification:** `grep '"Source:"' src/query/generator.py`
    - [ ] **Add `GenerationResult` construction** in `generate_answer`: Return `GenerationResult(answer_text=formatted, source_document_title=primary.document_title, source_drive_url=primary.drive_url)`
    - [ ] **Add OpenAI exception handler** in `generate_answer`: Catch `openai.OpenAIError`; log `ERROR` with `error_code=ErrorCode.OPENAI_UNAVAILABLE`; return `None`
        - **Verification:** `grep "OPENAI_UNAVAILABLE" src/query/generator.py`

### 3.8: WhatsApp Reply Sender — `src/query/sender.py`
- **Objective:** Send formatted replies to customers via the Meta API with retry/backoff, save interactions to mem0.ai, log all interactions as structured JSON, and handle fallback and unanswered-query paths.
- **Success Criteria:** All retries exhaust before logging `WHATSAPP_SEND_FAILED`; backoff intervals are 1s, 2s, 4s; raw phone number never appears in logs; all 8 `InteractionLog` fields emitted; unanswered queries appended to `unanswered.log`.
- **Dependencies:** 2.1 (AppConfig), 2.2 (GenerationResult, InteractionLog), 2.3 (ErrorCode)
- **Estimated Actions:** 28
- **Rationale:** Exponential backoff (`2 ** attempt` seconds) gives the Meta API time to recover from transient overload without overwhelming it with rapid retries. Three attempts with 1s + 2s + 4s delays = 7 seconds maximum additional latency, still within the 5-second p95 budget for the overall reply (the delay only occurs on failure paths).
- **Rationale (hashing):** SHA-256 of the raw phone number is a one-way transformation sufficient for log correlation without storing PII. The hash is consistent across log lines for the same number within a session.

<details>
<summary><strong>Boilerplate stub — `src/query/sender.py`</strong></summary>

```python
# src/query/sender.py
"""Send WhatsApp replies, save sessions, and log completed interactions."""

import hashlib
import json
import logging
import time
from datetime import datetime, timezone

import requests
from mem0 import MemoryClient

from src.types import GenerationResult, InteractionLog
from src.errors import ErrorCode

logger = logging.getLogger(__name__)
META_API_VERSION = "v19.0"


def hash_phone_number(phone_number: str) -> str:
    """Return SHA-256 hex digest of phone_number for PII-safe logging."""
    # Implementation stub
    pass


def send_whatsapp_message(phone_number: str, message_text: str, config) -> bool:
    """POST message to Meta API with up to 3 retries; return True on success."""
    # Implementation stub
    pass


def save_to_session(phone_number: str, question: str, answer: str, config) -> None:
    """Append question/answer pair to mem0.ai session; ignore mem0 failures."""
    # Implementation stub
    pass


def log_interaction(log: InteractionLog) -> None:
    """Emit a JSON-structured interaction log line."""
    # Implementation stub
    pass


def log_unanswered(phone_number_hash: str, message_text: str) -> None:
    """Append unanswered query to unanswered.log as a JSON line."""
    # Implementation stub
    pass


def run_reply_pipeline(
    phone_number: str,
    result: GenerationResult | None,
    question: str,
    intent: str,
    top_doc_id: str,
    similarity_score: float,
    start_time: float,
    config,
) -> None:
    """Send reply, save session, and log the completed interaction."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/query/sender.py`**: Write new file at `src/query/sender.py`
        - **Verification:** `test -f src/query/sender.py && echo exists`
    - [ ] **Add `requests` import** to `src/query/sender.py`: Add `import requests`
    - [ ] **Add `time` import** to `src/query/sender.py`: Add `import time`
    - [ ] **Add `hashlib` import** to `src/query/sender.py`: Add `import hashlib`
    - [ ] **Add `logging` import** to `src/query/sender.py`: Add `import logging`
    - [ ] **Add `datetime` import** to `src/query/sender.py`: Add `from datetime import datetime, timezone`
    - [ ] **Add `json` import** to `src/query/sender.py`: Add `import json`
    - [ ] **Add type imports** to `src/query/sender.py`: Add `from src.types import GenerationResult, InteractionLog`
    - [ ] **Add `ErrorCode` import** to `src/query/sender.py`: Add `from src.errors import ErrorCode`
    - [ ] **Add `hash_phone_number` function signature** to `src/query/sender.py`: Add `def hash_phone_number(phone_number: str) -> str:`
        - **Verification:** `grep "def hash_phone_number" src/query/sender.py`
    - [ ] **Add SHA-256 hash computation** in `hash_phone_number`: Return `hashlib.sha256(phone_number.encode()).hexdigest()`
        - **Verification:** `venv/bin/python -c "from src.query.sender import hash_phone_number; h=hash_phone_number('+1234567890'); assert len(h)==64; print('hash OK')"`
    - [ ] **Add `send_whatsapp_message` function signature** to `src/query/sender.py`: Add `def send_whatsapp_message(phone_number: str, message_text: str, config) -> bool:`
        - **Verification:** `grep "def send_whatsapp_message" src/query/sender.py`
    - [ ] **Add Meta API URL construction** in `send_whatsapp_message`: Build `url = f"https://graph.facebook.com/v19.0/{config.whatsapp_phone_number_id}/messages"`
        - **Verification:** `grep "graph.facebook.com" src/query/sender.py`
    - [ ] **Add request JSON body construction** in `send_whatsapp_message`: Build `{"messaging_product": "whatsapp", "to": phone_number, "type": "text", "text": {"body": message_text}}`
        - **Verification:** `grep "messaging_product" src/query/sender.py`
    - [ ] **Add retry loop** in `send_whatsapp_message`: Attempt POST up to 3 times with `attempts = 0`
    - [ ] **Add POST call** inside retry loop: Call `requests.post(url, headers={"Authorization": f"Bearer {config.whatsapp_token}"}, json=body)`
    - [ ] **Add success check** inside retry loop: If `response.status_code == 200`, return `True`
    - [ ] **Add backoff delay** inside retry loop: On non-200, sleep `2 ** attempts` seconds then increment `attempts`
        - **Verification:** `grep "2 \*\* attempts\|time.sleep" src/query/sender.py`
    - [ ] **Add failure log** after loop exhausted: Log `ERROR` with `error_code=ErrorCode.WHATSAPP_SEND_FAILED` and return `False`
        - **Verification:** `grep "WHATSAPP_SEND_FAILED" src/query/sender.py`
    - [ ] **Add `save_to_session` function signature** to `src/query/sender.py`: Add `def save_to_session(phone_number: str, question: str, answer: str, config) -> None:`
        - **Verification:** `grep "def save_to_session" src/query/sender.py`
    - [ ] **Add mem0 client construction** in `save_to_session`: Construct `MemoryClient(api_key=config.mem0_api_key)`
    - [ ] **Add mem0 add call** in `save_to_session`: Call `client.add([{"role": "user", "content": question}, {"role": "assistant", "content": answer}], user_id=phone_number)`
        - **Verification:** `grep "client.add" src/query/sender.py`
    - [ ] **Add mem0 exception handler** in `save_to_session`: Catch all exceptions; log `WARNING` with `error_code=ErrorCode.MEM0_UNAVAILABLE`; do not re-raise
    - [ ] **Add `log_interaction` function signature** to `src/query/sender.py`: Add `def log_interaction(log: InteractionLog) -> None:`
        - **Verification:** `grep "def log_interaction" src/query/sender.py`
    - [ ] **Add structured log emission** in `log_interaction`: Call `logging.getLogger("interaction").info(json.dumps(log.__dict__))`
        - **Verification:** `grep "json.dumps" src/query/sender.py`
    - [ ] **Add `log_unanswered` function signature** to `src/query/sender.py`: Add `def log_unanswered(phone_number_hash: str, message_text: str) -> None:`
        - **Verification:** `grep "def log_unanswered" src/query/sender.py`
    - [ ] **Add unanswered.log file append** in `log_unanswered`: Open `unanswered.log` in append mode; write JSON line with `timestamp`, `phone_number_hash`, `message_text`
        - **Verification:** `grep "unanswered.log" src/query/sender.py`
    - [ ] **Add `run_reply_pipeline` function signature** to `src/query/sender.py`: Add `def run_reply_pipeline(phone_number: str, result: GenerationResult | None, question: str, intent: str, top_doc_id: str, similarity_score: float, start_time: float, config) -> None:` that handles both answer and fallback paths, calls `send_whatsapp_message`, `save_to_session`, `log_interaction`, and `log_unanswered`
        - **Verification:** `grep "def run_reply_pipeline" src/query/sender.py`

### 3.9: Session Reset Job — `src/jobs/session_reset.py`
- **Objective:** Provide a callable job function that clears all mem0.ai sessions, used by the APScheduler cron job.
- **Success Criteria:** Function runs without exception when mem0.ai is available; logs INFO with session count; on failure logs ERROR and calls `send_alert` without crashing the scheduler.
- **Dependencies:** 2.1 (AppConfig), 3.10 (send_alert)
- **Estimated Actions:** 8
- **Rationale:** Daily session reset enforces the documented policy (docs Section 5) that no customer message history is retained across days, bounding PII exposure to a single calendar day.

<details>
<summary><strong>Boilerplate stub — `src/jobs/session_reset.py`</strong></summary>

```python
# src/jobs/session_reset.py
"""APScheduler job: clear all mem0.ai sessions at midnight."""

import logging
from mem0 import MemoryClient
from src.utils.alerting import send_alert

logger = logging.getLogger(__name__)


def reset_all_sessions(config) -> None:
    """Delete all mem0.ai sessions; alert admin on failure."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/jobs/__init__.py`**: Write empty file at `src/jobs/__init__.py`
        - **Verification:** `test -f src/jobs/__init__.py && echo exists`
    - [ ] **Create `src/jobs/session_reset.py`**: Write new file at `src/jobs/session_reset.py`
        - **Verification:** `test -f src/jobs/session_reset.py && echo exists`
    - [ ] **Add `mem0` import** to `src/jobs/session_reset.py`: Add `from mem0 import MemoryClient`
    - [ ] **Add `logging` import** to `src/jobs/session_reset.py`: Add `import logging`
    - [ ] **Add `reset_all_sessions` function signature** to `src/jobs/session_reset.py`: Add `def reset_all_sessions(config) -> None:`
        - **Verification:** `grep "def reset_all_sessions" src/jobs/session_reset.py`
    - [ ] **Add mem0 client construction** in `reset_all_sessions`: Construct `MemoryClient(api_key=config.mem0_api_key)`
    - [ ] **Add mem0 delete-all call** in `reset_all_sessions`: Call `client.delete_all()` to clear all stored sessions
        - **Verification:** `grep "delete_all" src/jobs/session_reset.py`
    - [ ] **Add success INFO log** in `reset_all_sessions`: Log `"session_reset_complete"` at INFO level
        - **Verification:** `grep "session_reset_complete" src/jobs/session_reset.py`

### 3.10: Alert Notification Utility — `src/utils/alerting.py`
- **Objective:** Provide a single `send_alert` function that POSTs a message to the configured Slack/email webhook, with stderr fallback on failure.
- **Success Criteria:** POST sent with `{"text": message}` body; on POST failure, message written to `sys.stderr`; function never raises.
- **Dependencies:** 2.1 (AppConfig)
- **Estimated Actions:** 8
- **Rationale:** Writing to `sys.stderr` on webhook failure prevents an infinite loop (alerting about a failed alert). Stderr output is captured by the system journal and visible in `journalctl`.

<details>
<summary><strong>Boilerplate stub — `src/utils/alerting.py`</strong></summary>

```python
# src/utils/alerting.py
"""Admin alert utility — POST to configured webhook; stderr fallback on failure."""

import sys
import logging
import requests

logger = logging.getLogger(__name__)


def send_alert(message: str, config) -> None:
    """POST alert message to ALERT_WEBHOOK_URL; never raises."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/utils/__init__.py`**: Write empty file at `src/utils/__init__.py`
        - **Verification:** `test -f src/utils/__init__.py && echo exists`
    - [ ] **Create `src/utils/alerting.py`**: Write new file at `src/utils/alerting.py`
        - **Verification:** `test -f src/utils/alerting.py && echo exists`
    - [ ] **Add `requests` import** to `src/utils/alerting.py`: Add `import requests`
    - [ ] **Add `sys` import** to `src/utils/alerting.py`: Add `import sys`
    - [ ] **Add `logging` import** to `src/utils/alerting.py`: Add `import logging`
    - [ ] **Add `send_alert` function signature** to `src/utils/alerting.py`: Add `def send_alert(message: str, config) -> None:`
        - **Verification:** `grep "def send_alert" src/utils/alerting.py`
    - [ ] **Add POST call** in `send_alert`: Call `requests.post(config.alert_webhook_url, json={"text": message}, timeout=5)`
        - **Verification:** `grep "alert_webhook_url" src/utils/alerting.py`
    - [ ] **Add exception handler** in `send_alert`: Catch all exceptions; write `f"[ALERT FAILED] {message}"` to `sys.stderr`; do not re-raise
        - **Verification:** `grep "ALERT FAILED\|sys.stderr" src/utils/alerting.py`

### Phase III Verification Checklist

```bash
# 1. All ingestion modules have valid syntax
venv/bin/python -m py_compile \
  src/ingestion/drive_sync.py \
  src/ingestion/extractor.py \
  src/ingestion/embedder.py && echo "ingestion syntax OK"

# 2. All query modules have valid syntax
venv/bin/python -m py_compile \
  src/query/classifier.py \
  src/query/retrieval.py \
  src/query/generator.py \
  src/query/sender.py && echo "query syntax OK"

# 3. All utility modules have valid syntax
venv/bin/python -m py_compile \
  src/webhook/server.py \
  src/jobs/session_reset.py \
  src/utils/alerting.py && echo "util syntax OK"

# 4. build_point_id returns deterministic ID
venv/bin/python -c "
from src.ingestion.embedder import build_point_id
assert build_point_id('doc123', 0) == 'doc123_0'
assert build_point_id('doc123', 99) == 'doc123_99'
print('build_point_id OK')
"

# 5. chunk_text filters short and whitespace chunks
venv/bin/python -c "
from src.ingestion.extractor import chunk_text
result = chunk_text('Valid content here\n\nHi\n\n   \n\nMore valid content here!')
for c in result:
    assert len(c.strip()) >= 20, f'Short chunk slipped through: {c!r}'
print('chunk_text filter OK, chunks:', len(result))
"

# 6. hash_phone_number produces 64-char SHA-256 hex string
venv/bin/python -c "
from src.query.sender import hash_phone_number
h = hash_phone_number('+1234567890')
assert len(h) == 64 and all(c in '0123456789abcdef' for c in h)
print('hash_phone_number OK:', h[:8] + '...')
"

# 7. verify_signature accepts correct HMAC and rejects tampered body
venv/bin/python -c "
import hmac, hashlib
from src.webhook.server import verify_signature
secret = 'test_secret'
body = b'hello world'
sig = 'sha256=' + hmac.new(secret.encode(), body, hashlib.sha256).hexdigest()
assert verify_signature(body, sig, secret) == True
assert verify_signature(b'tampered', sig, secret) == False
print('verify_signature OK')
"

# 8. SUPPORTED_MIME_TYPES contains all three expected types
venv/bin/python -c "
from src.ingestion.extractor import SUPPORTED_MIME_TYPES
assert 'application/vnd.google-apps.document' in SUPPORTED_MIME_TYPES
assert 'application/pdf' in SUPPORTED_MIME_TYPES
assert 'text/plain' in SUPPORTED_MIME_TYPES
print('SUPPORTED_MIME_TYPES OK')
"

# 9. All Phase III source files exist
for f in \
  src/ingestion/__init__.py src/ingestion/drive_sync.py \
  src/ingestion/extractor.py src/ingestion/embedder.py \
  src/webhook/__init__.py src/webhook/server.py \
  src/query/__init__.py src/query/classifier.py \
  src/query/retrieval.py src/query/generator.py src/query/sender.py \
  src/jobs/__init__.py src/jobs/session_reset.py \
  src/utils/__init__.py src/utils/alerting.py; do
  test -f "$f" && echo "OK: $f" || echo "MISSING: $f"
done
```

---

## Phase IV: Frontend Implementation

### 4.1: Not Applicable
- **Rationale:** This system has no web frontend. The customer interface is WhatsApp (managed by Meta). All administrative interaction is via logs, the Qdrant dashboard, and the runbook. No frontend implementation is required for v1.

---

## Phase V: Integration and Middleware

### 5.1: Application Entrypoint — `src/main.py`
- **Objective:** Wire all components together: load config, configure logging, start APScheduler with sync and session-reset jobs, register the initial sync call, and start the Flask server.
- **Success Criteria:** Running `python src/main.py` starts the server; first sync executes within 10 seconds of start; scheduler runs sync at `SYNC_INTERVAL_MINUTES` interval; session reset runs at `SESSION_RESET_CRON` schedule; SIGTERM triggers clean scheduler shutdown.
- **Dependencies:** 2.1 (config), 3.1 (sync), 3.4 (webhook server), 3.9 (session reset), 5.2 (scheduler), 7.1 (logging), 7.2 (metrics)
- **Estimated Actions:** 16
- **Rationale:** Running the initial sync synchronously before starting Flask ensures the vector store is populated before the first customer message arrives. APScheduler's `BackgroundScheduler` runs jobs in daemon threads so they do not block the Flask request loop.

<details>
<summary><strong>Boilerplate stub — `src/main.py`</strong></summary>

```python
# src/main.py
"""Application entrypoint: load config, start scheduler, run Flask server."""

import signal
from dotenv import load_dotenv
load_dotenv()

from apscheduler.schedulers.background import BackgroundScheduler
from apscheduler.events import EVENT_JOB_ERROR

from src.config import load_config
from src.utils.logging_config import configure_logging
from src.utils.tracing import configure_tracing
from src.webhook.server import app, configure as configure_server
from src.ingestion.drive_sync import run_delta_sync
from src.jobs.session_reset import reset_all_sessions
from src.utils.alerting import send_alert
import src.metadata_store as metadata_store


def main() -> None:
    config = load_config()
    configure_logging(config)
    configure_tracing(config)
    configure_server(config)

    scheduler = BackgroundScheduler()
    # Implementation stub — add jobs, listener, SIGTERM handler, initial sync
    scheduler.start()

    app.run(host="0.0.0.0", port=config.port)


if __name__ == "__main__":
    main()
```

</details>

- **Checklist:**
    - [ ] **Create `src/main.py`**: Write new file at `src/main.py`
        - **Verification:** `test -f src/main.py && echo exists`
    - [ ] **Add `load_config` import** to `src/main.py`: Add `from src.config import load_config`
    - [ ] **Add `configure_logging` import** to `src/main.py`: Add `from src.utils.logging_config import configure_logging`
    - [ ] **Add `app` import** to `src/main.py`: Add `from src.webhook.server import app`
    - [ ] **Add `run_delta_sync` import** to `src/main.py`: Add `from src.ingestion.drive_sync import run_delta_sync`
    - [ ] **Add `reset_all_sessions` import** to `src/main.py`: Add `from src.jobs.session_reset import reset_all_sessions`
    - [ ] **Add `BackgroundScheduler` import** to `src/main.py`: Add `from apscheduler.schedulers.background import BackgroundScheduler`
    - [ ] **Add `signal` import** to `src/main.py`: Add `import signal`
    - [ ] **Add `config` instantiation** in `src/main.py` main block: Call `config = load_config()`
    - [ ] **Add `configure_logging` call** in `src/main.py` main block: Call `configure_logging(config)`
    - [ ] **Add scheduler instantiation** in `src/main.py` main block: Call `scheduler = BackgroundScheduler()`
        - **Verification:** `grep "BackgroundScheduler()" src/main.py`
    - [ ] **Add interval job registration** in `src/main.py`: Call `scheduler.add_job(run_delta_sync, "interval", minutes=config.sync_interval_minutes, args=[config, metadata_store])`
        - **Verification:** `grep '"interval"' src/main.py`
    - [ ] **Add cron job registration** in `src/main.py`: Call `scheduler.add_job(reset_all_sessions, "cron", args=[config])` with cron trigger parsed from `config.session_reset_cron`
        - **Verification:** `grep '"cron"' src/main.py`
    - [ ] **Add scheduler start call** in `src/main.py`: Call `scheduler.start()` before Flask `app.run`
        - **Verification:** `grep "scheduler.start" src/main.py`
    - [ ] **Add initial sync call** in `src/main.py`: Call `run_delta_sync(config, metadata_store)` synchronously before Flask starts
        - **Verification:** `grep "run_delta_sync" src/main.py`
    - [ ] **Add Flask server start** in `src/main.py`: Call `app.run(host="0.0.0.0", port=config.port)`
        - **Verification:** `grep 'app.run.*host.*0.0.0.0' src/main.py`

### 5.2: APScheduler Job Error Handler
- **Objective:** Register a global APScheduler job error listener that calls `send_alert` whenever a scheduled job raises an unhandled exception.
- **Success Criteria:** APScheduler `EVENT_JOB_ERROR` listener fires on job exception; `send_alert` called with job id and exception message; scheduler continues running after error.
- **Dependencies:** 3.10 (send_alert), 5.1 (scheduler instance)
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] **Add `apscheduler.events` import** to `src/main.py`: Add `from apscheduler.events import EVENT_JOB_ERROR`
    - [ ] **Add `job_error_listener` function** to `src/main.py`: Add `def job_error_listener(event):` that calls `send_alert(f"Job {event.job_id} failed: {event.exception}", config)`
        - **Verification:** `grep "job_error_listener\|EVENT_JOB_ERROR" src/main.py`
    - [ ] **Add listener registration** in `src/main.py`: Call `scheduler.add_listener(job_error_listener, EVENT_JOB_ERROR)` before `scheduler.start()`
        - **Verification:** `grep "add_listener" src/main.py`
    - [ ] **Add SIGTERM handler** in `src/main.py`: Register `signal.signal(signal.SIGTERM, lambda s, f: scheduler.shutdown())` before server start
        - **Verification:** `grep "SIGTERM\|scheduler.shutdown" src/main.py`
    - [ ] **Add `scripts/run_sync.py`**: Write file at `scripts/run_sync.py` that loads config and calls `run_delta_sync(config, metadata_store)` as a one-shot CLI entrypoint
        - **Verification:** `test -f scripts/run_sync.py && echo exists`

### 5.3: WhatsApp Webhook Registration
- **Objective:** Register the public HTTPS webhook URL with the Meta Developer Console and verify end-to-end message delivery.
- **Success Criteria:** Meta sends GET verification request and receives correct `hub.challenge` value; test WhatsApp message from allowlisted number receives a response within 5 seconds.
- **Dependencies:** 3.4 (webhook server running), IX.2 (nginx with HTTPS configured)
- **Estimated Actions:** 6

- **Checklist:**
    - [ ] **Open Meta Developer Console** and navigate to the WhatsApp product for the app
    - [ ] **Enter webhook URL** `https://{domain}/webhook` in the webhook callback URL field
    - [ ] **Enter `WHATSAPP_VERIFY_TOKEN` value** in the verify token field
    - [ ] **Click Verify and Save** — confirm Meta receives HTTP 200 with challenge value
    - [ ] **Subscribe to `messages` webhook field** under Webhook Fields
    - [ ] **Send test WhatsApp message** from an allowlisted number and confirm reply received within 5 seconds

### Phase V Verification Checklist

```bash
# 1. src/main.py syntax valid
venv/bin/python -m py_compile src/main.py && echo "main.py syntax OK"

# 2. All required imports present in src/main.py
for sym in load_config configure_logging BackgroundScheduler run_delta_sync reset_all_sessions; do
  grep -q "$sym" src/main.py && echo "OK: $sym" || echo "MISSING: $sym"
done

# 3. Scheduler jobs registered (interval + cron)
grep -c "add_job" src/main.py
# expected: 2

# 4. SIGTERM handler registered
grep -q "SIGTERM" src/main.py && echo "SIGTERM handler OK"

# 5. Flask GET /webhook verification (local test)
# Start server in background, then:
# curl "http://localhost:$PORT/webhook?hub.mode=subscribe&hub.verify_token=$WHATSAPP_VERIFY_TOKEN&hub.challenge=test123"
# Expected output: test123

# 6. run_sync.py one-shot script exists and is importable
venv/bin/python -c "import scripts.run_sync" 2>&1 | grep -v "^$" || echo "run_sync importable"
```

---

## Phase VI: Testing

### 6.1: Unit Tests — `tests/test_extractor.py`
- **Objective:** Verify text extraction and chunking logic in isolation using mocked Drive API responses.
- **Success Criteria:** All 12 test cases pass; `pytest --cov=src/ingestion/extractor --cov-report=term` shows ≥ 80% coverage.
- **Dependencies:** 3.2 (extractor module complete)
- **Estimated Actions:** 14

- **Checklist:**
    - [ ] **Create `tests/__init__.py`**: Write empty file at `tests/__init__.py`
        - **Verification:** `test -f tests/__init__.py && echo exists`
    - [ ] **Create `tests/test_extractor.py`**: Write new file at `tests/test_extractor.py`
        - **Verification:** `test -f tests/test_extractor.py && echo exists`
    - [ ] **Add `pytest` import** to `tests/test_extractor.py`: Add `import pytest`
    - [ ] **Add `unittest.mock` import** to `tests/test_extractor.py`: Add `from unittest.mock import MagicMock`
    - [ ] **Add `build_chunks` import** to `tests/test_extractor.py`: Add `from src.ingestion.extractor import build_chunks, chunk_text`
    - [ ] **Add Google Docs mock fixture** to `tests/test_extractor.py`: Define `@pytest.fixture` returning a mock Drive client whose `files().export().execute()` returns `b"Section One\n\nSection Two\n\nSection Three"`
    - [ ] **Add test `test_google_docs_extraction`**: Assert `build_chunks` returns a list of 3 `TextChunk` objects with correct `text` values
    - [ ] **Add unsupported MIME type mock** to `tests/test_extractor.py`: Define mock file meta with `mimeType = "application/vnd.ms-excel"`
    - [ ] **Add test `test_unsupported_mime_returns_empty_list`**: Assert `build_chunks` returns `[]`
    - [ ] **Add test `test_chunk_text_double_newline_split`**: Call `chunk_text("A\n\nB\n\nC")` and assert result equals `["A", "B", "C"]`
    - [ ] **Add test `test_chunk_text_filters_short_chunks`**: Call `chunk_text("Hello\n\nHi")` and assert `"Hi"` (length 2) is excluded from result
    - [ ] **Add test `test_chunk_text_filters_whitespace_chunks`**: Call `chunk_text("Content\n\n   \n\nMore")` and assert whitespace-only chunk excluded
    - [ ] **Add test `test_chunk_text_truncates_long_chunk`**: Call `chunk_text("x" * 5000)` and assert returned chunk length equals 4096
    - [ ] **Add test `test_text_chunk_metadata_fields`**: Assert `TextChunk.document_id`, `TextChunk.drive_url`, and `TextChunk.chunk_index` match the values from the mock file meta
        - **Verification:** `venv/bin/pytest tests/test_extractor.py -v 2>&1 | tail -5`

### 6.2: Unit Tests — `tests/test_webhook.py`
- **Objective:** Verify signature verification, allowlist enforcement, message-type guards, and whitespace guards without calling external APIs.
- **Success Criteria:** All 11 test cases pass; Flask test client used throughout.
- **Dependencies:** 3.4 (webhook server complete)
- **Estimated Actions:** 13

- **Checklist:**
    - [ ] **Create `tests/test_webhook.py`**: Write new file at `tests/test_webhook.py`
        - **Verification:** `test -f tests/test_webhook.py && echo exists`
    - [ ] **Add `pytest` import** to `tests/test_webhook.py`: Add `import pytest`
    - [ ] **Add Flask test client fixture** to `tests/test_webhook.py`: Define `@pytest.fixture` returning `app.test_client()` with a mock config injected
    - [ ] **Add test `test_get_verify_token_match`**: GET `/webhook?hub.verify_token=correct&hub.challenge=xyz` — assert response body is `"xyz"`
    - [ ] **Add test `test_get_verify_token_mismatch`**: GET with wrong token — assert HTTP 403
    - [ ] **Add test `test_post_valid_signature`**: POST with correct HMAC signature — assert HTTP 200
    - [ ] **Add test `test_post_invalid_signature`**: POST with wrong `X-Hub-Signature-256` — assert HTTP 403
    - [ ] **Add test `test_post_non_allowlisted_sender`**: POST with phone number not in allowlist — assert `send_whatsapp_message` called with rejection message text `"Sorry, this service is not available to your number."`
    - [ ] **Add test `test_post_allowlisted_image_message`**: POST with `type="image"` from allowlisted number — assert `send_whatsapp_message` called with `"I can only answer text questions. Please type your question."`
    - [ ] **Add test `test_post_empty_body`**: POST with `body=""` — assert `send_whatsapp_message` called with `"Please type your question."`
    - [ ] **Add test `test_post_whitespace_body`**: POST with `body="   "` — assert `send_whatsapp_message` called with `"Please type your question."`
    - [ ] **Add test `test_post_valid_text_dispatches`**: POST with valid text from allowlisted number — assert `route_message` called with correct `phone_number` and `message_text`
    - [ ] **Add test `test_post_no_messages_field`**: POST with Meta payload containing no `messages` array — assert HTTP 200 with no side effects
    - [ ] **Add test `test_post_long_body_truncated`**: POST with body of 5000 chars — assert `route_message` receives body truncated to 4096 chars
        - **Verification:** `venv/bin/pytest tests/test_webhook.py -v 2>&1 | tail -5`

### 6.3: Unit Tests — `tests/test_retrieval.py`
- **Objective:** Verify retrieval query building, threshold filtering, result sorting, and no-answer signaling with mocked dependencies.
- **Success Criteria:** All 11 test cases pass; threshold filter applied before returning; empty post-filter list returns `None`.
- **Dependencies:** 3.6 (retrieval module complete)
- **Estimated Actions:** 13

- **Checklist:**
    - [ ] **Create `tests/test_retrieval.py`**: Write new file at `tests/test_retrieval.py`
        - **Verification:** `test -f tests/test_retrieval.py && echo exists`
    - [ ] **Add `pytest` import** to `tests/test_retrieval.py`: Add `import pytest`
    - [ ] **Add `unittest.mock` imports** to `tests/test_retrieval.py`: Add `from unittest.mock import patch, MagicMock`
    - [ ] **Add retrieval function imports** to `tests/test_retrieval.py`: Add `from src.query.retrieval import build_standalone_query, retrieve_chunks, run_retrieval`
    - [ ] **Add test `test_standalone_query_no_history`**: Call `build_standalone_query("what is the warranty?", [], mock_config)` — assert return value equals `"what is the warranty?"`
    - [ ] **Add test `test_standalone_query_with_history_calls_gpt4`**: Patch `openai.OpenAI`; call with non-empty session history — assert GPT-4 completion called once
    - [ ] **Add test `test_retrieve_chunks_above_threshold`**: Mock Qdrant search returning 3 results with scores `[0.9, 0.8, 0.76]` and threshold `0.75` — assert 3 `RetrievedChunk` objects returned
    - [ ] **Add test `test_retrieve_chunks_below_threshold_excluded`**: Mock Qdrant returning scores `[0.9, 0.74]` with threshold `0.75` — assert only 1 chunk returned
    - [ ] **Add test `test_retrieve_chunks_all_below_threshold`**: Mock Qdrant returning scores `[0.5, 0.6]` — assert empty list returned
    - [ ] **Add test `test_run_retrieval_empty_result_returns_none`**: Patch `retrieve_chunks` to return `[]` — assert `run_retrieval` returns `None`
    - [ ] **Add test `test_run_retrieval_sorts_by_score_descending`**: Mock unsorted chunks `[0.8, 0.9]` — assert returned list has `similarity_score` order `[0.9, 0.8]`
    - [ ] **Add test `test_qdrant_unavailability_returns_empty_list`**: Patch Qdrant client to raise exception — assert `retrieve_chunks` returns `[]`
    - [ ] **Add test `test_mem0_unavailability_returns_empty_session`**: Patch mem0 client to raise exception — assert `fetch_session_context` returns `[]`
    - [ ] **Add test `test_openai_condensation_failure_falls_back`**: Patch OpenAI to raise `OpenAIError` — assert `build_standalone_query` returns raw `message_text`
    - [ ] **Add test `test_retrieval_top_k_respected`**: Mock config with `retrieval_top_k=3`; assert Qdrant search called with `limit=3`
        - **Verification:** `venv/bin/pytest tests/test_retrieval.py -v 2>&1 | tail -5`

### 6.4: Integration Tests — `tests/test_pipeline_integration.py`
- **Objective:** Test the end-to-end query pipeline from classification through reply using a live local Qdrant and mocked OpenAI/Meta APIs.
- **Success Criteria:** All 8 test cases pass; formatted reply contains `Source:` line with drive URL; fallback message sent when no chunks found.
- **Dependencies:** All of Phase III complete, local Qdrant running
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] **Create `tests/test_pipeline_integration.py`**: Write new file at `tests/test_pipeline_integration.py`
        - **Verification:** `test -f tests/test_pipeline_integration.py && echo exists`
    - [ ] **Add Qdrant seed fixture** to `tests/test_pipeline_integration.py`: Define `@pytest.fixture` that upserts 3 test chunks into the `knowledge_base` collection with known text and drive URL, then yields, then deletes them
    - [ ] **Add test `test_product_question_returns_source_url`**: Patch OpenAI to return a canned answer; run full pipeline; assert reply contains `"Source:"` and the test drive URL
    - [ ] **Add test `test_out_of_scope_returns_decline`**: Patch classifier to return `OTHER`; assert reply contains `config.support_contact`
    - [ ] **Add test `test_greeting_returns_greeting_reply`**: Patch classifier to return `OTHER` with reason `"greeting"`; assert reply contains `"Hello"`
    - [ ] **Add test `test_no_answer_path_sends_fallback`**: Patch Qdrant to return no results above threshold; assert reply equals `config.fallback_message`
    - [ ] **Add test `test_follow_up_question_uses_session_context`**: Seed one session turn in mem0; run second query; assert condensation prompt includes prior turn content
    - [ ] **Add test `test_openai_generation_failure_sends_fallback`**: Patch generation to return `None`; assert reply equals `config.fallback_message`
    - [ ] **Add test `test_interaction_log_fields_complete`**: Capture log output; assert all 8 fields from `InteractionLog` present in JSON log line
    - [ ] **Add test `test_unanswered_query_logged_to_file`**: Force no-answer path; assert `unanswered.log` contains the query text
        - **Verification:** `venv/bin/pytest tests/test_pipeline_integration.py -v 2>&1 | tail -5`

### 6.5: Integration Tests — `tests/test_sync_integration.py`
- **Objective:** Verify delta sync correctly identifies new, modified, and deleted files and updates Qdrant and the metadata store accordingly.
- **Success Criteria:** All 8 test cases pass; unchanged files produce zero embedding API calls on re-sync; deleted file's Qdrant vectors removed.
- **Dependencies:** 3.1 (drive_sync), 1.1 (metadata_store), local Qdrant running
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] **Create `tests/test_sync_integration.py`**: Write new file at `tests/test_sync_integration.py`
        - **Verification:** `test -f tests/test_sync_integration.py && echo exists`
    - [ ] **Add Drive API mock fixture** to `tests/test_sync_integration.py`: Define `@pytest.fixture` returning a mock Drive client with 2 files having known IDs, names, and `modifiedTime` values
    - [ ] **Add test `test_initial_sync_indexes_all_files`**: Run `run_delta_sync` with mock; assert Qdrant collection contains points for both file IDs
    - [ ] **Add test `test_no_change_resync_skips_embedding`**: Run sync twice with same mock; assert OpenAI embed call count equals chunk count from first run only
    - [ ] **Add test `test_modified_file_reindexed`**: Update `modifiedTime` on one mock file; run sync; assert new embedding call made for that file
    - [ ] **Add test `test_deleted_file_vectors_removed`**: Remove one file from mock; run sync; assert Qdrant contains no points with that `document_id` in payload
    - [ ] **Add test `test_deleted_file_record_removed_from_metadata`**: Same setup as above; assert `metadata_store.get_file_record(deleted_id)` returns `None`
    - [ ] **Add test `test_qdrant_unavailable_aborts_sync`**: Patch Qdrant upsert to raise exception; assert `last_sync_timestamp` not updated
    - [ ] **Add test `test_drive_api_unavailable_sends_alert`**: Patch Drive client to raise exception; assert `send_alert` called once
    - [ ] **Add test `test_image_only_pdf_skipped_with_warning`**: Mock Drive export to return empty bytes for a PDF file; assert file not indexed and WARNING logged with `document_id`
        - **Verification:** `venv/bin/pytest tests/test_sync_integration.py -v 2>&1 | tail -5`

### Phase VI Verification Checklist

```bash
# 1. All test files exist
for f in tests/__init__.py tests/test_extractor.py tests/test_webhook.py \
          tests/test_retrieval.py tests/test_pipeline_integration.py tests/test_sync_integration.py; do
  test -f "$f" && echo "OK: $f" || echo "MISSING: $f"
done

# 2. All unit tests collected (no import errors)
venv/bin/pytest tests/test_extractor.py tests/test_webhook.py tests/test_retrieval.py \
  --collect-only 2>&1 | tail -3

# 3. Unit tests pass (extractor + webhook + retrieval)
venv/bin/pytest tests/test_extractor.py tests/test_webhook.py tests/test_retrieval.py -v

# 4. Extractor coverage ≥ 80%
venv/bin/pytest tests/test_extractor.py --cov=src/ingestion/extractor --cov-report=term-missing \
  2>&1 | grep "TOTAL"
# expected: coverage ≥ 80%

# 5. All test module names follow test_ prefix convention
ls tests/test_*.py | wc -l
# expected: 5

# 6. Integration tests collected without import errors
venv/bin/pytest tests/test_pipeline_integration.py tests/test_sync_integration.py \
  --collect-only 2>&1 | tail -3
```

---

## Phase VII: Observability

### 7.1: Structured Logging — `src/utils/logging_config.py`
- **Objective:** Configure the root Python logger to emit JSON-structured lines to stdout, with log rotation, and define exact log event formats for all key system events.
- **Success Criteria:** Every log line is valid JSON; base fields `timestamp`, `level`, `module`, `message` present on all lines; interaction log contains all 8 fields; raw phone numbers absent from all log formats.
- **Dependencies:** 2.2 (InteractionLog fields)
- **Estimated Actions:** 14
- **Rationale:** JSON logs are machine-parseable by any log aggregator (ELK, Loki, CloudWatch) without custom parsing rules. Rotating at 100 MB with 5 backups bounds disk usage at ~500 MB maximum.
- **Presumption:** `python-json-logger==3.2.1` is installed (in `requirements.txt`).

<details>
<summary><strong>Boilerplate stub — `src/utils/logging_config.py`</strong></summary>

```python
# src/utils/logging_config.py
"""JSON structured logging configuration."""

import sys
import logging
from logging.handlers import RotatingFileHandler
from pythonjsonlogger import jsonlogger

# Log event field name constants
LOG_SYNC_START = "sync_start"         # fields: folder_count, last_sync_time
LOG_SYNC_COMPLETE = "sync_complete"   # fields: files_new, files_modified, files_deleted, duration_ms
LOG_SYNC_FILE_SKIP = "sync_file_skip" # fields: document_id, reason
LOG_UNANSWERED = "unanswered_query"   # fields: phone_number_hash, message_preview
LOG_ALERT_SENT = "alert_sent"         # fields: webhook_url_domain


def configure_logging(config) -> None:
    """Attach JSON stdout + rotating file handlers to the root logger."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/utils/logging_config.py`**: Write new file at `src/utils/logging_config.py`
        - **Verification:** `test -f src/utils/logging_config.py && echo exists`
    - [ ] **Add `logging` import** to `src/utils/logging_config.py`: Add `import logging`
    - [ ] **Add `logging.handlers` import** to `src/utils/logging_config.py`: Add `from logging.handlers import RotatingFileHandler`
    - [ ] **Add `pythonjsonlogger` import** to `src/utils/logging_config.py`: Add `from pythonjsonlogger import jsonlogger`
        - **Verification:** `grep "pythonjsonlogger" src/utils/logging_config.py`
    - [ ] **Add `configure_logging` function signature** to `src/utils/logging_config.py`: Add `def configure_logging(config) -> None:`
        - **Verification:** `grep "def configure_logging" src/utils/logging_config.py`
    - [ ] **Add JSON formatter construction** in `configure_logging`: Construct `jsonlogger.JsonFormatter("%(asctime)s %(levelname)s %(module)s %(message)s")`
        - **Verification:** `grep "JsonFormatter" src/utils/logging_config.py`
    - [ ] **Add stdout handler** in `configure_logging`: Construct `logging.StreamHandler(sys.stdout)` with the JSON formatter attached
        - **Verification:** `grep "StreamHandler\|sys.stdout" src/utils/logging_config.py`
    - [ ] **Add rotating file handler** in `configure_logging`: Construct `RotatingFileHandler("app.log", maxBytes=config.log_max_bytes, backupCount=config.log_backup_count)` with the JSON formatter attached
        - **Verification:** `grep "RotatingFileHandler\|log_max_bytes" src/utils/logging_config.py`
    - [ ] **Add root logger configuration** in `configure_logging`: Call `logging.getLogger().setLevel(logging.INFO)` and attach both handlers
    - [ ] **Define `LOG_SYNC_START` format comment** in `src/utils/logging_config.py`: Add a module-level comment documenting fields: `event`, `folder_count`, `last_sync_time`
    - [ ] **Define `LOG_SYNC_COMPLETE` format comment**: Fields: `event`, `files_new`, `files_modified`, `files_deleted`, `duration_ms`
    - [ ] **Define `LOG_SYNC_FILE_SKIP` format comment**: Fields: `event`, `document_id`, `reason`
    - [ ] **Define `LOG_UNANSWERED_QUERY` format comment**: Fields: `event`, `phone_number_hash`, `message_preview` (first 50 chars of message)
    - [ ] **Define `LOG_ALERT_SENT` format comment**: Fields: `event`, `webhook_url_domain` (domain portion only, not full URL)
        - **Verification:** `grep "LOG_SYNC_START\|LOG_SYNC_COMPLETE\|LOG_UNANSWERED" src/utils/logging_config.py`

### 7.2: Metrics — `src/utils/metrics.py`
- **Objective:** Define and register all Prometheus metrics and expose them via a `/metrics` endpoint.
- **Success Criteria:** All 8 metrics registered at module import; `/metrics` returns valid Prometheus text format; `query_volume` increments on each completed query; `query_latency_ms` observed with correct value.
- **Dependencies:** 3.4 (Flask app instance)
- **Estimated Actions:** 12
- **Rationale:** Prometheus-format metrics integrate with Grafana, enabling dashboard creation without custom tooling. The `retrieval_hit_rate` and `fallback_rate` gauges are the primary quality indicators for the RAG system and should be monitored for degradation.
- **Presumption:** `prometheus-client==0.21.1` is installed.

<details>
<summary><strong>Boilerplate stub — `src/utils/metrics.py`</strong></summary>

```python
# src/utils/metrics.py
"""Prometheus metric definitions for the RAG pipeline."""

from prometheus_client import Counter, Histogram, Gauge, generate_latest, CONTENT_TYPE_LATEST

LATENCY_BUCKETS = [50, 100, 250, 500, 1000, 2500, 5000, 10000]

query_volume = Counter("rag_query_total", "Total number of queries processed")
query_latency_ms = Histogram("rag_query_latency_ms", "End-to-end query latency ms", buckets=LATENCY_BUCKETS)
sync_duration_ms = Histogram("rag_sync_duration_ms", "Drive sync duration ms")
retrieval_hit_rate = Gauge("rag_retrieval_hit_rate", "Fraction of queries with chunks above threshold")
fallback_rate = Gauge("rag_fallback_rate", "Fraction of queries resulting in fallback message")
classification_latency_ms = Histogram("rag_classification_latency_ms", "Classification stage latency ms", buckets=LATENCY_BUCKETS)
retrieval_latency_ms = Histogram("rag_retrieval_latency_ms", "Retrieval stage latency ms", buckets=LATENCY_BUCKETS)
generation_latency_ms = Histogram("rag_generation_latency_ms", "Generation stage latency ms", buckets=LATENCY_BUCKETS)
reply_latency_ms = Histogram("rag_reply_latency_ms", "Reply stage latency ms", buckets=LATENCY_BUCKETS)
```

</details>

- **Checklist:**
    - [ ] **Create `src/utils/metrics.py`**: Write new file at `src/utils/metrics.py`
        - **Verification:** `test -f src/utils/metrics.py && echo exists`
    - [ ] **Add `prometheus_client` imports** to `src/utils/metrics.py`: Add `from prometheus_client import Counter, Histogram, Gauge, generate_latest, CONTENT_TYPE_LATEST`
        - **Verification:** `grep "from prometheus_client" src/utils/metrics.py`
    - [ ] **Add `query_volume` counter** to `src/utils/metrics.py`: Add `query_volume = Counter("rag_query_total", "Total number of queries processed")`
        - **Verification:** `grep "rag_query_total" src/utils/metrics.py`
    - [ ] **Add `query_latency_ms` histogram** to `src/utils/metrics.py`: Add `query_latency_ms = Histogram("rag_query_latency_ms", "End-to-end query latency in ms", buckets=[100, 500, 1000, 2500, 5000, 10000])`
    - [ ] **Add `sync_duration_ms` histogram** to `src/utils/metrics.py`: Add `sync_duration_ms = Histogram("rag_sync_duration_ms", "Duration of each Drive sync run in ms")`
        - **Verification:** `grep "rag_sync_duration_ms" src/utils/metrics.py`
    - [ ] **Add `retrieval_hit_rate` gauge** to `src/utils/metrics.py`: Add `retrieval_hit_rate = Gauge("rag_retrieval_hit_rate", "Fraction of queries with at least one chunk above threshold")`
        - **Verification:** `grep "rag_retrieval_hit_rate" src/utils/metrics.py`
    - [ ] **Add `fallback_rate` gauge** to `src/utils/metrics.py`: Add `fallback_rate = Gauge("rag_fallback_rate", "Fraction of queries resulting in fallback message")`
        - **Verification:** `grep "rag_fallback_rate" src/utils/metrics.py`
    - [ ] **Add `classification_latency_ms` histogram** to `src/utils/metrics.py`: Add with buckets `[50, 100, 250, 500, 1000, 2500]`
    - [ ] **Add `retrieval_latency_ms` histogram** to `src/utils/metrics.py`: Add with same buckets as classification
    - [ ] **Add `generation_latency_ms` histogram** to `src/utils/metrics.py`: Add with same buckets as classification
    - [ ] **Add `reply_latency_ms` histogram** to `src/utils/metrics.py`: Add with same buckets as classification
        - **Verification:** `grep -c "Histogram\|Counter\|Gauge" src/utils/metrics.py`
    - [ ] **Add `GET /metrics` route** to `src/webhook/server.py`: Register `@app.route("/metrics", methods=["GET"])` that returns `generate_latest()` with `content_type=CONTENT_TYPE_LATEST`
        - **Verification:** `grep '"/metrics"' src/webhook/server.py`

### 7.3: Distributed Tracing — `src/utils/tracing.py`
- **Objective:** Initialise an OpenTelemetry tracer and provide helper functions to create spans for each pipeline stage.
- **Success Criteria:** Tracer initialised with service name `rag-whatsapp`; spans created for intake, classification, retrieval, generation, and reply stages; `phone_number_hash`, `intent`, and `similarity_score` attributes set on appropriate spans.
- **Dependencies:** 2.1 (AppConfig)
- **Estimated Actions:** 10
- **Rationale:** Distributed traces give per-request latency breakdowns across pipeline stages, which is essential for diagnosing which stage causes p95 latency to exceed the 5-second target.
- **Presumption:** `opentelemetry-sdk==1.30.0` and `opentelemetry-exporter-otlp==1.30.0` are installed.

<details>
<summary><strong>Boilerplate stub — `src/utils/tracing.py`</strong></summary>

```python
# src/utils/tracing.py
"""OpenTelemetry tracer initialisation."""

from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter


def configure_tracing(config) -> trace.Tracer:
    """Initialise OTLP tracing and return a tracer for 'rag-whatsapp'."""
    # Implementation stub
    pass
```

</details>

- **Checklist:**
    - [ ] **Create `src/utils/tracing.py`**: Write new file at `src/utils/tracing.py`
        - **Verification:** `test -f src/utils/tracing.py && echo exists`
    - [ ] **Add `opentelemetry.trace` import** to `src/utils/tracing.py`: Add `from opentelemetry import trace`
    - [ ] **Add `opentelemetry.sdk.trace` import** to `src/utils/tracing.py`: Add `from opentelemetry.sdk.trace import TracerProvider`
    - [ ] **Add OTLP exporter import** to `src/utils/tracing.py`: Add `from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter`
    - [ ] **Add `BatchSpanProcessor` import** to `src/utils/tracing.py`: Add `from opentelemetry.sdk.trace.export import BatchSpanProcessor`
    - [ ] **Add `configure_tracing` function signature** to `src/utils/tracing.py`: Add `def configure_tracing(config) -> trace.Tracer:`
        - **Verification:** `grep "def configure_tracing" src/utils/tracing.py`
    - [ ] **Add `TracerProvider` construction** in `configure_tracing`
        - **Verification:** `grep "TracerProvider" src/utils/tracing.py`
    - [ ] **Add OTLP exporter construction** in `configure_tracing`: Construct `OTLPSpanExporter(endpoint=config.otlp_endpoint)`
        - **Verification:** `grep "otlp_endpoint\|OTLPSpanExporter" src/utils/tracing.py`
    - [ ] **Add `BatchSpanProcessor` registration** in `configure_tracing`: Call `provider.add_span_processor(BatchSpanProcessor(exporter))`
        - **Verification:** `grep "BatchSpanProcessor" src/utils/tracing.py`
    - [ ] **Add tracer return** in `configure_tracing`: Call `trace.set_tracer_provider(provider)` and return `trace.get_tracer("rag-whatsapp")`
        - **Verification:** `grep "rag-whatsapp" src/utils/tracing.py`

### Phase VII Verification Checklist

```bash
# 1. All observability modules have valid syntax
venv/bin/python -m py_compile \
  src/utils/logging_config.py \
  src/utils/metrics.py \
  src/utils/tracing.py && echo "observability syntax OK"

# 2. Prometheus metrics importable and all 8 metric names present
venv/bin/python -c "
import src.utils.metrics as m
names = [
    'rag_query_total', 'rag_query_latency_ms', 'rag_sync_duration_ms',
    'rag_retrieval_hit_rate', 'rag_fallback_rate',
    'rag_classification_latency_ms', 'rag_retrieval_latency_ms',
    'rag_generation_latency_ms',
]
# Check all names appear in module source
import inspect, src.utils.metrics
src_text = inspect.getsource(src.utils.metrics)
for n in names:
    assert n in src_text, f'missing metric: {n}'
print('all 8 metrics present')
"

# 3. /metrics route registered
grep -q '"/metrics"' src/webhook/server.py && echo "/metrics route OK"

# 4. JSON formatter used (not plain text)
grep -q "JsonFormatter" src/utils/logging_config.py && echo "JSON formatter OK"

# 5. configure_tracing sets service name rag-whatsapp
grep -q "rag-whatsapp" src/utils/tracing.py && echo "tracer name OK"

# 6. RotatingFileHandler with configurable maxBytes
grep -q "log_max_bytes\|maxBytes" src/utils/logging_config.py && echo "rotation config OK"
```

---

## Phase VIII: Documentation

### 8.1: Runbook — `docs/runbook.md`
- **Objective:** Write a runbook with exact command sequences for service startup and recovery from all failure modes defined in documentation Section 7.
- **Success Criteria:** All 6 failure modes from documentation Section 7 have a runbook entry; each entry has detection step, root cause explanation, and recovery command sequence.
- **Dependencies:** All of Phase III
- **Estimated Actions:** 9

- **Checklist:**
    - [ ] **Create `docs/runbook.md`**: Write new file at `docs/runbook.md`
        - **Verification:** `test -f docs/runbook.md && echo exists`
    - [ ] **Add "Service Startup" section** to `docs/runbook.md`: Include commands `source venv/bin/activate`, `python src/main.py`, and verification step `curl http://localhost:{PORT}/metrics`
    - [ ] **Add "Drive Sync Failure" section** to `docs/runbook.md`: Detection via Slack alert; root cause: expired service account token or Drive API outage; recovery: `gcloud iam service-accounts keys create ...` to refresh key, then `python scripts/run_sync.py`
    - [ ] **Add "Qdrant Unavailable" section** to `docs/runbook.md`: Detection via ERROR log with `QDRANT_UNAVAILABLE`; recovery: `systemctl restart qdrant` (or `docker restart qdrant`), then `python scripts/run_sync.py`
    - [ ] **Add "OpenAI API Unavailable" section** to `docs/runbook.md`: Detection via ERROR logs; verify key with `curl https://api.openai.com/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"`; system auto-recovers on next request when API is restored
    - [ ] **Add "mem0.ai Unavailable" section** to `docs/runbook.md`: Note system degrades gracefully to stateless; verify key with `python3 -c "from mem0 import MemoryClient; MemoryClient(api_key='...')"`; no manual recovery required
    - [ ] **Add "Meta WhatsApp Send Failure" section** to `docs/runbook.md`: Detection via `WHATSAPP_SEND_FAILED` ERROR log; check token validity with `curl -H "Authorization: Bearer $WHATSAPP_TOKEN" https://graph.facebook.com/v19.0/me`; refresh token in Meta Developer Console and update `.env`
    - [ ] **Add "Unanswered Query Review" section** to `docs/runbook.md`: Command `cat unanswered.log | python3 -c "import sys,json; [print(json.loads(l)['message_text']) for l in sys.stdin]"` to list unanswered queries; process: identify content gaps and add documents to watched Drive folders
    - [ ] **Add "Log Inspection" section** to `docs/runbook.md`: Command `journalctl -u rag-whatsapp -f` to tail logs; command `journalctl -u rag-whatsapp --since "1 hour ago" | grep QDRANT_UNAVAILABLE` to filter by error code
        - **Verification:** `grep -c "^##" docs/runbook.md`

### 8.2: API Documentation — `docs/api.md`
- **Objective:** Document the webhook endpoint contract and the `/metrics` endpoint with example requests and responses.
- **Success Criteria:** `GET /webhook` documented with all query params; `POST /webhook` includes an example Meta payload JSON; `/metrics` shows example Prometheus output.
- **Dependencies:** 3.4 (webhook server)
- **Estimated Actions:** 6

- **Checklist:**
    - [ ] **Create `docs/api.md`**: Write new file at `docs/api.md`
        - **Verification:** `test -f docs/api.md && echo exists`
    - [ ] **Document `GET /webhook`** in `docs/api.md`: Include query params `hub.mode`, `hub.verify_token`, `hub.challenge`; show example request URL and expected response body (the challenge value)
        - **Verification:** `grep "hub.verify_token\|hub.challenge" docs/api.md`
    - [ ] **Document `POST /webhook`** in `docs/api.md`: Include full example Meta message payload JSON; state that all responses are HTTP 200 (except 403 for invalid signature)
        - **Verification:** `grep "messaging_product\|HTTP 200" docs/api.md`
    - [ ] **Document `GET /metrics`** in `docs/api.md`: Include 5-line example Prometheus output showing `rag_query_total` and `rag_query_latency_ms`
        - **Verification:** `grep "rag_query_total" docs/api.md`
    - [ ] **Update `README.md`**: Add "Architecture" section with the ASCII diagram from documentation Section 3; add "Setup" section referencing `.env.example`; add "Running" section with `python src/main.py`; add link to `docs/runbook.md`
        - **Verification:** `grep "runbook.md\|env.example" README.md`

### Phase VIII Verification Checklist

```bash
# 1. Both docs files exist
test -f docs/runbook.md && echo "runbook OK"
test -f docs/api.md && echo "api.md OK"

# 2. Runbook covers all 6 failure modes from docs Section 7
for section in "Drive Sync Failure" "Qdrant Unavailable" \
               "OpenAI API Unavailable" "mem0.ai Unavailable" \
               "Meta WhatsApp Send Failure" "Unanswered Query"; do
  grep -q "$section" docs/runbook.md && echo "OK: $section" || echo "MISSING: $section"
done

# 3. API docs cover all 3 endpoints
for endpoint in "GET /webhook" "POST /webhook" "GET /metrics"; do
  grep -q "$endpoint" docs/api.md && echo "OK: $endpoint" || echo "MISSING: $endpoint"
done

# 4. README references runbook and .env.example
grep -q "runbook.md" README.md && echo "README runbook link OK"
grep -q "env.example" README.md && echo "README env.example link OK"
```

---

## Phase IX: Deployment

### 9.1: Environment Variables — `.env.example`
- **Objective:** Finalise `.env.example` with all 28 variables, types, descriptions, and example values; commit to source control.
- **Success Criteria:** File contains all 28 variables; every variable has an inline comment describing its purpose; `.env` is in `.gitignore`; `.env.example` committed.
- **Dependencies:** All phases (all variables discovered)
- **Estimated Actions:** 9

- **Checklist:**
    - [ ] **Verify all 28 variables present** in `.env.example`: Check against the complete list in `AppConfig` fields (Section 2.1 checklist)
        - **Verification:** `grep -c "^[A-Z_]*=" .env.example`
    - [ ] **Add inline comment** for each variable in `.env.example`: Each line has `# <description>` comment above it
    - [ ] **Add `.env` entry** to `.gitignore`: Append `.env` if not present
        - **Verification:** `grep "^\.env$" .gitignore`
    - [ ] **Add `*.log` entry** to `.gitignore`: Append `*.log` to prevent `unanswered.log` and `app.log` from being committed
        - **Verification:** `grep "\*\.log" .gitignore`
    - [ ] **Add `data/` entry** to `.gitignore`: Append `data/` to prevent `metadata.db` from being committed
        - **Verification:** `grep "^data/" .gitignore`
    - [ ] **Add `venv/` entry** to `.gitignore`: Append `venv/` if not present
        - **Verification:** `grep "^venv/" .gitignore`
    - [ ] **Stage `.env.example`** with `git add .env.example`
    - [ ] **Stage `.gitignore`** with `git add .gitignore`
    - [ ] **Verify `requirements.txt` has all `==` pinned versions**: Run `grep -v "==" requirements.txt` and assert zero output
        - **Verification:** `grep -v "==" requirements.txt | grep -v "^#" | grep -v "^$"` → expected: zero output

### 9.2: VPS Deployment — System Setup
- **Objective:** Provision the VPS and install all system-level dependencies for a clean deployment.
- **Success Criteria:** `python3 --version` returns 3.11.x; Qdrant container running and responding on port 6333; nginx installed with valid TLS certificate.
- **Dependencies:** 9.1 (env vars finalised)
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] **Provision VPS** with Ubuntu 22.04 LTS, minimum 2 vCPU, 4 GB RAM
    - [ ] **Install Python 3.11** with `apt-get install -y python3.11 python3.11-venv`
        - **Verification:** `python3.11 --version`
    - [ ] **Install Docker** with `apt-get install -y docker.io` for running Qdrant
        - **Verification:** `docker --version`
    - [ ] **Start Qdrant container**: Run `docker run -d -p 6333:6333 qdrant/qdrant:v1.9.2` and confirm `curl http://localhost:6333/healthz` returns HTTP 200
        - **Verification:** `curl -s http://localhost:6333/healthz`
    - [ ] **Install nginx** with `apt-get install -y nginx`
        - **Verification:** `nginx -v`
    - [ ] **Install Certbot** with `apt-get install -y certbot python3-certbot-nginx`
    - [ ] **Obtain TLS certificate**: Run `certbot --nginx -d {domain}` and confirm certificate installed
        - **Verification:** `curl -s -o /dev/null -w "%{http_code}" https://{domain}/` → expected: 200 or 301
    - [ ] **Configure nginx site** at `/etc/nginx/sites-available/rag-whatsapp`: Add `location /webhook` and `location /metrics` proxy_pass blocks to `localhost:{PORT}`
        - **Verification:** `nginx -t` → expected output: `syntax is ok`
    - [ ] **Enable nginx site** with `ln -s /etc/nginx/sites-available/rag-whatsapp /etc/nginx/sites-enabled/` and reload nginx
        - **Verification:** `systemctl status nginx | grep "active (running)"`
    - [ ] **Verify nginx TLS**: Run `curl -s -o /dev/null -w "%{http_code}" https://{domain}/webhook?hub.verify_token=test` — assert response received (non-connection error)

### 9.3: VPS Deployment — Application Install
- **Objective:** Deploy application code, install dependencies, initialise databases, and register the systemd service.
- **Success Criteria:** Service starts without errors; `systemctl status rag-whatsapp` shows `active (running)`; first sync completes within configured interval.
- **Dependencies:** 9.2 (system setup complete)
- **Estimated Actions:** 12

- **Checklist:**
    - [ ] **Clone repository** to `/opt/rag-whatsapp` with `git clone {repo_url} /opt/rag-whatsapp`
        - **Verification:** `test -d /opt/rag-whatsapp/.git && echo "repo OK"`
    - [ ] **Copy `.env`** to `/opt/rag-whatsapp/.env` with production values populated
        - **Verification:** `test -f /opt/rag-whatsapp/.env && echo ".env OK"`
    - [ ] **Copy service account JSON** to path matching `GOOGLE_SERVICE_ACCOUNT_JSON` value in `.env`
    - [ ] **Create virtual environment** at `/opt/rag-whatsapp/venv` with `python3.11 -m venv /opt/rag-whatsapp/venv`
        - **Verification:** `test -f /opt/rag-whatsapp/venv/bin/python && echo "venv OK"`
    - [ ] **Install dependencies** with `/opt/rag-whatsapp/venv/bin/pip install -r /opt/rag-whatsapp/requirements.txt`
        - **Verification:** `/opt/rag-whatsapp/venv/bin/pip check` → expected: `No broken requirements`
    - [ ] **Initialise metadata store**: Run `/opt/rag-whatsapp/venv/bin/python scripts/init_db.py` and confirm printed confirmation
        - **Verification:** `sqlite3 /opt/rag-whatsapp/data/metadata.db ".tables"` → expected output includes `file_records  sync_state`
    - [ ] **Initialise Qdrant collection**: Run `/opt/rag-whatsapp/venv/bin/python scripts/init_qdrant.py` and confirm printed confirmation
        - **Verification:** `curl -s http://localhost:6333/collections/$QDRANT_COLLECTION | python3 -c "import sys,json; d=json.load(sys.stdin); print('collection OK:', d['result']['config']['params']['vectors']['size'])"`
    - [ ] **Write systemd service file** at `/etc/systemd/system/rag-whatsapp.service` with `ExecStart=/opt/rag-whatsapp/venv/bin/python src/main.py`, `WorkingDirectory=/opt/rag-whatsapp`, `EnvironmentFile=/opt/rag-whatsapp/.env`, `Restart=always`
        - **Verification:** `test -f /etc/systemd/system/rag-whatsapp.service && echo "service file OK"`
    - [ ] **Reload systemd** with `systemctl daemon-reload`
    - [ ] **Enable service** with `systemctl enable rag-whatsapp`
    - [ ] **Start service** with `systemctl start rag-whatsapp`
    - [ ] **Verify service active**: Run `systemctl status rag-whatsapp` and confirm `Active: active (running)`
        - **Verification:** `systemctl is-active rag-whatsapp`

### 9.4: Rollback Plan
- **Objective:** Define the exact command sequence to revert to the prior commit if a deployment causes failures.
- **Success Criteria:** Following steps restores the service to the prior working state; `systemctl status rag-whatsapp` shows `active (running)` after rollback.
- **Dependencies:** 9.3 (service running)
- **Estimated Actions:** 6

- **Checklist:**
    - [ ] **Stop the service**: Run `systemctl stop rag-whatsapp` on the VPS
        - **Verification:** `systemctl is-active rag-whatsapp` → expected: `inactive`
    - [ ] **Revert code**: Run `git -C /opt/rag-whatsapp checkout {previous_commit_sha}`
        - **Verification:** `git -C /opt/rag-whatsapp log -1 --oneline`
    - [ ] **Reinstall dependencies**: Run `/opt/rag-whatsapp/venv/bin/pip install -r /opt/rag-whatsapp/requirements.txt`
        - **Verification:** `/opt/rag-whatsapp/venv/bin/pip check` → expected: `No broken requirements`
    - [ ] **Restart service**: Run `systemctl start rag-whatsapp`
    - [ ] **Verify service active**: Run `systemctl status rag-whatsapp` and confirm `Active: active (running)`
        - **Verification:** `systemctl is-active rag-whatsapp` → expected: `active`
    - [ ] **Record incident**: Append entry to `INCIDENTS.md` with fields `date`, `failing_commit`, `reverted_to_commit`, `symptom`, `resolution`

### Phase IX Verification Checklist

```bash
# 1. .gitignore contains all required entries
for entry in ".env" "*.log" "data/" "venv/"; do
  grep -qF "$entry" .gitignore && echo "OK: $entry" || echo "MISSING: $entry"
done

# 2. All requirements.txt entries are == pinned (no ranges)
grep -v "^#" requirements.txt | grep -v "^$" | grep -v "==" && echo "UNPINNED FOUND" || echo "all pinned OK"

# 3. Service file has required fields
for field in ExecStart WorkingDirectory EnvironmentFile "Restart=always"; do
  grep -q "$field" /etc/systemd/system/rag-whatsapp.service && echo "OK: $field" || echo "MISSING: $field"
done

# 4. Service is active
systemctl is-active rag-whatsapp

# 5. /metrics endpoint responds
curl -s "http://localhost:$METRICS_PORT/metrics" | grep "rag_query_total"

# 6. Qdrant collection has correct vector dimension
curl -s "http://localhost:6333/collections/$QDRANT_COLLECTION" | \
  python3 -c "import sys,json; d=json.load(sys.stdin); \
  size=d['result']['config']['params']['vectors']['size']; \
  assert size == 1536, f'wrong size: {size}'; print('dimension OK')"

# 7. HTTPS webhook responds (Meta verification flow)
curl -s -o /dev/null -w "%{http_code}" \
  "https://{domain}/webhook?hub.mode=subscribe&hub.verify_token=$WHATSAPP_VERIFY_TOKEN&hub.challenge=probe123"
# expected: 200

# 8. .env not tracked by git
git status .env 2>&1 | grep -q "nothing to commit\|untracked" || git ls-files --error-unmatch .env 2>&1 | grep -q "error" && echo ".env not tracked OK"
```

---

*Pass 4 complete. Plan ready for implementation.*
