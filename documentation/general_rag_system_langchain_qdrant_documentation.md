# RAG System with LangChain and Qdrant — Feature Documentation

**Status:** Complete
**Created:** 2026-02-18
**Feature:** RAG System (Retrieval-Augmented Generation) with LangChain and Qdrant

---

## 1. Overview

A document Q&A system that answers questions about private/internal documents by retrieving relevant context from a Qdrant vector store at query time and grounding LLM-generated responses in that retrieved context.

**Problem solved:** LLMs have a knowledge cutoff and no access to private/internal documents. This system closes that gap by indexing documents into a vector store and injecting retrieved context into every LLM prompt at query time — without fine-tuning the model.

**Consumers:** Both human end-users (via a UI or direct API calls) and internal backend services.

**Success criteria:**
- Answers are accurate and grounded in retrieved documents
- Every answer includes source citations (file, author, date)
- Retrieval surfaces the most relevant chunks for the query
- A confidence score accompanies every response

---

## 2. Scope

### In scope
- Ingestion of documents from a local file system via a batch script
- Support for PDF, DOCX, TXT, MD, HTML, and CSV file formats
- Preprocessing, chunking, embedding, and storing documents in Qdrant
- Query pipeline: query rewriting → retrieval → reranking → LLM answer generation
- REST API (FastAPI) with two primary endpoints: `POST /ingest` and `POST /query`
- Document versioning: re-ingestion replaces old vectors with new ones (hard delete + re-insert)
- Chat history support (caller-provided, stateless server)

### Out of scope
- Real-time web search or live internet retrieval
- LLM fine-tuning
- Multi-modal content (images, audio, video)
- Server-side session state management
- Authentication (security relies on internal network isolation)
- Metrics dashboards or APM integration (application logs only)

---

## 3. Process Flow

### 3.1 Ingestion Pipeline

```
[Batch Script]
      |
      v
[LOAD] — Read files from disk; attach metadata (path, filename, category, author, date)
      |
      v
[PREPROCESS] — Format-appropriate document cleanup
      |
      v
[CHUNK] — Split into overlapping text chunks
      |
      v
[EMBED] — Embed each chunk via OpenAI embedding model
      |
      v
[STORE] — Upsert vectors + payloads into Qdrant (single collection)
      |
      v
[REPORT] — Return success/failure report to caller
```

**Decision point:** If a document with the same file path already exists in Qdrant, the old vectors are hard-deleted before the new vectors are inserted (no accumulation of stale data).

---

### 3.2 Query Pipeline

```
[POST /query] — Receive: question (string) + optional filters + optional chat_history
      |
      v
[QUERY REWRITE] — Step-back prompting: decompose complex queries into sub-questions
      |
      v
[EMBED] — Embed sub-questions using the same OpenAI embedding model
      |
      v
[RETRIEVE] — Top-5 similarity search in Qdrant; apply metadata filters if provided
      |
      v
[RERANK] — Cross-encoder reranker (Cohere Rerank) re-scores and re-orders chunks
      |
      v
[BUILD PROMPT] — Stuff chunks into LangChain RetrievalQA prompt (with chat_history)
      |
      v
[LLM] — Call configurable LLM for answer generation (via Instructor for structured output)
      |
      v
[RETURN] — { answer, sources: [{file, chunk_text, author, date}], confidence }
```

**Decision point:** If zero chunks are retrieved from Qdrant, the system returns a canned "no information found" response without calling the LLM.

---

## 4. Stage Details

### 4.1 Ingestion Pipeline Stages

#### LOAD

| Attribute | Value |
|-----------|-------|
| **Input** | List of file paths (provided by batch script caller) |
| **Output** | LangChain `Document` objects with metadata attached |
| **Supported formats** | PDF, DOCX, TXT, MD, HTML, CSV |
| **Metadata attached** | `source` (file path), `filename`, `category`, `author`, `creation_date` |
| **Error behavior** | Unsupported file types are recorded in the failure report; processing continues for other files |

LangChain document loaders are selected based on file extension:
- `.pdf` → `PyPDFLoader`
- `.docx` → `Docx2txtLoader`
- `.txt`, `.md` → `TextLoader`
- `.html` → `BSHTMLLoader`
- `.csv` → `CSVLoader`

---

#### PREPROCESS

