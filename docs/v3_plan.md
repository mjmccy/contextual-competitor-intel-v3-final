**V3 Implementation Plan (Recommended, Demo-Safe, Contextual-Native)**

## 1. Context
Goal: Deliver a daily competitive-intel email for 5 companies (`Retool`, `Bubble`, `n8n`, `OutSystems`, `Zapier`) using Contextual-native AI orchestration.

Design choice: single Event-to-Flow pipeline deployed as a Scheduled (Cron-to-Flow) agent, with AI Generate + AI Tool loop, deterministic gating, deterministic idempotency, persistent report record, and Contextual HTTP nodes only.

Retrieval strategy: use OpenRouter with model `perplexity/sonar-pro` so web-grounded retrieval works from existing OpenRouter credits while keeping Claude as the orchestrator/synthesizer in Contextual.

## 2. Core Principles
1. Use Contextual-native nodes (`Event Start/End/Error`, `AI Generate`, `AI Tool`, `AI Tool Response`, `HTTP POST`, Object nodes).
2. Keep one canonical run context in `msg.run`.
3. Use schema-validated AI output (no `JSON.parse` brittle path).
4. Use deterministic idempotency key based on local report date.
5. Never send email unless quality gate passes.
6. Always persist outcome (`sent`, `skipped`, `gated`, `failed`) for audit.

## 3. Required Components
1. Connection `openrouter` (Bearer, base URL `https://openrouter.ai/api/v1`)
2. Connection `sendgrid` (Bearer, base URL `https://api.sendgrid.com`)
3. AI Route `intel-analyst-route` (primary Claude model from tenant UI, fallback second model from tenant UI)
4. Object Type `competitor-report`
5. One flow `daily-competitor-intel-v3`
6. One Scheduled agent (`Cron to Flow`) with cron `0 7 * * *` in local tenant time

Flow records:
1. `id`: `daily-competitor-intel-v3`
2. `type`: `Event-to-Flow`
3. `description`: `Runs the full daily competitor-intel pipeline end-to-end as a scheduled event flow, including AI tool orchestration, deterministic quality gate, persistence, and email delivery.`

Scheduled agent deployment:
1. Create one agent of type `Cron to Flow` using this flow.
2. Select the flow entry node as `Event Start`.
3. Set schedule to `0 7 * * *` (daily at 07:00).
4. If the UI exposes timezone, set `America/Los_Angeles`.
5. If timezone is not exposed, confirm whether scheduler uses tenant local time or UTC, then adjust cron accordingly.
6. As of April 13, 2026, Los Angeles is PDT (UTC-7), so 07:00 local equals 14:00 UTC.

## 4. Object Type: `competitor-report`
Object Type record:
1. `id`: `competitor-report`
2. `name`: `Competitor Report`
3. `type`: `Data`
4. `description`: `Stores one daily competitive-intel run, including findings, quality-gate outcome, and email delivery state for audit and replay safety.`
5. `auditTrail`: `Enabled`
6. `recordVersioning`: `Enabled`

Field definitions (use these exact `type` + `description` values):

| Field ID | Type | Description |
| --- | --- | --- |
| `id` | `string` | Auto-generated record identifier (primary key). |
| `run_key` | `string` | Deterministic idempotency key in format `YYYY-MM-DD:competitor-intel`. |
| `report_date` | `string` | Local run date in format `YYYY-MM-DD`. |
| `status` | `string` | Current run state (`running`, `completed`, `skipped`, `gated`, `failed`, `completed_pre_send`). |
| `companies` | `array` | Company list targeted for this run (expected 5 names). |
| `findings` | `array` | Final structured findings array returned by AI Generate. |
| `analyst_note` | `string` | Cross-company synthesis note included in report output. |
| `coverage_count` | `integer` | Count of substantive findings (`impact_level != none`). |
| `gate_passed` | `boolean` | Whether deterministic quality checks passed. |
| `gate_failures` | `array` | Failure reasons produced by the quality gate. |
| `email_sent` | `boolean` | Whether delivery succeeded for this run key. |
| `email_sent_at` | `datetime` | Timestamp when email delivery succeeded. |
| `raw_ai_output` | `object` | Raw schema output payload from AI Generate for audit/debug. |
| `created_at` | `datetime` | Record creation timestamp. |
| `updated_at` | `datetime` | Last update timestamp for the record. |

Drop-in schema (paste directly into the Object Type Schema editor):

```json
{
  "primaryKey": "id",
  "type": "object",
  "$comment": "Stores one daily competitive-intel run, including findings, quality-gate outcome, and email delivery state for audit and replay safety.",
  "properties": {
    "id": {
      "type": "string",
      "generate": {
        "type": "uuid",
        "format": "short"
      },
      "description": "Auto-generated record identifier (primary key)."
    },
    "run_key": {
      "type": "string",
      "minLength": 1,
      "description": "Deterministic idempotency key in format YYYY-MM-DD:competitor-intel."
    },
    "report_date": {
      "type": "string",
      "pattern": "^\\d{4}-\\d{2}-\\d{2}$",
      "description": "Local run date in format YYYY-MM-DD."
    },
    "status": {
      "type": "string",
      "enum": [
        "running",
        "completed",
        "skipped",
        "gated",
        "failed",
        "completed_pre_send"
      ],
      "description": "Current run state."
    },
    "companies": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1
      },
      "description": "Company list targeted for this run (expected 5 names)."
    },
    "findings": {
      "type": "array",
      "description": "Final structured findings array returned by AI Generate.",
      "items": {
        "type": "object",
        "properties": {
          "company": { "type": "string" },
          "headline": { "type": "string" },
          "change_type": {
            "type": "string",
            "enum": [
              "product_update",
              "pricing",
              "funding",
              "partnership",
              "leadership",
              "none",
              "other"
            ]
          },
          "impact_level": {
            "type": "string",
            "enum": ["high", "medium", "low", "none"]
          },
          "summary": { "type": "string" },
          "source_url": { "type": "string" }
        },
        "required": [
          "company",
          "headline",
          "change_type",
          "impact_level",
          "summary",
          "source_url"
        ],
        "additionalProperties": false
      }
    },
    "analyst_note": {
      "type": "string",
      "minLength": 1,
      "description": "Cross-company synthesis note included in report output."
    },
    "coverage_count": {
      "type": "integer",
      "minimum": 0,
      "description": "Count of substantive findings (impact_level != none)."
    },
    "gate_passed": {
      "type": "boolean",
      "description": "Whether deterministic quality checks passed."
    },
    "gate_failures": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Failure reasons produced by the quality gate."
    },
    "email_sent": {
      "type": "boolean",
      "default": false,
      "description": "Whether delivery succeeded for this run key."
    },
    "email_sent_at": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp when email delivery succeeded."
    },
    "raw_ai_output": {
      "type": "object",
      "description": "Raw schema output payload from AI Generate for audit/debug."
    },
    "created_at": {
      "type": "string",
      "format": "date-time",
      "description": "Record creation timestamp."
    },
    "updated_at": {
      "type": "string",
      "format": "date-time",
      "description": "Last update timestamp for the record."
    }
  },
  "required": [
    "run_key",
    "report_date",
    "status",
    "companies",
    "findings",
    "analyst_note",
    "coverage_count",
    "gate_passed",
    "gate_failures",
    "email_sent",
    "created_at",
    "updated_at"
  ],
  "additionalProperties": false
}
```

