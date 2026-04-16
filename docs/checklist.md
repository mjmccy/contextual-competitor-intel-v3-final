Create `openrouter` connection.

Set base URL `https://openrouter.ai/api/v1`.

Set auth type `Bearer` token.

Save/test connection.

Create `sendgrid` connection.

Set base URL `https://api.sendgrid.com`.

Set auth type `Bearer` token.

Save/test connection.

Create AI Route `intel-analyst-route`.

Pick a Claude model from tenant UI as primary.

Pick a second available model as fallback.

Save route.

Create Object Type `competitor-report`.

Set Object Type values:
- `ID`: `competitor-report`
- `Name`: `Competitor Report`
- `Type`: `Data`
- `Description`: `Stores one daily competitive-intel run, including findings, quality-gate outcome, and email delivery state for audit and replay safety.`
- `Audit Trail`: `Enabled`
- `Record Versioning`: `Enabled`

Paste this schema directly into the Object Type Schema editor:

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

Add fields with explicit `type` and `description`:
- `id` — `string` — `Auto-generated record identifier (primary key).`
- `run_key` — `string` — `Deterministic idempotency key in format YYYY-MM-DD:competitor-intel.`
- `report_date` — `string` — `Local run date in format YYYY-MM-DD.`
- `status` — `string` — `Current run state (running/completed/skipped/gated/failed/completed_pre_send).`
- `companies` — `array` — `Company list targeted for this run (expected 5 names).`
- `findings` — `array` — `Final structured findings array returned by AI Generate.`
- `analyst_note` — `string` — `Cross-company synthesis note included in report output.`
- `coverage_count` — `integer` — `Count of substantive findings (impact_level != none).`
- `gate_passed` — `boolean` — `Whether deterministic quality checks passed.`
- `gate_failures` — `array` — `Failure reasons produced by the quality gate.`
- `email_sent` — `boolean` — `Whether delivery succeeded for this run key.`
- `email_sent_at` — `datetime` — `Timestamp when email delivery succeeded.`
- `raw_ai_output` — `object` — `Raw schema output payload from AI Generate for audit/debug.`
- `created_at` — `datetime` — `Record creation timestamp.`
- `updated_at` — `datetime` — `Last update timestamp for the record.`

Reason for these two toggles in this test:
- `Audit Trail Enabled`: strengthens enterprise-grade auditability and “who changed what” traceability for debrief.
- `Record Versioning Enabled`: gives rollback safety if a run or patch writes incorrect data during testing/demo.

Make sure `run_key` is queryable/indexed.

Save Object Type.

Create flow `daily-competitor-intel-v3`.

Set flow values:
- `ID`: `daily-competitor-intel-v3`
- `Type`: `Event-to-Flow`
- `Description`: `Runs the full daily competitor-intel pipeline end-to-end as a scheduled event flow, including AI tool orchestration, deterministic quality gate, persistence, and email delivery.`

Create these exact nodes (authoritative inventory):
- `Node 1` — `Event Start` — name `eventStartDaily`
- `Node 2` — `Function` — name `initRunContext`
- `Node 3` — `Search Object` — name `searchReportByRunKey`
- `Node 4` — `Function` — name `normalizeExistingReport`
- `Node 5` — `Switch` — name `Switch: idempotency`
- `Node 6` — `Function` — name `prepSkippedRecord`
- `Node 7` — `Records Upsert/Patch` — name `upsertSkippedReport`
- `Node 8` — `AI Generate` — name `generateDigest`
- `Node 9` — `Function` — name `normalizeDigest`
- `Node 10` — `Function` — name `validateDigest`
- `Node 11` — `Switch` — name `Switch: gatePassed`
- `Node 12` — `Function` — name `prepGatedRecord`
- `Node 13` — `Records Upsert/Patch` — name `upsertGatedReport`
- `Node 14` — `Function` — name `prepPreSendRecord`
- `Node 15` — `Records Upsert/Patch` — name `upsertPreSendReport`
- `Node 16` — `Function` — name `buildHtmlEmail`
- `Node 17` — `HTTP POST` — name `postSendGrid`
- `Node 18` — `Function` — name `prepSentRecord`
- `Node 19` — `Records Upsert/Patch` — name `upsertSentReport`
- `Node 20` — `Event End` — name `eventEndDaily`
- `Node 21` — `Catch` — name `catchAllErrors`
- `Node 22` — `Log Tap` — name `logFlowErrors`
- `Node 23` — `Function` — name `prepFailedRecord`
- `Node 24` — `Records Upsert/Patch` — name `upsertFailedReport`
- `Node 25` — `Event Error` — name `eventErrorDaily`
- `Node 26` — `AI Tool` — name `search_competitor_news`
- `Node 27` — `Function` — name `buildOpenRouterRequest`
- `Node 28` — `HTTP POST` — name `postOpenRouter`
- `Node 29` — `Function` — name `normalizeToolResult`
- `Node 30` — `AI Tool Response` — name `toolResponse_search_competitor_news`