| Attribute | Value |
|-----------|-------|
| **Input** | Raw `Document` objects from the LOAD stage |
| **Output** | Cleaned `Document` objects ready for chunking |
| **Operations** | See table below |

Preprocessing operations applied per format:

| Format | Operations |
|--------|-----------|
| **All formats** | Strip leading/trailing whitespace; normalize line endings; normalize encoding to UTF-8 |
| **PDF** | Remove headers and footers |
| **HTML** | Strip HTML tags (via BSHTMLLoader) |
| **CSV** | No additional preprocessing beyond universal steps |

---

#### CHUNK

| Attribute | Value |
|-----------|-------|
| **Input** | Cleaned `Document` objects |
| **Output** | List of `Document` chunks |
| **Strategy** | LangChain `RecursiveCharacterTextSplitter` |
| **chunk_size** | 1000 tokens |
| **chunk_overlap** | 200 tokens |
| **Split priority** | Paragraphs → sentences → words (preserves semantic boundaries) |

Each chunk inherits all metadata from its parent document.

---

#### EMBED

| Attribute | Value |
|-----------|-------|
| **Input** | List of chunk texts |
| **Output** | List of float vectors |
| **Model** | OpenAI `text-embedding-3-small` or `text-embedding-3-large` (set via `EMBEDDING_MODEL` env var) |
| **API** | OpenAI Embeddings API |
| **Error behavior** | If the OpenAI API call fails, fail fast and surface the error; the batch is not retried automatically |

---

#### STORE

| Attribute | Value |
|-----------|-------|
| **Input** | Chunk texts, vectors, and metadata |
| **Output** | Upsert confirmation from Qdrant |
| **Qdrant collection** | Single collection for all documents (name set via `QDRANT_COLLECTION_NAME` env var) |
| **Payload fields stored** | `chunk_text`, `source` (file path), `author`, `creation_date`, `category` |
| **Qdrant connectivity** | Retry 3 times with exponential backoff on connection failure; fail after 3 attempts |
| **Duplicate handling** | Before inserting, hard-delete all existing vectors where `payload.source == file_path` |

---

#### REPORT

| Attribute | Value |
|-----------|-------|
| **Output** | JSON report: `{ succeeded: [list of file paths], failed: [{ path, reason }] }` |
| **Partial success** | Supported — some documents may succeed while others fail |

---

### 4.2 Query Pipeline Stages

#### RECEIVE (POST /query)

| Attribute | Value |
|-----------|-------|
| **Endpoint** | `POST /query` |
| **Request body** | `{ question: string, filters?: { category?, author?, date_from?, date_to? }, chat_history?: [{ role, content }] }` |
| **Authentication** | None (internal network only) |

---

#### QUERY REWRITE

| Attribute | Value |
|-----------|-------|
| **Strategy** | Step-back prompting |
| **Mechanism** | LLM is prompted to decompose the user's question into simpler sub-questions that address underlying concepts |
| **Output** | List of sub-questions (strings) |
| **Purpose** | Improves retrieval recall for complex or abstract queries |

---

#### EMBED (Query)

| Attribute | Value |
|-----------|-------|
| **Input** | Sub-questions from the QUERY REWRITE stage |
| **Output** | Float vectors — one per sub-question |
| **Model** | Same OpenAI embedding model as ingestion (set via `EMBEDDING_MODEL` env var) |
| **Error behavior** | Fail fast on API error; surface error to caller |

---

#### RETRIEVE

| Attribute | Value |
|-----------|-------|
| **Input** | Query vectors + optional metadata filters |
| **Output** | Top-5 most similar Qdrant points (vectors + payloads) |
| **top-k** | 5 |
| **Similarity metric** | Cosine similarity (Qdrant default) |
| **Metadata filters** | Optional; supported fields: `category`, `author`, `date_from`, `date_to` — passed as Qdrant filter clause |
| **Zero results behavior** | If 0 chunks retrieved, return `{ answer: "No relevant information found in the knowledge base.", sources: [], confidence: 0.0 }` without calling the LLM |
| **Qdrant connectivity** | Retry 3 times with exponential backoff; fail after 3 attempts |

---

#### RERANK

| Attribute | Value |
|-----------|-------|
| **Input** | Top-5 retrieved chunks + original query |
| **Output** | Re-ordered list of chunks by relevance score |
| **Method** | Cohere Rerank (cross-encoder) |
| **API** | Cohere Rerank API (key set via `COHERE_API_KEY` env var) |
| **Error behavior** | If Cohere API fails, fall back to original retrieval order; log a warning |

