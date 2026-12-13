# n8n Business Workflows

Collection of example n8n workflows for business automation use cases. Each one is designed as a connector-agnostic starting point that can be adapted for a specific client stack.

Every workflow includes:

- A `README.md` explaining what it does, how it works, implementation requirements, concurrency/error handling, and examples.
- An importable n8n workflow `.json` file.
- An `examples/` folder containing sample inputs and outputs.

## Current workflows

| Workflow | Business value | Import file |
| --- | --- | --- |
| `ai-lead-intake-qualification-router/` | Consolidates inbound leads from webhook, Gmail and Google Forms; applies structured AI qualification; suppresses duplicates; stores and routes leads; and prepares sales alerts, follow-up tasks and responses. Useful where fragmented intake and inconsistent triage cause slow response or lost opportunities. | `ai-lead-intake-qualification-router/ai-lead-intake-qualification-router.json` |
| `multi-channel-campaign-orchestrator/` | Converts one approved campaign definition into coordinated setup work across email, ads, CRM, and internal comms. Useful where campaign launches are slow because teams duplicate setup across tools. | `multi-channel-campaign-orchestrator/multi-channel-campaign-orchestrator.json` |
| `reports-weekly-status-local-llm/` | Generates a structured weekly leadership report from operational notes using a local LLM endpoint, with input guardrails, preview/audit checkpoints, failure-alert handling, optional approval placeholder, and email delivery. Useful where teams need consistent reporting without sending sensitive business context to third-party LLM APIs. | `reports-weekly-status-local-llm/reports-weekly-status-local-llm.json` |
| `churn-risk-alerts/` | Identifies customer accounts showing churn-risk signals across product usage, billing, CRM and support activity, then prepares a prioritised watchlist for the customer success team. | `churn-risk-alerts/churn-risk-alerts.json` | 
| `customer-support-digest` | It fetches ticket data, normalises it into a common structure, filters spam and low-signal records, prepares a privacy-aware LLM prompt, generates a Markdown digest, prepares the leadership notification payload, and captures an audit snapshot for review or durable storage. | `customer-support-digest/customer-support-digest.json` | 
| `incident-response-orchestrator` | Coordinates the first-response process for high-severity incidents across alert intake, ownership routing, enrichment, collaboration, ticketing, status-page handling, on-call notification, operational alerts, and post-incident documentation preparation. | `incident-response-orchestrator/incident-response-orchestrator.json` | 
| `invoice-collections-automation` | Automates daily overdue-invoice follow-up across customer reminders, account-owner visibility, escalation preparation, finance summary reporting and audit capture. | `invoice-collections-automation/invoice-collections-automation.json` | 
| `sales-pipeline-enrichment` | Enriches new leads or deals, scores them, and prepares routing actions for the correct sales motion. | `sales-pipeline-enrichment/sales-pipeline-enrichment.json` | 

## Using the workflows

1. Open your n8n instance.
2. Open the folder for the workflow you want to use.
3. Import the workflow JSON file into n8n.
4. Review the workflow-specific `README.md`.
5. Configure credentials and environment-specific settings in n8n, such as email, Slack, CRM, task management, database, or local/hosted LLM endpoints.
6. Run the workflow manually first, then enable any schedule, webhook, polling, or production trigger once configuration has been validated.

## Implementation stance

These workflows are templates so the business logic, control flow, and implementation notes are the value. Real deployments should replace placeholder Code nodes and static data with authenticated connectors, client-specific data sources, proper credentials, and production error handling.
