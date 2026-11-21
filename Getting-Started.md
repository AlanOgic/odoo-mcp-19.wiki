# Getting started

Set up the Odoo MCP Server in under 5 minutes.

## Prerequisites

Before you begin, ensure you have:

- [ ] An Odoo 19+ instance with API access
- [ ] An API key from your Odoo user preferences
- [ ] Docker **or** Python 3.11+

## Step 1: Install

Choose one installation method:

### Option A: Docker (recommended)

Build the image from source:

```bash
git clone https://github.com/AlanOgic/odoo-mcp-19.git
cd odoo-mcp-19
docker build -t odoo-mcp-19:latest .
```

### Option B: pip (from GitHub)

```bash
pip install git+https://github.com/AlanOgic/odoo-mcp-19.git
```

### Option C: From source

```bash
git clone https://github.com/AlanOgic/odoo-mcp-19.git
cd odoo-mcp-19
pip install -e .
```

## Step 2: Get your Odoo API key

1. Log into your Odoo 19 instance
2. Go to **Preferences** (click your avatar → Preferences)
3. Navigate to **Account Security**
4. Click **New API Key**
5. Enter a description (e.g., "MCP Server")
6. Copy the generated key immediately - you won't see it again

## Step 3: Configure environment

Create a `.env` file in your working directory:

```env
ODOO_URL=https://your-instance.odoo.com
ODOO_DB=your-database
ODOO_USERNAME=your-username
ODOO_API_KEY=your-api-key
```

| Variable | Required | Description |
|----------|----------|-------------|
| `ODOO_URL` | Yes | Your Odoo server URL |
| `ODOO_DB` | Yes | Database name |
| `ODOO_USERNAME` | Yes | Login username |
| `ODOO_API_KEY` | Yes | API key from step 2 |
| `ODOO_TIMEOUT` | No | Request timeout in seconds (default: 30) |
| `ODOO_VERIFY_SSL` | No | SSL verification (default: true) |
| `MCP_TRANSPORT` | No | `stdio` (default) or `streamable-http` |
| `MCP_API_KEY` | HTTP only | Static Bearer token (required for HTTP unless `USERS_DB_PATH` is set) |
| `MCP_HOST` | No | HTTP bind address (default: `0.0.0.0`) |
| `MCP_PORT` | No | HTTP port (default: `8080`) |
| `MCP_SAFETY_MODE` | No | `permissive`, `strict` (default), or `locked` |
| `MCP_READ_ONLY` | No | `true` rejects every method that is not a known read (fail-closed) |
| `MCP_WRITE_ALLOWLIST` | No | Comma-separated `model.method` / `model.*` entries permitted as side effects |
| `MCP_VALIDATE_PAYLOADS` | No | `true` pre-flights write payloads against live `fields_get` |
| `MCP_VERBOSE` | No | Startup banner to stderr (default: `true`) |
| `USERS_DB_PATH` | No | Path to the CLORAG registry → enables multi-user mode |

> **Tip:** the interactive setup wizard generates `.env`, Docker commands, and a Claude
> Desktop config for you. Run `python -m odoo_mcp --setup` (from source) or
> `odoo-mcp-19 --setup` (from pip).

## Step 4: Add to Claude Desktop

Edit your Claude Desktop configuration:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

> **Server name:** register this server as `odoo19-mcp` (the name the `--setup` wizard
> generates). Skills installed alongside it (distributed separately) may refer to its
> tools under this name, so a different name can leave them unable to call the server's tools.

### Docker configuration

```json
{
  "mcpServers": {
    "odoo19-mcp": {
      "command": "docker",
      "args": ["run", "--rm", "-i",
        "-e", "ODOO_URL=https://your-instance.odoo.com",
        "-e", "ODOO_DB=your-database",
        "-e", "ODOO_USERNAME=your-username",
        "-e", "ODOO_API_KEY=your-api-key",
        "odoo-mcp-19:latest"
      ]
    }
  }
}
```

### pip configuration

```json
{
  "mcpServers": {
    "odoo19-mcp": {
      "command": "odoo-mcp-19",
      "env": {
        "ODOO_URL": "https://your-instance.odoo.com",
        "ODOO_DB": "your-database",
        "ODOO_USERNAME": "your-username",
        "ODOO_API_KEY": "your-api-key"
      }
    }
  }
}
```

Restart Claude Desktop after saving.

The server can be launched directly as `python -m odoo_mcp` (from source) or via the
`odoo-mcp-19` console entry point (from pip).

## HTTP transport

To run as a remote/multi-client HTTP server, set `MCP_TRANSPORT=streamable-http` and a
static Bearer token in `MCP_API_KEY`:

```bash
docker run -d -p 8080:8080 \
  -e ODOO_URL=https://your.odoo.com \
  -e ODOO_DB=mydb \
  -e ODOO_USERNAME=admin \
  -e ODOO_API_KEY=xxx \
  -e MCP_TRANSPORT=streamable-http \
  -e MCP_API_KEY=your-secret-token \
  odoo-mcp-19:latest
```

The MCP endpoint is at `http://localhost:8080/mcp`. The HTTP server **refuses to start**
unless `MCP_API_KEY` (or `USERS_DB_PATH`) is set. Claude Desktop config for HTTP:

```json
{
  "mcpServers": {
    "odoo19-mcp": {
      "type": "streamable-http",
      "url": "http://localhost:8080/mcp",
      "headers": { "Authorization": "Bearer your-secret-token" }
    }
  }
}
```

## Multi-user mode

For teams, set `USERS_DB_PATH` to the CLORAG registry (`users.db`) to serve many users from
one HTTP process. Each user authenticates with their own bearer key and acts as their **own**
Odoo account, with role-based safety. A call that arrives without a key is refused, never
served by the `.env` account; only a STDIO server started with `python -m odoo_mcp` (or
`odoo-mcp-19`) treats key-less calls as the operator. See the
[README's Multi-user section](https://github.com/AlanOgic/odoo-mcp-19#multi-user-mode) for
the full setup, crypto contract, and deployment overlay.

## Step 5: Verify connection

Ask Claude:

> "List the first 5 partners in Odoo"

Claude should use `execute_method` to query `res.partner` and return results.

## Troubleshooting

### "Connection refused" error

- Verify your `ODOO_URL` is correct and accessible
- Check if your Odoo instance allows API access
- Ensure no firewall blocks the connection

### "Invalid API key" error

- API keys expire - generate a new one if needed
- Verify the key was copied correctly (no extra spaces)
- Check the username matches the API key owner

### "Database not found" error

- Verify `ODOO_DB` matches exactly (case-sensitive)
- If using Odoo.com, the database name is usually your subdomain

## Option D: Connect to a remote server

If someone has already deployed the MCP server for you (see [[Deployment]]), configure Claude Desktop to connect via URL:

```json
{
  "mcpServers": {
    "odoo": {
      "type": "url",
      "url": "https://your-domain.com/mcp",
      "headers": {
        "Authorization": "Bearer your-mcp-api-key"
      }
    }
  }
}
```

No local installation required. The Bearer token is provided by your server administrator.

## Next steps

- [[Tools]] - Learn the 5 available tools
- [[Resources]] - Discover models and schemas
- [[ORM Methods]] - Master the query methods
- [[Deployment]] - Deploy as a production HTTP service