Why these object settings are recommended for this test:
1. `Audit Trail = Enabled`: gives immutable change history with actor attribution, which strengthens security and compliance credibility in the debrief.
2. `Record Versioning = Enabled`: allows point-in-time restore and diffing if a run writes bad data or a flow bug appears during demo.
3. Tradeoff: slightly higher storage/retention overhead, acceptable for a developer-test tenant.

### 5.0 Node Inventory (Authoritative)
Treat this section as the canonical node list. Each row is one node you place on the canvas.

| Seq | Node Type | Exact Node Name | Branch |
| --- | --- | --- | --- |
| 1 | Event Start | `eventStartDaily` | Main |
| 2 | Function | `initRunContext` | Main |
| 3 | Search Object | `searchReportByRunKey` | Main |
| 4 | Function | `normalizeExistingReport` | Main |
| 5 | Switch | `Switch: idempotency` | Main |
| 6 | Function | `prepSkippedRecord` | Skip |
| 7 | Records Upsert/Patch | `upsertSkippedReport` | Skip |
| 8 | AI Generate | `generateDigest` | AI execution |
| 9 | Function | `normalizeDigest` | AI execution |
| 10 | Function | `validateDigest` | AI execution |
| 11 | Switch | `Switch: gatePassed` | AI execution |
| 12 | Function | `prepGatedRecord` | Gate fail |
| 13 | Records Upsert/Patch | `upsertGatedReport` | Gate fail |
| 14 | Function | `prepPreSendRecord` | Gate pass |
| 15 | Records Upsert/Patch | `upsertPreSendReport` | Gate pass |
| 16 | Function | `buildHtmlEmail` | Gate pass |
| 17 | HTTP POST | `postSendGrid` | Gate pass |
| 18 | Function | `prepSentRecord` | Gate pass |
| 19 | Records Upsert/Patch | `upsertSentReport` | Gate pass |
| 20 | Event End | `eventEndDaily` | Endpoints |
| 21 | Catch | `catchAllErrors` | Error |
| 22 | Log Tap | `logFlowErrors` | Error |
| 23 | Function | `prepFailedRecord` | Error |
| 24 | Records Upsert/Patch | `upsertFailedReport` | Error |
| 25 | Event Error | `eventErrorDaily` | Error |
| 26 | AI Tool | `search_competitor_news` | Tool branch |
| 27 | Function | `buildOpenRouterRequest` | Tool branch |
| 28 | HTTP POST | `postOpenRouter` | Tool branch |
| 29 | Function | `normalizeToolResult` | Tool branch |
| 30 | AI Tool Response | `toolResponse_search_competitor_news` | Tool branch |

Wiring summary by branch:
1. Main branch: 1 -> 2 -> 3 -> 4 -> 5.
2. Skip branch: 5 output 1 -> 6 -> 7 -> 20.
3. AI execution branch: 5 output 2 -> 8 -> 9 -> 10 -> 11.
4. Gate fail branch: 11 output 2 -> 12 -> 13 -> 20.
5. Gate pass branch: 11 output 1 -> 14 -> 15 -> 16 -> 17 -> 18 -> 19 -> 20.
6. Tool branch (invoked by AI Generate): 26 -> 27 -> 28 -> 29 -> 30.
7. Error branch: 21 -> 22 -> 23 -> 24 -> 25.

## 5. Flow Topology
1. Trigger input:
- `Event Start` (used by Scheduled/Cron-to-Flow agent)
2. Trigger goes to `Function: initRunContext`
3. `Search Object competitor-report by run_key`
4. `Function: normalizeExistingReport`
5. `Switch: idempotency`
- already sent -> skip path
- not sent / not found -> execution path
6. Skip path:
- `Function: prepSkippedRecord`
- `Records Upsert/Patch: upsertSkippedReport`
- `Event End`
7. Execution path:
- `AI Generate` with tool `search_competitor_news`
- `Function: normalizeDigest`
- `Function: validateDigest`
- `Switch: gatePassed`
8. Gate fail path:
- `Function: prepGatedRecord`
- `Records Upsert/Patch: upsertGatedReport` (`status=gated`)
- `Event End` (no email)
9. Gate pass path:
- `Function: prepPreSendRecord`
- `Records Upsert/Patch: upsertPreSendReport` (`status=completed_pre_send`)
- `Function: buildHtmlEmail` (escaped)
- `HTTP POST` SendGrid
- `Function: prepSentRecord`
- `Records Upsert/Patch: upsertSentReport` (`email_sent=true`, `status=completed`)
- `Event End`
10. Global catch path:
- `Catch -> Log Tap -> Function: prepFailedRecord -> Records Upsert/Patch: upsertFailedReport -> Event Error`

### 5.1 `Search Object` node config (`competitor-report` by `run_key`)
Use the Search node as follows.

General tab:
1. `Name`: `searchReportByRunKey`
2. `Config`: select your flow config (required)
3. `Type Id` source: `type`
4. `Type Id` value: `competitor-report`
5. `Page Size`: `1` (required; only need latest matching record)
6. `Output`: `msg.searchResults`
7. `Filter Mode`: `AND`
8. `Search` statement rows (in this same General tab in current UI):
- add one statement
- map the row inputs exactly as shown in UI:
  - left text box (object property): `run_key`
  - middle dropdown (value source): `msg.`
  - right text box (value path): `run.run_key`
  - if your tenant expects full path text instead, use `msg.run.run_key`
9. `Filter` rows:
- leave empty (no filter rows required)
10. `Order By` rows:
- add one statement
- map the row inputs exactly as shown in UI:
  - left text box (object property): `updated_at`
  - right text box (sort direction): `desc`
  - if your UI renders sort as a dropdown instead, choose `desc`

Source tab (current UI meaning):
1. This tab is for source-execution behavior only, not record query criteria.
2. `Unfold all pages to source`: leave unchecked.
3. `Parallelism`: `None`.
4. Keep defaults unless this node is explicitly used in a Source context.

Notes:
1. Search statements are partial and case-insensitive in Contextual docs. Using full deterministic `run_key` plus `Page Size=1` and `Order By updated_at desc` gives stable idempotency lookup behavior.
2. If you choose a different output path than `msg.searchResults`, update `normalizeExistingReport` accordingly.

### 5.2 Switch node configs (mapped to current UI)

#### A) `Switch: idempotency`
General tab:
1. `Name`: `Switch: idempotency`
2. `Property`:
- left dropdown: `msg.`
- property path box: `alreadySent`
3. Rule row 1 (top row):
- operator dropdown: `==`
- value type dropdown: `expression`
- value input: `true`
- output mapping: `-> 1` (skip path)
4. Rule row 2:
- operator dropdown: `otherwise`
- output mapping: `-> 2` (continue execution path)

