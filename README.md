# SmartRx Safety Agents (`smartrx-safety-agents`)

**Enterprise Production-Grade Clinical AI Safety Gateway** — Deterministic-first medication reconciliation, HL7 FHIR R4 synthesis, cryptographic HMAC-SHA256 plan signing, and Dual-Transport MCP (`smartrx://`) governance.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.13+" />
  <img src="https://img.shields.io/badge/Pydantic-v2%20Frozen-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic v2" />
  <img src="https://img.shields.io/badge/Standard-HL7%20FHIR%20R4-0078D4?style=for-the-badge" alt="HL7 FHIR R4" />
  <img src="https://img.shields.io/badge/Protocol-MCP%20stdio%20%2B%20SSE-blueviolet?style=for-the-badge" alt="MCP Protocol" />
  <img src="https://img.shields.io/badge/Tests-60%20Passing-brightgreen?style=for-the-badge" alt="60 Passing Tests" />
  <img src="https://img.shields.io/badge/Coverage-92.84%25-brightgreen?style=for-the-badge" alt="92.84% Test Coverage" />
  <img src="https://img.shields.io/badge/CI%20Token%20Cost-%240.00%20Offline-success?style=for-the-badge" alt="$0.00 CI Token Cost" />
  <img src="https://img.shields.io/badge/Docker-Non--Root%20Read--Only-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Non-Root" />
  <img src="https://img.shields.io/badge/Release-v1.0.0-success?style=for-the-badge" alt="Release v1.0.0" />
</p>

---

## Executive Summary & Production Architectural Invariants

When patients transition across hospitals, clinics, and retail pharmacies, medication lists frequently drift—creating silent drug-drug interactions (DDIs), missed allergy cross-reactivities, or unsafe doses for impaired renal or hepatic function. While LLMs excel at parsing unstructured clinical notes, **LLMs must never be trusted to synthesize clinical orders or HL7 FHIR payloads directly**.

**`smartrx-safety-agents` operates as a zero-trust deterministic clinical gatekeeper** built on five non-negotiable production invariants:

- **Deterministic-First Clinical Safety Gate:** Zero unverified LLM guesses on DDIs, allergy cross-reactivity, Narrow Therapeutic Index (NTI) renal/hepatic dosing bounds, or AGS Beer's Criteria. [`DeterministicClinicalEngine`](src/smartrx_safety_agents/heuristics/engine.py) executes offline rule matrices against RxNorm/SNOMED/LOINC catalogs before any liaison synthesis occurs.
- **Pre-LLM HIPAA PHI Redaction & Homoglyph Defense:** [`PHIRedactor`](src/smartrx_safety_agents/heuristics/phi_redactor.py) and `normalize_clinical_identifier()` apply Unicode NFKC folding, zero-width character stripping, and deterministic patient tokenization (`pt_<sha256>`) before any text reaches Gemini or OpenRouter.
- **Fail-Closed `GuardrailEngine` & HL7 FHIR R4 Overwrite:** [`GuardrailEngine`](src/smartrx_safety_agents/guardrails/engine.py) unconditionally discards LLM-drafted `draft_execution_payload` dicts, enforces the 6-value `ActionType` Literal Enum allowlist, synthesizes deterministic HL7 FHIR R4 `Bundle` payloads (`MedicationRequest`, `DetectedIssue`, `Task`), and quarantines unsafe plans.
- **Cryptographic HMAC-SHA256 Sealing & Anti-Replay TTL:** Every `RemediationPlan` is canonically serialized (`sort_keys=True`, `separators=(",", ":")`), sealed with SHA-256 `plan_digest` + HMAC-SHA256 `plan_signature`, and bounded by a strict `<= 300s` `expires_at` TTL and monotonic `plan_id` / `idempotency_key` deduplication.
- **SQLite WAL + `FileLock` Hash-Chained Audit Ledger:** [`AuditLedger`](src/smartrx_safety_agents/persistence/ledger.py) wraps write mutations in per-operation `filelock.FileLock` (offloaded via `asyncio.to_thread()`), runs reads lock-free via SQLite WAL MVCC, and links every record with a SHA-256 cryptographic hash chain.

---

## Verified Engineering Scorecard

| Metric | Verified Value | Proof / Gate |
|---|---|---|
| **Passing Tests** | **60 / 60 (`100%`)** | `pytest -q --tb=short` (`smartrx-dev`) |
| **Code Coverage** | **92.84%** (`2012` stmts, `144` missed) | `pytest --cov=src/smartrx_safety_agents --cov-fail-under=90` |
| **Security & Adversarial Tests** | **14 Dedicated Tests** (`9` Phase 9 + `5` Adversarial) | [`tests/test_phase9_hardening.py`](tests/test_phase9_hardening.py), [`tests/test_adversarial_regression.py`](tests/test_adversarial_regression.py) |
| **CI/CD Token Cost** | **`$0.00` per CI Run** (`100%` Offline Deterministic) | Zero live LLM calls in CI; `httpx.MockTransport` + Tertiary Heuristics |
| **Full Suite Runtime** | **`9.79s` (`< 10s`)** | `pytest-timeout = 15s` thread gate enforced |
| **Static Analysis & Typing** | **31 Source Files (`0` Ruff / `0` Mypy Errors)** | `ruff check`, `ruff format --check`, `mypy src/` |
| **Container Footprint** | **`~208.8 MiB` (`218,954,958` bytes)** | Multi-stage `python:3.13-slim`, non-root `smartrx` (`UID 10001`), `read_only: true` |

