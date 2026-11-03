# Campaign Claims Assistant

A fictional campaign demo for a FoneWorx discussion. Run with synthetic test evidence only. It does not issue rewards or connect to FoneWorx.

Open the browser chat. Try a clear synthetic receipt, resend that same sample, try the unreadable sample, and inspect it in Reviewer workspace. Switch to isiZulu and ask about status. A reviewer records a decision and reason. Use the same browser tab to retrieve the claim.

## Explain it in one minute

DeepSeek V4.1 Flash 1017 reads the receipt and proposes structured facts. Python applies published rules to those facts and records the outcome with the policy version. For chat, the model selects one of three allowlisted read operations. The server supplies rules, the current claim status, or next steps, then DeepSeek explains those facts. The application performs and constrains the actions. A reviewer can resolve exceptions. No reward action is available.

## Run locally

Install requirements with Python 3.12, set FIREWORKS_API_KEY and REVIEWER_TOKEN, and run python -m flask --app app run. SQLite is used unless DATABASE_URL is set. Set DEMO_ACCESS_TOKEN to control access to inference.

## Railway and PostgreSQL

Deploy this directory using its Dockerfile. Add PostgreSQL and set DATABASE_URL on the app to the database service's private connection URL. Set FIREWORKS_API_KEY, REVIEWER_TOKEN and DEMO_ACCESS_TOKEN as Railway service variables. Use high-entropy tokens. The /health endpoint checks database access. Keep keys outside GitHub.

DBeaver is a database client. To inspect Railway PostgreSQL with DBeaver, use an authorised database connection from your computer, typically the Railway database's TCP proxy endpoint if enabled and approved. Keep the app on the private connection. The claims table holds policy version and status. The events table records transitions.

Demo limits: one goal-oriented agent with constrained actions, one campaign, image-only extraction, session-scoped claim reads, and recent reviewer records. Before a live pilot, add verified customer identity, protected evidence storage and retention, stronger receipt validation, measured model evaluation and resilient queue processing.
