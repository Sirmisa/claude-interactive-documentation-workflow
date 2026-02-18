# RAG System (Google Drive + WhatsApp): Implementation Plan

**Plan Version:** 0.1.0
**Estimated Atomic Actions:** ~180 (to be refined in Pass 2)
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
| Pass 1: Skeleton | Structure + compound actions | In Progress |
| Pass 2: Atomicity | Single-verb, single-location actions | Pending |
| Pass 3: Detail Enrichment | Code blocks, rationales, prerequisites | Pending |
| Pass 4: Verification | Verification commands | Pending |

### Current State
- **Current Pass:** Pass 1 (Skeleton)
- **Next Pass:** Pass 2 (Atomicity)
- **Blocking Issues:** None

### Pass Completion Criteria

**Pass 1 (Skeleton):**
- [ ] All phases present
- [ ] Each objective has success criteria
- [ ] Dependencies mapped

**Pass 2 (Atomicity):**
- [ ] Every action single verb
- [ ] Every action single location
- [ ] No compound "and" actions

**Pass 3 (Detail Enrichment):**
- [ ] Every new file has boilerplate
- [ ] Complex actions have rationale
- [ ] Dependencies have prerequisites

**Pass 4 (Verification):**
- [ ] 50%+ actions have verification
- [ ] Phase checklists complete

---

## Compliance Checklist

- [ ] All file paths are absolute from project root
- [ ] All code snippets are syntactically valid
- [ ] Every objective has 5+ atomic actions
- [ ] Zero instances of forbidden phrases (Section 9 of guidelines)
- [ ] All configuration values reference the Configuration Reference in documentation Section 12

---

## 0. Pre-Implementation

### 0.1: Verify External Service Access
- **Objective:** Confirm all external APIs and services are reachable and credentials are valid before writing any application code.
- **Success Criteria:** Each external service returns a successful authentication or health-check response.
- **Dependencies:** None (first phase).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Verify Google Drive API service account credentials authenticate successfully and can list files in a watched folder
    - [ ] Verify OpenAI API key is valid and can generate an embedding with the configured model
    - [ ] Verify Qdrant instance is reachable and a test collection can be created and deleted
    - [ ] Verify mem0.ai API key is valid and a test session can be written and read
    - [ ] Verify Meta WhatsApp Business API token can send a test message to a known number
    - [ ] Verify the alert webhook URL accepts a test POST payload

### 0.2: Verify Development Environment
- **Objective:** Confirm local development tooling, language runtime, and package manager are available at required versions.
- **Success Criteria:** Runtime version check passes; package manager initializes a project skeleton.
- **Dependencies:** None.
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Verify language runtime is installed at the required version
    - [ ] Verify package manager is available
    - [ ] Initialize project directory structure (`src/`, `tests/`, `config/`)
    - [ ] Create a dependency manifest file listing all external libraries
    - [ ] Install all declared dependencies and verify they import without error

### 0.3: Establish Configuration Loading
- **Objective:** Define a single configuration-loading mechanism that reads all environment variables documented in Section 12 of the documentation.
- **Success Criteria:** A configuration object/struct is loadable from environment variables, and missing required variables produce a clear startup error.
- **Dependencies:** 0.2
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] Define a configuration data structure with typed fields for every variable in the Configuration Reference (Section 12)
    - [ ] Add a loader that reads each variable from the environment
    - [ ] Add validation: required variables (`OPENAI_API_KEY`, `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN`, `MEM0_API_KEY`, `QDRANT_URL`, `WATCHED_FOLDER_IDS`) must be non-empty
    - [ ] Add validation: numeric variables (`SYNC_INTERVAL_MINUTES`, `RETRIEVAL_TOP_K`, `SESSION_MEMORY_TURNS`) must parse to positive integers
    - [ ] Add validation: `RETRIEVAL_SIMILARITY_THRESHOLD` must parse to a float between 0 and 1
    - [ ] Add validation: `ALLOWLIST_PHONE_NUMBERS` must parse to a list of E.164-formatted strings (each starts with `+` followed by digits)
    - [ ] Add validation: `SESSION_RESET_CRON` must be a valid cron expression
    - [ ] Add default values for optional variables: `SYNC_INTERVAL_MINUTES=60`, `RETRIEVAL_TOP_K=5`, `RETRIEVAL_SIMILARITY_THRESHOLD=0.75`, `SESSION_MEMORY_TURNS=5`, `SESSION_RESET_CRON=0 0 * * *`
    - [ ] Add a startup function that loads config and halts with a clear error if validation fails

---

## I. Database Layer (Vector Store and Metadata)

