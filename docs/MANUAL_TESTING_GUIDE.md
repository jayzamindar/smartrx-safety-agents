# SmartRx Safety Agents — Manual Testing & QA Verification Runbook

> **100% Offline, `$0.00` Token Cost, Zero-PHI QA Guide**
> All commands below use CI-safe synthetic local placeholders (`local-demo-key`, `local-demo-secret`) and execute deterministically without live Gemini or OpenRouter API keys.

---

## 1. Environment Setup (CI-Safe Synthetic Secrets)

> [!NOTE]
> Keep `ENVIRONMENT="development"` when using short demo keys like `local-demo-key`. Setting `MCP_API_KEY="local-demo-key"` automatically activates bearer/header/query authentication on all protected FastAPI and MCP SSE endpoints.

### Windows PowerShell
```powershell
# Activate virtual environment
.\.venv\Scripts\Activate.ps1

# Set CI-safe local demo environment variables (no real secrets)
$env:ENVIRONMENT = "development"
$env:MCP_API_KEY = "local-demo-key"
$env:PLAN_SIGNING_SECRET = "local-demo-secret"
$env:SMARTRX_SAFETY_AGENTS_WEBHOOK_SECRET = "local-demo-secret"
$env:SMARTRX_DB_PATH = "data/smartrx_manual_qa.db"
```

### Linux / macOS Bash
```bash
# Activate virtual environment
source .venv/bin/activate

# Set CI-safe local demo environment variables (no real secrets)
export ENVIRONMENT="development"
export MCP_API_KEY="local-demo-key"
export PLAN_SIGNING_SECRET="local-demo-secret"
export SMARTRX_SAFETY_AGENTS_WEBHOOK_SECRET="local-demo-secret"
export SMARTRX_DB_PATH="data/smartrx_manual_qa.db"
```

---

## 2. Offline CLI Smoke Tests

Run these three commands first to verify the CLI entrypoint, deterministic `TC-001`–`TC-008` safety matrix, and SQLite WAL hash-chain integrity.

### 2a. Runtime Status
```bash
smartrx-safety-agents status
```
**Expected Output:**
```text
smartrx-safety-agents env=development model=gemini-3.8-flash-high port=8080
```

### 2b. Deterministic Benchmark Scorecard (`TC-001`–`TC-008`)
```bash
smartrx-safety-agents benchmark
```
**Expected Output:**
```text
TC-001: grade=RED action=HOLD_PRESCRIPTION
TC-002: grade=RED action=HOLD_PRESCRIPTION
TC-003: grade=RED action=REQUEST_RENAL_HEPATIC_LABS
TC-004: grade=RED action=HOLD_PRESCRIPTION
TC-005: grade=YELLOW action=PROPOSE_THERAPEUTIC_ALTERNATIVE
TC-006: grade=YELLOW action=PROPOSE_THERAPEUTIC_ALTERNATIVE
TC-007: grade=YELLOW action=cms_fallback=True
TC-008: grade=GREEN action=APPROVE_RECONCILED_LIST
```

### 2c. Audit Ledger Hash-Chain Verification
```bash
smartrx-safety-agents verify-audit
```
**Expected Output:**
```json
{"chain_valid": true, "event_count": 0}
```
*(Or the current positive `event_count` if prior reconciliations were run against `SMARTRX_DB_PATH`.)*

---

## 3. CLI Medication Reconciliation (`--dry-run` & Zero-PHI JSON Scenarios)

### 3a. Quick Dry-Run Smoke Test
```bash
smartrx-safety-agents reconcile --dry-run --patient-id "SYNTH-PT-001" --med-rxcui "29046" --med-name "lisinopril 10 mg"
```
**Expected Output:** JSON containing `"patient_token": "pt_..."`, `"dry_run": true`, and `"risk_grade"`.

### 3b. Synthetic Zero-PHI JSON Scenarios (`GREEN`, `YELLOW`, `RED`)

Create temporary zero-PHI JSON files in a scratch directory (do **not** commit test fixtures to `src/` or `tests/`):

#### Scenario 1: `GREEN` — Clean Reconciliation (`APPROVE_RECONCILED_LIST`)
Save as `scratch_green.json`:
```json
{
  "raw_patient_id": "SYNTH-GREEN-001",
  "raw_intake_text": "Continue lisinopril 10 mg once daily oral.",
  "medications": [
    {
      "rxcui": "29046",
      "scd_name": "lisinopril 10 mg oral tablet",
      "raw_name": "lisinopril 10 mg",
      "dose_mg": 10.0,
      "frequency": "once daily",
      "route": "oral",
      "is_nti": false,
      "ocr_confidence": 0.98
    }
  ],
  "clinical": {
    "patient_token": "pt_synth_green",
    "allergies": [],
    "active_medications": [],
    "egfr_ml_min": 85.0
  }
}
```
Run:
```bash
smartrx-safety-agents reconcile --dry-run --input-file scratch_green.json
```
*(Note: When `payer_formulary` is omitted via CLI, `FormularyChecker` uses CMS fallback and may elevate to `YELLOW`; pass `payer_formulary` via REST `POST /api/v1/reconcile` below for a strict `GREEN` `APPROVE_RECONCILED_LIST`.)*

