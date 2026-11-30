# CLAUDE.md — Principal AI Systems Architect & Clinical Safety Entrypoint

**Project:** `smartrx-safety-agents` (Deterministic-First Multi-Agent Clinical Medication Reconciliation & Safety Verification System)  
**Standard:** Enterprise AI Agent Blueprint `2c001f0`  
**Master Handbook:** [`GEMINI.md`](GEMINI.md) | **Backlog:** [`Enterprise_Blueprint.md`](Enterprise_Blueprint.md) | **Index:** [`PROJECT_MAP.md`](PROJECT_MAP.md)

---

## 1. 4-Line Pre-Flight Invariant Echo (Mandatory Every Turn)
Begin every coding, refactoring, or audit response with a 4-line pre-flight echo confirming:
1. **Scope:** Exact target files/modules and boundary constraints (e.g., `src/` and `tests/` touched vs. frozen).
2. **Target Repository:** `smartrx-safety-agents` (Deterministic-First Clinical Medication Reconciliation & Safety Verification System).
3. **Safety & Progress Invariants:** Fail-closed `GuardrailEngine`, pre-LLM `PHIRedactor` tokenization, 3-turn `AdversarialAuditorAgent` circuit breaker, and preservation of all `[x]` checkboxes.
4. **UTF-8 & Zero Ghost Tools:** Explicit `encoding="utf-8"` on all file I/O and strictly verified dependencies from `pyproject.toml`.

---

## 2. Phase -1 Interactive Architect PLAN Mode (`APPROVED` Stop Gate)
Before executing any multi-file feature, schema change, or architectural refactor, **STOP** and present a Phase -1 Architect Plan for explicit `APPROVED` sign-off:
- List exact files to create/modify and confirm Pydantic v2 contract impacts (`ConfigDict(extra="forbid", frozen=True)`).
- Identify impacts on `ActionType`, `GuardrailEngine`, `DeterministicClinicalEngine`, `MultiTierLLMClient`, and `AuditLedger`.
- State the exact verification commands to run after implementation.
- Wait for explicit `APPROVED` from the user before modifying `src/` or `tests/`.

---

## 3. Non-Negotiable Code, Security & Clinical Guardrails
- **Python & Static Analysis:** Python 3.13+, `mypy --strict` (`mypy src`), `ruff check src tests` (including Bandit `S` rules), `ruff format --check src tests`, and `pytest --cov=src --cov-fail-under=90` (`timeout = 15`, `timeout_method = "thread"`).
- **Zero Ghost Dependencies:** Only use verified packages from `pyproject.toml`: `pydantic`, `pydantic-settings`, `fastapi`, `uvicorn`, `httpx`, `filelock`, `click`, `python-dotenv`, optional `streamlit`, and `opentelemetry` in `observability.py`.
- **Fail-Closed Clinical Guardrails (`GuardrailEngine`):**
  - Canonical `ActionType` Enum allowlist; reject unknown actions (`INVALID_ACTION_ENUM_TYPE`).
  - Quarantine any Safety Risk Score $\ge 3$ lacking explicit rollback (`MISSING_MANDATORY_ROLLBACK`).
  - Unconditionally overwrite LLM `execution_payload` with deterministic HL7 FHIR R4 JSON (`MedicationRequest`, `DetectedIssue`, `Task`).
  - Seal plans with canonical JSON + SHA-256 `plan_digest` + HMAC-SHA256 `plan_signature` + anti-replay TTL $\le 300\text{s}$ + `hmac.compare_digest()`.
- **Pre-LLM `PHIRedactor` & Prompt Defense:** Tokenize MRN/SSN/DOB/names before LLM calls, apply Unicode NFKC + zero-width normalization, wrap untrusted text in `<untrusted_telemetry_data>`, and enforce `Path.is_relative_to(prompts_dir)`.
- **3-Turn `AdversarialAuditorAgent` Circuit Breaker:** Halt with `AgentStatus.HALT_FOR_HUMAN`, `RiskGrade.RED`, and `ESCALATE_TO_CLINICAL_PHARMACIST` if adversarial audit fails on turn 3.
- **Persistence & Transport Safety:** SQLite WAL mode (`PRAGMA journal_mode=WAL;`), per-operation `filelock.FileLock` on **writes only** offloaded via `asyncio.to_thread()`, MVCC read-bypass on reads, dual-layer 10MB payload ceiling (`HTTP 413`), and `encoding="utf-8"` on all file I/O.
- **Anti-Test-Cheating & 3-Strike Rule:** Never weaken assertions, skip tests, or self-mock internal guardrails. Halt after 3 consecutive failures on the same error and log in `Blueprint_Debug_Log.md`.

---

## 4. 5-Part Detailed Fresh-Session Handoff Prompt Protocol
When context approaches compaction (~60% window, 1–2 cohesive phases, or 8–10 tool-heavy turns), update `AUDIT_REMEDIATION_LOG.md`, `PROJECT_MAP.md`, and `Enterprise_Blueprint.md`, verify `git status -s`, and output a **5-Part Fresh-Session Handoff Prompt**:
1. **Current State & Verified Baseline:** Git commit/status and verbatim `ruff`/`mypy`/`pytest` results.
2. **Completed Scope:** Phase/Task IDs and files updated.
3. **Remaining Scope & Next Step:** Exact next Phase/Task IDs and acceptance criteria.
4. **Exact Files to Read First:** 2–4 targeted file paths (with line ranges).
5. **Copy-Paste Starter Prompt:** Ready-to-run prompt for the next session.