Wire by node number:
- Main: `1 -> 2 -> 3 -> 4 -> 5`
- Skip: `5(output 1) -> 6 -> 7 -> 20`
- AI execution: `5(output 2) -> 8 -> 9 -> 10 -> 11`
- Gate fail: `11(output 2) -> 12 -> 13 -> 20`
- Gate pass: `11(output 1) -> 14 -> 15 -> 16 -> 17 -> 18 -> 19 -> 20`
- Tool loop branch: `26 -> 27 -> 28 -> 29 -> 30`
- Error branch: `21 -> 22 -> 23 -> 24 -> 25`

Notation rule for this checklist:
- Any line starting with `Node` means “create a node on canvas.”
- Lines starting with `General >`, `Retry >`, `Source >` are configuration details inside a node.

Add `Event Start` node as the entry point.

Add `Event End` and `Event Error` nodes.

Connect `Event Start` into `Function: initRunContext`.

In `initRunContext`, compute local `report_date` (not UTC), set `run_key = <date>:competitor-intel`, set company list and `window_hours=24`.

Add `Records Search` on `competitor-report` by `run_key`.

Configure that Search node exactly:
- `Name`: `searchReportByRunKey`
- `General > Config`: select your flow config
- `General > Type Id source`: `type`
- `General > Type Id`: `competitor-report`
- `General > Page Size`: `1`
- `General > Output`: `msg.searchResults`
- `General > Filter Mode`: `AND`
- `General > Search`: add one row
- `General > Search row LEFT box (object path)`: `run_key`
- `General > Search row MIDDLE dropdown (source)`: `msg.`
- `General > Search row RIGHT box (path)`: `run.run_key`
- If your UI expects a full path in the right box, use `msg.run.run_key` instead.
- `General > Filter`: no rows
- `General > Order By`: add one row
- `General > Order By row LEFT box (object path)`: `updated_at`
- `General > Order By row RIGHT box (sort)`: `desc`
- If sort is shown as a dropdown in your tenant, choose `desc`.
- `Source > Unfold all pages to source`: unchecked
- `Source > Parallelism`: `None`

If your UI labels differ slightly, keep the same semantic values above.

Add `Function: normalizeExistingReport`.

Add `Switch: already_sent?`.

Configure `Switch: idempotency` exactly to match the current UI:
- `Name`: `Switch: idempotency`
- `Property` left dropdown: `msg.`
- `Property` path box: `alreadySent`
- Rule row 1:
  - operator: `==`
  - value type dropdown: `expression`
  - value: `true`
  - output: `-> 1` (skip path)
- Rule row 2:
  - operator: `otherwise`
  - output: `-> 2` (continue execution)
- Wiring:
  - output 1 -> `prepSkippedRecord`
  - output 2 -> AI execution branch

Build `already_sent=true` branch.

Add `Function: prepSkippedRecord`.

Configure `Patch Object` node `upsertSkippedReport` exactly:
- `General > Name`: `upsertSkippedReport`
- `General > Config`: `marty-mccoy` (or your active config)
- `General > Type Id` source: `type`
- `General > Type Id` value: `competitor-report`
- `General > Object Id` source: `msg.`
- `General > Object Id` path: `patchObjectId`
- `General > Input` source: `msg.`
- `General > Input` path: `patchOps`
- `General > Concurrency control`: unchecked
- `General > Output`: `msg.payload`
- `General > Response`: `msg._response`
- `Source` tab: defaults (`Parallelism None`, `Unfold all pages to source` unchecked)