#### B) `Switch: gatePassed`
General tab:
1. `Name`: `Switch: gatePassed`
2. `Property`:
- left dropdown: `msg.`
- property path box: `gatePassed`
3. Rule row 1 (top row):
- operator dropdown: `==`
- value type dropdown: `expression`
- value input: `true`
- output mapping: `-> 1` (gate pass path)
4. Rule row 2:
- operator dropdown: `otherwise`
- output mapping: `-> 2` (gate fail path)

Wire mapping (important):
1. `Switch: idempotency` output `1` -> `prepSkippedRecord`; output `2` -> AI execution path.
2. `Switch: gatePassed` output `1` -> `prepPreSendRecord`; output `2` -> `prepGatedRecord`.

### 5.3 Patch node config: `upsertSkippedReport` (exact UI inputs)
Use this for `Node 7` (`Patch Object` type).

General tab:
1. `Name`: `upsertSkippedReport`
2. `Config`: `marty-mccoy` (or your active config)
3. `Type Id`:
- source dropdown: `type`
- value: `competitor-report`
4. `Object Id`:
- source dropdown: `msg.`
- path/value: `patchObjectId`
5. `Input`:
- source dropdown: `msg.`
- path/value: `patchOps`
6. `Concurrency control`: unchecked
7. `Output`: `msg.payload`
8. `Response`: `msg._response`

Source tab:
1. Keep defaults (`Parallelism None`, `Unfold all pages to source` unchecked).

Required upstream contract from `prepSkippedRecord`:
1. `msg.patchObjectId` contains the target record id (from search result).
2. `msg.patchOps` contains an array of patch operations:
- example entry shape: `{ "op": "set", "path": "/status", "value": "skipped" }`

### 5.4 Patch node config: `upsertGatedReport` (exact UI inputs)
Use this for `Node 13` (`Patch Object` type).

General tab:
1. `Name`: `upsertGatedReport`
2. `Config`: `marty-mccoy` (or your active config)
3. `Type Id`:
- source dropdown: `type`
- value: `competitor-report`
4. `Object Id`:
- source dropdown: `msg.`
- path/value: `patchObjectId`
5. `Input`:
- source dropdown: `msg.`
- path/value: `patchOps`
6. `Concurrency control`: unchecked
7. `Output`: `msg.payload`
8. `Response`: `msg._response`

Source tab:
1. Keep defaults (`Parallelism None`, `Unfold all pages to source` unchecked).

Required upstream contract from `prepGatedRecord`:
1. `msg.patchObjectId` contains the target record id.
2. `msg.patchOps` contains patch operations that set gated-status fields.

### 5.5 Patch node config: `upsertPreSendReport` (exact UI inputs)
Use this for `Node 15` (`Patch Object` type).

General tab:
1. `Name`: `upsertPreSendReport`
2. `Config`: `marty-mccoy` (or your active config)
3. `Type Id`:
- source dropdown: `type`
- value: `competitor-report`
4. `Object Id`:
- source dropdown: `msg.`
- path/value: `patchObjectId`
5. `Input`:
- source dropdown: `msg.`
- path/value: `patchOps`
6. `Concurrency control`: unchecked
7. `Output`: `msg.payload`
8. `Response`: `msg._response`

Source tab:
1. Keep defaults (`Parallelism None`, `Unfold all pages to source` unchecked).

Required upstream contract from `prepPreSendRecord`:
1. `msg.patchObjectId` contains the target record id.
2. `msg.patchOps` contains patch operations that set pre-send status fields.

### 5.6 Patch node config: `upsertSentReport` (exact UI inputs)
Use this for `Node 19` (`Patch Object` type).

General tab:
1. `Name`: `upsertSentReport`
2. `Config`: `marty-mccoy` (or your active config)
3. `Type Id`:
- source dropdown: `type`
- value: `competitor-report`
4. `Object Id`:
- source dropdown: `msg.`
- path/value: `patchObjectId`
5. `Input`:
- source dropdown: `msg.`
- path/value: `patchOps`
6. `Concurrency control`: unchecked
7. `Output`: `msg.payload`
8. `Response`: `msg._response`

Source tab:
1. Keep defaults (`Parallelism None`, `Unfold all pages to source` unchecked).

Required upstream contract from `prepSentRecord`:
1. `msg.patchObjectId` contains the target record id.
2. `msg.patchOps` contains patch operations that set sent-status fields.

### 5.7 Patch node config: `upsertFailedReport` (exact UI inputs)
Use this for `Node 24` (`Patch Object` type).

General tab:
1. `Name`: `upsertFailedReport`
2. `Config`: `marty-mccoy` (or your active config)
3. `Type Id`:
- source dropdown: `type`
- value: `competitor-report`
4. `Object Id`:
- source dropdown: `msg.`
- path/value: `patchObjectId`
5. `Input`:
- source dropdown: `msg.`
- path/value: `patchOps`
6. `Concurrency control`: unchecked
7. `Output`: `msg.payload`
8. `Response`: `msg._response`

Source tab:
1. Keep defaults (`Parallelism None`, `Unfold all pages to source` unchecked).

Required upstream contract from `prepFailedRecord`:
1. `msg.patchObjectId` contains the target record id.
2. `msg.patchOps` contains patch operations that set failed-status fields.

### 5.8 Catch node config: `catchAllErrors` (exact UI inputs)
Use this for `Node 21` (`Catch` type).

General tab:
1. `Name`: `catchAllErrors`
2. `Catch from` / scope mode: `selected nodes`
3. Select these nodes in the scope picker:
- `initRunContext`
- `searchReportByRunKey`
- `normalizeExistingReport`
- `Switch: idempotency`
- `prepSkippedRecord`
- `upsertSkippedReport`
- `generateDigest`
- `normalizeDigest`
- `validateDigest`
- `Switch: gatePassed`
- `prepGatedRecord`
- `upsertGatedReport`
- `prepPreSendRecord`
- `upsertPreSendReport`
- `buildHtmlEmail`
- `postSendGrid`
- `prepSentRecord`
- `upsertSentReport`
- `search_competitor_news`
- `buildOpenRouterRequest`
- `postOpenRouter`
- `normalizeToolResult`
- `toolResponse_search_competitor_news`
4. `Uncaught errors only`: unchecked

Source tab:
1. Keep defaults (`Parallelism None`, `Unfold all pages to source` unchecked), if shown in your tenant UI.

Why selected-nodes mode (instead of catch-all):
1. Prevents recursive error loops if a node in the error-handling path itself throws.
2. Keeps catch behavior focused on primary execution and tool branches.

Catch output contract (for downstream `prepFailedRecord`):
1. `msg.error.message` = error text.
2. `msg.error.source.id` / `msg.error.source.type` / `msg.error.source.name` identify the node that failed.
3. Original message is forwarded, so existing context like `msg.run` remains available when present.