### 1.1: Qdrant Collection Provisioning
- **Objective:** Create the Qdrant collection used for storing document chunk embeddings with the correct vector dimensions and distance metric.
- **Success Criteria:** A Qdrant collection exists with the configured name, correct vector size for the chosen embedding model, and cosine distance metric.
- **Dependencies:** 0.1 (Qdrant access verified), 0.3 (config loaded).
- **Estimated Actions:** 6

- **Checklist:**
    - [ ] Define the Qdrant collection name from config (`QDRANT_COLLECTION`)
    - [ ] Determine vector dimension from the configured embedding model (`text-embedding-3-small` = 1536 dimensions; `text-embedding-3-large` = 3072 dimensions)
    - [ ] Create the collection with cosine distance metric if it does not already exist
    - [ ] Define payload schema: `document_id` (string), `document_title` (string), `drive_url` (string), `chunk_index` (integer)
    - [ ] Create a payload index on `document_id` to support filtered deletion during delta sync
    - [ ] Verify collection exists and has correct parameters

### 1.2: Sync Metadata Store
- **Objective:** Define a persistent local store that tracks the last successful sync timestamp and per-file modification records to support delta sync.
- **Success Criteria:** A metadata store can be written, read, and queried for per-file modification timestamps.
- **Dependencies:** 0.2 (project structure exists).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Choose storage format: local JSON file (`sync_metadata.json`) in a configurable data directory
    - [ ] Define the metadata data structure: `{ last_sync_timestamp: ISO8601 string, files: { [file_id]: { modified_time: ISO8601, title: string, chunk_count: int } } }`
    - [ ] Write a function to load metadata from disk, returning an empty structure if the file does not exist
    - [ ] Write a function to save metadata to disk atomically (write to temp file, then rename)
    - [ ] Write a function to get the recorded `modified_time` for a given file ID (returns null if not tracked)
    - [ ] Write a function to update a single file's record in the metadata structure
    - [ ] Write a function to remove a file's record from the metadata structure (for deletions)
    - [ ] Write a function to update the `last_sync_timestamp` to the current UTC time

---

## II. Type Definitions and Contracts

### 2.1: Core Data Structures
- **Objective:** Define all shared data structures used across ingestion, retrieval, and messaging subsystems.
- **Success Criteria:** All structures are defined with typed fields and can be imported by any module.
- **Dependencies:** None (types have no runtime dependencies).
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] Define `ChunkMetadata` structure: `document_id: string`, `document_title: string`, `drive_url: string`, `chunk_index: int`
    - [ ] Define `TextChunk` structure: `text: string`, `metadata: ChunkMetadata`
    - [ ] Define `RetrievedChunk` structure: `text: string`, `metadata: ChunkMetadata`, `similarity_score: float`
    - [ ] Define `IncomingMessage` structure: `sender_phone: string`, `message_text: string`, `message_type: string`, `timestamp: ISO8601 string`
    - [ ] Define `OutgoingMessage` structure: `recipient_phone: string`, `body: string`
    - [ ] Define `IntentResult` structure: `label: enum(product_question, other)`, `reason: string`
    - [ ] Define `SyncFileRecord` structure: `file_id: string`, `modified_time: ISO8601 string`, `title: string`, `chunk_count: int`
    - [ ] Define `SyncMetadata` structure: `last_sync_timestamp: ISO8601 string`, `files: map<string, SyncFileRecord>`

### 2.2: Error Code Definitions
- **Objective:** Define all error codes and their associated human-readable messages for both internal logging and customer-facing replies.
- **Success Criteria:** A single enum/constant set covers every error condition documented in Section 7 of the documentation.
- **Dependencies:** None.
- **Estimated Actions:** 12

- **Checklist:**
    - [ ] Define error code: `DRIVE_AUTH_FAILED` — "Google Drive authentication failed"
    - [ ] Define error code: `DRIVE_API_UNAVAILABLE` — "Google Drive API is unreachable"
    - [ ] Define error code: `FILE_EXTRACTION_FAILED` — "Text extraction failed for file"
    - [ ] Define error code: `QDRANT_UNAVAILABLE` — "Qdrant vector database is unreachable"
    - [ ] Define error code: `OPENAI_UNAVAILABLE` — "OpenAI API is unreachable"
    - [ ] Define error code: `MEM0_UNAVAILABLE` — "mem0.ai session memory is unreachable"
    - [ ] Define error code: `WHATSAPP_SEND_FAILED` — "Failed to send WhatsApp message after retries"
    - [ ] Define error code: `WEBHOOK_SIGNATURE_INVALID` — "Invalid webhook signature"
    - [ ] Define error code: `PHONE_NOT_ALLOWLISTED` — "Phone number not on allowlist"
    - [ ] Define error code: `UNSUPPORTED_MESSAGE_TYPE` — "Non-text message received"
    - [ ] Define error code: `MESSAGE_TOO_LONG` — "Message exceeds 4096 character limit"
    - [ ] Define error code: `EMPTY_MESSAGE` — "Empty or whitespace-only message received"