---

## 1. Visual Architecture & Execution Walkthrough

### 1a. Numbered End-to-End Data Flow (`0`–`7`)

```mermaid
flowchart LR
    N0["0. Raw Prescription & EHR Intake"] -->|"0. Validate 10MB Cap & Auth"| N1["1. T001 PHIRedactor Tokenization"]
    N1 -->|"1. Zero-PHI + NFKC Fold"| N2["2. T002 Parallel Intake & Clinical History"]
    N2 -->|"2. asyncio.gather() Outputs"| N3["3. T003 DeterministicClinicalEngine Safety Gate"]
    N3 -->|"3. DDI / Allergy / NTI / Beers"| N4["4. T004 Insurance & CMS Formulary Check"]
    N4 -->|"4. Coverage & PA Status"| N5["5. T005 Liaison & 3-Turn Adversarial Critic Loop"]
    N5 -->|"5. <=3 Turns / Circuit Breaker"| N6["6. T006 GuardrailEngine FHIR R4 + HMAC Sealing"]
    N6 -->|"6. Canonical JSON + 300s TTL"| N7["7. T007 SQLite WAL Hash-Chained AuditLedger"]
```

### 1b. Pipeline Task Summary Table (`T001`–`T007`)

| Task ID | Pipeline Stage | Mapped Module (`src/smartrx_safety_agents/`) | Primary Inputs | Execution Mode | Verified Outputs |
|---|---|---|---|---|---|
| **`T001`** | **PHI Scrubbing & Tokenization** | [`heuristics/phi_redactor.py`](src/smartrx_safety_agents/heuristics/phi_redactor.py) | `raw_patient_id`, `raw_intake_text`, `raw_ehr_summary` | Deterministic | `patient_token` (`pt_<hash>`), `[PHI_*]` scrubbed text |
| **`T002`** | **Parallel Intake & Clinical History** | [`agents/specialists.py`](src/smartrx_safety_agents/agents/specialists.py) (`IntakeAgent`, `ClinicalHistoryAgent`) | Scrubbed intake & EHR text, `fallback_*` | Parallel `asyncio.gather` + 3-Tier LLM Cascade | `IntakeOutput` (RxCUI, OCR conf), `ClinicalOutput` (allergies, labs) |
| **`T003`** | **Deterministic Safety Gate** | [`agents/specialists.py`](src/smartrx_safety_agents/agents/specialists.py) (`SafetyAuditorAgent`) & [`heuristics/engine.py`](src/smartrx_safety_agents/heuristics/engine.py) | `IntakeOutput`, `ClinicalOutput`, `patient_age` | 100% Deterministic Offline Rules | `SafetyOutput` (`RiskGrade`, `ClinicalAlert[]`, `recommended_action`) |
| **`T004`** | **Insurance & Formulary Check** | [`agents/specialists.py`](src/smartrx_safety_agents/agents/specialists.py) (`InsuranceAgent`) & [`heuristics/formulary_checker.py`](src/smartrx_safety_agents/heuristics/formulary_checker.py) | `NormalizedMedication[]`, `payer_formulary` | Deterministic + 3-Tier LLM Enrichment | `InsuranceOutput` (tier, PA required, CMS alternative) |
| **`T005`** | **Liaison & 3-Turn Adversarial Loop** | [`agents/specialists.py`](src/smartrx_safety_agents/agents/specialists.py) (`PharmacistLiaisonAgent`, `AdversarialAuditorAgent`) | `IntakeOutput`, `SafetyOutput`, `InsuranceOutput` | 3-Tier LLM Cascade + `<= 3`-Turn Circuit Breaker | `LiaisonOutput`, `AuditorOutput` (`HALT_FOR_HUMAN` if turn 3 fails) |
| **`T006`** | **FHIR R4 Overwrite & HMAC Sealing** | [`guardrails/engine.py`](src/smartrx_safety_agents/guardrails/engine.py) & [`guardrails/fhir_generator.py`](src/smartrx_safety_agents/guardrails/fhir_generator.py) | `LiaisonOutput`, `medications`, `alerts` | 100% Deterministic Fail-Closed | Sealed `RemediationPlan` (`plan_digest`, `plan_signature`, `expires_at`) |
| **`T007`** | **Hash-Chained Audit Persistence** | [`persistence/ledger.py`](src/smartrx_safety_agents/persistence/ledger.py) (`AuditLedger`) | All 6 stage outputs + `RemediationPlan` | Per-op `FileLock` (`asyncio.to_thread`) + SQLite WAL | Immutable SHA-256 hash-chained SQLite rows + daily JSONL |