### 5.9 Log Tap node config: `logFlowErrors` (exact UI inputs)
Use this for `Node 22` (`Log Tap` type).

General tab:
1. `Name`: `logFlowErrors`
2. `Output`:
- source dropdown: `msg.`
- path/value: `error`
3. `Log Level`: `error`
4. `Send to Console`: checked
5. `Send to Sidebar`: checked

Why this setting:
1. Catch branch should emit error-severity logs, not debug-level logs.
2. Logging `msg.error` keeps logs focused and consistent with downstream failure processing.

## 6. Function Node JavaScript (Copy/Paste)

### 6.1 `initRunContext`
```javascript
// Build one canonical run context.
const tz =
  (typeof env !== "undefined" &&
    typeof env.get === "function" &&
    env.get("REPORT_TIMEZONE")) ||
  "America/Los_Angeles";

function toLocalDateYYYYMMDD(date, timeZone) {
  const parts = new Intl.DateTimeFormat("en-CA", {
    timeZone,
    year: "numeric",
    month: "2-digit",
    day: "2-digit"
  }).formatToParts(date);

  const year = parts.find((p) => p.type === "year").value;
  const month = parts.find((p) => p.type === "month").value;
  const day = parts.find((p) => p.type === "day").value;
  return year + "-" + month + "-" + day;
}

const now = new Date();
const reportDate = toLocalDateYYYYMMDD(now, tz);

msg.run = {
  trigger_type: "scheduled",
  timezone: tz,
  started_at: now.toISOString(),
  report_date: reportDate,
  run_key: reportDate + ":competitor-intel",
  companies: ["Retool", "Bubble", "n8n", "OutSystems", "Zapier"],
  window_hours: 24
};

return msg;
```

### 6.2 `normalizeExistingReport`
```javascript
// Normalize search output shape so Switch can use msg.alreadySent.
const rows =
  (Array.isArray(msg.searchResults) && msg.searchResults) ||
  (Array.isArray(msg.payload) && msg.payload) ||
  [];

msg.existingReport = rows.length > 0 ? rows[0] : null;
msg.alreadySent = !!(
  msg.existingReport && msg.existingReport.email_sent === true
);

return msg;
```

### 6.3 `buildOpenRouterRequest` (tool path)
```javascript
// AI Tool docs: tool arguments are provided in msg.payload.
const toolInput = msg.payload || {};
const company = String(toolInput.company || "").trim();

if (!company) {
  throw new Error("search_competitor_news requires payload.company");
}

const parsedHours = Number(toolInput.window_hours);
const windowHours =
  Number.isFinite(parsedHours) && parsedHours > 0
    ? Math.floor(parsedHours)
    : (msg.run && msg.run.window_hours) || 24;

msg.toolContext = {
  company,
  window_hours: windowHours
};

msg.payload = {
  model: "perplexity/sonar-pro",
  temperature: 0,
  max_tokens: 1200,
  messages: [
    {
      role: "system",
      content:
        "You are a competitive-intelligence researcher. Return only verifiable facts with source URLs."
    },
    {
      role: "user",
      content:
        "Find the most important updates for " +
        company +
        " in the last " +
        windowHours +
        " hours. Focus on product updates, pricing, funding, partnerships, and leadership changes. " +
        "Return up to 3 items. For each item include: headline, short summary, source URL, and published date."
    }
  ]
};

return msg;
```

### 6.4 `normalizeToolResult` (tool path)
```javascript
// Build a stable tool result object for AI Tool Response.
const toolContext = msg.toolContext || {};
const httpStatus =
  Number(msg.statusCode) ||
  (msg._response && Number(msg._response.statusCode)) ||
  200;

const raw = msg.payload || {};
const body = raw && typeof raw.body === "object" ? raw.body : raw;

function extractText(content) {
  if (typeof content === "string") return content;
  if (!Array.isArray(content)) return "";

  return content
    .map((part) => {
      if (typeof part === "string") return part;
      if (part && typeof part.text === "string") return part.text;
      return "";
    })
    .filter(Boolean)
    .join("\n");
}

const choice0 = body && body.choices && body.choices[0] ? body.choices[0] : {};
const message = choice0.message || {};
const rawText = extractText(message.content || "");

const urls = new Set();
if (Array.isArray(body && body.citations)) {
  body.citations.forEach((u) => {
    if (typeof u === "string" && /^https?:\/\/\S+$/i.test(u)) urls.add(u);
  });
}
if (Array.isArray(message.annotations)) {
  message.annotations.forEach((a) => {
    if (a && typeof a.url === "string" && /^https?:\/\/\S+$/i.test(a.url)) {
      urls.add(a.url);
    }
  });
}

const citations = Array.from(urls);
const hasData = rawText.trim().length > 20 || citations.length > 0;

msg.payload = {
  company: toolContext.company || "",
  window_hours: toolContext.window_hours || 24,
  raw_text: rawText,
  citations,
  has_data: httpStatus < 400 && hasData,
  status_code: httpStatus,
  error: httpStatus >= 400 ? "http_" + httpStatus : ""
};

return msg;
```

### 6.5 `normalizeDigest`
```javascript
// Normalize AI object output to deterministic shape.
const aiObj = (msg.ai && msg.ai.object) || {};
const rawFindings = Array.isArray(aiObj.findings) ? aiObj.findings : [];
const requiredCompanies = (msg.run && msg.run.companies) || [];

function cleanText(value, maxLen) {
  const s = String(value || "").replace(/\s+/g, " ").trim();
  return s.length > maxLen ? s.slice(0, maxLen) : s;
}

function canonicalChangeType(value) {
  const allowed = new Set([
    "product_update",
    "pricing",
    "funding",
    "partnership",
    "leadership",
    "none",
    "other"
  ]);
  const v = String(value || "").trim().toLowerCase();
  return allowed.has(v) ? v : "other";
}

function canonicalImpact(value) {
  const allowed = new Set(["high", "medium", "low", "none"]);
  const v = String(value || "").trim().toLowerCase();
  return allowed.has(v) ? v : "none";
}

function findForCompany(company) {
  const needle = company.toLowerCase();
  for (let i = 0; i < rawFindings.length; i += 1) {
    const f = rawFindings[i] || {};
    if (String(f.company || "").trim().toLowerCase() === needle) return f;
  }
  return null;
}

const findings = requiredCompanies.map((company) => {
  const src = findForCompany(company);
  if (!src) {
    return {
      company,
      headline: "No significant update found",
      change_type: "none",
      impact_level: "none",
      summary: "No major update was identified within the search window.",
      source_url: ""
    };
  }

  return {
    company,
    headline: cleanText(src.headline || "Update", 80),
    change_type: canonicalChangeType(src.change_type),
    impact_level: canonicalImpact(src.impact_level),
    summary: cleanText(src.summary || "", 300),
    source_url: cleanText(src.source_url || "", 500)
  };
});

const substantiveCount = findings.filter((f) => f.impact_level !== "none").length;

msg.digest = {
  report_date: (msg.run && msg.run.report_date) || "",
  findings,
  analyst_note: cleanText(aiObj.analyst_note || "", 1000),
  coverage_count: substantiveCount
};

return msg;
```