---

#### BUILD PROMPT

| Attribute | Value |
|-----------|-------|
| **Chain** | LangChain `RetrievalQA` with `StuffDocumentsChain` |
| **Strategy** | All reranked chunks are stuffed into a single prompt |
| **Chat history** | Included in the prompt when `chat_history` is provided in the request |
| **Prompt template** | Instructs LLM to answer using only the provided context; to cite sources; to state "I don't know" if context is insufficient |

---

#### LLM

| Attribute | Value |
|-----------|-------|
| **Model** | Configurable via `LLM_MODEL` env var (e.g., `gpt-4o`, `gpt-4o-mini`, `claude-3-5-sonnet`) |
| **Provider** | Configurable via `LLM_PROVIDER` env var |
| **Structured output** | Enforced via [Instructor](https://github.com/jxnl/instructor) library; Instructor handles automatic retries on malformed output |
| **Output schema** | `{ answer: string, sources: [{file, chunk_text, author, date}], confidence: float }` |

---

#### RETURN

| Attribute | Value |
|-----------|-------|
| **Response body** | `{ answer: string, sources: [{ file: string, chunk_text: string, author: string, date: string }], confidence: float }` |
| **HTTP status** | `200 OK` on success; `500` on unrecoverable errors |

---

## 5. Error Handling

| Scenario | Behavior |
|----------|----------|
| Unsupported file format (ingest) | Skip file; add to `failed` list in report; continue batch |
| Qdrant unavailable (ingest or query) | Retry 3× with exponential backoff (1s, 2s, 4s); fail with descriptive error after 3rd attempt |
| OpenAI embedding API failure | Fail fast; surface error to caller; no automatic retry |
| Cohere Rerank API failure | Fall back to original retrieval order; log WARNING; continue query |
| LLM malformed/empty output | Instructor retries automatically; if still malformed after Instructor's retry budget, surface error |
| Zero chunks retrieved | Return canned "no information found" response; do not call LLM |
| Duplicate document ingestion | Hard-delete old vectors for that file path, then re-insert new vectors |

---

## 6. Edge Cases

| Scenario | Behavior |
|----------|----------|
| Same document ingested twice | Old vectors hard-deleted; new vectors inserted; no duplicates accumulate |
| Query with no filters | Full-collection similarity search; no Qdrant filter clause applied |
| Very long document (many chunks) | Chunking handles size automatically; chunk_size=1000 tokens, overlap=200 tokens ensures no chunk exceeds embedding model limits |
| Chat history provided | Included in the stuffed prompt; server holds no session state |
| Chat history not provided | Treated as a fresh, stateless query |
| Empty question string | FastAPI request validation rejects the request with HTTP 422 |
| Qdrant collection does not exist | Fail with a clear error on first operation; operator must create the collection before ingesting |

---

## 7. Affected Systems

| System | Relationship |
|--------|-------------|
| **Qdrant** | Primary vector store; all vectors and payloads live here |
| **OpenAI API** | Provides embedding model for both ingestion and query |
| **Cohere API** | Provides cross-encoder reranking in the query pipeline |
| **Existing caller service** | An upstream internal service calls `POST /query`; must be updated if the request/response schema changes |

---

## 8. API Reference

### POST /ingest

Triggers ingestion of a list of documents.

**Request:**
```json
{
  "file_paths": ["string"],
  "metadata": {
    "category": "string",
    "author": "string",
    "creation_date": "YYYY-MM-DD"
  }
}
```

**Response:**
```json
{
  "succeeded": ["file/path/one.pdf"],
  "failed": [
    { "path": "file/path/bad.xyz", "reason": "Unsupported file type: .xyz" }
  ]
}
```

---

### POST /query

Submits a question and returns an answer with citations.

**Request:**
```json
{
  "question": "string",
  "filters": {
    "category": "string (optional)",
    "author": "string (optional)",
    "date_from": "YYYY-MM-DD (optional)",
    "date_to": "YYYY-MM-DD (optional)"
  },
  "chat_history": [
    { "role": "user", "content": "string" },
    { "role": "assistant", "content": "string" }
  ]
}
```

**Response:**
```json
{
  "answer": "string",
  "sources": [
    {
      "file": "string",
      "chunk_text": "string",
      "author": "string",
      "date": "string"
    }
  ],
  "confidence": 0.87
}
```

**Zero results response:**
```json
{
  "answer": "No relevant information found in the knowledge base.",
  "sources": [],
  "confidence": 0.0
}
```

---

## 9. Configuration (Environment Variables)

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENAI_API_KEY` | Yes | OpenAI API key for embeddings and (optionally) LLM |
| `EMBEDDING_MODEL` | Yes | OpenAI embedding model name (e.g., `text-embedding-3-small`) |
| `QDRANT_URL` | Yes | URL of the Qdrant instance (e.g., `http://qdrant:6333`) |
| `QDRANT_COLLECTION_NAME` | Yes | Name of the Qdrant collection to read/write |
| `COHERE_API_KEY` | Yes | Cohere API key for reranking |
| `LLM_PROVIDER` | Yes | LLM provider (e.g., `openai`, `anthropic`) |
| `LLM_MODEL` | Yes | LLM model name (e.g., `gpt-4o-mini`, `claude-3-5-sonnet-20241022`) |
| `CHUNK_SIZE` | No | Chunk size in tokens (default: `1000`) |
| `CHUNK_OVERLAP` | No | Chunk overlap in tokens (default: `200`) |
| `TOP_K` | No | Number of chunks to retrieve from Qdrant (default: `5`) |
| `LOG_LEVEL` | No | Logging level: `DEBUG`, `INFO`, `WARNING`, `ERROR` (default: `INFO`) |
| `LOG_FORMAT` | No | Log format: `json` or `text` (default: `json`) |

---

## 10. Logging

All logs are structured JSON with the following fields:

| Field | Description |
|-------|-------------|
| `trace_id` | Unique ID per request for correlation across log lines |
| `stage` | Pipeline stage name (e.g., `EMBED`, `RETRIEVE`, `RERANK`) |
| `duration_ms` | Wall time for the stage in milliseconds |
| `token_count` | Token count for embedding or LLM calls (where applicable) |
| `level` | Log severity: `DEBUG`, `INFO`, `WARNING`, `ERROR` |
| `message` | Human-readable description |
| `error` | Error details (only present on `ERROR` level entries) |

**Log events emitted:**

| Event | Level |
|-------|-------|
| Request received | `INFO` |
| Each stage start | `INFO` |
| Each stage end (with duration) | `INFO` |
| Input/output data per stage | `DEBUG` |
| Non-fatal failure (e.g., Cohere fallback) | `WARNING` |
| Fatal failure (with stack trace) | `ERROR` |
| Response sent | `INFO` |

---

## 11. Deployment

**Stack:** Docker Compose

| Service | Image / Source |
|---------|---------------|
| `api` | FastAPI application (built from local Dockerfile) |
| `qdrant` | `qdrant/qdrant` (official Qdrant Docker image) |

**Network:** Both containers share an internal Docker network. No external network exposure required (internal service only; no application-level auth).

**Security:** Internal network isolation; no API authentication layer.

---

## 12. Decisions Log

| Decision | Choice Made | Rationale |
|----------|-------------|-----------|
| Chunking strategy | RecursiveCharacterTextSplitter | LangChain default; preserves semantic boundaries at paragraph/sentence level without requiring embeddings |
| Chunk size | 1000 tokens, 200 overlap | Balanced precision vs. context; large enough to include surrounding context, small enough for precise retrieval |
| Single vs. multiple Qdrant collections | Single collection | Simplifies operations; category-based filtering handles segmentation needs |
| Query rewriting strategy | Step-back prompting (sub-question decomposition) | Better suited for complex conceptual queries than HyDE or simple rephrasing |
| Reranking | Cohere Rerank (cross-encoder) | Higher relevance precision than MMR; offloads compute to managed API |
| LLM output validation | Instructor library | Handles structured output retries automatically without custom retry logic |
| Zero results handling | Canned response (no LLM call) | Prevents hallucination when there is no retrieved context to ground the answer |
| Duplicate document handling | Hard-delete + re-insert (no soft versioning) | Simpler than soft-delete with status flags; no stale data accumulates |
| Authentication | None (internal network only) | Avoids auth infrastructure complexity for a purely internal service |
| Monitoring | Application logs only | Sufficient for initial deployment; metrics dashboard deferred to a later iteration |
| Cohere failure behavior | Fall back to retrieval order | Reranking is a quality enhancement, not a correctness requirement; graceful degradation preferred |
