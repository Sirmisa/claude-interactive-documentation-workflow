# Google Drive → Qdrant → WhatsApp RAG Service: Implementation Plan
**Plan Version:** 1.0.0
**Estimated Atomic Actions:** 60
**Last Updated:** 2026-02-18T00:00:00Z

## Required Reading
- Primary: `/documentation/general_rag_google_drive_whatsapp_documentation.md`
- Related: `/documentation/general_plan_crafting_guidelines.md`

## Plan Development Status

### Development Passes

| Pass | Focus | Status |
|------|-------|--------|
| Pass 1: Skeleton | Structure + compound actions | Complete |
| Pass 2: Atomicity | Single-verb, single-location actions | Complete |
| Pass 3: Detail Enrichment | Contracts, snippets, rationale | Complete |
| Pass 4: Verification | Command-level validation | Complete |

### Current State
- **Current Pass:** Pass 4 (Verification)
- **Next Pass:** Execution readiness review
- **Blocking Issues:** None

## Compliance Checklist
- [x] All file paths are absolute from project root
- [x] All code snippets are syntactically valid
- [x] All SQL is parameterized with exact types (not applicable: no SQL store in v1 path)
- [x] Every objective has 5+ atomic actions
- [x] Zero vague action phrases

## 0. Pre-Implementation
### 0.1: Baseline and release controls
- **Objective:** Establish safe execution guardrails before service code changes.
- **Success Criteria:** Baseline artifacts, rollback assets, and flag policy are documented and verified.
- **Dependencies:** None
- **Estimated Actions:** 6
- **Rationale:** Stable baseline data reduces regression and rollback risk.
- **Assumption:** Runtime uses containerized services on one VPS.
- **Presumption:** Operator has shell access to app host and Qdrant instance.

<details>
<summary><strong>Specifications</strong></summary>

```bash
# /scripts/ops/preflight_baseline.sh
set -euo pipefail
mkdir -p /artifacts/preflight
```

```yaml
# /config/feature_flags.yaml
rag_whatsapp_v1:
  enabled: false
  rollout: allowlist_only
```
</details>

- **Checklist:**
  - [ ] **[State Audit]**: Record existing service directories and config files under `/src`, `/config`, `/infra`.
  - [ ] **[Backup]**: Export Qdrant collection snapshot to `/artifacts/backups/qdrant_<timestamp>.snapshot`.
  - [ ] **[Backup]**: Copy environment file to `/artifacts/backups/env_<timestamp>.secure` with restricted permissions.
  - [ ] **[Feature Flag]**: Add `rag_whatsapp_v1.enabled=false` in `/config/feature_flags.yaml`.
  - [ ] **[Verification]**: Run preflight script and persist checksum manifest in `/artifacts/preflight/manifest.sha256`.
  - [ ] **[Rollback Prep]**: Document restore commands in `/runbooks/rag_whatsapp_rollback.md`.

## I. Database Layer
### 1.1: Qdrant collection provisioning and schema constraints
- **Objective:** Define deterministic vector storage behavior in Qdrant.
- **Success Criteria:** Qdrant collection exists with expected vector size, distance metric, and payload indexes.
- **Dependencies:** 0.1
- **Estimated Actions:** 6
- **Rationale:** Retrieval quality and idempotent upserts depend on stable collection contracts.
- **Assumption:** Embedding model dimension is known before first sync.
- **Presumption:** Qdrant HTTP endpoint is reachable from application runtime.

<details>
<summary><strong>Specifications</strong></summary>

```json
// /contracts/qdrant/collection_schema.json
{
  "name": "knowledge_base",
  "vectors": { "size": 1536, "distance": "Cosine" },
  "payload_schema": {
    "document_id": "keyword",
    "document_title": "text",
    "drive_url": "keyword",
    "chunk_index": "integer"
  }
}
```
</details>