### 1c. `T001` Main Orchestration Walkthrough + 4-Bullet Screen-Share Guide

[`SmartRxOrchestrator.run_reconciliation()`](src/smartrx_safety_agents/agents/orchestrator.py#L116-L334) coordinates the entire 5-stage reconciliation lifecycle over an immutable [`BlackboardState`](src/smartrx_safety_agents/agents/orchestrator.py#L42-L58):

1. **Zero-PHI Boundary (`L133-L141`):** Tokenizes `raw_patient_id` via `PHIRedactor.tokenize_patient_id()` and scrubs `raw_intake_text` and `raw_ehr_summary` before any agent runs.
2. **Stage 1 — Parallel Intake & History (`L143-L159`):** Launches `IntakeAgent` and `ClinicalHistoryAgent` concurrently via `asyncio.gather()`.
3. **Stage 2 & 3 — Deterministic Safety Gate & Formulary (`L161-L174`):** Executes `SafetyAuditorAgent` (`DeterministicClinicalEngine`) **before** any liaison synthesis, then runs `InsuranceAgent`.
4. **Stage 4 — 3-Turn Adversarial Critic Circuit Breaker (`L176-L221`):** Iterates `PharmacistLiaisonAgent` $\to$ `AdversarialAuditorAgent` up to `_MAX_CIRCUIT_BREAKER_TURNS = 3`. On a 3rd failed audit, forces `AgentStatus.HALT_FOR_HUMAN`, `RiskGrade.RED`, and `ESCALATE_TO_CLINICAL_PHARMACIST`.
5. **Stage 5 — Guardrail Overwrite & Hash-Chained Commit (`L223-L334`):** Invokes `GuardrailEngine.enforce()` to overwrite any LLM draft payload with deterministic HL7 FHIR R4 JSON, seals with HMAC-SHA256, and commits all 6 stage events to `AuditLedger` via `asyncio.to_thread()`.

> [!TIP]
> **Live Interview Screen-Share Guide (4 Key Files to Highlight):**
> - **1. Orchestration & 3-Turn Circuit Breaker:** Open [`agents/orchestrator.py`](src/smartrx_safety_agents/agents/orchestrator.py#L116-L239) (`SmartRxOrchestrator.run_reconciliation()`) to show parallel `asyncio.gather()` intake, deterministic-before-LLM ordering, and the 3-turn `HALT_FOR_HUMAN` circuit breaker.
> - **2. Pre-LLM PHI Scrubbing & NFKC Homoglyph Defense:** Open [`models/clinical.py`](src/smartrx_safety_agents/models/clinical.py#L41-L48) (`normalize_clinical_identifier`) and [`heuristics/phi_redactor.py`](src/smartrx_safety_agents/heuristics/phi_redactor.py) to show zero-width stripping and `PHIRedactor.redact()`.
> - **3. Deterministic FHIR R4 Overwrite & HMAC Sealing:** Open [`guardrails/engine.py`](src/smartrx_safety_agents/guardrails/engine.py#L77-L180) (`GuardrailEngine.enforce()` & `verify_plan()`) to show `_ = draft_execution_payload` discard, quarantine flags, and `hmac.compare_digest()`.
> - **4. SQLite WAL MVCC & Hash-Chain Integrity:** Open [`persistence/ledger.py`](src/smartrx_safety_agents/persistence/ledger.py) (`AuditLedger`) to show per-operation `FileLock` on writes only, lock-free MVCC reads, and `verify_chain_integrity()`.

### 1d. Lifecycle State Machine (`stateDiagram-v2`)

```mermaid
stateDiagram-v2
    [*] --> IntakeAndPHI: "0. Receive Request (CLI / REST / MCP)"
    IntakeAndPHI --> ParallelExtract: "1. PHIRedactor + NFKC Normalize"
    ParallelExtract --> DeterministicSafety: "2. IntakeAgent + ClinicalHistoryAgent"
    DeterministicSafety --> InsuranceCheck: "3. DeterministicClinicalEngine Gate"
    InsuranceCheck --> AdversarialLoop: "4. Formulary & PA Evaluation"

    AdversarialLoop --> GuardrailVerify: "5. Auditor Passed (AgentStatus.SUCCESS / PARTIAL)"
    AdversarialLoop --> AdversarialLoop: "6. Audit Failed (Turn < 3 -> Revise)"
    AdversarialLoop --> HaltedForHuman: "7. Turn == 3 Circuit Breaker (AgentStatus.HALT_FOR_HUMAN)"

    HaltedForHuman --> GuardrailVerify: "8. Force RiskGrade.RED + ESCALATE_TO_CLINICAL_PHARMACIST"

    GuardrailVerify --> Quarantined: "9. Invalid Enum / Missing Rollback / Bad FHIR"
    GuardrailVerify --> SealedGreen: "10. RiskGrade.GREEN (>= 0.90, 0 Alerts)"
    GuardrailVerify --> SealedYellow: "11. RiskGrade.YELLOW (0.70-0.89 / Moderate)"
    GuardrailVerify --> SealedRed: "12. RiskGrade.RED (< 0.70 / Major DDI / NTI)"

    Quarantined --> SealedRed: "13. Coerce ESCALATE_TO_CLINICAL_PHARMACIST"
    SealedGreen --> AuditCommitted: "14. Auto-Log + HMAC Seal"
    SealedYellow --> AuditCommitted: "15. Affirmative Review + HMAC Seal"
    SealedRed --> AuditCommitted: "16. Mandatory Lock (NPI Attestation) + HMAC Seal"
    AuditCommitted --> [*]: "17. Return Signed FHIR R4 Bundle"
```

### 1e. End-to-End Sequence Diagram (`sequenceDiagram`)

```mermaid
sequenceDiagram
    autonumber
    participant C as "0. Client (CLI / FastAPI / MCP)"
    participant P as "1. PHIRedactor"
    participant O as "2. SmartRxOrchestrator"
    participant D as "3. DeterministicClinicalEngine"
    participant L as "4. MultiTierLLMClient"
    participant A as "5. AdversarialAuditorAgent"
    participant G as "6. GuardrailEngine"
    participant W as "7. AuditLedger (SQLite WAL)"

    C->>O: 0. Submit reconciliation request (10MB + auth checked)
    O->>P: 1. Tokenize patient_id & scrub intake/EHR PHI
    P-->>O: 2. Return patient_token + zero-PHI delimited text
    par Parallel Intake & History
        O->>L: 3. IntakeAgent (Gemini -> OpenRouter -> Fallback)
        O->>L: 4. ClinicalHistoryAgent (Gemini -> OpenRouter -> Fallback)
    end
    L-->>O: 5. Return frozen IntakeOutput & ClinicalOutput
    O->>D: 6. Run deterministic DDI, allergy, NTI & Beer's rules
    D-->>O: 7. Return SafetyOutput (RiskGrade + ClinicalAlerts)
    loop <= 3-Turn Adversarial Critic Circuit Breaker
        O->>L: 8. PharmacistLiaisonAgent synthesizes summary
        O->>A: 9. AdversarialAuditorAgent verifies claims & zero-PHI
        A-->>O: 10. Return audit_passed or feedback (HALT_FOR_HUMAN on turn 3)
    end
    O->>G: 11. enforce() -> discard LLM draft, generate FHIR R4, HMAC-SHA256 seal
    G-->>O: 12. Return signed RemediationPlan (expires_at <= 300s)
    O->>W: 13. asyncio.to_thread() FileLock write 6 stage rows + SHA-256 chain
    W-->>C: 14. Return signed FHIR R4 Bundle & provenance metadata
```

### 1f. Adaptive Color-Coded N-Tier Clinical Governance & Execution Graph

```mermaid
flowchart TD
    G0["0. GuardrailEngine.enforce() & classify_traffic_light()"] --> G1{"1. ActionType Enum, Rollback >= Risk 3 & FHIR Valid?"}

    G1 -->|"2. Invalid Enum / Missing Rollback / Bad FHIR ID"| Q1["3. FAIL-CLOSED QUARANTINE: quarantined=True"]
    Q1 --> Q2["4. Coerce Action -> ESCALATE_TO_CLINICAL_PHARMACIST"]

    G1 -->|"5. Validated Plan"| G2{"6. Evaluate RiskGrade, Confidence & Circuit Breaker"}

    G2 -->|"7. >= 0.90 Conf, 0 Alerts, No PA/Fallback"| T1["8. TIER 1 GREEN: APPROVE_RECONCILED_LIST"]
    T1 --> T1A["9. Passive Observation: Non-Blocking Auto-Log to AuditLedger"]

    G2 -->|"10. 0.70-0.89 Conf, Moderate DDI / Beers / PA"| T2["11. TIER 2 YELLOW: Affirmative Pharmacist Review"]
    T2 --> T2A["12. Pharmacist Accept or Modify (reason_text Required)"]

    G2 -->|"13. < 0.70 Conf, Major DDI, Allergy, NTI OCR, or 3-Turn Trip"| T3["14. TIER 3 RED: Mandatory Workflow Lock (blocked=True)"]
    T3 --> T3A["15. Requires clinical_justification_code + Digital npi_attestation"]

    classDef tier1Green fill:#1b5e20,stroke:#4caf50,color:#ffffff,stroke-width:2px
    classDef tier2Yellow fill:#b26a00,stroke:#fbc02d,color:#ffffff,stroke-width:2px
    classDef tier3Red fill:#c62828,stroke:#ef5350,color:#ffffff,stroke-width:2px
    classDef quarantine fill:#4a0007,stroke:#d32f2f,color:#ffffff,stroke-width:2px

    class T1,T1A tier1Green
    class T2,T2A tier2Yellow
    class T3,T3A tier3Red
    class Q1,Q2 quarantine
```

**Traffic-Light Color Legend:**
- **Tier 1 Green (`#1b5e20` / `#4caf50`):** Autonomous approval (`APPROVE_RECONCILED_LIST`, confidence `>= 0.90`, 0 alerts) with passive audit logging.
- **Tier 2 Yellow (`#b26a00` / `#fbc02d`):** Clinical Amber/Yellow — affirmative pharmacist review required (`0.70–0.89` confidence, moderate DDI / Beers / PA).
- **Tier 3 Red (`#c62828` / `#ef5350`):** Clinical Alert Red — mandatory workflow lock (`blocked=True`), requires `clinical_justification_code` + digital `npi_attestation`.
- **Fail-Closed Quarantine (`#4a0007` / `#d32f2f`):** Dark Security Crimson/Maroon — invalid `ActionType`, missing rollback (`Risk >= 3`), or bad FHIR ID; coerces to `ESCALATE_TO_CLINICAL_PHARMACIST`.

---

## Verified Technology Stack & Tooling Inventory

Every dependency listed below is verified directly against [`pyproject.toml`](pyproject.toml) and [`observability.py`](src/smartrx_safety_agents/observability.py):

| Scope | Verified Package / Tool | Version / Spec | Role in `smartrx-safety-agents` |
|---|---|---|---|
| **Core Runtime** | `pydantic` | `>=2.0,<3.0` | Frozen (`extra="forbid"`, `frozen=True`) clinical & remediation schemas |
| **Core Runtime** | `pydantic-settings` | `>=2.2,<3.0` | Typed environment configuration & fail-closed secret loading |
| **Core Runtime** | `fastapi` | `>=0.115.0` | Async REST gateway, auth dependencies, and 10MB streaming body guard |
| **Core Runtime** | `uvicorn` | `>=0.30.0` | Non-blocking ASGI server with `SensitiveQueryParamFilter` access logs |
| **Core Runtime** | `httpx` | `>=0.27.0` | Direct async REST client for Gemini 3.8 Flash High & OpenRouter + `MockTransport` |
| **Core Runtime** | `filelock` | `>=3.14.0` | Cross-platform write-only mutex locking for SQLite WAL (`asyncio.to_thread`) |
| **Core Runtime** | `click` | `>=8.1.7` | `smartrx-safety-agents` CLI (`status`, `reconcile`, `benchmark`, `verify-audit`, `serve`, `mcp`) |
| **Core Runtime** | `python-dotenv` | `>=1.0.1` | Local `.env` loading in development environments |
| **Optional `[ui]`** | `streamlit` | `>=1.38.0` | 3-Column Pharmacist HITL Workbench ([`ui/dashboard.py`](src/smartrx_safety_agents/ui/dashboard.py)) |
| **Observability** | `opentelemetry` (`api` / `sdk` optional import) | Graceful no-op fallback | Distributed `trace_span` & `.shutdown()` in [`observability.py`](src/smartrx_safety_agents/observability.py) |
| **Dev & Quality `[dev]`** | `pytest`, `pytest-cov`, `pytest-asyncio`, `pytest-timeout` | `>=8.3.0` / `>=5.0.0` / `>=0.24.0` / `>=2.3.1` | 60 offline tests, `>=90%` coverage gate, `15s` thread timeout |
| **Dev & Quality `[dev]`** | `ruff`, `mypy` | `>=0.6.0` / `>=1.11.0` | Strict linting (`E,F,I,B,UP,S`), formatting, and `mypy --strict` |

> [!NOTE]
> **Why Heavy Orchestration Frameworks Are Intentionally Excluded:**
> Frameworks such as **LangChain**, **LlamaIndex**, **Chroma**, and **pgvector** are **not** installed runtime dependencies. `smartrx-safety-agents` intentionally implements its own typed Blackboard orchestrator ([`SmartRxOrchestrator`](src/smartrx_safety_agents/agents/orchestrator.py)), direct `httpx` 3-tier LLM cascade ([`MultiTierLLMClient`](src/smartrx_safety_agents/agents/llm_client.py)), and deterministic JSON clinical catalogs (`config/drug_interactions.json`) to eliminate dependency bloat, keep the production container under `~209 MiB`, and guarantee 100% deterministic clinical execution.

---

## Zero-Token Deterministic Testing & Edge-Case Coverage

All 60 automated tests execute **100% offline in Python in `< 10` seconds at `$0.00` token cost**. Networked LLM calls are isolated strictly at the `httpx.MockTransport` HTTP boundary inside `MultiTierLLMClient`, while every clinical heuristic, FHIR R4 generator, HMAC-SHA256 verifier, FastAPI/MCP transport middleware, and SQLite WAL ledger runs against real, unmocked production code.

| Attack / Failure Vector | Test Suite & Exact Test | Deterministic Fail-Closed Behavior | Token Cost |
|---|---|---|---|
| **Unicode NFKC & Zero-Width Homoglyph PHI/DDI Evasion** (`"peni\u200bcillin"`, `"Ｊｏｈｎ\u200b Ｄｏｅ"`) | [`tests/test_adversarial_regression.py`](tests/test_adversarial_regression.py) (`test_adversarial_zero_width_homoglyph_bypass_blocked`, `test_adversarial_phi_redactor_blocks_homoglyph_identifiers`) | `normalize_clinical_identifier()` strips zero-width chars + NFKC folds before allergy/DDI/PHI checks; triggers `RED` `HOLD_PRESCRIPTION` & blocks PHI leak. | `$0.00` |
| **Streaming Chunked & Fast-Path >10MB Payload DoS** (`Transfer-Encoding: chunked` & `Content-Length`) | [`tests/test_phase9_hardening.py`](tests/test_phase9_hardening.py) (`test_phase9_chunked_transfer_over_10mb_returns_413`) | `PayloadSizeLimitMiddleware` (`_PayloadTooLargeError(BaseException)`) aborts streaming bodies >`10,485,760` bytes with HTTP `413` before heap buffering. | `$0.00` |
| **Cryptographic Payload Tampering & Anti-Replay TTL** (`plan_signature`, `expires_at <= 300s`, `plan_id` nonce) | [`tests/test_phase9_hardening.py`](tests/test_phase9_hardening.py) (`test_phase9_hmac_tampering_expired_ttl_replay_and_canonical_determinism`) | `GuardrailEngine.verify_plan()` rejects modified `execution_payload`, `current_time >= expires_at`, and replayed `plan_id` nonces with `PlanVerificationError`. | `$0.00` |
| **LLM Hallucinated Action Enums, Unapproved FHIR & Missing Rollbacks** (`Risk >= 3` quarantine) | [`tests/test_phase9_hardening.py`](tests/test_phase9_hardening.py) (`test_phase9_quarantine_invalid_action_and_deterministic_fhir_overwrite`) | Discards `draft_execution_payload`, quarantines invalid `ActionType` (`INVALID_ACTION_ENUM_TYPE`) or wildcard IDs (`INVALID_FHIR_IDENTIFIER`), overwrites with FHIR R4 `Bundle`. | `$0.00` |
| **Missing / Corrupted Clinical Interaction Catalog** (`config/drug_interactions.json`) | [`tests/test_phase9_hardening.py`](tests/test_phase9_hardening.py) (`test_phase9_catalog_not_found_and_tertiary_fallback_cascade`) | `load_catalog()` raises `CatalogNotFoundError` fail-closed; `/health` returns `503 degraded`; `MultiTierLLMClient` cascades cleanly to `deterministic_fallback`. | `$0.00` |
| **Missing NTI Organ-Function Labs & Boundary eGFR Thresholds** (`0.0`, `15.0`, `< 30.0`) | [`tests/test_adversarial_regression.py`](tests/test_adversarial_regression.py) (`test_adversarial_empty_medications_and_boundary_egfr_thresholds`) | Missing NTI labs trigger `REQUEST_RENAL_HEPATIC_LABS`; `eGFR 0.0` triggers `RED` `HOLD_PRESCRIPTION`; `eGFR 15.0` boundary triggers `YELLOW` `PROPOSE_THERAPEUTIC_ALTERNATIVE`. | `$0.00` |
| **Multi-Threaded SQLite WAL Read/Write Contention & Hash-Chain Integrity** (`6-thread` concurrent load) | [`tests/test_adversarial_regression.py`](tests/test_adversarial_regression.py) (`test_adversarial_concurrent_sqlite_wal_read_write_contention`) | Per-operation `FileLock` serializes writes while MVCC reads run lock-free; `AuditLedger.verify_chain_integrity()` remains `True` across 18 concurrent appends. | `$0.00` |
| **Prompt Injection Delimiters, Path Traversal & `?apiKey=` Log Redaction** | [`tests/test_phase9_hardening.py`](tests/test_phase9_hardening.py) (`test_phase9_clean_gemini_schema_defs_anyof_execution_payload_and_think_strip`, `test_phase9_sensitive_query_param_filter_redacts_api_key`) | `wrap_untrusted_data()` escapes XML delimiters; `load_prompt_module()` blocks `../` traversal; `SensitiveQueryParamFilter` masks `?apiKey=***` in `uvicorn.access`. | `$0.00` |

---

## Example Input $\to$ Deterministic Output Showcase

**1. Untrusted Input (PHI + Major DDI: Warfarin + Amiodarone):**
```json
{
  "plan_id": "plan-rx-9041",
  "raw_patient_id": "MRN-88412",
  "raw_intake_text": "Patient: Jane Doe (DOB: 1954-04-12). Start amiodarone 200 mg daily; active warfarin 5 mg daily."
}
```
- **Pre-LLM PHI Redactor Output:** `"Patient: [PHI_NAME_1] ([PHI_DOB_1]). Start amiodarone 200 mg daily; active warfarin 5 mg daily."` (zero PHI ever reaches Gemini/OpenRouter).

**2. `GuardrailEngine` Deterministic Output (Overwritten HL7 FHIR R4 + HMAC-SHA256 Seal):**
```json
{
  "plan_id": "plan-rx-9041",
  "patient_token": "pt_7a91c4e0b218",
  "action_type": "HOLD_PRESCRIPTION",
  "risk_score": 5,
  "risk_grade": "RED",
  "quarantined": false,
  "execution_payload": {
    "resourceType": "Bundle",
    "type": "transaction",
    "dryRun": false,
    "entry": [
      {
        "resource": {
          "resourceType": "DetectedIssue",
          "id": "ddi-11289-703",
          "status": "preliminary",
          "severity": "high",
          "patient": { "reference": "Patient/pt_7a91c4e0b218" },
          "detail": "Major DDI: Amiodarone inhibits CYP2C9/CYP3A4 warfarin metabolism, elevating INR and bleeding risk.",
          "reference": "RxNorm:11289+703 | Lexicomp Major DDI"
        }
      }
    ]
  },
  "expires_at": "2026-11-27T23:45:00Z",
  "plan_digest": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "plan_signature": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
}
```

---

## Quick Start, CLI, FastAPI Gateway, MCP Server & Streamlit Workbench

### Local & Docker Quick Start

```bash
# 1. Configure environment (never commit .env)
cp .env.example .env

# 2. Run static analysis, strict typing & full test suite inside smartrx-dev
docker run --rm -v "${PWD}:/app" smartrx-dev sh -c \
  "ruff check src/ tests/ && ruff format --check src/ tests/ && mypy src/ && pytest -q --tb=short --cov=src/smartrx_safety_agents --cov-report=term:skip-covered --cov-fail-under=90"

# 3. Launch the hardened production container and probe /health
docker compose -f docker-compose.prod.yml up -d
curl http://127.0.0.1:8080/health
```

### CLI Entrypoints (`smartrx-safety-agents`)

| Command | Purpose |
|---|---|
| `smartrx-safety-agents status` | Inspect active configuration and SQLite WAL ledger health. |
| `smartrx-safety-agents reconcile --dry-run` | Run dry-run medication reconciliation without mutating EHR state. |
| `smartrx-safety-agents benchmark` | Execute deterministic `TC-001`–`TC-008` clinical safety benchmarks. |
| `smartrx-safety-agents verify-audit` | Verify SHA-256 hash-chain integrity across the SQLite WAL audit ledger. |
| `smartrx-safety-agents serve` | Start the FastAPI REST & authenticated SSE gateway on port `8080`. |
| `smartrx-safety-agents mcp` | Start the `smartrx://` Model Context Protocol server (`--transport stdio` or SSE). |

### FastAPI Endpoints (`src/smartrx_safety_agents/api/server.py`)

| Method & Path | Auth (`MCP_API_KEY`) | Responsibility |
|---|---|---|
| `GET /health`, `GET /v1/health` | Public | Probes clinical catalog readiness & SQLite WAL ledger (`200 ok` / `503 degraded`). |
| `POST /api/v1/reconcile` | Required | Runs `SmartRxOrchestrator.run_reconciliation()` and returns signed `RemediationPlan`. |
| `GET /api/v1/reconcile/stream` | Required | Streams non-blocking Server-Sent Events (SSE) reconciliation telemetry. |
| `POST /api/v1/adjudicate` | Required | Records pharmacist HITL adjudication (`clinical_justification_code`, `npi_attestation`, `reason_text`). |
| `GET /api/v1/audit/verify` | Required | Verifies SQLite WAL SHA-256 hash-chain integrity and returns chain status. |

### Dual-Transport MCP Server (`smartrx://`) & Streamlit HITL Workbench

- **MCP Primitives ([`api/mcp_server.py`](src/smartrx_safety_agents/api/mcp_server.py)):** Exposes Tool `smartrx://reconcile/verify`, Resources `smartrx://catalog/interactions` and `smartrx://audit/escalations`, and Prompt `clinical_reconciliation_review` over local `stdio` or authenticated HTTP/SSE (`/sse`, `/messages`).
- **3-Column Pharmacist HITL Workbench ([`ui/dashboard.py`](src/smartrx_safety_agents/ui/dashboard.py)):** Optional `[ui]` Streamlit dashboard (`streamlit run src/smartrx_safety_agents/ui/dashboard.py`) rendering `TrafficLightBadge` locks, `BPMHDiffItem` reconciliation diffs, and Tier 1 RED NPI attestation workflows.

### Multi-Cloud Deployment Quickstart (AWS, Azure, GCP)

`smartrx-safety-agents` ships with non-root (`UID 10001`), read-only rootfs Docker images ([`Dockerfile`](Dockerfile), [`Dockerfile.serverless`](Dockerfile.serverless)) and turnkey manifests (see [`docs/Cloud_Deployment_Guide.md`](docs/Cloud_Deployment_Guide.md)):

| Cloud Provider | Target Service | Manifest / Image | Secrets & Durable Storage |
|---|---|---|---|
| **AWS** | Amazon ECS Fargate | [`deploy/aws-ecs-task-definition.json`](deploy/aws-ecs-task-definition.json) | ECR + AWS Secrets Manager + EFS (POSIX) / S3 |
| **Microsoft Azure** | Azure Container Apps | [`deploy/azure-container-app.yaml`](deploy/azure-container-app.yaml) | ACR + Azure Key Vault (Managed Identity) + Azure Files / Blob |
| **Google Cloud** | Google Cloud Run | [`deploy/serverless-container.yaml`](deploy/serverless-container.yaml) & [`Dockerfile.serverless`](Dockerfile.serverless) | Artifact Registry + Secret Manager + Filestore / GCS |

---

## Documentation & Governance Navigation Hub

### Technical, Security & Operational Specifications (`docs/` & Playbooks)

| Document | What It Does |
|---|---|
| [`docs/URD.md`](docs/URD.md) | Defines user personas, 6-agent BPMH workflows, 3-tier HITL thresholds, and `smartrx://` MCP requirements. |
| [`docs/PRD.md`](docs/PRD.md) | Specifies product vision, functional specifications (`FS-1`–`FS-8`), clinical edge cases, and release KPIs. |
| [`docs/TRD.md`](docs/TRD.md) | Details pipeline architecture, Pydantic v2 contracts, HMAC/WAL specs, and `TC-001`–`TC-008` test cases. |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Presents the hexagonal system architecture, Mermaid data flow, and module responsibility matrix. |
| [`docs/SECURITY_HARDENING.md`](docs/SECURITY_HARDENING.md) | Maps all 22 Phase 9 security controls, `?apiKey=` access-log guidance, and `.env` hygiene rules. |
| [`docs/Cloud_Deployment_Guide.md`](docs/Cloud_Deployment_Guide.md) | Provides AWS ECS/Fargate, Azure Container Apps, GCP Cloud Run, Kubernetes, OIDC, and rollback runbooks. |
| [`docs/MONITORING_AND_OBSERVABILITY.md`](docs/MONITORING_AND_OBSERVABILITY.md) | Establishes CPU/RAM/WAL/`audit_logs/` thresholds, API/MCP SLAs, AI governance, and alert routing. |
| [`docs/Ephemeral_Ledger_Architecture.md`](docs/Ephemeral_Ledger_Architecture.md) | Documents POSIX persistent volume requirements for SQLite WAL and JSONL object-storage sync. |
| [`docs/MANUAL_TESTING_GUIDE.md`](docs/MANUAL_TESTING_GUIDE.md) | Provides copy-pasteable PowerShell/Bash QA commands, zero-PHI scenarios, REST/MCP probes, and CI gates. |
| [`buildprompt.md`](buildprompt.md) | Provides copy-pasteable phase-by-phase build prompts (Phases 0–12) to reproduce or adapt `v1.0.0`. |

### Governance & Audit Ledgers

| Document | What It Does |
|---|---|
| [`CHEATSHEET.md`](CHEATSHEET.md) | Principal AI Architect & Clinical Security screen-share cheatsheet with 45s hook, module table, and 12 Q&As. |
| [`GEMINI.md`](GEMINI.md) | Master engineering constitution defining non-negotiable security, typing, testing, and I/O invariants. |
| [`CLAUDE.md`](CLAUDE.md) | Repository-specific AI engineering guide mirroring core architecture, testing, and safety rules. |
| [`Enterprise_Blueprint.md`](Enterprise_Blueprint.md) | 12-phase master engineering roadmap, Definition of Done, and 100% completed task checklist. |
| [`PROJECT_MAP.md`](PROJECT_MAP.md) | Compact (`< 60` lines) repository symbol index enabling targeted reads without context rot. |
| [`Blueprint_Repo_Baseline_AuditReport.md`](Blueprint_Repo_Baseline_AuditReport.md) | Phase 0.1 10-dimension forensic baseline audit and technical debt evaluation. |
| [`Blueprint_Production_Readiness_Report.md`](Blueprint_Production_Readiness_Report.md) | Phase 10.2 8-pillar SRE Production Readiness Review (`100/100 PASS`). |
| [`Blueprint_Debug_Log.md`](Blueprint_Debug_Log.md) | Forensic incident debugging ledger and historical loophole defense registry. |
| [`AUDIT_REMEDIATION_LOG.md`](AUDIT_REMEDIATION_LOG.md) | Chronological ledger of all feature additions, security remediations, verbatim test proofs, and **Section 3: Smart Model-Aware Build Token & Cost FinOps Ledger** (`2c001f0`). |
