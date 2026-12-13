# AI Lead Intake, Qualification & Routing

This workflow captures inbound leads from multiple channels, converts each source into a lead contract, uses an OpenAI-compatible LLM to classify and qualify the enquiry, suppresses duplicates, stores the structured record, routes the lead by commercial priority, and prepares the relevant notifications, follow-up tasks, personalised response, and audit output.

The workflow is runnable using the manual demo path, while credential-dependent Gmail, Google Forms/Sheets, Airtable/PostgreSQL, Slack, ClickUp/Trello and email operations are represented by configured or code-based placeholders.

## What the workflow does

- Accepts leads from a Webhook, Gmail trigger, or Google Forms response Sheet.
- Normalises inconsistent source fields into one canonical lead schema.
- Validates minimum contact and enquiry data before invoking an LLM.
- Sends a constrained prompt to an OpenAI-compatible endpoint for:
  - intent classification;
  - qualification scoring;
  - buying-signal extraction;
  - recommended routing;
  - draft response generation.
- Validates the returned JSON rather than trusting free-form model output.
- Checks for an existing lead using normalised email/idempotency metadata.
- Stores new leads in an Airtable or PostgreSQL replacement point.
- Routes leads to priority sales, nurture, manual review, or non-sales handling.
- Prepares Slack alerts, ClickUp/Trello tasks, and personalised emails according to route.
- Captures a structured audit record and a failure-alert payload.

## Business value

Most businesses lose leads because enquiries arrive through fragmented channels, are assessed inconsistently, and sit unowned until someone manually notices them. This workflow creates a controlled lead operations layer:

- Faster first response and assignment for commercially important enquiries.
- Consistent qualification criteria across inboxes, forms and integrations.
- Less manual copying between email, spreadsheets, CRM-like stores and task systems.
- Duplicate suppression before downstream notifications and tasks are created.
- Structured lead data that can be measured, searched and reported on.
- Clear human-review routing where the model is uncertain or the enquiry is sensitive.
- Audit and error outputs that make failed or partial processing visible.

## How the flow works

1. **Lead ingestion**
   - `Manual Trigger (dev)` and `Set Demo Lead` provide a credential-free demonstration path.
   - `Webhook Lead Intake (prod)` accepts HTTP POST payloads.
   - `Gmail Trigger (placeholder)` is disabled until credentials and lead-specific filters are configured.
   - `Google Forms via Sheets (placeholder)` uses the response Sheet because Google Forms submissions are commonly exposed through Google Sheets.

2. **Canonical normalisation**
   - `Normalise Lead Contract` maps common field variations into stable fields such as `name`, `email`, `company`, `message`, `source_external_id`, and `marketing_consent`.
   - It also creates an idempotency key and rejects unusable email/message data.

3. **LLM qualification**
   - `Build Qualification Prompt` demands one strict JSON object with an intent, confidence, score, band, extracted signals, route, and safe draft response.
   - `Call Compatible LLM` points to `http://localhost:5001/completions` and sends `prompt` plus the `general` alias.
   - `Validate LLM Output` strips optional code fences, parses JSON, and validates enumerations and the 0–100 score range.

4. **Duplicate control and storage**
   - `Check Duplicate (demo)` represents an Airtable search or PostgreSQL query using normalised email and/or idempotency key.
   - Existing leads follow `Log Duplicate Outcome` and do not create another record, task or email.
   - New leads follow `Store Lead (demo)`, which should become an Airtable upsert or PostgreSQL `INSERT ... ON CONFLICT` operation.

5. **Qualification routing**
   - `sales_priority`: alert sales, create a follow-up task, and prepare a response.
   - `sales_nurture`: create a lower-priority task and prepare a response.
   - `manual_review`: alert the responsible team and create a review task; automatic email is withheld.
   - fallback (`non_sales` or `discard`): retain the classification but do not create sales work.

