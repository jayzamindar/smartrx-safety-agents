# SmartRx Safety Agents — Principal AI Architect & Clinical Security Cheatsheet

> **Live Screen-Share Reference** | Target: `smartrx-safety-agents` (`v1.0.0`, Python 3.13+, `$0.00` CI token cost)
> **Scope:** Exact class names, security thresholds, architectural trade-offs, and 12 Principal-level Q&As.

---

## 1. 45-Second Live Screen-Share Opening Hook

> *"In clinical medication reconciliation, LLMs are great at parsing messy discharge notes—but **you can never let an LLM synthesize clinical orders or HL7 FHIR payloads directly**. That's why I built `smartrx-safety-agents` as a **zero-trust, deterministic-first clinical safety gatekeeper**.*
>
> *Before any text ever leaves our boundary, `PHIRedactor` scrubs patient identifiers and normalizes Unicode homoglyphs. Next, `DeterministicClinicalEngine` evaluates drug-drug interactions, allergy cross-reactivity, narrow therapeutic index (NTI) renal/hepatic dosing, and AGS Beer's Criteria in offline Python—**before** any LLM synthesis runs. Any AI summary passes through a 3-turn `AdversarialAuditorAgent` circuit breaker (`HALT_FOR_HUMAN` on turn 3). Finally, `GuardrailEngine` unconditionally discards LLM-drafted execution payloads, overwrites them with deterministic HL7 FHIR R4 `Bundle` JSON, seals the `RemediationPlan` with HMAC-SHA256 (`<= 300s` TTL), and commits a SHA-256 hash-chained audit trail to SQLite WAL."*

### 4-File Live Screen-Share Tour
1. [`src/smartrx_safety_agents/agents/orchestrator.py`](src/smartrx_safety_agents/agents/orchestrator.py) — `SmartRxOrchestrator.run_reconciliation()`: parallel `asyncio.gather()` intake, deterministic-before-LLM ordering, 3-turn circuit breaker.
2. [`src/smartrx_safety_agents/heuristics/phi_redactor.py`](src/smartrx_safety_agents/heuristics/phi_redactor.py) & [`src/smartrx_safety_agents/models/clinical.py`](src/smartrx_safety_agents/models/clinical.py) — `PHIRedactor` & `normalize_clinical_identifier()` (NFKC + zero-width strip).
3. [`src/smartrx_safety_agents/guardrails/engine.py`](src/smartrx_safety_agents/guardrails/engine.py) — `GuardrailEngine.enforce()` & `verify_plan()`: `_ = draft_execution_payload` discard, FHIR R4 overwrite, HMAC-SHA256 + `<= 300s` anti-replay.
4. [`src/smartrx_safety_agents/persistence/ledger.py`](src/smartrx_safety_agents/persistence/ledger.py) — `AuditLedger`: per-operation `FileLock` on writes, lock-free SQLite WAL MVCC reads, `verify_chain_integrity()`.

---

## 2. Quick-Recall Module & Terminology Table

