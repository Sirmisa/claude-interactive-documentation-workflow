# RAG System: Google Drive Knowledge Base via WhatsApp

**Version:** 1.0.0
**Status:** Complete
**Date:** 2026-02-18

---

## 1. Overview

A retrieval-augmented generation (RAG) system that allows customers to ask product support questions via WhatsApp and receive answers — along with a link to the source Google Drive document — derived from a curated set of Drive folders.

**Problem solved:** Customers need quick answers to product questions without navigating Google Drive or waiting for a human agent. This system surfaces the right document content instantly through a channel customers already use (WhatsApp).

**Primary consumer:** End customers interacting via WhatsApp.

---

## 2. Scope

### In Scope
- Ingesting and indexing text content from specific, designated Google Drive folders
- Processing all text-extractable file types (Google Docs, PDFs, plain text, etc.)
- Answering product-related support questions via WhatsApp
- Returning answers with a Google Drive URL pointing to the source document
- Short session memory (last 3–5 messages within a daily session window)
- Phone number allowlist for access control

### Out of Scope
- Creating, editing, or deleting Google Drive documents
- Answering questions requiring real-time or live data (inventory, pricing, order status)
- Complex multi-step reasoning or creative generation
- Non-product intents (billing, shipping, HR, etc.)
- Image/audio/video input processing from WhatsApp

---

## 3. System Architecture Overview

```
[Google Drive]
     |
     | (scheduled delta sync, configurable interval)
     v
[Drive Ingestion Service]
     |
     | (extract text, chunk by paragraph/section, embed)
     v
[Qdrant Vector Database]
     |
     | (semantic search at query time)
     v
[Query Service] <----> [mem0.ai] (session memory)
     ^
     |
[WhatsApp Business API (Meta Cloud)]
     |
     v
[Customer via WhatsApp]
```

---

## 4. Process Flow

### Stage 1: Drive Ingestion (Scheduled)

**Trigger:** Configurable schedule (set via environment variable, e.g., `SYNC_INTERVAL_MINUTES`).

**Steps:**
1. Authenticate to Google Drive API using a service account.
2. List all files in the configured watched folders (folder IDs stored in config).
3. Compare each file's `modifiedTime` against the last-recorded sync timestamp stored in a local metadata store.
4. For **new** or **modified** files: extract text → chunk → embed → upsert into Qdrant.
5. For **deleted** files: remove all associated vectors from Qdrant by document ID.
6. Update the metadata store with the new sync timestamp and file modification records.

**Input:** Google Drive folder IDs (config), last sync metadata (local store).
**Output:** Updated vector embeddings in Qdrant.

---

### Stage 2: Text Extraction and Chunking

**Trigger:** Called per file during Stage 1.

**Steps:**
1. Export file content using the Google Drive API:
   - Google Docs → export as plain text (`text/plain`)
   - PDFs → export as plain text via Drive API or parse locally
   - Other text-extractable formats → extract as plain text
   - Files where text cannot be extracted → log warning and skip.
2. Split extracted text at paragraph and section boundaries (e.g., on double newlines and Markdown/heading markers).
3. Tag each chunk with metadata: `{ document_id, document_title, drive_url, chunk_index }`.

**Input:** Raw file content from Drive API.
**Output:** List of text chunks with metadata.

---

### Stage 3: Embedding and Storage

**Trigger:** Called per chunk during Stage 1.

**Steps:**
1. Send each chunk to OpenAI `text-embedding-3-small` (or `text-embedding-3-large` — configurable via `OPENAI_EMBEDDING_MODEL`).
2. Upsert the resulting vector into Qdrant with the chunk metadata as payload.
3. Use the `document_id + chunk_index` as the Qdrant point ID to enable deterministic upserts (idempotent re-indexing).

**Input:** Text chunk + metadata.
**Output:** Vector stored in Qdrant.

---

### Stage 4: WhatsApp Message Intake

**Trigger:** Inbound webhook POST from Meta WhatsApp Business API.