Note for this node:
- Patch node expects an array of patch operations, not a full object.
- `prepSkippedRecord` now provides:
  - `msg.patchObjectId` (record id to patch)
  - `msg.patchOps` (array of `{op,path,value}` records)

Route to `Event End`.

Build `not sent` execution branch.

Add `AI Generate` using route `intel-analyst-route`.

Configure `AI Generate` exactly to match the current UI:
- `General > Name`: `generateDigest`
- `General > Config`: `marty-mccoy` (or your active config)
- `General > AI Route`: `intel-analyst-route`
- `General > Input`: `msg.run`
- `General > Tools`: `search_competitor_news` (not `None`)
- In the Tools panel after selecting `Selected Tool Nodes`:
  - select `search_competitor_news`
  - set `Max steps` = `8`
  - leave `Enable dynamic tool filtering` unchecked
- `General > Timeout (ms)`: `90000`
- `General > Output`: `msg.ai`
- `General > Response`: `msg._response` (leave default)
- `Retry` tab: keep defaults
- `Source` tab: keep defaults (`Parallelism None`)

If the Selected Tool Nodes list is empty:
- confirm an `AI Tool` node exists in the same flow
- open that tool and set Tool ID to `search_competitor_news`
- make sure the tool branch ends in `AI Tool Response`
- click `Done` on tool config, reopen Generate node, then select it

Enable structured output with Digest JSON schema.

Add tool `search_competitor_news`.

Set max tool steps (for example 8) and timeout.

Add `AI Tool` node `search_competitor_news`.

Configure `AI Tool` node exactly:
- `General > Name`: `search_competitor_news`
- `General > Tool ID`: `search_competitor_news`
- `General > Description`: `Search recent competitor updates and return evidence with source URLs.`
- `General > Schema mode`: `Editor`
- `General > Schema`: paste this JSON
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

Add `Function: buildOpenRouterRequest` to build OpenRouter request body from tool input.

Call `POST /chat/completions` on OpenRouter.

Set model to `perplexity/sonar-pro`.

Optionally add OpenRouter web-search tool payload (`openrouter:web_search` with `engine=exa`).

Add Contextual `HTTP POST` via `openrouter` connection.

Configure `HTTP POST (OpenRouter)` exactly:
- `General > Name`: `postOpenRouter`
- `General > Config`: `marty-mccoy` (or your active config)
- `General > Connection`: `openrouter`
- `General > Path` type dropdown: `string`
- `General > Path` value: `/chat/completions`
- `General > Path Variables`: none
- `General > Query`: none
- `General > Content Type` type: `string`
- `General > Content Type` value: `application/json`
- `General > Input`: `msg.payload`
- `General > Headers`: none required
- `General > Keepalive`: unchecked
- `General > Timeout (ms)`: `90000`
- `General > Return`: `Auto`
- `General > Output`: `msg.payload`
- `General > Response`: `msg._response`
- `Retry` tab: defaults (no retries)
- `Source` tab: defaults (`Parallelism None`)

Add `Function: normalizeToolResult` to include `company`, evidence text, and citations/URLs.

Return result with `AI Tool Response`.

Configure `AI Tool Response` node:
- `Name`: `toolResponse_search_competitor_news`
- `Output`: `msg.payload`

Wire the tool branch exactly in this order:
- `AI Tool (search_competitor_news)` -> `buildOpenRouterRequest` -> `HTTP POST (OpenRouter)` -> `normalizeToolResult` -> `AI Tool Response`

Wiring note:
- `AI Tool` has only a right connector (branch entry).
- `AI Tool Response` has only a left connector (branch exit).
- `AI Generate` does not wire directly into the tool node; it invokes selected tool nodes internally.

After `AI Generate`, add `Function: normalizeDigest`.

Add `Function: validateDigest`.

Validate: all 5 companies represented, at least 2 substantive findings, valid URLs, analyst note length.

Compute deterministic `coverage_count` in code (not model-provided).

Add `Switch: gatePassed`.

Configure `Switch: gatePassed` exactly to match the current UI:
- `Name`: `Switch: gatePassed`
- `Property` left dropdown: `msg.`
- `Property` path box: `gatePassed`
- Rule row 1:
  - operator: `==`
  - value type dropdown: `expression`
  - value: `true`
  - output: `-> 1` (gate pass)