- **Checklist:**
  - [ ] **[Schema Audit]**: Query existing collections and capture output in `/artifacts/qdrant/collections_before.json`.
  - [ ] **[Collection]**: Provision `/knowledge_base` collection with cosine distance and embedding dimension.
  - [ ] **[Index]**: Add payload indexes for `document_id`, `drive_url`, and `chunk_index`.
  - [ ] **[Upsert Key]**: Define point id format as `${document_id}:${chunk_index}` in storage contract.
  - [ ] **[Deletion]**: Define delete filter contract keyed by `document_id`.
  - [ ] **[Verification]**: Validate schema against `/contracts/qdrant/collection_schema.json`.

## II. Type Definitions & Contracts
### 2.1: Canonical contracts for ingestion, retrieval, and replies
- **Objective:** Publish strict data contracts across all pipeline stages.
- **Success Criteria:** Shared typed schemas exist for every cross-stage payload.
- **Dependencies:** 1.1
- **Estimated Actions:** 6
- **Rationale:** Explicit contracts prevent drift across ingestion and query paths.
- **Assumption:** Project uses TypeScript or JSON-schema-compatible validation.
- **Presumption:** Runtime rejects invalid payloads at boundaries.

<details>
<summary><strong>Specifications</strong></summary>

```ts
// /src/contracts/rag.ts
export type IntentLabel = 'product_question' | 'other';

export interface RetrievedChunk {
  documentId: string;
  documentTitle: string;
  driveUrl: string;
  chunkIndex: number;
  similarity: number;
  text: string;
}
```
</details>

- **Checklist:**
  - [ ] **[Types]**: Define `DriveFileRecord`, `ChunkRecord`, `EmbeddingRecord`, and `RetrievedChunk`.
  - [ ] **[Validation]**: Define runtime schemas for webhook payload and outbound reply payload.
  - [ ] **[Errors]**: Define error code enum for signature, allowlist, retrieval, and provider failures.
  - [ ] **[Config]**: Define schema for all required environment variables and defaults.
  - [ ] **[Contracts]**: Define no-answer response contract with support contact token.
  - [ ] **[Verification]**: Run static contract checks and fail on missing fields.

## III. Backend Implementation
### 3.1: Service modules for sync, intake, classification, retrieval, and generation
- **Objective:** Deliver deterministic server-side modules for every documented stage.
- **Success Criteria:** All nine stages execute with expected branching behavior.
- **Dependencies:** 2.1
- **Estimated Actions:** 6
- **Rationale:** Stage-isolated modules simplify testing and failure handling.
- **Assumption:** Service is organized by domain modules.
- **Presumption:** Provider API credentials are injected via environment variables.

<details>
<summary><strong>Specifications</strong></summary>

```ts
// /src/pipeline/stage_router.ts
export interface StageContext {
  phoneNumber: string;
  messageText: string;
  sessionTurns: number;
}
```

```text
# /src/pipeline/order.txt
intake -> classify -> retrieve -> generate -> reply
```
</details>

- **Checklist:**
  - [ ] **[Ingestion]**: Add scheduler module for delta sync using Drive `modifiedTime` checkpoints.
  - [ ] **[Extraction]**: Add extractor module for Docs, PDF, and text fallback handling.
  - [ ] **[Embedding]**: Add embedding module using configured OpenAI embedding model.
  - [ ] **[Intake]**: Add webhook intake module for signature verification and message-type filtering.
  - [ ] **[Retrieval/Generation]**: Add retrieval and answer modules with threshold gate and source formatting.
  - [ ] **[Reply]**: Add WhatsApp sender module with retry policy (1s/2s/4s backoff).

## IV. Frontend Implementation
### 4.1: Operator-facing UI impact review
- **Objective:** Confirm whether UI additions are required for v1 scope.
- **Success Criteria:** Explicitly documented as “no UI changes” with evidence and rationale.
- **Dependencies:** 3.1
- **Estimated Actions:** 6
- **Rationale:** Scope boundary avoids accidental dashboard drift during backend delivery.
- **Assumption:** Customer interaction is exclusively via WhatsApp.
- **Presumption:** Existing operations are CLI/log driven for v1.

<details>
<summary><strong>Specifications</strong></summary>

```md
<!-- /documentation/ui_impact_notes.md -->
v1 scope: no browser UI surface required.
Operations use logs, metrics, and runbooks.
```
</details>