### 2.3: Configuration Contract
- **Objective:** Define the typed configuration structure matching the Configuration Reference (Section 12 of documentation).
- **Success Criteria:** Every variable from Section 12 has a typed field with documented default or required status.
- **Dependencies:** None.
- **Estimated Actions:** 20

- **Checklist:**
    - [ ] Define `AppConfig` structure with one typed field per variable in Section 12 of the documentation
    - [ ] Mark each field as required or optional with its default value (see Phase 0.3 for defaults)
    - [ ] Define `ALLOWLIST_PHONE_NUMBERS` as a parsed list of strings, not a raw comma-separated string

---

## III. Backend Implementation

### 3.1: Google Drive Client
- **Objective:** Encapsulate all Google Drive API interactions: authentication, file listing, text export.
- **Success Criteria:** The client can authenticate, list files in a folder, detect modifications, and export file text content.
- **Dependencies:** 0.1 (Drive API verified), 0.3 (config loaded).
- **Estimated Actions:** 12

- **Checklist:**
    - [ ] Write an authentication function that loads the service account credentials and returns an authenticated API client
    - [ ] Write a function to list all files in a given folder ID, returning file ID, title, MIME type, `modifiedTime`, and web view link
    - [ ] Write a text-export function for Google Docs (export as `text/plain` via Drive export endpoint)
    - [ ] Write a text-export function for PDFs (export as `text/plain` or parse locally if Drive export unsupported)
    - [ ] Write a text-export function for other text-extractable MIME types
    - [ ] Write a dispatch function that routes a file to the correct export function by MIME type
    - [ ] Return `None`/null for files that cannot be text-extracted, with a logged warning

### 3.2: Text Chunking
- **Objective:** Split extracted document text into chunks at semantic boundaries, attaching metadata to each chunk.
- **Success Criteria:** Given a document's text and metadata, the function returns a list of `TextChunk` objects split on paragraph/section boundaries.
- **Dependencies:** 2.1 (`TextChunk`, `ChunkMetadata` types).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Write a chunking function that accepts raw text, `document_id`, `document_title`, and `drive_url`
    - [ ] Split text on double newlines and Markdown heading markers (`# `, `## `, etc.)
    - [ ] Filter out empty or whitespace-only chunks
    - [ ] Assign sequential `chunk_index` values starting from 0
    - [ ] Attach `ChunkMetadata` to each chunk
    - [ ] Return the list of `TextChunk` objects

### 3.3: Embedding Client
- **Objective:** Encapsulate OpenAI embedding API calls for both ingestion and query-time embedding.
- **Success Criteria:** A function accepts a text string and returns a float vector of the correct dimension.
- **Dependencies:** 0.1 (OpenAI API verified), 0.3 (config loaded).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Write a function that sends a single text string to the configured OpenAI embedding model and returns the vector
    - [ ] Write a batch embedding function that accepts a list of text strings and returns a list of vectors (for ingestion efficiency)
    - [ ] Include retry logic with exponential backoff (3 retries: 1s, 2s, 4s) for transient API failures
    - [ ] Raise a typed error (`OPENAI_UNAVAILABLE`) if all retries fail

### 3.4: Qdrant Client Wrapper
- **Objective:** Encapsulate all Qdrant operations: upsert, search, delete by filter.
- **Success Criteria:** Functions exist to upsert vectors with metadata, search by vector with score threshold, and delete all points matching a document ID.
- **Dependencies:** 1.1 (Qdrant collection provisioned), 2.1 (types defined).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Write an upsert function that accepts a point ID (string: `document_id + "_" + chunk_index`), a vector, and a `ChunkMetadata` payload
    - [ ] Write a batch-upsert function for ingestion efficiency
    - [ ] Write a search function that accepts a query vector, `top_k`, and `score_threshold`, returning a list of `RetrievedChunk`
    - [ ] Write a delete function that removes all points where `document_id` matches a given value
    - [ ] Include connection error handling that raises `QDRANT_UNAVAILABLE`

### 3.5: Drive Ingestion Service (Delta Sync)
- **Objective:** Orchestrate the scheduled ingestion pipeline: list files, detect changes, extract/chunk/embed new or modified files, remove deleted files.
- **Success Criteria:** Running the sync function updates Qdrant to reflect the current state of the watched Drive folders, with only changed files reprocessed.
- **Dependencies:** 3.1 (Drive client), 3.2 (chunker), 3.3 (embedding client), 3.4 (Qdrant client), 1.2 (sync metadata store).
- **Estimated Actions:** 18