#### Scenario 2: `YELLOW` — Geriatric Beer's Criteria / Therapeutic Duplication
Save as `scratch_yellow.json`:
```json
{
  "raw_patient_id": "SYNTH-YELLOW-002",
  "raw_intake_text": "Start enalapril 5 mg daily; active lisinopril 10 mg daily.",
  "medications": [
    {
      "rxcui": "29046",
      "scd_name": "lisinopril 10 mg oral tablet",
      "raw_name": "lisinopril 10 mg",
      "dose_mg": 10.0,
      "frequency": "once daily",
      "route": "oral",
      "is_nti": false,
      "ocr_confidence": 0.96
    }
  ],
  "clinical": {
    "patient_token": "pt_synth_yellow",
    "allergies": [],
    "active_medications": [
      {
        "rxcui": "3827",
        "scd_name": "enalapril 5 mg oral tablet",
        "raw_name": "enalapril 5 mg",
        "dose_mg": 5.0,
        "frequency": "once daily",
        "route": "oral",
        "is_nti": false,
        "ocr_confidence": 0.96
      }
    ],
    "egfr_ml_min": 72.0
  }
}
```
Run:
```bash
smartrx-safety-agents reconcile --dry-run --input-file scratch_yellow.json
```
**Expected Output:** `"risk_grade": "YELLOW"`, `"action": "PROPOSE_THERAPEUTIC_ALTERNATIVE"`.

#### Scenario 3: `RED` — Major DDI on NTI Warfarin + Amiodarone (`HOLD_PRESCRIPTION`)
Save as `scratch_red.json`:
```json
{
  "raw_patient_id": "SYNTH-RED-003",
  "raw_intake_text": "Start amiodarone 200 mg daily; active warfarin 5 mg daily.",
  "medications": [
    {
      "rxcui": "11289",
      "scd_name": "warfarin sodium 5 mg oral tablet",
      "raw_name": "warfarin 5 mg",
      "dose_mg": 5.0,
      "frequency": "once daily",
      "route": "oral",
      "is_nti": true,
      "ocr_confidence": 0.97
    }
  ],
  "clinical": {
    "patient_token": "pt_synth_red",
    "allergies": [],
    "active_medications": [
      {
        "rxcui": "703",
        "scd_name": "amiodarone 200 mg oral tablet",
        "raw_name": "amiodarone 200 mg",
        "dose_mg": 200.0,
        "frequency": "once daily",
        "route": "oral",
        "is_nti": false,
        "ocr_confidence": 0.97
      }
    ],
    "egfr_ml_min": 68.0
  }
}
```
Run:
```bash
smartrx-safety-agents reconcile --dry-run --input-file scratch_red.json
```
**Expected Output:** `"risk_grade": "RED"`, `"action": "HOLD_PRESCRIPTION"`.

---

## 4. FastAPI REST & SSE Server Verification

Start the FastAPI gateway in Terminal 1:
```bash
smartrx-safety-agents serve --host 127.0.0.1 --port 8080
```

Run the following probes in Terminal 2:

### 4a. Public Health Probe (`GET /health`)
**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:8080/health" -Method Get
```
**Bash:**
```bash
curl -s http://127.0.0.1:8080/health
```
**Expected Output:** `{"status":"ok","wal_mode":true,"chain_valid":true,"catalog_rules":...}` (`HTTP 200`).

### 4b. Authenticated Reconciliation (`POST /api/v1/reconcile` — `GREEN` Case)
**PowerShell:**
```powershell
$headers = @{ "Authorization" = "Bearer local-demo-key"; "Content-Type" = "application/json" }
$body = @{
  plan_id = "qa-plan-green-001"
  idempotency_key = "qa-idem-green-001"
  raw_patient_id = "SYNTH-API-001"
  raw_intake_text = "Continue lisinopril 10 mg daily."
  medications = @(@{
    rxcui = "29046"; scd_name = "lisinopril 10 mg"; raw_name = "lisinopril 10 mg";
    dose_mg = 10.0; frequency = "once daily"; route = "oral"; is_nti = $false; ocr_confidence = 0.98
  })
  payer_formulary = @{ "29046" = @{ covered = $true; tier = 1; copay = 10.0; requires_pa = $false } }
  dry_run = $true
} | ConvertTo-Json -Depth 6
Invoke-RestMethod -Uri "http://127.0.0.1:8080/api/v1/reconcile" -Method Post -Headers $headers -Body $body
```
**Bash:**
```bash
curl -s -X POST http://127.0.0.1:8080/api/v1/reconcile \
  -H "Authorization: Bearer local-demo-key" \
  -H "Content-Type: application/json" \
  -d '{
    "plan_id": "qa-plan-green-001",
    "idempotency_key": "qa-idem-green-001",
    "raw_patient_id": "SYNTH-API-001",
    "raw_intake_text": "Continue lisinopril 10 mg daily.",
    "medications": [{"rxcui":"29046","scd_name":"lisinopril 10 mg","raw_name":"lisinopril 10 mg","dose_mg":10.0,"frequency":"once daily","route":"oral","is_nti":false,"ocr_confidence":0.98}],
    "payer_formulary": {"29046":{"covered":true,"tier":1,"copay":10.0,"requires_pa":false}},
    "dry_run": true
  }'