### 6.6 `validateDigest`
```javascript
// Deterministic quality gate. No email on failure.
const requiredCompanies = (msg.run && msg.run.companies) || [];
const findings = (msg.digest && msg.digest.findings) || [];
const failures = [];

if (findings.length !== requiredCompanies.length) {
  failures.push("unexpected_findings_count:" + findings.length);
}

const byCompany = new Set(
  findings.map((f) => String((f && f.company) || "").trim().toLowerCase())
);
const missing = requiredCompanies.filter(
  (c) => !byCompany.has(String(c).toLowerCase())
);
if (missing.length > 0) {
  failures.push("missing_companies:" + missing.join(","));
}

const substantive = findings.filter((f) => f && f.impact_level !== "none");
if (substantive.length < 2) {
  failures.push("low_coverage:" + substantive.length);
}

const invalidSource = substantive
  .filter((f) => !/^https?:\/\/\S+$/i.test(String((f && f.source_url) || "")))
  .map((f) => f.company);
if (invalidSource.length > 0) {
  failures.push("invalid_source_url:" + invalidSource.join(","));
}

const note = String((msg.digest && msg.digest.analyst_note) || "").trim();
if (note.length < 30) {
  failures.push("missing_analyst_note");
}

msg.gatePassed = failures.length === 0;
msg.gateFailures = failures;
msg.digest.coverage_count = substantive.length;

return msg;
```

### 6.7 `prepSkippedRecord`
```javascript
const nowIso = new Date().toISOString();
const existing = msg.existingReport || {};
const existingId = existing.id || existing._id || "";

if (!existingId) {
  throw new Error("upsertSkippedReport requires an existing record id in msg.existingReport.id");
}

const patchTarget = {
  run_key: msg.run.run_key,
  report_date: msg.run.report_date,
  status: "skipped",
  companies: msg.run.companies,
  findings: Array.isArray(existing.findings) ? existing.findings : [],
  analyst_note:
    existing.analyst_note ||
    "Skipped run because email was already sent for this run_key.",
  coverage_count: Number(existing.coverage_count) || 0,
  gate_passed: existing.gate_passed === true,
  gate_failures: Array.isArray(existing.gate_failures) ? existing.gate_failures : [],
  email_sent: true,
  email_sent_at: existing.email_sent_at || nowIso,
  raw_ai_output:
    existing.raw_ai_output && typeof existing.raw_ai_output === "object"
      ? existing.raw_ai_output
      : {},
  updated_at: nowIso
};

msg.record = patchTarget;
msg.patchObjectId = existingId;
msg.patchOps = Object.entries(patchTarget).map(([key, value]) => ({
  op: "set",
  path: "/" + key,
  value
}));

return msg;
```

### 6.8 `prepGatedRecord`
```javascript
const nowIso = new Date().toISOString();
const existing = msg.existingReport || {};
const existingId = existing.id || existing._id || "";

if (!existingId) {
  throw new Error("upsertGatedReport requires an existing record id in msg.existingReport.id");
}

const patchTarget = {
  run_key: msg.run.run_key,
  report_date: msg.run.report_date,
  status: "gated",
  companies: msg.run.companies,
  findings: msg.digest.findings,
  analyst_note: msg.digest.analyst_note,
  coverage_count: msg.digest.coverage_count,
  gate_passed: false,
  gate_failures: Array.isArray(msg.gateFailures) ? msg.gateFailures : [],
  email_sent: false,
  raw_ai_output:
    msg.ai && msg.ai.object && typeof msg.ai.object === "object" ? msg.ai.object : {},
  updated_at: nowIso
};

msg.record = patchTarget;
msg.patchObjectId = existingId;
msg.patchOps = Object.entries(patchTarget).map(([key, value]) => ({
  op: "set",
  path: "/" + key,
  value
}));

return msg;
```

### 6.9 `prepPreSendRecord`
```javascript
const nowIso = new Date().toISOString();
const existing = msg.existingReport || {};
const existingId = existing.id || existing._id || "";

if (!existingId) {
  throw new Error("upsertPreSendReport requires an existing record id in msg.existingReport.id");
}

const patchTarget = {
  run_key: msg.run.run_key,
  report_date: msg.run.report_date,
  status: "completed_pre_send",
  companies: msg.run.companies,
  findings: msg.digest.findings,
  analyst_note: msg.digest.analyst_note,
  coverage_count: msg.digest.coverage_count,
  gate_passed: true,
  gate_failures: [],
  email_sent: false,
  raw_ai_output:
    msg.ai && msg.ai.object && typeof msg.ai.object === "object" ? msg.ai.object : {},
  updated_at: nowIso
};

msg.record = patchTarget;
msg.patchObjectId = existingId;
msg.patchOps = Object.entries(patchTarget).map(([key, value]) => ({
  op: "set",
  path: "/" + key,
  value
}));

return msg;
```

### 6.10 `buildHtmlEmail`
```javascript
function readEnv(key, fallback) {
  if (typeof env !== "undefined") {
    if (typeof env.get === "function") {
      const v = env.get(key);
      if (v !== undefined && v !== null && String(v).trim() !== "") return String(v);
    }
    if (env[key] !== undefined && env[key] !== null && String(env[key]).trim() !== "") {
      return String(env[key]);
    }
  }
  return fallback;
}

function esc(value) {
  return String(value || "")
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

const recipient = readEnv("REPORT_RECIPIENT", "");
const sender = readEnv("SENDER_EMAIL", "");
if (!recipient || !sender) {
  throw new Error("Missing REPORT_RECIPIENT or SENDER_EMAIL environment variable");
}

const colors = {
  high: "#c0392b",
  medium: "#e67e22",
  low: "#27ae60",
  none: "#95a5a6"
};

const rows = msg.digest.findings
  .map((f) => {
    const impact = String(f.impact_level || "none").toLowerCase();
    const source = /^https?:\/\/\S+$/i.test(String(f.source_url || ""))
      ? '<a href="' + esc(f.source_url) + '">Source</a>'
      : "N/A";
    return (
      "<tr>" +
      "<td><strong>" + esc(f.company) + "</strong></td>" +
      "<td>" + esc(f.headline) + "</td>" +
      "<td>" + esc(f.change_type) + "</td>" +
      '<td style="color:' +
      (colors[impact] || "#333333") +
      ';font-weight:700">' +
      esc(impact.toUpperCase()) +
      "</td>" +
      "<td>" + esc(f.summary) + "</td>" +
      "<td>" + source + "</td>" +
      "</tr>"
    );
  })
  .join("");

const html =
  '<div style="font-family:Arial,sans-serif;max-width:900px">' +
  "<h2>Competitive Intel - " + esc(msg.digest.report_date) + "</h2>" +
  "<p><em>" + esc(msg.digest.analyst_note) + "</em></p>" +
  '<table border="1" cellpadding="8" cellspacing="0" width="100%">' +
  "<tr>" +
  "<th>Company</th><th>Headline</th><th>Type</th><th>Impact</th><th>Summary</th><th>Source</th>" +
  "</tr>" +
  rows +
  "</table>" +
  '<p style="color:#666;font-size:12px">Coverage: ' +
  String(msg.digest.coverage_count) +
  "/" +
  String(msg.run.companies.length) +
  "</p>" +
  "</div>";

msg.payload = {
  personalizations: [{ to: [{ email: recipient }] }],
  from: { email: sender, name: "Competitive Intel Bot" },
  subject: "Competitive Intel - " + msg.digest.report_date,
  content: [{ type: "text/html", value: html }]
};

return msg;
```

