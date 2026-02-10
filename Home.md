```
   ____      __               __  _____________     _______
  / __ \____/ /___  ____     /  |/  / ____/ __ \   <  / __ \  __
 / / / / __  / __ \/ __ \   / /|_/ / /   / /_/ /   / / /_/ /_/ /_
/ /_/ / /_/ / /_/ / /_/ /  / /  / / /___/ ____/   / /\__, /_  __/
\____/\__,_/\____/\____/  /_/  /_/\____/_/       /_//____/ /_/
```

Connect Claude and AI assistants to Odoo 19+ via the Model Context Protocol (MCP).

## Quick navigation

| Section | Description |
|---------|-------------|
| [Getting Started](Getting-Started) | Install and configure in 5 minutes |
| [Tools](Tools) | The 4 available tools |
| [Resources](Resources) | 22 discovery resources |
| [ORM Methods](ORM-Methods) | 30 documented methods |
| [Module Knowledge](Module-Knowledge) | 13 modules with special methods |
| [AI Module](AI-Module) | Odoo 19 Enterprise AI integration |
| [Domain Syntax](Domain-Syntax) | Search filter reference |
| [Prompts](Prompts) | 13 guided workflow prompts |
| [Deployment](Deployment) | Production deployment with Nginx |

---

## What this server does

The Odoo MCP Server provides:

- **4 tools** for executing Odoo operations
- **22 resources** for dynamic model discovery
- **30 ORM methods** fully documented
- **13 modules** with special method knowledge
- **13 prompts** for guided workflows

## Architecture

**Local (STDIO)**:
```
Claude Desktop / AI Assistant
        │
        ▼
   MCP Protocol (STDIO)
        │
        ▼
   Odoo MCP Server
        │
        ▼
   Odoo v2 JSON-2 API
        │
        ▼
   Odoo 19+ Instance
```

**Remote (HTTP)** — see [[Deployment]]:
```
Any MCP Client
        │
        ▼
   HTTPS + Bearer token
        │
        ▼
   Nginx → Docker container
        │
        ▼
   Odoo MCP Server (streamable-http)
        │
        ▼
   Odoo v2 JSON-2 API
```

## Key features

### Dynamic discovery

Query any Odoo model dynamically. The 13 documented modules provide special method knowledge, but **all models** are accessible via introspection.

### Schema-first workflow

Always introspect before querying:

1. Read `odoo://model/{model}/schema` for field names
2. Read `odoo://methods/{model}` for available methods
3. Execute with correct parameters

### Smart error handling

The server provides contextual suggestions when errors occur, based on known patterns and module knowledge.

---

## Requirements

- Python 3.10+
- Odoo 19+
- FastMCP 3.0.0b1+ (with tasks extra)

## License

MIT