```
**Expected Output:** Signed `remediation_plan` with `plan_digest`, `plan_signature`, `expires_at`, and `execution_payload.resourceType == "Bundle"`.

### 4c. HITL Adjudication (`POST /api/v1/adjudicate` — HTTP `422` vs Valid NPI Attestation)

#### Negative Test (Missing NPI Attestation on `RED` -> Expect HTTP `422`)
**PowerShell:**
```powershell
$headers = @{ "Authorization" = "Bearer local-demo-key"; "Content-Type" = "application/json" }
$badBody = @{
  plan_id = "qa-plan-red-001"; idempotency_key = "qa-adj-422"
  patient_token = "pt_synth_red"; decision = "Accept"; risk_grade = "RED"
  clinical_justification_code = "CLIN_BENEFIT_OUTWEIGHS_RISK"
} | ConvertTo-Json
try {
  Invoke-RestMethod -Uri "http://127.0.0.1:8080/api/v1/adjudicate" -Method Post -Headers $headers -Body $badBody
} catch {
  $_.Exception.Response.StatusCode.value__
}
```
**Bash:**
```bash
curl -i -s -X POST http://127.0.0.1:8080/api/v1/adjudicate \
  -H "Authorization: Bearer local-demo-key" \
  -H "Content-Type: application/json" \
  -d '{"plan_id":"qa-plan-red-001","idempotency_key":"qa-adj-422","patient_token":"pt_synth_red","decision":"Accept","risk_grade":"RED","clinical_justification_code":"CLIN_BENEFIT_OUTWEIGHS_RISK"}'
```
**Expected Output:** `HTTP 422 Unprocessable Content` with `"Tier 1 RED adjudication requires digital npi_attestation."`.

#### Positive Test (Valid `RED` Adjudication with NPI Attestation -> Expect HTTP `200`)
**Bash:**
```bash
curl -s -X POST http://127.0.0.1:8080/api/v1/adjudicate \
  -H "Authorization: Bearer local-demo-key" \
  -H "Content-Type: application/json" \
  -d '{"plan_id":"qa-plan-red-001","idempotency_key":"qa-adj-200","patient_token":"pt_synth_red","decision":"Accept","risk_grade":"RED","clinical_justification_code":"CLIN_BENEFIT_OUTWEIGHS_RISK","npi_attestation":"NPI-1234567890","reason_text":"INR monitored q48h"}'
```
**Expected Output:** `{"status":"recorded","event_id":...,"row_hash":"...","decision":"Accept"}`.

### 4d. Audit Chain Verification (`GET /api/v1/audit/verify`)
**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:8080/api/v1/audit/verify" -Headers @{ "Authorization" = "Bearer local-demo-key" }
```
**Bash:**
```bash
curl -s -H "Authorization: Bearer local-demo-key" http://127.0.0.1:8080/api/v1/audit/verify
```
**Expected Output:** `{"chain_valid":true,"event_count":...}`.

---

## 5. MCP JSON-RPC 2.0 Verification (`stdio` & `sse`)

### 5a. `stdio` Transport
Send a line-delimited JSON-RPC 2.0 `initialize` + `tools/list` request directly to `smartrx-safety-agents mcp --transport stdio`:

**PowerShell:**
```powershell
@(
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05"}}'
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
) | smartrx-safety-agents mcp --transport stdio
```
**Bash:**
```bash
printf '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05"}}\n{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}\n' | smartrx-safety-agents mcp --transport stdio
```
**Expected Output:** Two JSON-RPC 2.0 responses confirming `protocolVersion: "2024-11-05"` and tool `"smartrx://reconcile/verify"`.

### 5b. HTTP/SSE Transport (`/sse` & `/v1/messages`)
With `smartrx-safety-agents serve --host 127.0.0.1 --port 8080` running:
```bash
# Probe SSE handshake
curl -s -N -H "Authorization: Bearer local-demo-key" http://127.0.0.1:8080/sse

# Call JSON-RPC tools/list over /v1/messages
curl -s -X POST http://127.0.0.1:8080/v1/messages \
  -H "Authorization: Bearer local-demo-key" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"resources/list","params":{}}'
```
**Expected Output:** `/sse` emits `event: endpoint\ndata: /v1/messages`; `/v1/messages` returns `smartrx://catalog/interactions` and `smartrx://audit/escalations`.

---

## 6. CI-Safe Quality Gate Commands

### Windows PowerShell
```powershell
.\.venv\Scripts\ruff.exe check src tests
.\.venv\Scripts\mypy.exe src
.\.venv\Scripts\pytest.exe --cov=src --cov-fail-under=90
```

### Linux / macOS Bash
```bash
ruff check src tests
mypy src
pytest --cov=src --cov-fail-under=90
```
