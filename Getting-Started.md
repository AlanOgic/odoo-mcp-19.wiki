# Getting started

Set up the Odoo MCP Server in under 5 minutes.

## Prerequisites

Before you begin, ensure you have:

- [ ] Python 3.10 or higher
- [ ] An Odoo 19+ instance with API access
- [ ] An API key from your Odoo user preferences

## Step 1: Install the package

Choose one installation method:

**From PyPI (recommended)**
```bash
pip install odoo-mcp-19
```

**From source**
```bash
git clone https://github.com/AlanOgic/odoo-mcp-19.git
cd odoo-mcp-19
pip install -e .
```

**Verify installation**
```bash
odoo-mcp-19 --help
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

## Step 4: Add to Claude Desktop

Edit your Claude Desktop configuration:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "odoo": {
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

## Step 5: Verify connection

Ask Claude:

> "List the first 5 partners in Odoo"

Claude should use `execute_method` to query `res.partner` and return results.

## Docker setup

If you prefer Docker:

**Build the image**
```bash
docker build -t odoo-mcp-19 .
```

**Configure Claude Desktop**
```json
{
  "mcpServers": {
    "odoo": {
      "command": "/path/to/odoo-mcp-19/run-docker.sh",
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

## Next steps

- [[Tools]] - Learn the 3 available tools
- [[Resources]] - Discover models and schemas
- [[ORM Methods]] - Master the query methods