**Steps:**
1. Verify webhook signature (Meta `X-Hub-Signature-256` header).
2. Extract sender phone number and message content.
3. **Allowlist check:** If the sender's phone number is not in the allowlist, reply with: `"Sorry, this service is not available to your number."` and stop processing.
4. **Message type check:** If the message is not text (image, audio, video, document, sticker, etc.), reply with: `"I can only answer text questions. Please type your question."` and stop processing.
5. Pass the text message to the Classification stage.

**Input:** Raw Meta webhook payload.
**Output:** Verified text message + sender phone number.

---

### Stage 5: Intent Classification

**Trigger:** After message passes intake checks.

**Steps:**
1. Send the message text to GPT-4 with a classification prompt: determine if the message is a **product support question** or **other** (greeting, out-of-scope, etc.).
2. If classified as **other**: reply with a contextually appropriate response (e.g., greet back for greetings; send fallback message for out-of-scope).
3. If classified as **product support question**: pass to the Retrieval stage.

**Prompt guidance:** The classification prompt includes a description of what counts as a product question for this deployment (configured as `INTENT_CLASSIFIER_CONTEXT` environment variable).

**Input:** Customer text message.
**Output:** Intent label (`product_question` | `other`) + optional classification reason.

---

### Stage 6: Retrieval

**Trigger:** After message is classified as a product question.

**Steps:**
1. Fetch the current session's last 3–5 messages from mem0.ai to construct conversational context.
2. Build a retrieval query by combining the current message with session context (e.g., condensed into a standalone question via a prompt to GPT-4 if the message is a follow-up).
3. Embed the retrieval query using `text-embedding-3-small` (same model as ingestion).
4. Query Qdrant for the top-K most similar chunks (default K=5, configurable via `RETRIEVAL_TOP_K`).
5. If no chunks exceed the relevance threshold (configurable cosine similarity, default `0.75` via `RETRIEVAL_SIMILARITY_THRESHOLD`): proceed to the No-Answer path.
6. If chunks are found: pass to the Generation stage.

**Input:** Customer message + session context.
**Output:** List of relevant chunks with metadata (document title, drive URL, text).

---

### Stage 7: Answer Generation

**Trigger:** After retrieval returns relevant chunks.

**Steps:**
1. Construct a prompt to GPT-4 including: system instructions, retrieved chunks, session context (last 3–5 turns), and the customer's question.
2. Instruct the model to answer strictly from the provided context, cite the source document, and avoid hallucinating beyond the chunks.
3. Receive generated answer text.
4. Identify the primary source document (the chunk with the highest similarity score).
5. Format the final reply: `{generated_answer}\n\nSource: {document_title} — {drive_url}`.

**Input:** Retrieved chunks + session context + customer question.
**Output:** Formatted answer string.

---

### Stage 8: Reply via WhatsApp

**Trigger:** After answer generation (or fallback/error conditions).

**Steps:**
1. Send the formatted reply to the customer via the Meta WhatsApp Business API (`POST /messages`).
2. Save the message pair (customer question + system answer) to mem0.ai session under the customer's phone number.
3. Log the completed interaction (query, intent, top document retrieved, latency, model used).

**Input:** Formatted answer + sender phone number.
**Output:** WhatsApp message delivered to customer.

---

### Stage 9: No-Answer Path

**Trigger:** Retrieval returns no chunks above the similarity threshold.

**Steps:**
1. Send the customer a fallback message: `"I don't have information about that. For further help, please contact our support team at [configured contact]."`.
2. Log the unanswered query for review (useful for identifying gaps in Drive content).

**Input:** Customer question (unanswered).
**Output:** Fallback WhatsApp reply + logged query.

---

## 5. Session Memory

**Provider:** mem0.ai

**Scope:** Per customer phone number.

**Window:** Last 3–5 message turns (configurable via `SESSION_MEMORY_TURNS`).

**Reset policy:** Sessions reset daily at midnight (server local time, configurable via `SESSION_RESET_CRON`).

**Data stored in session:** Customer questions and system answers within the current day's session only. No PII beyond the phone number key is stored.

**Purpose:** Enables follow-up questions within a session (e.g., "What about the warranty?" after a previous product question).

---

## 6. Access Control

**Mechanism:** Phone number allowlist.