- Rule row 2:
  - operator: `otherwise`
  - output: `-> 2` (gate fail)
- Wiring:
  - output 1 -> `prepPreSendRecord`
  - output 2 -> `prepGatedRecord`

Use `expression` + `true` because your tenant value-type menu does not include boolean.

Build gate-fail branch.

Add `Function: prepGatedRecord`.

Configure `Patch Object` node `upsertGatedReport` exactly:
- `General > Name`: `upsertGatedReport`
- `General > Config`: `marty-mccoy` (or your active config)
- `General > Type Id` source: `type`
- `General > Type Id` value: `competitor-report`
- `General > Object Id` source: `msg.`
- `General > Object Id` path: `patchObjectId`
- `General > Input` source: `msg.`
- `General > Input` path: `patchOps`
- `General > Concurrency control`: unchecked
- `General > Output`: `msg.payload`
- `General > Response`: `msg._response`
- `Source` tab: defaults (`Parallelism None`, `Unfold all pages to source` unchecked)

Note for this node:
- `prepGatedRecord` now provides:
  - `msg.patchObjectId` (record id to patch)
  - `msg.patchOps` (array of `{op,path,value}` records)

Exit to `Event End` without sending email.

Build gate-pass branch.

Add `Function: prepPreSendRecord`.

Configure `Patch Object` node `upsertPreSendReport` exactly:
- `General > Name`: `upsertPreSendReport`
- `General > Config`: `marty-mccoy` (or your active config)
- `General > Type Id` source: `type`
- `General > Type Id` value: `competitor-report`
- `General > Object Id` source: `msg.`
- `General > Object Id` path: `patchObjectId`
- `General > Input` source: `msg.`
- `General > Input` path: `patchOps`
- `General > Concurrency control`: unchecked
- `General > Output`: `msg.payload`
- `General > Response`: `msg._response`
- `Source` tab: defaults (`Parallelism None`, `Unfold all pages to source` unchecked)

Note for this node:
- `prepPreSendRecord` now provides:
  - `msg.patchObjectId` (record id to patch)
  - `msg.patchOps` (array of `{op,path,value}` records)

Add `Function: buildHtmlEmail`.

Escape/sanitize all model text before HTML output.

Add Contextual `HTTP POST` to SendGrid via `sendgrid` connection.

Configure `HTTP POST (SendGrid)` exactly:
- `General > Name`: `postSendGrid`
- `General > Config`: `marty-mccoy` (or your active config)
- `General > Connection`: `sendgrid`
- `General > Path` type dropdown: `string`
- `General > Path` value: `/v3/mail/send`
- `General > Path Variables`: none
- `General > Query`: none
- `General > Content Type` type: `string`
- `General > Content Type` value: `application/json`
- `General > Input`: `msg.payload`
- `General > Headers`: none required
- `General > Keepalive`: unchecked
- `General > Timeout (ms)`: `90000`
- `General > Return`: `Auto`
- `General > Output`: `msg.payload`
- `General > Response`: `msg._response`
- `Retry` tab: defaults (no retries; avoids accidental duplicate email sends)
- `Source` tab: defaults (`Parallelism None`)

Add `Function: prepSentRecord`.

Configure `Patch Object` node `upsertSentReport` exactly:
- `General > Name`: `upsertSentReport`
- `General > Config`: `marty-mccoy` (or your active config)
- `General > Type Id` source: `type`
- `General > Type Id` value: `competitor-report`
- `General > Object Id` source: `msg.`
- `General > Object Id` path: `patchObjectId`
- `General > Input` source: `msg.`
- `General > Input` path: `patchOps`
- `General > Concurrency control`: unchecked
- `General > Output`: `msg.payload`
- `General > Response`: `msg._response`
- `Source` tab: defaults (`Parallelism None`, `Unfold all pages to source` unchecked)

Note for this node:
- `prepSentRecord` now provides:
  - `msg.patchObjectId` (record id to patch)
  - `msg.patchOps` (array of `{op,path,value}` records)

Exit to `Event End`.

Add global `Catch` path.