- **Checklist:**
    - [ ] Write the main sync orchestrator function
    - [ ] For each configured folder ID, call the Drive client to list all files
    - [ ] Compare each file's `modifiedTime` against the recorded time in the metadata store
    - [ ] Identify new files (not in metadata), modified files (newer `modifiedTime`), and deleted files (in metadata but not in Drive listing)
    - [ ] For each new or modified file: extract text, chunk, embed all chunks, upsert into Qdrant, update metadata record
    - [ ] For each deleted file: delete all associated vectors from Qdrant by `document_id`, remove metadata record
    - [ ] Update the `last_sync_timestamp` in the metadata store after a complete sync pass
    - [ ] Log a summary: count of new, modified, deleted, skipped files
    - [ ] On Drive auth failure: log `DRIVE_AUTH_FAILED`, send alert to `ALERT_WEBHOOK_URL`, abort sync
    - [ ] On Qdrant unavailability: log `QDRANT_UNAVAILABLE`, send alert, abort sync
    - [ ] On single file extraction failure: log `FILE_EXTRACTION_FAILED` with file ID, skip file, continue

### 3.6: WhatsApp Webhook Handler
- **Objective:** Receive inbound WhatsApp messages via the Meta webhook, verify signatures, enforce allowlist, and dispatch text messages into the query pipeline.
- **Success Criteria:** The webhook endpoint validates signatures, rejects non-allowlisted senders, rejects non-text messages, and routes valid text messages to the classification stage.
- **Dependencies:** 0.3 (config loaded), 2.1 (message types), 2.2 (error codes).
- **Estimated Actions:** 15

- **Checklist:**
    - [ ] Register an HTTP POST endpoint for inbound webhooks
    - [ ] Register an HTTP GET endpoint for Meta webhook verification (echo-back of `hub.challenge` when `hub.verify_token` matches)
    - [ ] Verify the `X-Hub-Signature-256` header against the payload using the app secret
    - [ ] Return HTTP 403 and log `WEBHOOK_SIGNATURE_INVALID` if signature check fails
    - [ ] Parse the webhook payload to extract the sender phone number, message content, and message type
    - [ ] Check if message text is empty or whitespace-only; if so, reply with `"Please type your question."` and stop
    - [ ] Check message length; if > 4096 characters, truncate to 4096 and log `MESSAGE_TOO_LONG` warning
    - [ ] Check the sender phone number against `ALLOWLIST_PHONE_NUMBERS`; if not found, reply with the rejection message and stop
    - [ ] Check the message type; if not text, reply with `"I can only answer text questions. Please type your question."` and stop
    - [ ] Dispatch the validated message to the intent classification stage

### 3.7: Intent Classification
- **Objective:** Classify each incoming text message as either a product support question or other (greeting, out-of-scope, etc.).
- **Success Criteria:** Given a text message, the classifier returns an `IntentResult` with label `product_question` or `other`.
- **Dependencies:** 0.3 (config: `INTENT_CLASSIFIER_CONTEXT`, `OPENAI_CHAT_MODEL`), 2.1 (`IntentResult` type).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Write a classification function that sends the customer message to the configured chat model with a classification system prompt
    - [ ] The system prompt includes the `INTENT_CLASSIFIER_CONTEXT` value so the model understands what constitutes a product question
    - [ ] Parse the model's response to extract the intent label and optional reason
    - [ ] If classified as `other`: generate a contextually appropriate short reply (greet back for greetings, fallback for out-of-scope)
    - [ ] If classified as `product_question`: return the result for the retrieval stage
    - [ ] On OpenAI API failure: log `OPENAI_UNAVAILABLE`, return the configured `FALLBACK_MESSAGE` to the customer

### 3.8: Session Memory Client (mem0.ai)
- **Objective:** Encapsulate all mem0.ai interactions: store message turns, retrieve session context, reset sessions.
- **Success Criteria:** Functions exist to store a message pair, retrieve the last N turns for a phone number, and clear a session.
- **Dependencies:** 0.1 (mem0.ai API verified), 0.3 (config loaded).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Write a function to store a message pair (customer question + system answer) under a phone-number session key
    - [ ] Write a function to retrieve the last `SESSION_MEMORY_TURNS` message pairs for a given phone number
    - [ ] Write a function to clear/reset a session for a given phone number
    - [ ] On mem0.ai unavailability: log `MEM0_UNAVAILABLE` warning, return empty session context (graceful degradation)
    - [ ] Write a scheduled job or cron-triggered function that resets all sessions at the time defined by `SESSION_RESET_CRON`

