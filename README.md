# Deterministic State Machine Engine (n8n)

A fault-tolerant n8n workflow export demonstrating how to orchestrate deterministic lead routing across fragile APIs.

## Concept
In visual automation tools, the "happy path" fails when an upstream provider changes their payload schema or when an API times out. This state machine explicitly designs for the failure path.

## Key Features
- **Strict Webhook Reception:** Webhooks are treated as untrusted inputs.
- **Fail-Safe Branching:** Malformed payloads are routed to a Slack alerting channel instead of crashing the workflow.
- **OpenAI State Qualifier:** The workflow offloads text analysis to an LLM, requesting a strictly formatted JSON output before proceeding to the CRM sync.

## Usage
You can import `n8n-workflow.json` directly into your n8n instance to view the architecture visually.

*Engineered by Fathan Faqih Ali.*
