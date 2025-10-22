# AI-Powered Automation System (n8n)

This starter deploys an n8n automation stack with Postgres using Docker. Includes example workflows you can import:

- Webhook Echo (no credentials required)
- AI Decision Router (template; requires AI API key)

## Prerequisites

- Docker Desktop (Windows)
- PowerShell

## Setup

1. Copy `.env.example` to `.env` and update values (especially `N8N_ENCRYPTION_KEY`).
2. Start the stack:
```powershell
docker compose up -d
```
3. Open n8n at: `http://localhost:5678`
4. Complete the initial n8n setup wizard.

## Import example workflows

- In n8n UI: Workflows -> Import -> Upload file
- Import files from `workflows/`:
  - `webhook_echo.json` (works immediately)
  - `ai_decision_router.json` (configure credentials first)

## Configure credentials

- OpenAI (or Anthropic/Azure OpenAI): Settings -> Credentials -> New -> OpenAI
  - Set API Key via environment variable or direct input.
- Slack: Create a Bot token (xoxb-...). Add Slack credential in n8n.
- Gmail/Email: Use `SMTP` credential or `Gmail` OAuth.
- Notion: Create an internal integration and share the database with it.

## Example: AI Decision Router

Flow:
- Webhook receives JSON `{ "text": "..." }`.
- AI classifies intent (support vs sales vs other).
- Routes:
  - support -> Slack channel `#support`
  - sales -> Slack channel `#sales`
  - other -> email fallback

Import `workflows/ai_decision_router.json`, then:
- Set the `OpenAI` credential on the `OpenAI` node
- Set Slack credential on Slack nodes
- Set SMTP/Gmail on the Email node

## Data and persistence

- n8n configuration: Docker volume `n8n_data`
- Postgres data: Docker volume `n8n_postgres_data`

Back up by stopping the stack and snapshotting volumes or exporting workflows/credentials from n8n.

## Security notes

- Do not expose n8n directly to the internet without auth/reverse proxy.
- If you must expose, put it behind a reverse proxy with SSL and basic auth or SSO.
- Keep your `.env` out of version control.

## Troubleshooting

- Change port if 5678 is in use: update `N8N_PORT` and restart.
- View logs:
```powershell
docker compose logs -f n8n
```
- Reset admin password via n8n docs if locked out.

## Next steps

- Add your specific workflows and integrations.
- Enable telemetry/monitoring if needed.
- Consider cloud n8n if you prefer managed hosting.
