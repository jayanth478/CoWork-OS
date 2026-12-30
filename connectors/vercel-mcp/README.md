# Vercel MCP Connector (MVP)

This connector exposes read-only Vercel REST API (`https://api.vercel.com`) tools to CoWork OS over MCP stdio transport.

## Requirements

- `VERCEL_TOKEN` (required) — create a token from the [Vercel Access Tokens documentation](https://vercel.com/docs/rest-api#creating-an-access-token) or account token settings.

## Build & Run

```bash
cd connectors/vercel-mcp
npm install
npm run build
VERCEL_TOKEN=your_token npm start
```

## Tools

- `vercel.health` — Check connector health and authentication status (`GET /v2/user`).
- `vercel.list_projects` — List Vercel projects (`GET /v9/projects`). Optional: `limit`, `teamId`.
- `vercel.get_project` — Get a project by ID or name (`GET /v9/projects/:projectId`). Required: `projectId`. Optional: `teamId`.
- `vercel.list_deployments` — List deployments (`GET /v6/deployments`). Optional: `projectId`, `limit`, `teamId`.
- `vercel.get_deployment` — Get a deployment by ID (`GET /v13/deployments/:deploymentId`). Required: `deploymentId`. Optional: `teamId`.