### 6.11 `prepSentRecord`
```javascript
const nowIso = new Date().toISOString();
const existing = msg.existingReport || {};
const existingId = existing.id || existing._id || "";

if (!existingId) {
  throw new Error("upsertSentReport requires an existing record id in msg.existingReport.id");
}

const patchTarget = {
  run_key: msg.run.run_key,
  report_date: msg.run.report_date,
  status: "completed",
  companies: msg.run.companies,
  findings: msg.digest.findings,
  analyst_note: msg.digest.analyst_note,
  coverage_count: msg.digest.coverage_count,
  gate_passed: true,
  gate_failures: [],
  email_sent: true,
  email_sent_at: nowIso,
  raw_ai_output:
    msg.ai && msg.ai.object && typeof msg.ai.object === "object" ? msg.ai.object : {},
  created_at: existing.created_at || nowIso,
  updated_at: nowIso
};

msg.record = patchTarget;
msg.patchObjectId = existingId;
msg.patchOps = Object.entries(patchTarget).map(([key, value]) => ({
  op: "set",
  path: "/" + key,
  value
}));

return msg;
```

### 6.12 `prepFailedRecord`
```javascript
const nowIso = new Date().toISOString();
const existing = msg.existingReport || {};
const existingId = existing.id || existing._id || "";
const err = msg.error || {};

if (!existingId) {
  throw new Error("upsertFailedReport requires an existing record id in msg.existingReport.id");
}

let errMessage = "unknown_error";
if (typeof err === "string") errMessage = err;
else if (err && typeof err.message === "string") errMessage = err.message;
else {
  try {
    errMessage = JSON.stringify(err);
  } catch (_e) {
    errMessage = "unserializable_error";
  }
}

const failures = Array.isArray(msg.gateFailures) ? msg.gateFailures.slice(0, 10) : [];
failures.push("runtime_error:" + String(errMessage).slice(0, 180));

const patchTarget = {
  run_key: (msg.run && msg.run.run_key) || "unknown:" + nowIso,
  report_date: (msg.run && msg.run.report_date) || nowIso.slice(0, 10),
  status: "failed",
  companies: (msg.run && msg.run.companies) || [],
  findings: (msg.digest && msg.digest.findings) || [],
  analyst_note: (msg.digest && msg.digest.analyst_note) || "",
  coverage_count:
    (msg.digest && Number(msg.digest.coverage_count)) || 0,
  gate_passed: false,
  gate_failures: failures,
  email_sent: false,
  raw_ai_output:
    msg.ai && msg.ai.object && typeof msg.ai.object === "object" ? msg.ai.object : {},
  created_at: existing.created_at || nowIso,
  updated_at: nowIso
};

msg.record = patchTarget;
msg.patchObjectId = existingId;
msg.patchOps = Object.entries(patchTarget).map(([key, value]) => ({
  op: "set",
  path: "/" + key,
  value
}));

return msg;
```

### 6.13 Function Editor Tab Placement (`On Start` / `On Message` / `On Stop`)
Use this placement for every function in this flow:

| Function node | On Start | On Message | On Stop |
| --- | --- | --- | --- |
| `initRunContext` | leave blank | paste script | leave blank |
| `normalizeExistingReport` | leave blank | paste script | leave blank |
| `buildOpenRouterRequest` | leave blank | paste script | leave blank |
| `normalizeToolResult` | leave blank | paste script | leave blank |
| `normalizeDigest` | leave blank | paste script | leave blank |
| `validateDigest` | leave blank | paste script | leave blank |
| `prepSkippedRecord` | leave blank | paste script | leave blank |
| `prepGatedRecord` | leave blank | paste script | leave blank |
| `prepPreSendRecord` | leave blank | paste script | leave blank |
| `buildHtmlEmail` | leave blank | paste script | leave blank |
| `prepSentRecord` | leave blank | paste script | leave blank |
| `prepFailedRecord` | leave blank | paste script | leave blank |

Why:
1. These functions are pure per-message transforms and do not require startup initialization.
2. They do not open long-lived resources (timers/connections) that require shutdown cleanup.
3. Keeping all logic in `On Message` reduces hidden state and makes behavior easier to debug during the demo.

Setup tab defaults for this v3:
1. `Outputs = 1` for every function node.
2. `Timeout = 5` seconds for every function node (guardrail against accidental infinite synchronous loops).
3. `Modules = none` for every function node.
4. Note: timeout applies to synchronous code paths.

When to use other tabs (not needed in this v3):
1. `On Start`: initialize context/shared state, preload constants, or async startup prep before processing messages.
2. `On Stop`: clean up external resources or custom listeners if you create them.

## 7. AI Generate + Tool Config

### AI Generate
1. Route: `intel-analyst-route`
2. Output property: `msg.ai`
3. Mode: object generation with schema
4. Tools: `search_competitor_news`
5. Max steps: `8`
6. Timeout: set explicit value (for example 90s)

Exact field mapping for the current `Edit Generate node` UI:
1. `General > Name`: `generateDigest`
2. `General > Config`: `marty-mccoy` (or your active config)
3. `General > AI Route`: `intel-analyst-route`
4. `General > Input`: `msg.run`
5. `General > Tools`: select `search_competitor_news` (must not be `None`)
6. `General > Timeout (ms)`: `90000`
7. `General > Output`: `msg.ai`
8. `General > Response`: keep default `msg._response`
9. `Retry` tab: keep defaults
10. `Source` tab: keep defaults (`Parallelism None` unless you intentionally run this node in a Source context)
11. Tools panel details (after selecting `Selected Tool Nodes`):
- select the `AI Tool` node with Tool ID `search_competitor_news` in the list
- set `Max steps` to `8`
- keep `Enable dynamic tool filtering` unchecked for v3

If the Selected Tool Nodes list is empty:
1. Ensure an `AI Tool` node exists in this same flow/tab.
2. Open the `AI Tool` node and set Tool ID exactly: `search_competitor_news` (unique).
3. Ensure the tool path ends at `AI Tool Response`.
4. Click `Done` on the tool node, then reopen the Generate node.
5. Re-select `Selected Tool Nodes`; the tool should now appear.