Configure `Catch` node `catchAllErrors` exactly:
- `General > Name`: `catchAllErrors`
- `General > Catch from` (scope mode): `selected nodes`
- `General > Selected nodes`: include exactly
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
- `General > Uncaught errors only`: unchecked
- `Source` tab (if present): defaults (`Parallelism None`, `Unfold all pages to source` unchecked)

Why this setting:
- scope is limited to the main/tool branches so errors inside the error branch itself do not recursively retrigger this catch path.

Configure `Log Tap` node `logFlowErrors` exactly:
- `General > Name`: `logFlowErrors`
- `General > Output` source: `msg.`
- `General > Output` path: `error`
- `General > Log Level`: `error`
- `General > Send to Console`: checked
- `General > Send to Sidebar`: checked

Why this setting:
- keeps error-branch logs at correct severity and logs the catch payload (`msg.error`) directly.

Add `Function: prepFailedRecord`.

Configure `Patch Object` node `upsertFailedReport` exactly:
- `General > Name`: `upsertFailedReport`
- `General > Config`: `marty-mccoy` (or your active config)
- `General > Type Id` source: `type`
- `General > Type Id` value: `competitor-report`
- `General > Object Id` source: `msg.`
- `General > Object Id` path: `patchObjectId`
- `General > Input` source: `msg.`
- `General > Input` path: `patchOps`
- `General > Concurrency control`: unchecked
- `General > Output`: `msg.payload`
- `General > Response`: `msg._response`
- `Source` tab: defaults (`Parallelism None`, `Unfold all pages to source` unchecked)

Note for this node:
- `prepFailedRecord` now provides:
  - `msg.patchObjectId` (record id to patch)
  - `msg.patchOps` (array of `{op,path,value}` records)

Route error branch to `Event Error`.

Add Debug/Log taps at key points: trigger, idempotency decision, AI output, gate result, send result.

Save and deploy flow.

Create and deploy Agent for this flow:
- `Type`: `Cron to Flow` (Scheduled)
- `Schedule`: `0 7 * * *` (daily at 07:00 local tenant time)
- `Start node`: the `Event Start` node configured above
- If timezone field is available, set it to `America/Los_Angeles`
- If timezone is not available, verify scheduler timezone first; as of `2026-04-13`, 07:00 Los Angeles equals `14:00 UTC`

Use Agent `Manual Run` for ad hoc tests (instead of an HTTP endpoint).

Run manual test from Agent `Manual Run`.

Confirm one `competitor-report` record created.

Confirm email sent on gate pass.

Run idempotency test: manual run again same date.

Confirm skip path and no second email.

Run gate-fail test with mock bad payload (missing URLs).

Confirm `status=gated`, `email_sent=false`, and no email call.

Run failure test with temporary bad OpenRouter key.

Confirm Catch path logs and `status=failed`.

Validate email rendering in Gmail and Outlook.

Confirm all source links are clickable and safe.

Invite `ben.edwards@contextual.io` as Admin for walkthrough.


## Function Node JavaScript (Copy/Paste)
These are the same canonical scripts from v3_plan Section 6.

### Function editor tab settings (applies to every function below)
- `On Message`: paste the function JavaScript.
- `On Start`: leave empty.
- `On Stop`: leave empty.
- `Setup > Outputs`: `1`.
- `Setup > Timeout`: `5` seconds (recommended guardrail for accidental infinite synchronous loops).
- `Setup > Modules`: none required for this v3 flow.
- Timeout note: this guardrail applies to synchronous function code paths.

Use `On Start` only if you later add startup initialization/state, and `On Stop` only if you add timers/connections/listeners that need explicit cleanup.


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


## Contextual Docs Consulted (for JS behavior)
- Function node: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/function/function
- Message Object: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/message-object
- AI Generate: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-generate
- AI Tool: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-tool
- AI Tool Response: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/ai-gateway/ai-tool-response
- Function lifecycle tabs and timeout semantics: https://nodered.org/docs/user-guide/writing-functions
- Search Object node reference: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/object/search-object-type
- HTTP POST node reference: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/request/http-post
- Patch Object node reference: https://docs.contextual.io/documentation-and-resources/components-and-data/flows/node-reference/object/patch-object