| Exact Class / Symbol | File Path | Responsibility & Key Invariant |
|---|---|---|
| `SmartRxOrchestrator` | [`src/smartrx_safety_agents/agents/orchestrator.py`](src/smartrx_safety_agents/agents/orchestrator.py) | Coordinates 5-stage `BlackboardState` pipeline; enforces deterministic gate before liaison and `<= 3`-turn circuit breaker. |
| `DeterministicClinicalEngine` | [`src/smartrx_safety_agents/heuristics/engine.py`](src/smartrx_safety_agents/heuristics/engine.py) | Orchestrates DDI, allergy, dosing, and formulary checks; computes `RiskGrade` (`GREEN`/`YELLOW`/`RED`) and `ActionType`. |
| `DDIEngine` | [`src/smartrx_safety_agents/heuristics/ddi_engine.py`](src/smartrx_safety_agents/heuristics/ddi_engine.py) | Evaluates `config/drug_interactions.json`; raises `CatalogNotFoundError` fail-closed if catalog is missing or invalid. |
| `AllergyChecker` | [`src/smartrx_safety_agents/heuristics/allergy_checker.py`](src/smartrx_safety_agents/heuristics/allergy_checker.py) | Detects direct and cross-reactive allergies (e.g., penicillin -> amoxicillin) after NFKC normalization; forces `RED` `HOLD_PRESCRIPTION`. |
| `DosingValidator` | [`src/smartrx_safety_agents/heuristics/dosing_validator.py`](src/smartrx_safety_agents/heuristics/dosing_validator.py) | Checks eGFR/hepatic bounds, NTI OCR confidence (`< 0.70`), and AGS Beer's Criteria (`age >= 65`). |
| `FormularyChecker` | [`src/smartrx_safety_agents/heuristics/formulary_checker.py`](src/smartrx_safety_agents/heuristics/formulary_checker.py) | Evaluates payer coverage/PA status; falls back to CMS formulary baseline (`used_cms_fallback=True`, `YELLOW`) if payer is unavailable. |
| `PHIRedactor` | [`src/smartrx_safety_agents/heuristics/phi_redactor.py`](src/smartrx_safety_agents/heuristics/phi_redactor.py) | Tokenizes `raw_patient_id` (`pt_<sha256>`) and scrubs names, MRNs, SSNs, DOBs, and phones before LLM calls. |
| `MultiTierLLMClient` | [`src/smartrx_safety_agents/agents/llm_client.py`](src/smartrx_safety_agents/agents/llm_client.py) | Direct `httpx` 3-tier cascade: Gemini 3.8 Flash High (`thinkingBudget=2048`, `maxOutputTokens=8192`) -> OpenRouter -> `deterministic_fallback`. |
| `AdversarialAuditorAgent` | [`src/smartrx_safety_agents/agents/specialists.py`](src/smartrx_safety_agents/agents/specialists.py) | Critic agent verifying zero-PHI leakage and clinical claim grounding; trips `HALT_FOR_HUMAN` on turn 3 failure. |
| `GuardrailEngine` | [`src/smartrx_safety_agents/guardrails/engine.py`](src/smartrx_safety_agents/guardrails/engine.py) | Discards LLM draft payloads, validates 6-value `ActionType` Enum, overwrites with HL7 FHIR R4 JSON, seals/verifies HMAC-SHA256. |
| `AuditLedger` | [`src/smartrx_safety_agents/persistence/ledger.py`](src/smartrx_safety_agents/persistence/ledger.py) | SQLite WAL (`PRAGMA user_version`) + per-op `filelock.FileLock` writes + lock-free MVCC reads + SHA-256 hash chain + daily JSONL. |
| `SmartRxMCPServer` | [`src/smartrx_safety_agents/api/mcp_server.py`](src/smartrx_safety_agents/api/mcp_server.py) | Dual-transport (`stdio` + authenticated HTTP/SSE `/sse`, `/messages`) JSON-RPC 2.0 server exposing `smartrx://` primitives. |

---

## 3. Top Architectural Trade-Off Defenses

