# Issue Tracker MCP Server

An MCP server project for exploring how tool design affects an LLM's ability to work with an issue tracker. The server exposes a REST API through two approaches, giving the model either fine-grained control over API fields or task-specific tools with predefined rules.

The supporting application includes a Fastify REST API, SQLite storage, Better Auth authentication, and a React interface.

## How it works

An MCP client discovers the server's tools and supplies arguments when calling one. The tool validates its inputs with Zod, calls the backend over HTTP, and returns the HTTP status, response data, and headers as text in an MCP response.

### API-based tools

`api-based-tools.js` exposes operations that closely mirror the REST endpoints. The caller chooses the fields allowed by each tool's schema.

For example, `issues-create` accepts a title and optional description, status, priority, assignee, and tag IDs. The caller decides which settings to send.

Available tools

- Issues — `issues-list`, `issues-create`, `issues-get`, `issues-update`, `issues-delete`
- Tags — `tags-list`, `tags-create`, `tags-delete`
- Users — `users-list`
- Authentication — `api-key-verify`
- Health — `health-status`, `health-ready`, `health-live`

### Jobs-based tools

`jobs-based-tools.js` exposes common tasks. The server supplies predefined settings so the caller has fewer fields to choose.

| Tool | Caller supplies | Server supplies |
| --- | --- | --- |
| `create-bug` | Title and description | High priority, initial status, bug tag |
| `create-feature-request` | Title and description | Low priority, initial status, feature tag |
| `update-ticket-status` | Issue ID and status | Update request containing only the status |

All three tools also require an API key. The creation tools currently use fixed tag IDs, 3 for bugs and 4 for features. Confirm those IDs match the database before using them.

### Choosing an approach

| | API-based | Jobs-based |
| --- | --- | --- |
| Parameter freedom | More fields within the schema | Inputs specific to the task |
| LLM decisions | More choices about field values | Fewer choices because defaults are fixed |
| Predictability | Depends on the caller's choices | More predictable when the task matches the defaults |
| Risk of confusion | Higher when business rules are implicit | Lower when tool purposes and defaults are clear |
| Output | HTTP status, data, headers | Same HTTP response format |

Use API-based tools for custom settings. Use jobs-based tools for repeatable tasks whose rules are known in advance.

## Project structure

```text
issue-tracker-mcp/
  main.js                 # Stdio MCP server, API-based tools and schema resource
  streamable.js           # Streamable HTTP MCP server, jobs-based tools
  api-based-tools.js      # Resource-oriented tool definitions
  jobs-based-tools.js     # Task-oriented tool definitions
backend/                  # Fastify API, authentication and SQLite
frontend/                 # React and Vite issue tracker UI
API.md                    # REST API reference
TESTING.md                # Application testing notes
```

## Getting started

Use a current Node.js release compatible with the dependencies (Node.js 22.12+ recommended) and npm.

### 1. Install dependencies

From the repository root

```bash
npm install
npm --prefix backend install
npm --prefix frontend install
npm --prefix issue-tracker-mcp install
```

### 2. Prepare the backend

```bash
cp backend/.env.template backend/.env
cp frontend/.env.template frontend/.env
```

Set a strong `BETTER_AUTH_SECRET` in `backend/.env`. The application expects SQLite at `backend/database.sqlite`, including the Better Auth, API key, and issue tracker tables.

The repository includes a development database. Back it up before making changes. Fresh database setup needs additional care because the migration runner executes individual statements and some migration files are empty. The Better Auth schema is in `backend/better-auth_migrations/`; the API key table must also be provisioned for the installed Better Auth plugin.

Optional sample data can be loaded with `npm --prefix backend run db:seed`. **Seeding deletes existing issue, tag, and user data.** Use it only with a disposable development database.

### 3. Start the application

```bash
npm run dev
```

The frontend runs at http://localhost:5173 and the backend at http://localhost:3000. Sign up through the UI and use **Copy API Key** to generate a key for authenticated tool calls. This invalidates previous keys for the user. Keep the key private.

### 4. Connect an MCP client

Choose the entry point for the transport and tool set you want to explore.

#### Stdio · API-based tools

Configure your MCP client to launch Node with the absolute path to `main.js`. For example, replace the path below with your checkout path

```json
{
  "mcpServers": {
    "issue-tracker": {
      "command": "node",
      "args": ["/absolute/path/to/issue-tracker-mcp/main.js"],
      "env": {
        "API_BASE_URL": "http://localhost:3000/api"
      }
    }
  }
}
```

This server also exposes the read-only `schema://database` resource, which reads the SQLite table definitions.

#### Streamable HTTP · Jobs-based tools

Start the HTTP server

```bash
API_BASE_URL=http://localhost:3000/api node issue-tracker-mcp/streamable.js
```

Connect an MCP client supporting Streamable HTTP to http://localhost:3100/mcp. The server creates a session during initialization.

Both tool sets accept `apiKey` for authenticated operations and send it to the backend as `x-api-key`. The default `API_BASE_URL` is `http://localhost:3000/api`.

## Try the tools

With the backend and MCP client connected, try asking

- API-based — “Create an issue titled Login fails with high priority.”
- Jobs-based — “Create a bug titled Login fails with the default bug settings.”

Inspect the tool arguments and response in your client to see which decisions the model made and which the server supplied.

## Implementation notes

- The MCP schemas and backend route validation use `not_started`, `in_progress`, and `done`. Migration 006 defines `open`, `in_progress`, `resolved`, and `closed` instead. The included database currently uses the former values. Align the schema and routes before applying migrations that change these values.
- The jobs-based tool defaults currently include `not_started`, so they also need alignment with the backend.
- The HTTP server is intended for local development. It disables DNS rebinding protection for Inspector compatibility. Review transport security before exposing it to a network.
- API responses are returned with their HTTP status even when the backend reports an error. A network failure returns status 0 and an error message.

## API and tests

See [API.md](API.md) for endpoint examples and [TESTING.md](TESTING.md) for test notes. The REST documentation may differ from current implementation details.

```bash
npm run build
npm run test
```

For single-run test suites

```bash
npm --prefix backend run test:run
npm --prefix frontend run test:run
```

## License

[Apache 2.0](LICENSE)