6. **Action execution and audit**
   - `Execute Actions (demo)` creates structured placeholder results for Slack, ClickUp/Trello and email.
   - `Build Audit Record` records the source, duplicate result, qualification, storage result, action results and final status.
   - Failures from the LLM, response validation, storage or action stage flow to `Prepare Failure Alert` and `Failure Alert Output (demo)`.

## Canonical lead contract

The normalised payload includes:

```json
{
  "lead_id": "lead_...",
  "source": "webhook|gmail|google_forms",
  "source_external_id": "...",
  "received_at": "ISO-8601 timestamp",
  "name": "...",
  "email": "...",
  "phone": "...",
  "company": "...",
  "job_title": "...",
  "message": "...",
  "marketing_consent": false,
  "metadata": {},
  "control": {
    "duplicate_key": "normalised email",
    "idempotency_key": "lead:<source>:<external-id>",
    "retry_policy": {}
  }
}
```

## Client-specific implementation requirements

| Area | Required client decision |
| --- | --- |
| Webhook | Authentication, signature verification, rate limits, accepted schema, CORS and response behaviour. |
| Gmail | Mailbox/label, sender or subject filters, attachment handling, HTML-to-text conversion and privacy controls. |
| Google Forms | Form questions, linked Sheet, column mapping, consent wording and access permissions. |
| LLM | Provider, endpoint, authentication, model, data residency, redaction, prompt/version control and response SLA. |
| Qualification | Ideal customer profile, disqualifiers, score weights, confidence thresholds and mandatory human-review rules. |
| Storage | Airtable base/table or PostgreSQL schema, unique constraints, retention, deletion and ownership model. |
| Slack | Workspace, channel, message format, mention/escalation rules and sensitive-data restrictions. |
| Tasks | ClickUp/Trello workspace, list/board, assignee mapping, due-date policy, priority mapping and links back to the lead. |
| Email | Sender identity, templates, reply mailbox, approval rules, unsubscribe/consent handling and deliverability controls. |
| Monitoring | Durable execution log, alert destination, replay procedure, dashboard/SLA and personal-data access controls. |

## Concurrency, idempotency and error handling

### Concurrency

Multiple trigger executions may run at the same time. A code-only duplicate check is not sufficient in production because two executions can both pass the check before either creates the record.

Use one of these controls:

- PostgreSQL unique constraints on `source + source_external_id` and, where appropriate, normalised email.
- Airtable automation with a deterministic idempotency field and an atomic/upsert-capable integration layer.
- A dedicated idempotency table acquired before any task, notification or email side effect.

### Retry policy

Retry transient failures only:

- network timeouts;
- HTTP `408` and `429`;
- provider `5xx` errors;
- temporary database connection failures.

Do not blindly retry validation failures, malformed LLM JSON, authentication errors, or other permanent `4xx` responses. Preserve the same idempotency key across retries.

### Partial failure

In production, Slack, task and email actions should record independent statuses. Use per-action idempotency keys such as:

- `<lead-id>:slack:priority-alert`
- `<lead-id>:task:initial-follow-up`
- `<lead-id>:email:first-response`

### Human control

Do not allow the LLM to autonomously commit pricing, contractual terms, delivery dates, regulated advice, or sensitive support decisions. Route those cases to review and use approved templates.

## Example data

- `examples/sample_webhook_input.json`
- `examples/sample_gmail_input.json`
- `examples/sample_google_forms_input.json`
- `examples/sample_qualified_output.json`
- `examples/sample_duplicate_output.json`

## Demo instructions

1. Import `ai-lead-intake-qualification-router.json` into n8n.
2. Confirm the local compatible LLM service is reachable at `http://localhost:5001/completions` and accepts `prompt` and `alias`.
3. Run `Manual Trigger (dev)`.
4. Inspect the output of `Build Audit Record`.
5. To test duplicate suppression, change the demo email to an address ending in `@duplicate.example`.
6. To test failures, set `simulate_failure_stage` to `storage` or `actions`.

The Gmail and Google Sheets triggers are disabled by default so the workflow imports without requiring those credentials.