### Trade-Off 1: Deterministic Python Engines *Before* LLM Synthesis
- **Decision:** `SafetyAuditorAgent` (`DeterministicClinicalEngine`) runs **before** `PharmacistLiaisonAgent`, and `GuardrailEngine` unconditionally overwrites `draft_execution_payload` (`_ = draft_execution_payload`).
- **Why:** LLMs are probabilistic and cannot be trusted with clinical safety invariants (e.g., CYP2C9/CYP3A4 Warfarin+Amiodarone DDI, penicillin cross-reactivity, NTI eGFR bounds, or AGS Beer's Criteria). Running deterministic rules first guarantees `100%` reproducible `RiskGrade` classification and zero hallucinated FHIR resources, while still leveraging LLMs for unstructured intake parsing and pharmacist-readable summaries.

### Trade-Off 2: Excluding Heavy Orchestration Frameworks (LangChain / LlamaIndex / External Vector DBs)
- **Decision:** Built directly on `pydantic` v2 (`extra="forbid"`, `frozen=True`), `httpx`, `fastapi`, `filelock`, and JSON catalogs (`config/drug_interactions.json`)—no LangChain, LlamaIndex, Chroma, or pgvector.
- **Why:**
  1. **Zero Hidden Prompts / Bloat:** Direct `httpx` gives full control over OpenAPI 3.0 `responseSchema` sanitization (`ALLOWED_GEMINI_FIELDS`), `<think>` tag stripping, and `maxOutputTokens=8192` caps.
  2. **Container & Latency Footprint:** Keeps the hardened non-root `python:3.13-slim` container at `~208.8 MiB` with `< 10s` full test suite runtime and `$0.00` offline CI cost.
  3. **Auditability:** Every inter-agent handoff is a frozen Pydantic model validated at runtime and statically checked via `mypy --strict`.

### Trade-Off 3: SQLite WAL MVCC Read-Bypass + Per-Operation `FileLock` + Hash Chain
- **Decision:** `AuditLedger` wraps **writes only** in a freshly instantiated `filelock.FileLock(..., timeout=FILELOCK_TIMEOUT_SEC)` offloaded via `asyncio.to_thread()`, while **reads** (`get_events`, `verify_chain_integrity`) bypass `FileLock` and use SQLite WAL MVCC (`PRAGMA journal_mode=WAL; PRAGMA busy_timeout=5000;`).
- **Why:** Sharing a single `FileLock` across `asyncio.to_thread()` threads causes Windows descriptor conflicts, and locking reads causes writer starvation and blocks `/sse` streams. Per-operation `FileLock` + MVCC reads allow concurrent non-blocking reads alongside serialized SHA-256 hash-chained writes (`prev_hash` -> `row_hash`).

---

## 4. 12 Principal AI Architect & Security Interview Q&As

1. **Q: How do you prevent an LLM from hallucinating dangerous clinical orders or invalid HL7 FHIR payloads?**
   - **A:** `GuardrailEngine.enforce()` in [`guardrails/engine.py`](src/smartrx_safety_agents/guardrails/engine.py) executes `_ = draft_execution_payload`—completely discarding any LLM-synthesized payload. It validates the action against the 6-value `ActionType` Literal Enum, quarantines `risk_score >= 3` actions missing rollback procedures (`MISSING_MANDATORY_ROLLBACK`), and synthesizes `execution_payload` deterministically via [`guardrails/fhir_generator.py`](src/smartrx_safety_agents/guardrails/fhir_generator.py) (`MedicationRequest`, `DetectedIssue`, `Task`).

2. **Q: What happens if the `PharmacistLiaisonAgent` and `AdversarialAuditorAgent` loop indefinitely?**
   - **A:** `SmartRxOrchestrator` enforces `_MAX_CIRCUIT_BREAKER_TURNS = 3` in [`agents/orchestrator.py`](src/smartrx_safety_agents/agents/orchestrator.py). If turn 3 still fails audit, the circuit breaker trips: `circuit_breaker_tripped=True`, `AgentStatus.HALT_FOR_HUMAN`, `RiskGrade.RED`, and `ESCALATE_TO_CLINICAL_PHARMACIST`.

3. **Q: How are the Three-Tier HITL Confidence Thresholds (`0.70`, `0.90`) enforced?**
   - **A:** `GuardrailEngine.classify_traffic_light()` and `DeterministicClinicalEngine` enforce:
     - **Tier 1 RED (`< 0.70` or Major DDI / Allergy / NTI low OCR / circuit breaker):** Mandatory workflow lock (`blocked=True`, `HOLD_PRESCRIPTION`). `POST /api/v1/adjudicate` returns HTTP `422` unless both `clinical_justification_code` and `npi_attestation` are provided.
     - **Tier 2 YELLOW (`0.70–0.89` or Moderate DDI / Beer's Criteria / CMS fallback / PA):** Affirmative pharmacist review; `Modify`/`Dismiss` requires `reason_text` (HTTP `422` otherwise).
     - **Tier 3 GREEN (`>= 0.90` and `0` alerts):** Passive observation auto-logged to `AuditLedger`.

4. **Q: How do you prevent replay attacks and signature tampering on `RemediationPlan`s?**
   - **A:** Every plan includes `issued_at`, `expires_at` (`<= 300s` TTL), and a monotonic `plan_id` / `idempotency_key`. `GuardrailEngine` computes `plan_digest` (SHA-256) and `plan_signature` (HMAC-SHA256) over canonical JSON (`sort_keys=True, separators=(",", ":"), ensure_ascii=False`). `verify_plan()` checks `current_time >= expires_at`, rejects seen `plan_id` nonces, and verifies signatures with `hmac.compare_digest()`.

5. **Q: How do you block Unicode homoglyph and zero-width character bypasses on drug names or allergies?**
   - **A:** `normalize_clinical_identifier()` in [`models/clinical.py`](src/smartrx_safety_agents/models/clinical.py) strips zero-width characters (`\u200b`, `\u200c`, `\u200d`, `\ufeff`, etc.), applies `unicodedata.normalize("NFKC", val)`, and `.strip().casefold()`s every medication, allergy, and PHI identifier before DDI/allergy/PHI matching (e.g., `"peni\u200bcillin"` -> `"penicillin"`).

6. **Q: How is HIPAA PHI protected from leaking into Gemini/OpenRouter prompts, logs, or SQLite?**
   - **A:** `PHIRedactor` ([`heuristics/phi_redactor.py`](src/smartrx_safety_agents/heuristics/phi_redactor.py)) runs at Stage 0 before any agent: `raw_patient_id` becomes `pt_<sha256[:12]>`, and names/MRNs/SSNs/DOBs/phones are replaced with `[PHI_*]` placeholders. In `POST /api/v1/adjudicate`, `npi_attestation` is also tokenized via `PHIRedactor.tokenize_patient_id()` before persisting.

7. **Q: How does the FastAPI gateway defend against 10MB+ memory DoS attacks—especially `Transfer-Encoding: chunked`?**
   - **A:** `PayloadSizeLimitMiddleware` in [`api/server.py`](src/smartrx_safety_agents/api/server.py) uses a dual-layer defense (`max_bytes=10_485_760`): (1) fast-path `Content-Length` header check returning HTTP `413`, and (2) wrapping `receive()` in `_counting_receive()` which raises `_PayloadTooLargeError(BaseException)` the instant cumulative streamed bytes exceed 10MB, aborting before heap buffering. `SmartRxMCPServer.handle_raw_line()` enforces the same 10MB cap on `stdio`.

8. **Q: How do you prevent `?apiKey=` secrets from leaking into `uvicorn.access` logs?**
   - **A:** `create_app()` registers `SensitiveQueryParamFilter` on `logging.getLogger("uvicorn.access")`, rewriting `apiKey=[^&\s"]+` to `apiKey=***`. Authentication supports `Authorization: Bearer`, `X-API-Key`, and `?apiKey=` using `hmac.compare_digest()`.

9. **Q: What happens when Gemini 3.8 Flash High times out, returns 429/503, or hits the RAM ceiling?**
   - **A:** `MultiTierLLMClient` ([`agents/llm_client.py`](src/smartrx_safety_agents/agents/llm_client.py)) catches **all** Primary exceptions (timeouts, HTTP errors, JSON/Pydantic errors, RAM ceiling watchdog triggers) and cascades to Secondary (OpenRouter, stripping `<think>...</think>` tags), then to Tertiary (`deterministic_fallback`). CI runs 100% on `httpx.MockTransport` + Tertiary heuristics at `$0.00` token cost.

10. **Q: How do you ensure Gemini `responseSchema` never fails Google Protobuf C++ validation?**
    - **A:** `clean_gemini_schema()` strips `$defs`/`$ref` by inlining them, converts Pydantic v2 `anyOf` nullable unions into OpenAPI 3.0 `{"type": "...", "nullable": True}`, filters keys against `ALLOWED_GEMINI_FIELDS`, and re-injects `{"type": "object"}` for dynamic dict fields (`execution_payload`).

11. **Q: How does `AuditLedger` prevent SQLite WAL bloat and cross-platform locking bugs?**
    - **A:** `AuditLedger` ([`persistence/ledger.py`](src/smartrx_safety_agents/persistence/ledger.py)) versions schemas via `PRAGMA user_version`, sets `PRAGMA journal_mode=WAL; PRAGMA busy_timeout=5000;`, runs `PASSIVE` checkpoints when WAL exceeds 50MB, and executes `PRAGMA wal_checkpoint(TRUNCATE)` in FastAPI's `_lifespan` shutdown hook.

12. **Q: What happens if `config/drug_interactions.json` is missing or corrupted in production?**
    - **A:** `load_catalog()` raises `CatalogNotFoundError` fail-closed (never silently returning empty rules). `/health` and `/v1/health` catch it and return HTTP `503` (`{"status": "degraded"}`), while offline evaluation routes cleanly to deterministic fallback rules.