### 3.9: Retrieval Service
- **Objective:** Given a customer question and session context, build a retrieval query, embed it, and search Qdrant for relevant chunks.
- **Success Criteria:** The function returns a list of `RetrievedChunk` objects ranked by similarity, or an empty list if no chunks exceed the threshold.
- **Dependencies:** 3.3 (embedding client), 3.4 (Qdrant client), 3.8 (session memory client).
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] Fetch session context from mem0.ai for the customer's phone number
    - [ ] If session context exists, send the current message plus context to the chat model to condense into a standalone retrieval question
    - [ ] Embed the retrieval query using the embedding client
    - [ ] Query Qdrant with the embedded vector, `RETRIEVAL_TOP_K`, and `RETRIEVAL_SIMILARITY_THRESHOLD`
    - [ ] Return the list of `RetrievedChunk` objects, or an empty list if none exceed the threshold

### 3.10: Answer Generation Service
- **Objective:** Given retrieved chunks, session context, and the customer question, generate a grounded answer citing the source document.
- **Success Criteria:** The function returns a formatted answer string including the source document title and Drive URL.
- **Dependencies:** 3.9 (retrieval), 3.8 (session memory).
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] Construct a generation prompt with: system instructions (answer only from provided context, cite source, do not hallucinate), retrieved chunk texts, session context, and the customer question
    - [ ] Send the prompt to the configured chat model
    - [ ] Extract the generated answer text
    - [ ] Identify the primary source document (chunk with highest similarity score)
    - [ ] Format the reply: `"{generated_answer}\n\nSource: {document_title} — {drive_url}"`
    - [ ] On OpenAI API failure: log `OPENAI_UNAVAILABLE`, return the configured `FALLBACK_MESSAGE`

### 3.11: No-Answer Path
- **Objective:** When retrieval returns no relevant chunks, send the fallback message and log the unanswered query.
- **Success Criteria:** Fallback message is sent to the customer and the unanswered query is logged for admin review.
- **Dependencies:** 0.3 (config: `FALLBACK_MESSAGE`, `SUPPORT_CONTACT`).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Format the fallback message, substituting the `SUPPORT_CONTACT` value
    - [ ] Send the fallback message via the WhatsApp send function
    - [ ] Log the unanswered query with fields: `phone_number_hash`, `query_text`, `timestamp`