- **Checklist:**
  - [ ] **[Inventory]**: Audit `/web`, `/frontend`, and `/ui` directories for impacted routes.
  - [ ] **[Decision]**: Record “no UI delta” decision in `/documentation/ui_impact_notes.md`.
  - [ ] **[Guardrail]**: Add CI rule that blocks unintended UI file changes for this scope.
  - [ ] **[Runbook]**: Add operator instructions for log-only triage flows.
  - [ ] **[Verification]**: Confirm no UI bundle output changes in CI artifacts.
  - [ ] **[Signoff]**: Record product signoff for UI omission.

## V. Integration & Middleware
### 5.1: External provider wiring and middleware policy
- **Objective:** Wire third-party integrations with explicit middleware behavior.
- **Success Criteria:** Requests traverse auth, logging, throttling, and provider adapters predictably.
- **Dependencies:** 3.1
- **Estimated Actions:** 6
- **Rationale:** Centralized middleware ensures consistent security and reliability controls.
- **Assumption:** Service uses HTTP middleware stack.
- **Presumption:** Inbound webhook endpoint supports TLS and public reachability.

<details>
<summary><strong>Specifications</strong></summary>

```ts
// /src/middleware/request_context.ts
export interface RequestContext {
  requestId: string;
  phoneHash?: string;
  stage: 'intake' | 'classify' | 'retrieve' | 'generate' | 'reply';
}
```
</details>

- **Checklist:**
  - [ ] **[Webhook Auth]**: Add Meta signature validator middleware before body parsing side effects.
  - [ ] **[Allowlist]**: Add phone allowlist middleware with early rejection response path.
  - [ ] **[Rate Control]**: Add per-phone rate limiter for inbound WhatsApp requests.
  - [ ] **[Provider Adapters]**: Add adapters for Drive, OpenAI, Qdrant, mem0, and WhatsApp APIs.
  - [ ] **[Retry Policy]**: Add outbound retry middleware for WhatsApp send failures.
  - [ ] **[Verification]**: Validate middleware order with integration test snapshots.

## VI. Testing (Mandatory Detail)
### 6.1: Comprehensive validation matrix for all stages and failure branches
- **Objective:** Verify nominal and failure paths across the full workflow.
- **Success Criteria:** Automated tests cover each stage, branch, and provider-degradation behavior.
- **Dependencies:** 5.1
- **Estimated Actions:** 6
- **Rationale:** Stage-level coverage prevents regressions in multi-provider orchestration.
- **Assumption:** Test runner supports unit, integration, and e2e suites.
- **Presumption:** Provider clients can be stubbed or emulated.

<details>
<summary><strong>Specifications</strong></summary>

```bash
# /tests/scripts/run_rag_suite.sh
set -euo pipefail
npm run test:unit && npm run test:integration && npm run test:e2e
```
</details>

- **Checklist:**
  - [ ] **[Unit]**: Add pure-function tests for chunk splitter and retrieval threshold gate.
  - [ ] **[Integration]**: Add Drive→Qdrant delta sync integration test with modified/deleted file cases.
  - [ ] **[API]**: Add webhook tests for signature invalid, allowlist reject, non-text reject, and text accept.
  - [ ] **[Conversation]**: Add retrieval-generation tests with session follow-up message condensation path.
  - [ ] **[Resilience]**: Add degradation tests for mem0 outage and OpenAI/Qdrant failure fallback messaging.
  - [ ] **[E2E]**: Add end-to-end staged flow test from inbound webhook to WhatsApp send adapter call.

## VII. Observability
### 7.1: Logs, metrics, traces, and alert rules for runtime operations
- **Objective:** Ensure full runtime visibility aligned with documented signals.
- **Success Criteria:** Query and sync events emit structured logs, metrics, traces, and alerts.
- **Dependencies:** 5.1
- **Estimated Actions:** 6
- **Rationale:** Fast diagnosis requires correlated telemetry across all service stages.
- **Assumption:** Observability stack accepts JSON logs and OpenTelemetry traces.
- **Presumption:** Alert webhook endpoint is available.