## Historical Archive — Superseded by Final Sync
Keep this section as read-only history; operational truth is in `Final Sync Update — 2026-04-16`.

### Completion Snapshot — 2026-04-14 19:30 PT
- [x] Created Cron-to-Flow agent `daily-competitor-intel-v3-cron`.
- [x] Set schedule to `0 7 * * *`.
- [x] Set env vars (`REPORT_RECIPIENT`, `SENDER_EMAIL`, `REPORT_TIMEZONE`).
- [x] Started the agent (status observed: `Running`).
- [x] Immediate validation run path established (via temporary trigger + cron debug cadence during remediation).

### Runtime Debug Snapshot — 2026-04-14 21:15 PDT
- [x] Fixed catch-path log output to use string property (no longer logging `msg.error` object directly).
- [x] Captured readable root-cause logs from `generateDigest`.
- [x] Added `Function` node `buildGenerateInput` before `generateDigest` (later iterated to current `flows (4).json` prompt/tool strategy).
- [x] Set `generateDigest` input to `msg.aiInput`.
- [x] Kept tool path enabled and iterated through provider/schema constraints.
- [x] Cleared blocking Zod input-contract failures and progressed through full run path.

## Final Sync Update — 2026-04-16 (Based on `flows (4).json`)

### A. Core flow and orchestration
- [x] `eventStart_main -> initRunContext -> searchReportByRunKey -> normalizeExistingReport -> Switch: idempotency`.
- [x] Idempotency skip path persists and exits: `prepSkippedRecord -> upsertSkippedReport -> contextual-end`.
- [x] AI path is active: `buildGenerateInput -> generateDigest -> normalizeDigest -> validateDigest -> Switch: gatePassed`.
- [x] Tool path is active: `search_competitor_news -> buildOpenRouterRequest -> postOpenRouter -> normalizeToolResult -> toolResponse_search_competitor_news`.

### B. Persistence resiliency (create-or-patch)
- [x] Main persistence mode switch exists: `Switch: persistModeMain`.
- [x] Main patch path exists: `upsertPreSendReport`.
- [x] Main create path exists: `createCompetitorReport`.
- [x] Failed persistence mode switch exists: `Switch: persistModeFailed`.
- [x] Failed patch path exists: `upsertFailedReport`.
- [x] Failed create path exists: `createFailedCompetitorReport`.

### C. Delivery + fallback
- [x] Primary email path exists: `buildHtmlEmail -> buildZapierFallbackPayload -> postSendGrid`.
- [x] SendGrid failure is caught by `catchAllErrors`.
- [x] Fallback branch exists: `prepZapierFallback -> postZapierFallback`.
- [x] Fallback payload cache strategy exists (`msg.zapierFallbackPayload` + `flow.set("zapierFallback:"+run_key, ...)`).

### D. Logging and observability
- [x] Run checkpoint logs are in place: `logRunStart`, `logIdempotencySkip`, `logIdempotencyProceed`.
- [x] Pre-send persistence checkpoint exists: `logAfterUpsertPreSendReport`.
- [x] Catch-path error log exists: `logFlowErrors`.

### E. Verified from latest logs
- [x] OpenRouter tool HTTP calls returning `200`.
- [x] AI generation producing full finding set in `logAfterGenerateDigest`.
- [x] Pre-send report persistence returning `201`.
- [x] SendGrid currently fails with `401 Maximum credits exceeded` (expected account constraint, not flow wiring failure).

### F. Remaining tasks before final handoff
- [ ] Verify `logBeforeZapierFallback` contains real digest content (not placeholder/default rows).
- [ ] Validate `postZapierFallback` success response and payload shape in logs.
- [ ] Validate Zap -> Google Doc creation in designated folder and capture folder/doc URL.
- [ ] Confirm `competitor-report` final state for fallback run (`status`, `gate_*`, `email_sent` semantics).
- [ ] Revert test cron frequency to production schedule (`0 7 * * *`, `America/Los_Angeles`) after validation.
- [ ] Capture final demo evidence bundle:
  - [ ] one successful run trace (agent + flow logs),
  - [ ] one `competitor-report` record snapshot,
  - [ ] one delivered artifact (email or Zapier/Google Doc fallback),
  - [ ] concise architecture narrative for Ben.