Important compatibility note:
1. `normalizeDigest` reads from `msg.ai.object`, so do not leave Output as `msg.payload` unless you also change `normalizeDigest`.

### System prompt
Use the tool once per company in this list: `Retool, Bubble, n8n, OutSystems, Zapier`.
Only use tool evidence. Do not invent claims.
Return exactly one finding per company.
If no substantive update for a company, set `impact_level` to `none` and explain briefly.
Use a valid `source_url` from tool evidence.

### Output schema (DigestSchema)
Require:
1. `report_date` string
2. `analyst_note` string
3. `findings` array (exactly 5 items)
4. each finding has `company`, `headline`, `change_type`, `impact_level`, `summary`, `source_url`

## 8. AI Tool: `search_competitor_news`
1. Tool input schema:
- `company` string
- `window_hours` integer
2. `Function: buildOpenRouterRequest` builds the OpenRouter payload from `msg.payload` tool args.
3. Build OpenRouter request:
- `POST /chat/completions`
- `model: perplexity/sonar-pro`
- prompt requests top recent updates with URLs
- optional `tools: [{"type":"openrouter:web_search","parameters":{"engine":"exa","max_results":5,"max_total_results":5}}]`
4. `HTTP POST` via `openrouter` connection
5. `Function: normalizeToolResult` maps response to a stable object containing:
- `company`
- `raw_text` (`choices[0].message.content`)
- `citations` (from `choices[0].message.annotations` URL citations when present)
- `has_data` boolean
6. Return `msg.payload` via `AI Tool Response`

### 8.1 Exact `AI Tool` node UI settings
General tab:
1. `Name`: `search_competitor_news`
2. `Tool ID`: `search_competitor_news` (must exactly match what AI Generate selects)
3. `Description`: `Search recent competitor updates and return evidence with source URLs.`
4. `Schema` mode: `Editor`
5. `Schema` value (paste exactly):
```json
{
  "type": "object",
  "properties": {
    "company": {
      "type": "string",
      "minLength": 1,
      "description": "Competitor company name to research."
    },
    "window_hours": {
      "type": "integer",
      "minimum": 1,
      "maximum": 168,
      "description": "Lookback window in hours."
    }
  },
  "required": ["company", "window_hours"],
  "additionalProperties": false
}
```

`AI Tool Response` node settings:
1. `Name`: `toolResponse_search_competitor_news`
2. `Output`: `msg.payload` (default; matches `normalizeToolResult`)

### 8.2 Wiring semantics (important)
1. `AI Tool` node is a tool-entry node and has only a right connector.
2. `AI Tool Response` node is a tool-exit node and has only a left connector.
3. Tool branch wire chain should be:
- `AI Tool (search_competitor_news)` -> `Function: buildOpenRouterRequest` -> `HTTP POST (OpenRouter)` -> `Function: normalizeToolResult` -> `AI Tool Response`
4. Do not wire `AI Generate` directly into the tool node.
5. Do not wire anything after `AI Tool Response`.
6. `AI Generate` calls selected tool nodes internally at runtime when the model decides to use them.

### 8.3 HTTP POST node settings (exact UI mapping)

#### A) `HTTP POST (OpenRouter)` node
General tab:
1. `Name`: `postOpenRouter`
2. `Config`: `marty-mccoy` (or your active config)
3. `Connection`: `openrouter` (base URL `https://openrouter.ai/api/v1`)
4. `Path`:
- type dropdown: `string`
- value: `/chat/completions`
5. `Path Variables`: none
6. `Query`: none
7. `Content Type`:
- type dropdown: `string`
- value: `application/json`
8. `Input`: `msg.payload`
9. `Headers`: none required (connection provides Authorization)
10. `Keepalive`: unchecked
11. `Timeout (ms)`: `90000`
12. `Return`: `Auto`
13. `Output`: `msg.payload`
14. `Response`: `msg._response`

Retry tab:
1. keep defaults (no retries) for v3

Source tab:
1. keep defaults (`Parallelism None`)

#### B) `HTTP POST (SendGrid)` node
General tab:
1. `Name`: `postSendGrid`
2. `Config`: `marty-mccoy` (or your active config)
3. `Connection`: `sendgrid` (base URL `https://api.sendgrid.com`)
4. `Path`:
- type dropdown: `string`
- value: `/v3/mail/send`
5. `Path Variables`: none
6. `Query`: none
7. `Content Type`:
- type dropdown: `string`
- value: `application/json`
8. `Input`: `msg.payload`
9. `Headers`: none required (connection provides Authorization)
10. `Keepalive`: unchecked
11. `Timeout (ms)`: `90000`
12. `Return`: `Auto`
13. `Output`: `msg.payload`
14. `Response`: `msg._response`

Retry tab:
1. keep defaults (no retries) to avoid duplicate sends in test tenant

Source tab:
1. keep defaults (`Parallelism None`)

## 9. Idempotency and Status Rules
1. `run_key = report_date + ':competitor-intel'`
2. If existing record has `email_sent=true`, set `status=skipped`, exit no-send.
3. If gate fails, persist `status=gated`, `email_sent=false`, exit no-send.
4. Only one successful send per `run_key`.

## 10. Verification Plan
1. Manual run: use Agent `Manual Run` and verify one record created.
2. Idempotency: run twice same day, second run must skip send.
3. Gate test: force missing URLs, ensure `status=gated` and no email.
4. Success path: confirm SendGrid 2xx and record patched `email_sent=true`.
5. Schedule test: confirm cron `0 7 * * *` fires at 07:00 local tenant time.
6. Failure test: bad OpenRouter key should hit catch path and persist `status=failed`.

## 11. Debrief Script
“I built a Contextual-native single-flow agent pipeline. Claude orchestrates tool calls, and each retrieval call runs through OpenRouter using Perplexity Sonar Pro for web-grounded evidence. AI output is schema-validated in AI Generate object mode, then a deterministic quality gate enforces URL evidence and minimum coverage before delivery. I added local-date idempotency keyed by `run_key`, plus audit persistence in `competitor-report`. Credentials are managed in Connections, and email delivery uses Contextual HTTP POST with SendGrid.”

If you want, next step is I can convert this into a node-by-node build checklist you can execute in the UI in one pass.

## 12. Contextual Docs Consulted
1. Function node: `A JavaScript function to run against the messages being received by the node.`
- https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/function/function
2. Message Object behavior (`msg.payload`, custom properties, flow mutation).
- https://docs.contextual.io/documentation-and-resources/components-and-data/flows/message-object
3. AI Generate tool-calling flow and standardized output shape.
- https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-generate
4. AI Tool behavior (`msg.payload` contains tool parameters, original message context preserved).
- https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-tool
5. AI Tool Response behavior (Output property, objects stringified when returned).
- https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-tool-response
6. Function lifecycle tabs (`On Start`, `On Stop`) and timeout behavior (Node-RED Function node reference used for these tab semantics).
- https://nodered.org/docs/user-guide/writing-functions
7. Search Object node configuration (`Config`, `Type Id`, `Page Size`, `Output`, `Filter Mode`, Search/Filter/Order By statements).
- https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/object/search-object-type
8. HTTP POST node reference (base behavior; UI-mapped settings applied in this plan).
- https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/request/http-post
9. Patch Object node reference (input must be array of patch operations).
- https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/object/patch-object