<details>
<summary><strong>Specifications</strong></summary>

```json
// /observability/log_schema/query_event.json
{
  "timestamp": "string",
  "phone_number_hash": "string",
  "intent": "product_question|other",
  "top_document_id": "string|null",
  "similarity_score": "number|null",
  "latency_ms": "number",
  "model_used": "string"
}
```
</details>

- **Checklist:**
  - [ ] **[Logging]**: Add structured log emitters for sync start/end, query start/end, and failure cases.
  - [ ] **[Metrics]**: Add counters/histograms for volume, stage latency, retrieval hit rate, fallback rate.
  - [ ] **[Tracing]**: Add distributed trace spans for intake→classification→retrieval→generation→reply.
  - [ ] **[Privacy]**: Add one-way phone hash utility and block raw phone logging.
  - [ ] **[Alerts]**: Add alert rule for sync failure and sustained fallback-rate spike.
  - [ ] **[Verification]**: Validate dashboards and alert webhook delivery in staging.

## VIII. Documentation
### 8.1: Operator and developer documentation alignment
- **Objective:** Keep operational docs synchronized with runtime behavior.
- **Success Criteria:** Runbook, environment guide, and API notes match delivered behavior.
- **Dependencies:** 7.1
- **Estimated Actions:** 6
- **Rationale:** Accurate docs reduce operational error and onboarding time.
- **Assumption:** Documentation is maintained inside `/documentation` and `/runbooks`.
- **Presumption:** Team reviews doc updates in same pull request.

<details>
<summary><strong>Specifications</strong></summary>

```md
<!-- /runbooks/rag_whatsapp_operations.md -->
Sections: startup, sync checks, query triage, no-answer review, rollback.
```
</details>

- **Checklist:**
  - [ ] **[Runbook]**: Add startup/shutdown, sync troubleshooting, and escalation procedures.
  - [ ] **[Config Docs]**: Add environment variable table with required/optional markers.
  - [ ] **[API Notes]**: Add webhook contract examples and signature troubleshooting notes.
  - [ ] **[Failure Playbooks]**: Add provider outage playbooks for Drive/OpenAI/Qdrant/mem0/WhatsApp.
  - [ ] **[Gap Review]**: Add unanswered-query review loop and content-gap remediation steps.
  - [ ] **[Verification]**: Add doc lint/check links into CI pipeline.

## IX. Deployment
### 9.1: Release sequence, verification gates, and rollback path
- **Objective:** Deliver controlled rollout from disabled flag to allowlist production traffic.
- **Success Criteria:** Release completes with post-deploy checks and tested rollback path.
- **Dependencies:** 8.1
- **Estimated Actions:** 6
- **Rationale:** Controlled rollout reduces customer-facing risk during first production release.
- **Assumption:** Deployments run through CI/CD pipeline with environment promotion.
- **Presumption:** On-call operator can execute rollback immediately.

<details>
<summary><strong>Specifications</strong></summary>

```bash
# /scripts/deploy/release_rag_whatsapp_v1.sh
set -euo pipefail
# 1) deploy
# 2) run smoke checks
# 3) enable feature flag for allowlist
```
</details>

- **Checklist:**
  - [ ] **[Env Setup]**: Populate all required variables from Section 12 of source documentation.
  - [ ] **[Deploy]**: Deploy service with `rag_whatsapp_v1.enabled=false` and run smoke tests.
  - [ ] **[Migrate]**: Run Qdrant provisioning and seed sync job once before traffic enablement.
  - [ ] **[Ramp]**: Enable feature flag for allowlisted numbers only.
  - [ ] **[Postflight]**: Validate p95 latency, retrieval hit rate, and fallback rate targets.
  - [ ] **[Rollback]**: Disable feature flag, restore previous release artifact, and verify recovery.

## Verification Commands
```bash
# Contract checks
npm run lint
npm run typecheck

# Automated tests
/tests/scripts/run_rag_suite.sh

# Qdrant schema check
curl -s "$QDRANT_URL/collections/$QDRANT_COLLECTION" | jq .

# Webhook local integration check
npm run test:webhook
```