**Storage:** Allowlist stored in a config file or environment-loaded list (`ALLOWLIST_PHONE_NUMBERS`), as a comma-separated list of E.164-formatted phone numbers.

**Enforcement:** Checked in Stage 4 (Intake), before any processing occurs.

**Non-allowlisted callers:** Receive a single rejection message; no data is retrieved or stored for them.

---

## 7. Error Handling

### Drive Sync Failure

| Failure Type | Behavior |
|---|---|
| Auth token expired | Log error at ERROR level, alert admin (email/Slack via configured webhook), continue serving from last successful sync |
| Drive API unavailable | Same as above |
| Single file extraction fails | Log warning, skip file, continue syncing remaining files |
| Qdrant unavailable during sync | Log error, alert admin, abort sync; retry at next scheduled window |

**Alert channel:** Configured via `ALERT_WEBHOOK_URL` (Slack/email webhook).

---

### Query-Time Failures

| Failure Type | Behavior |
|---|---|
| OpenAI API unavailable (classification or generation) | Send fallback message to customer + log for escalation; no human handoff automation — admin reviews logs |
| Qdrant unavailable | Send fallback message to customer + log error |
| Meta WhatsApp API send failure | Retry up to 3 times with exponential backoff (1s, 2s, 4s); if still failing, log error |
| mem0.ai unavailable | Proceed without session context (degrade gracefully to stateless); log warning |
| Webhook signature invalid | Return HTTP 403, log security warning, take no action |

---

### Escalation to Human

There is no automated human handoff. When the system cannot answer, it sends a fallback message directing the customer to the configured support contact. Admin reviews logged unanswered queries periodically to identify content gaps.

---

## 8. Edge Cases

| Scenario | Handling |
|---|---|
| Customer sends a message with only whitespace or an empty string | Treat as non-question; send: `"Please type your question."` |
| Customer sends an extremely long message (>4096 chars) | Truncate to 4096 chars before embedding; log a warning |
| A Drive folder contains zero indexable files | Log info; no error; Qdrant collection remains as-is |
| A document has no extractable text (e.g., image-only PDF) | Log warning, skip document; it will not be indexed |
| Qdrant returns chunks from a document that was since deleted | Delta sync removes deleted file vectors; stale data window is bounded by sync interval |
| Customer follows up with a pronoun reference ("What about that?") | Session context is used to construct a standalone retrieval query; if context is insufficient, the model replies asking for clarification |
| Same document updated multiple times between syncs | Delta sync uses `modifiedTime`; the most recent version is indexed at next sync; intermediate states are not captured |
| Drive URL is not publicly accessible | URL is included in reply but customer may need Drive access to open it; this is expected behavior — docs should be shared appropriately |

---

## 9. Non-Functional Requirements

| Requirement | Target |
|---|---|
| Query response latency (p95) | < 5 seconds end-to-end (WhatsApp receive to reply sent) |
| Sync latency | New/updated docs available for retrieval within one sync cycle |
| Availability | Best-effort on single VPS; no SLA defined for v1 |
| No PII storage | Customer messages must not be persisted outside mem0.ai session (which resets daily); phone numbers used only as session keys |

---

## 10. Observability

**Approach:** Full observability — structured logs, metrics, and distributed traces.

| Signal | Tool/Destination |
|---|---|
| Structured logs | JSON logs to stdout; collected by VPS log aggregator |
| Metrics | Query volume, latency per stage, sync duration, retrieval hit rate, fallback rate |
| Traces | Distributed trace per query (Intake → Classification → Retrieval → Generation → Reply) |
| Sync alerts | Admin webhook (Slack/email) on sync failure |
| Dashboard | To be configured in deployment (e.g., Grafana + Prometheus, or hosted equivalent) |

**Key logged fields per query:** `timestamp`, `phone_number_hash` (hashed, not raw), `intent`, `top_document_id`, `similarity_score`, `latency_ms`, `answer_length`, `model_used`.

Note: Raw phone numbers are never logged. A one-way hash is used for correlation.

---

## 11. Affected Systems and Dependencies