## Execution Status Update — 2026-04-14 19:30 PT
- Agent provisioning complete in tenant UI.
- Agent ID: `daily-competitor-intel-v3-cron`.
- Runtime status after activation: `Running`.
- Observed platform nuance: cron agent detail UI did not expose a direct one-click manual run in this tenant; `Operations -> Agent Instances` remains empty until a scheduled or externally triggered execution occurs.

## 13. Runtime Remediation: `generateDigest` Input Contract (2026-04-14)

### Confirmed failure
`AI Generate` at node `generateDigest` fails with `ZodError invalid_union` indicating required request shape is missing. Runtime expects:
1. one of `prompt` or `messages`
2. `schema` when using structured object generation

### Remediation design
Insert a pre-AI function that builds a complete request object and route that object into `generateDigest`.

### Node change
1. Add `Function` node before `generateDigest`: `buildGenerateInput`
2. Wire: `... -> buildGenerateInput -> generateDigest -> ...`

### `buildGenerateInput` JavaScript
```javascript
const companies = (msg.run && Array.isArray(msg.run.companies))
  ? msg.run.companies
  : ["Retool", "Bubble", "n8n", "OutSystems", "Zapier"];

const reportDate = (msg.run && msg.run.report_date)
  ? msg.run.report_date
  : new Date().toISOString().slice(0, 10);

const windowHours =
  (msg.run && Number.isFinite(Number(msg.run.window_hours)) && Number(msg.run.window_hours) > 0)
    ? Math.floor(Number(msg.run.window_hours))
    : 24;

msg.aiInput = {
  messages: [
    {
      role: "system",
      content:
        "You are a competitive intelligence analyst. Use the available tool to gather evidence. " +
        "Do not invent facts. If evidence is weak or missing, mark impact_level as 'none'."
    },
    {
      role: "user",
      content:
        `Report date: ${reportDate}. ` +
        `Lookback window: ${windowHours} hours. ` +
        `Companies: ${companies.join(", ")}. ` +
        "Use the tool once per company, then return one finding per company with source_url values when available."
    }
  ],
  schema: {
    type: "object",
    additionalProperties: false,
    required: ["report_date", "findings", "analyst_note", "coverage_count"],
    properties: {
      report_date: {
        type: "string",
        minLength: 1
      },
      coverage_count: {
        type: "integer",
        minimum: 0,
        maximum: 5
      },
      analyst_note: {
        type: "string",
        minLength: 1,
        maxLength: 1000
      },
      findings: {
        type: "array",
        maxItems: 5,
        items: {
          type: "object",
          additionalProperties: false,
          required: [
            "company",
            "headline",
            "change_type",
            "impact_level",
            "summary",
            "source_url"
          ],
          properties: {
            company: {
              type: "string",
              minLength: 1,
              maxLength: 60
            },
            headline: {
              type: "string",
              minLength: 1,
              maxLength: 80
            },
            change_type: {
              type: "string",
              enum: [
                "product_update",
                "pricing",
                "funding",
                "partnership",
                "leadership",
                "none",
                "other"
              ]
            },
            impact_level: {
              type: "string",
              enum: ["high", "medium", "low", "none"]
            },
            summary: {
              type: "string",
              minLength: 1,
              maxLength: 300
            },
            source_url: {
              type: "string",
              maxLength: 500
            }
          }
        }
      }
    }
  }
};

return msg;
```

### `generateDigest` settings update
1. `Input`: `msg.aiInput`
2. Keep route/tools unchanged.
3. Keep output property aligned with downstream (`normalizeDigest` currently expects `msg.ai.object`).

### Exit criteria
1. No `generateDigest` Zod input-contract errors in logs.
2. Flow progresses past AI Generate to `validateDigest`.
3. Resume verification plan (Section 10).

## 14. Final Architecture Sync (2026-04-16)
Source of truth reviewed:
1. `SolutionAI` draft writeup provided by user.
2. Exported flow JSON: `/Users/martinmccoy/Downloads/flows (4).json`.

### 14.1 Confirmed implemented design
1. Runtime flow includes full AI-tool orchestration, deterministic idempotency, persistence, and dual-channel delivery.
2. Primary delivery is `postSendGrid`.
3. Fallback delivery path is `postZapierFallback` from catch-path error handling.
4. Persistence now supports both existing-record patch and first-run create:
- `Switch: persistModeMain` routes to `upsertPreSendReport` or `createCompetitorReport`.
- `Switch: persistModeFailed` routes to `upsertFailedReport` or `createFailedCompetitorReport`.
5. Tool pipeline is active and wired:
- `search_competitor_news -> buildOpenRouterRequest -> postOpenRouter -> normalizeToolResult -> toolResponse_search_competitor_news`.
6. Observability checkpoints are active:
- `logRunStart`, `logIdempotencySkip`, `logIdempotencyProceed`, `logAfterUpsertPreSendReport`, `logFlowErrors`.

### 14.2 Important implementation delta vs earlier plan
1. `generateDigest` is currently running from `msg.aiInput.messages` only (text-generation mode).
2. Structured schema-mode output is not currently the active strategy in this export.
3. `normalizeDigest` now performs defensive parsing from `msg.ai.text` when `msg.ai.object` is absent.
4. `normalizeToolResult` now parses JSON string HTTP bodies before extraction.
5. Fallback payload is explicitly constructed before SendGrid:
- `buildZapierFallbackPayload` stores canonical payload on `msg.zapierFallbackPayload`.
- Same payload is cached as `flow.set("zapierFallback:"+run_key, bundle)`.
- `prepZapierFallback` reads from caught message and flow cache deterministically.

### 14.3 Current operational status
1. Research/tool calls and AI synthesis are confirmed working (observed 200 responses + populated `logAfterGenerateDigest`).
2. Pre-send persistence is confirmed working (observed `upsert/create` success).
3. SendGrid is currently failing due account credit limit (`401 Maximum credits exceeded`), which is expected for fallback testing.
4. Zapier fallback branch is firing, but content-quality parity with the primary email payload is still the active stabilization target.

### 14.4 Next stabilization targets (remaining)
1. Ensure `logBeforeZapierFallback` shows the same digest content as the pre-send report (no placeholder rows when real findings exist).
2. Verify Zapier webhook writes a Google Doc in the target folder using the canonical fallback bundle.
3. Confirm final record semantics for SendGrid-failure runs:
- `status=failed` retained for primary-channel failure.
- delivery artifact still preserved via fallback route.
4. Run one end-to-end proof cycle and capture artifacts:
- agent log snippet,
- flow log snippet,
- `competitor-report` record,
- created Google Doc link.
