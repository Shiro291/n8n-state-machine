# n8n Resilient State Machine Architecture

A production-grade n8n architecture demonstrating how to decouple logic, natively handle API rate limits, and globally capture errors.

## Architecture Structure

Instead of a single brittle file, this repository is split into a 3-tier enterprise structure:

1. **`n8n-main-workflow.json`**: The entrypoint (Webhook). It validates the payload immediately. If malformed, it triggers a `Stop And Error` node. If valid, it delegates to a sub-workflow.
2. **`process-lead-subworkflow.json`**: The complex execution logic (OpenAI qualification and CRM sync). It is configured with n8n's native API resilience:
   - `retryOnFail`: true
   - `maxTries`: 3
   - `waitBetweenTries`: 5000 ms
3. **`error-catcher-workflow.json`**: Contains the **Error Trigger** node. Any failure in the main flow (payload validation, OOM, timeout) gets routed here globally, extracting the error context and sending a Slack alert.

## How to Deploy

1. Open your n8n instance.
2. Import **`error-catcher-workflow.json`** and save it. (Take note of its ID or Name).
3. Import **`process-lead-subworkflow.json`** and save it. (Take note of its ID or Name).
4. Import **`n8n-main-workflow.json`**.
5. Inside the Main Workflow:
   - Double click the **Execute Sub-workflow** node and select the `process-lead-subworkflow`.
   - Go to Workflow Settings (the gear icon), find **Error Workflow**, and select your `error-catcher-workflow`.
6. Save and activate the Main Workflow!