### 3.12: WhatsApp Reply Client
- **Objective:** Encapsulate outbound WhatsApp message sending via the Meta API, with retry logic.
- **Success Criteria:** A function sends a text message to a given phone number via the Meta API and retries up to 3 times on failure.
- **Dependencies:** 0.3 (config: `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Write a function that sends a text message via the Meta WhatsApp Business API `POST /{phone_number_id}/messages` endpoint
    - [ ] Include retry logic: up to 3 retries with exponential backoff (1s, 2s, 4s)
    - [ ] On persistent failure after retries: log `WHATSAPP_SEND_FAILED` error
    - [ ] Return a success/failure indicator to the caller

### 3.13: Query Orchestrator
- **Objective:** Tie together the full query-time pipeline: intake validation, classification, retrieval, generation, reply, session update.
- **Success Criteria:** A single orchestrator function coordinates the full lifecycle of an inbound message from validation through reply and session storage.
- **Dependencies:** 3.6, 3.7, 3.8, 3.9, 3.10, 3.11, 3.12.
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] Accept a validated `IncomingMessage` from the webhook handler
    - [ ] Call the intent classifier; if `other`, send the classifier's reply and return
    - [ ] If `product_question`: call the retrieval service
    - [ ] If retrieval returns empty: call the no-answer path and return
    - [ ] If retrieval returns chunks: call the answer generation service
    - [ ] Send the generated answer to the customer via the reply client
    - [ ] Store the message pair (question + answer) in session memory
    - [ ] Log the completed interaction with all observability fields

---

## IV. Frontend Implementation

**Not Applicable.** This system has no frontend UI. The customer interface is WhatsApp, handled entirely via the Meta WhatsApp Business API webhook (Phase III) and reply client (Phase III). No web pages, dashboards, or frontend components are in scope for v1.

---

## V. Integration and Middleware

### 5.1: Webhook Endpoint Registration with Meta
- **Objective:** Register the application's public HTTPS endpoint with Meta WhatsApp Business API as the webhook callback URL.
- **Success Criteria:** Meta sends a verification GET request and the application responds correctly; subsequent inbound messages arrive at the webhook endpoint.
- **Dependencies:** 3.6 (webhook handler), IX (deployment — endpoint must be publicly accessible).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Ensure the application exposes the GET verification endpoint that echoes `hub.challenge`
    - [ ] Configure the Meta App Dashboard with the webhook URL and the `WHATSAPP_VERIFY_TOKEN`
    - [ ] Subscribe to the `messages` webhook field
    - [ ] Verify a test inbound message reaches the webhook handler

### 5.2: Scheduled Sync Job
- **Objective:** Run the Drive ingestion service on a recurring schedule defined by `SYNC_INTERVAL_MINUTES`.
- **Success Criteria:** The ingestion service runs automatically at the configured interval without manual intervention.
- **Dependencies:** 3.5 (ingestion service), 0.3 (config).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Register a recurring task/cron that invokes the sync orchestrator every `SYNC_INTERVAL_MINUTES` minutes
    - [ ] Ensure the scheduler prevents overlapping runs (if a sync is still running, skip the next trigger)
    - [ ] Log each sync invocation start and end with duration

### 5.3: Session Reset Scheduled Job
- **Objective:** Reset all mem0.ai sessions at the time defined by `SESSION_RESET_CRON`.
- **Success Criteria:** At the configured cron time, all active sessions are cleared.
- **Dependencies:** 3.8 (session memory client), 0.3 (config).
- **Estimated Actions:** 4

- **Checklist:**
    - [ ] Register a cron-triggered task using `SESSION_RESET_CRON`
    - [ ] Invoke the session-reset function for all active sessions
    - [ ] Log the reset event with count of cleared sessions

### 5.4: Alert Webhook Dispatcher
- **Objective:** Provide a utility function for sending admin alerts to the configured webhook (Slack/email).
- **Success Criteria:** A function sends a JSON payload to `ALERT_WEBHOOK_URL` with a message and severity level.
- **Dependencies:** 0.3 (config).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Write a function that POSTs a JSON payload (`{ "text": message, "severity": level }`) to `ALERT_WEBHOOK_URL`
    - [ ] Include retry logic (2 retries) for transient failures
    - [ ] On persistent failure: log locally (do not recurse into alerting)

---

## VI. Testing

### 6.1: Unit Tests — Text Chunking
- **Objective:** Verify the chunking function splits text correctly at paragraph and heading boundaries.
- **Success Criteria:** All test cases pass with correct chunk counts, boundaries, and metadata.
- **Dependencies:** 3.2 (chunker).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Test: single paragraph input produces one chunk
    - [ ] Test: two paragraphs separated by double newline produce two chunks
    - [ ] Test: Markdown headings produce separate chunks
    - [ ] Test: whitespace-only segments are excluded
    - [ ] Test: metadata fields (`document_id`, `document_title`, `drive_url`, `chunk_index`) are correctly attached
    - [ ] Test: empty input returns an empty list

### 6.2: Unit Tests — Configuration Loader
- **Objective:** Verify configuration loading, validation, and defaults.
- **Success Criteria:** All test cases pass covering valid, missing, and malformed inputs.
- **Dependencies:** 0.3 (config).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Test: all required variables present produces a valid config
    - [ ] Test: missing required variable produces clear error naming the variable
    - [ ] Test: non-numeric value for `SYNC_INTERVAL_MINUTES` produces error
    - [ ] Test: `RETRIEVAL_SIMILARITY_THRESHOLD` out of range produces error
    - [ ] Test: `ALLOWLIST_PHONE_NUMBERS` with invalid format produces error
    - [ ] Test: default values are applied when optional variables are absent

### 6.3: Unit Tests — Intent Classifier
- **Objective:** Verify the classifier correctly routes product questions vs. other intents.
- **Success Criteria:** Mock-based tests confirm correct label assignment and reply generation.
- **Dependencies:** 3.7 (classifier).
- **Estimated Actions:** 6

- **Checklist:**
    - [ ] Test: product question input returns `product_question` label
    - [ ] Test: greeting input returns `other` label with greeting reply
    - [ ] Test: out-of-scope input returns `other` label with fallback reply
    - [ ] Test: OpenAI API failure returns fallback message

### 6.4: Unit Tests — Webhook Validation
- **Objective:** Verify webhook signature validation, allowlist enforcement, and message type filtering.
- **Success Criteria:** All edge cases from documentation Sections 4, 6, and 8 are covered.
- **Dependencies:** 3.6 (webhook handler).
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] Test: valid signature allows request
    - [ ] Test: invalid signature returns HTTP 403
    - [ ] Test: allowlisted phone number proceeds to processing
    - [ ] Test: non-allowlisted phone number receives rejection message
    - [ ] Test: text message dispatches to classifier
    - [ ] Test: image message receives text-only instruction reply
    - [ ] Test: empty message receives "Please type your question." reply
    - [ ] Test: message > 4096 chars is truncated and warning logged

### 6.5: Integration Tests — Drive Sync Pipeline
- **Objective:** Verify end-to-end ingestion: Drive file listing, extraction, chunking, embedding, Qdrant upsert.
- **Success Criteria:** After a sync run with test data, Qdrant contains the expected vectors with correct metadata.
- **Dependencies:** 3.5 (ingestion service).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Test: new file appears and vectors are upserted into Qdrant with correct metadata
    - [ ] Test: modified file triggers replacement of old vectors with new vectors
    - [ ] Test: deleted file triggers removal of all associated vectors from Qdrant
    - [ ] Test: non-extractable file is skipped, no vectors created, warning logged
    - [ ] Test: sync metadata is updated after successful run

### 6.6: Integration Tests — Query Pipeline
- **Objective:** Verify end-to-end query flow: message, classification, retrieval, generation, reply.
- **Success Criteria:** Given a seeded Qdrant collection, a product question returns a relevant answer with source link.
- **Dependencies:** 3.13 (query orchestrator).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Test: product question with matching content returns answer including source URL
    - [ ] Test: product question with no matching content sends fallback message
    - [ ] Test: follow-up question in session uses session context for retrieval
    - [ ] Test: greeting message triggers appropriate greeting reply (no retrieval)
    - [ ] Test: out-of-scope message triggers fallback reply (no retrieval)

### 6.7: Unit Tests — Error Handling
- **Objective:** Verify each error condition from documentation Section 7 produces the correct behavior.
- **Success Criteria:** Mocked failure scenarios trigger the documented error handling path.
- **Dependencies:** 2.2 (error codes), all service modules.
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] Test: Drive auth failure logs `DRIVE_AUTH_FAILED`, sends alert, aborts sync
    - [ ] Test: Qdrant unavailable during sync logs `QDRANT_UNAVAILABLE`, sends alert, aborts sync
    - [ ] Test: single file extraction failure logs warning, skips file, sync continues
    - [ ] Test: OpenAI unavailable at query time sends fallback message to customer
    - [ ] Test: Qdrant unavailable at query time sends fallback message
    - [ ] Test: WhatsApp send failure after retries logs error
    - [ ] Test: mem0.ai unavailable proceeds without session context, logs warning

---

## VII. Observability

### 7.1: Structured Logging
- **Objective:** Define structured log formats and ensure all log points use them consistently.
- **Success Criteria:** All log output is JSON-formatted to stdout with standardized fields.
- **Dependencies:** None (cross-cutting concern applied to all modules).
- **Estimated Actions:** 10

- **Checklist:**
    - [ ] Define a structured log format: `{ "timestamp": ISO8601, "level": "INFO|WARN|ERROR", "event": string, "fields": { ... } }`
    - [ ] Define per-query log fields (from documentation Section 10): `phone_number_hash`, `intent`, `top_document_id`, `similarity_score`, `latency_ms`, `answer_length`, `model_used`
    - [ ] Ensure raw phone numbers are never logged; apply a one-way hash before logging
    - [ ] Add INFO log at sync start and completion (with duration, file counts)
    - [ ] Add ERROR log for each error code in the error code enum
    - [ ] Add WARN log for edge cases (truncated message, skipped file, mem0.ai fallback)

### 7.2: Metrics Collection
- **Objective:** Define and emit metrics for system health monitoring.
- **Success Criteria:** Key metrics are emitted and can be scraped or pushed to a monitoring system.
- **Dependencies:** None.
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Define counter: `queries_total` (labels: `intent`, `outcome`)
    - [ ] Define histogram: `query_latency_seconds` (labels: `stage`: classification, retrieval, generation, total)
    - [ ] Define counter: `sync_files_processed_total` (labels: `action`: new, modified, deleted, skipped)
    - [ ] Define gauge: `sync_last_success_timestamp`
    - [ ] Define counter: `retrieval_no_answer_total`
    - [ ] Define counter: `whatsapp_send_failures_total`
    - [ ] Emit each metric at the appropriate point in the code

### 7.3: Distributed Tracing
- **Objective:** Attach a trace ID to each inbound query and propagate it through classification, retrieval, generation, and reply stages.
- **Success Criteria:** A single query's lifecycle can be reconstructed from logs by filtering on its trace ID.
- **Dependencies:** 7.1 (structured logging).
- **Estimated Actions:** 6

- **Checklist:**
    - [ ] Generate a unique trace ID at webhook intake
    - [ ] Pass the trace ID through each stage function
    - [ ] Include the trace ID in every structured log entry for that query
    - [ ] Include the trace ID in metric labels where applicable

### 7.4: Admin Alert Integration
- **Objective:** Wire sync failure alerts to the configured admin webhook.
- **Success Criteria:** On sync failure (Drive auth, Qdrant down), an alert is sent to `ALERT_WEBHOOK_URL`.
- **Dependencies:** 5.4 (alert dispatcher), 3.5 (sync service).
- **Estimated Actions:** 4

- **Checklist:**
    - [ ] On `DRIVE_AUTH_FAILED`: call alert dispatcher with error details
    - [ ] On `DRIVE_API_UNAVAILABLE`: call alert dispatcher
    - [ ] On `QDRANT_UNAVAILABLE` during sync: call alert dispatcher

---

## VIII. Documentation

### 8.1: API Documentation — Webhook Endpoint
- **Objective:** Document the webhook endpoint's expected payloads, responses, and verification flow.
- **Success Criteria:** A developer or Meta configuration guide can reference this documentation to register the webhook correctly.
- **Dependencies:** 3.6 (webhook handler).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Document the GET verification endpoint: query parameters (`hub.mode`, `hub.challenge`, `hub.verify_token`), expected response
    - [ ] Document the POST inbound message endpoint: expected headers (`X-Hub-Signature-256`), payload structure, response codes
    - [ ] Document error responses: 403 (signature invalid), 200 (acknowledged)

### 8.2: README and Setup Guide
- **Objective:** Provide a setup guide covering environment configuration, dependency installation, and first-run instructions.
- **Success Criteria:** A new developer can go from zero to a running local instance by following the README.
- **Dependencies:** All phases.
- **Estimated Actions:** 6

- **Checklist:**
    - [ ] Document all environment variables with example values (mirror Section 12 of the feature documentation)
    - [ ] Document the sequence for first-time setup: credentials, config, Qdrant provisioning, first sync, webhook registration
    - [ ] Document how to trigger a manual sync
    - [ ] Document how to verify the system is working end-to-end

### 8.3: Runbook — Common Failures
- **Objective:** Provide troubleshooting steps for each error scenario documented in Section 7.
- **Success Criteria:** Each error code maps to a diagnostic and remediation procedure.
- **Dependencies:** 2.2 (error codes), 7.1 (logging).
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Runbook entry: `DRIVE_AUTH_FAILED` — check service account key, check folder permissions
    - [ ] Runbook entry: `QDRANT_UNAVAILABLE` — check Qdrant container status, check URL config
    - [ ] Runbook entry: `OPENAI_UNAVAILABLE` — check API key, check OpenAI status page
    - [ ] Runbook entry: `WHATSAPP_SEND_FAILED` — check token validity, check Meta API status
    - [ ] Runbook entry: `MEM0_UNAVAILABLE` — check API key, verify service operational; system degrades gracefully
    - [ ] Runbook entry: unanswered queries accumulating — review logged queries, add missing content to Drive

---

## IX. Deployment

### 9.1: Environment Variable Setup
- **Objective:** Define the exact set of environment variables required on the production VPS.
- **Success Criteria:** A `.env.example` file contains every variable with an example value and a comment.
- **Dependencies:** 2.3 (config contract).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Create `.env.example` with all 19 variables from Section 12, each with an example value and a comment describing its purpose
    - [ ] Mark required vs. optional variables clearly
    - [ ] Add a note about never committing the actual `.env` file

### 9.2: Qdrant Deployment
- **Objective:** Run Qdrant on the VPS (container or binary) and provision the collection.
- **Success Criteria:** Qdrant is running, reachable at `QDRANT_URL`, and the collection exists with correct parameters.
- **Dependencies:** 1.1 (collection spec).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Define container run command or systemd unit for Qdrant with persistent volume
    - [ ] Run the collection provisioning function from Phase I
    - [ ] Verify collection existence and parameters

### 9.3: Application Deployment
- **Objective:** Deploy the application on the VPS with HTTPS (required for Meta webhook).
- **Success Criteria:** Application is running, reachable via public HTTPS URL, and webhook verification succeeds.
- **Dependencies:** All phases.
- **Estimated Actions:** 8

- **Checklist:**
    - [ ] Define a process manager configuration (systemd unit or container compose file) for the application
    - [ ] Configure a reverse proxy (nginx/caddy) with TLS termination for the webhook endpoint
    - [ ] Start the application and verify it responds to health-check requests
    - [ ] Trigger a manual sync and verify Qdrant is populated
    - [ ] Register the webhook with Meta and verify verification succeeds
    - [ ] Send a test WhatsApp message and verify a response is received

### 9.4: Rollback Plan
- **Objective:** Define exact steps to revert to a previous working state if deployment fails.
- **Success Criteria:** A numbered list of rollback commands is documented.
- **Dependencies:** 9.3 (deployment).
- **Estimated Actions:** 5

- **Checklist:**
    - [ ] Document rollback steps: stop application, restore previous application version, restart
    - [ ] Document Qdrant rollback: if collection schema changed, recreate collection and trigger full re-sync
    - [ ] Document config rollback: restore previous `.env` and restart