| System | Role | Notes |
|---|---|---|
| Google Drive API | Source of truth for knowledge base | Requires service account with read access to watched folders |
| OpenAI API | Embedding (`text-embedding-3`) + generation (GPT-4) | Single provider for both; API key required |
| Qdrant | Vector storage and similarity search | Self-hosted on the same VPS or separate container |
| mem0.ai | Session memory provider | External managed service; system degrades gracefully if unavailable |
| Meta WhatsApp Business API | Message intake and delivery | Webhook endpoint must be publicly accessible via HTTPS |

---

## 12. Configuration Reference

| Variable | Purpose | Example |
|---|---|---|
| `SYNC_INTERVAL_MINUTES` | How often Drive sync runs | `60` |
| `WATCHED_FOLDER_IDS` | Comma-separated Drive folder IDs to index | `1abc...,2def...` |
| `OPENAI_API_KEY` | OpenAI authentication | — |
| `OPENAI_EMBEDDING_MODEL` | Embedding model name | `text-embedding-3-small` |
| `OPENAI_CHAT_MODEL` | Generation model name | `gpt-4` |
| `QDRANT_URL` | Qdrant instance URL | `http://localhost:6333` |
| `QDRANT_COLLECTION` | Collection name in Qdrant | `knowledge_base` |
| `RETRIEVAL_TOP_K` | Number of chunks to retrieve | `5` |
| `RETRIEVAL_SIMILARITY_THRESHOLD` | Min cosine similarity to consider a chunk | `0.75` |
| `MEM0_API_KEY` | mem0.ai authentication | — |
| `SESSION_MEMORY_TURNS` | Number of turns to retain in session | `5` |
| `SESSION_RESET_CRON` | Cron expression for session reset | `0 0 * * *` (midnight) |
| `ALLOWLIST_PHONE_NUMBERS` | E.164 phone numbers permitted to use the system | `+1234567890,+0987654321` |
| `WHATSAPP_TOKEN` | Meta WhatsApp Business API bearer token | — |
| `WHATSAPP_PHONE_NUMBER_ID` | Meta phone number ID | — |
| `WHATSAPP_VERIFY_TOKEN` | Webhook verification token | — |
| `ALERT_WEBHOOK_URL` | Slack/email webhook for admin alerts | — |
| `SUPPORT_CONTACT` | Contact shown in fallback messages | `support@example.com` |
| `INTENT_CLASSIFIER_CONTEXT` | Description of product context for classifier | `"We sell..."`|
| `FALLBACK_MESSAGE` | Message sent when no answer is found | `"I don't have information..."` |

---

## 13. Decisions Log

| Decision | Choice | Rationale |
|---|---|---|
| Vector DB | Qdrant | User-specified |
| LLM + Embeddings | OpenAI GPT-4 + text-embedding-3 | User-specified; single provider simplifies ops |
| WhatsApp platform | Meta WhatsApp Business API (Cloud) | User-specified; official, production-grade |
| Session memory | mem0.ai | User-specified; managed service reduces infra burden |
| Session reset trigger | Daily at midnight | User-specified; simple and predictable |
| Chunking strategy | Paragraph/section boundaries | Preserves semantic coherence better than fixed-size |
| Sync strategy | Delta sync by `modifiedTime` | Avoids re-embedding unchanged documents; reduces cost |
| Document update handling | Delta sync upsert by `document_id + chunk_index` | Deterministic; allows idempotent re-indexing |
| No-answer fallback | Static message + log | No automated human handoff in v1; admin reviews logs |
| LLM unavailability | Fallback message to customer | Consistent user experience; no silent failures |
| mem0.ai unavailability | Degrade gracefully to stateless | Availability over perfect session coherence |
| Non-text WhatsApp messages | Reply with text-only instruction | Scope is text Q&A; no OCR/transcription in v1 |
| PII handling | No raw phone numbers in logs; hash only | No PII stored policy; phone number is session key only |
| Access control | Phone number allowlist | Simple, auditable; suitable for controlled customer rollout |
| Sync failure response | Alert + serve stale | Availability preferred over accuracy during transient failures |
| Deployment | Single VPS | User-specified; sufficient for v1 scale |
