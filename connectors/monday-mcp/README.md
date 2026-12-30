# monday.com MCP Connector (MVP)

This connector exposes read-only monday.com GraphQL API (`https://api.monday.com/v2`, `API-Version: 2024-01`) tools to CoWork OS over MCP stdio transport.

## Requirements

- `MONDAY_API_TOKEN` (required) — generate a personal API token from your monday.com account as described in the [monday.com API authentication docs](https://developer.monday.com/api-reference/docs/authentication).

## Build & Run

```bash
cd connectors/monday-mcp
npm install
npm run build
MONDAY_API_TOKEN=your_token npm start
```

## Tools

- `monday.health` — Check connector health and authentication status (`query { me { id name } }`).
- `monday.list_boards` — List monday.com boards (`id`, `name`, `state`, `board_kind`). Optional: `limit` (defaults to `50`).
- `monday.get_board` — Get a board by ID (`id`, `name`, `state`, `board_kind`). Required: `boardId`.
