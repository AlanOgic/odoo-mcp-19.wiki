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
| [Tools](Tools) | The 5 available tools |
| [Resources](Resources) | 38 discovery and reference resources |
| [ORM Methods](ORM-Methods) | 30 documented methods |
| [Module Knowledge](Module-Knowledge) | 13 modules with special methods |
| [AI Module](AI-Module) | Odoo 19 Enterprise AI integration |
| [Domain Syntax](Domain-Syntax) | Search filter reference |
| [Prompts](Prompts) | 12 guided workflow prompts |
| [Deployment](Deployment) | Production deployment with Nginx |

---

## What this server does

The Odoo MCP Server provides:

- **3 tools** for executing Odoo operations
- **38 resources** for dynamic model discovery and API reference
- **30 ORM methods** fully documented
- **13 modules** with special method knowledge
- **12 prompts** for guided workflows
- **Safety layer** — pre-execution risk classification with token-gated confirmation
- **HTTP transport** — streamable-HTTP with Bearer-token authentication
- **Multi-user mode** — per-user API keys, personal Odoo clients, role-based safety
- **Locked mode** (v1.16.0) — `MCP_SAFETY_MODE=locked` for a read-only, loopback-bound deployment
- **v1.17.0** — `odoo://methods/{model}` publishes the exact JSON-2 parameter names (derived from the argument mapping, no more `fields_list`), `/docs` costs one query for all selection options, the large resources are emitted as compact JSON, and `configure_odoo` sets up API-key auth only
- **v1.18.0** — ten new resources: eight static `odoo://api/*` references transcribed from the Odoo 19 source (JSON-2 protocol and error codes, ORM renames since 15.2, x2many command triples, date handling, chatter, security model, `web_read`, XML ids), the live `odoo://api-index` catalogue and `odoo://session`; `odoo://record` no longer ships binary blobs; read calls retry once after a 429
- **v1.19.0** — safety hardening: blocked models are protected against indirect writes (x2many commands, context defaults, `load` columns), proxy models are blocked, `execute_workflow` refuses blocked steps, and a new *privileged* tier (`ir.actions.server`, `base.automation`, `ir.cron`, `ir.model`, `ir.model.fields`, `ir.default`, `ir.ui.view`) lets the admin build automations, scheduled actions and custom models with a confirmation on every call while refusing other roles; static knowledge re-checked against Odoo Online 19.3 (removed `read_group`, `check_access_rights`, `toggle_active`; `odoo://api/version-drift` covers 19.1 → 20.0)
- **v2.0.0** — FastMCP 4: one deployment answers both MCP `2026-07-28` (sessionless) and `2025-11-25` (session-based), negotiated per connection, so existing clients keep working. The `configure_odoo` tool is removed (it relied on elicitation, which does not exist in the new protocol) — use `python -m odoo_mcp --setup`
- **v2.0.1** — the `cyanview-*` prompts that query Odoo first identify who runs them (`odoo://session` + the caller's `res.users` record) instead of assuming a fixed person, and stop if the session is not authenticated
- **v2.0.2** — the `cyanview-*` prompts name this server's tools bare (`execute_method`, `read_resource`, `batch_execute`), so they resolve in every client whatever prefix it gives the server
- **v2.1.0** — the 7 `cyanview-*` skill prompts are removed (prompts 19 → 12): the Cyanview workflows ship only as Claude skills from a private repository. The per-user prompt filter and the `user_skills` lookup went with them
- **v2.1.1** — security fixes. The blocked-model guard judges every value shape Odoo turns into an x2many write (`null`/`false` is Odoo's *clear*, a bare dict is a new record). In multi-user mode a call without the caller's key is refused instead of being served by the server's own Odoo account, `odoo://bundle` and `odoo://session-bootstrap` read schemas as the caller, and the `/doc-bearer` cache is kept per user
- **v2.2.0** — the `execute_workflow` tool is removed (tools 4 → 3): its two hard-coded workflows were wrong against Odoo 19 JSON-2. Use `batch_execute` (one confirmation for the whole list) or `execute_method` per step. The tool descriptions now spell out the whole confirmation protocol (`confirmed=true` **and** the `confirmation_token`)
- **v2.3.0** — Python 3.11+ and FastMCP `>=4.2.3`. The server reads the connected Odoo version (`GET /web/version`) and adapts the calls whose shape changed: `read_group` takes the 20.0 signature on Odoo 20 and is refused with its replacement on saas-19.1 to 19.4, like `check_access_rights`, `check_access_rule` and `toggle_active` after 19.0; `odoo://methods/{model}` lists only what the connected server has. Security fixes: `base.import.module` and `base.module.install.review` are blocked, `website.page` and `website.controller.page` are privileged (they write `ir.ui.view`), a command list in a `default_<field>` context key or a `context` that is not a JSON object is refused, `load` column paths are split like Odoo splits them, and the process environment wins over `.env` (`docker-compose.yml` now forwards `MCP_READ_ONLY`, `MCP_WRITE_ALLOWLIST` and `MCP_VALIDATE_PAYLOADS`). `search` / `search_read`: a positional limit is defaulted and capped like a named one, the `search_read` fallback keeps a positional domain, and a result as long as its limit carries a `note` saying more may match. Every `odoo://` resource is compact JSON
- **v2.4.0** — FastMCP `>=4.2.10` (upstream security fixes in every install and image). `docker-compose.yml` gains a `/mcp` healthcheck and `restart: unless-stopped`, so the server comes back after a Docker daemon restart. A `read_resource` answer cut at `max_chars` stays valid JSON, with a `_truncated` marker naming what was dropped; `odoo://session-bootstrap` becomes a digest that fits one read (its `schemas.{model}.fields` map is gone: read `odoo://bundle/{models}`). The handshake reports this server's version, both write tools are declared destructive, a batched search gets the same limits as a single one, and a refused call is no longer `pending_confirmation`. Prompt recipes and module knowledge were run on Odoo Online 19.3 and corrected: stock in internal locations only, posted invoices for aging, chatter through `message_post`, invoicing through the `sale.advance.payment.inv` wizard, order and time off state machines as Odoo 19 has them
- **v2.5.0** — A deployment can publish its own guidance from files outside the package: `MCP_INSTRUCTIONS_FILE` (server `instructions`) and `MCP_SKILLS_DIR` (Agent Skills over the MCP Skills extension). Both off by default. See [[Deployment]].

## Architecture

**Local (STDIO)**:
```
Claude Desktop / AI Assistant
        │
        ▼
   MCP Protocol (STDIO or streamable-HTTP)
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

### Safety layer

Every operation is classified before execution as `SAFE`, `MEDIUM`, `HIGH`, or `BLOCKED`. Dangerous writes (sensitive models, irreversible actions) return `pending_confirmation=true` with a single-use `confirmation_token`; the caller must re-call with `confirmed=true` **and** that token. See [[Tools]] for the confirmation flow.

Writes are refused outright on security-critical models (users, groups, access rights, API keys, system parameters, module installation, password wizards…), including when reached indirectly through a relational field of another model. Models that run code or reshape the database (server actions, automations, scheduled actions, custom models and fields, views) are *privileged*: the admin may write to them with a confirmation on every call, other roles may not. **Reads are never blocked** — the connected Odoo account's rights decide what is readable.

### Deployment shapes

- **Single-user STDIO** — default; one Odoo account via `.env`
- **Single-user HTTP** — `streamable-http` transport behind one static `MCP_API_KEY` Bearer token
- **Multi-user HTTP** — set `USERS_DB_PATH` to serve many users from one process, each with their own bearer key, personal Odoo client, and role-based safety. See the README's Multi-user section for detail.

---

## Requirements

- Python 3.11+
- Odoo 19+
- FastMCP `>=4.2.10,<5` (with the `tasks` extra)

Since v2.0.0 the server runs on FastMCP 4 and speaks MCP `2026-07-28` and `2025-11-25`,
negotiated per connection. The `<5` ceiling is deliberate: a FastMCP major is not a drop-in.
See `docs/mcp-2026-07-28-migration.md` in the repository for what the migration took.

## License

MIT
