# Deployment

Deploy the Odoo MCP Server as a production HTTP service behind Nginx with TLS.

## Architecture

```
Claude Desktop / Claude Code / Any MCP Client
        │
        ▼
   HTTPS (TLS)
        │
        ▼
   Nginx reverse proxy
        │
        ▼
   localhost:8080 (Docker)
        │
        ▼
   Odoo MCP Server (streamable-http)
        │
        ▼
   Odoo v2 JSON-2 API
```

One container per client. Each container gets its own Odoo credentials and MCP API key. Nginx routes by path to the appropriate container port.

## Quick start

```bash
# 1. Build the image from source
git clone https://github.com/AlanOgic/odoo-mcp-19.git && cd odoo-mcp-19
docker build -t odoo-mcp-19:latest .

# 2. Run the server with HTTP transport
docker run -d -p 127.0.0.1:8080:8080 \
  -e ODOO_URL=https://your-instance.odoo.com \
  -e ODOO_DB=your-database \
  -e ODOO_USERNAME=your-username \
  -e ODOO_API_KEY=your-odoo-api-key \
  -e MCP_TRANSPORT=streamable-http \
  -e MCP_API_KEY=$(python3 -c "import secrets; print(secrets.token_urlsafe(32))") \
  --name odoo-mcp \
  --restart unless-stopped \
  odoo-mcp-19:latest

# 3. Verify it's running
docker ps
```

## Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ODOO_URL` | Yes | Odoo server URL |
| `ODOO_DB` | Yes | Database name |
| `ODOO_USERNAME` | Yes | Username |
| `ODOO_API_KEY` | Yes | Odoo API key |
| `MCP_TRANSPORT` | Yes | Set to `streamable-http` for remote access |
| `MCP_API_KEY` | Yes | Bearer token for MCP authentication |
| `MCP_HOST` | No | Bind address (default: 0.0.0.0, or 127.0.0.1 under `locked`) |
| `MCP_PORT` | No | HTTP port (default: 8080) |
| `ODOO_TIMEOUT` | No | Request timeout (default: 30) |
| `ODOO_VERIFY_SSL` | No | SSL verification (default: true) |

## Guidance: instructions and skills (v2.5.0)

Off by default. `MCP_INSTRUCTIONS_FILE` sends a text file to every client as the server's `instructions`; `MCP_SKILLS_DIR` serves a directory of [Agent Skills](https://agentskills.io/specification) through the MCP Skills extension. With Docker, add the overlay **last** and keep it in every later `docker compose` command: without it the server starts normally, but without the guidance.

```bash
# .env: MCP_GUIDANCE_HOST_DIR=/opt/odoo-mcp-guidance
#       MCP_INSTRUCTIONS_FILE=/guidance/instructions.md
#       MCP_SKILLS_DIR=/guidance/skills
docker compose -f docker-compose.yml -f docker-compose.guidance.yml up -d
```

Files are read at startup. A configured path that cannot be used stops the server. Every caller who can authenticate can read every skill.

## Locked mode

`MCP_SAFETY_MODE=locked` is the hardened profile for an exposed deployment. It is an
umbrella that sets four defaults, each of which can still be overridden individually:

| Under `locked` | Default | Override with |
|----------------|---------|---------------|
| Global write kill-switch | on | `MCP_READ_ONLY=false` |
| Write allowlist enforcement | on | — (enforced whenever `MCP_WRITE_ALLOWLIST` is set) |
| HTTP bind | `127.0.0.1` | `MCP_HOST=0.0.0.0` |
| Payload pre-flight | on | `MCP_VALIDATE_PAYLOADS=false` |

```bash
# Fully locked down: reads only, loopback only
MCP_SAFETY_MODE=locked

# Locked, but permit two specific side-effect calls
MCP_SAFETY_MODE=locked
MCP_READ_ONLY=false
MCP_WRITE_ALLOWLIST=crm.lead.write,sale.order.*
```

`MCP_READ_ONLY` is **fail-closed**: the gate is "not a known read", so an unrecognised
method is rejected rather than assumed safe. Only the 13 `SAFE_METHODS` (`search_read`,
`read`, `search`, `search_count`, `fields_get`, …) pass through. Overriding `MCP_HOST`
back to `0.0.0.0` under `locked`, or disabling `MCP_READ_ONLY`, is allowed but surfaces
a warning in `odoo://server-status` and the startup banner.

Behind a reverse proxy or tunnel, a loopback bind answers `421` to requests whose `Host` or
`Origin` names the public hostname (FastMCP 4.2.9+). Allow that name with
`FASTMCP_HTTP_ALLOWED_HOSTS='["mcp.example.com"]'`: it must be a JSON list, and a
comma-separated value stops the server at startup. The compose deployment is unaffected:
it binds `0.0.0.0` inside the container and publishes the port on `127.0.0.1`.

## Nginx configuration

Add to your Nginx site config:

```nginx
# MCP protocol endpoint
location /mcp {
    proxy_pass http://127.0.0.1:8080/mcp;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    client_max_body_size 10m;
}
```

### Critical settings

| Setting | Why |
|---------|-----|
| `proxy_buffering off` | Required for SSE/streaming (MCP uses server-sent events) |
| `proxy_cache off` | Prevents caching of streaming responses |
| `proxy_read_timeout 3600s` | MCP sessions can be long-lived |
| `proxy_http_version 1.1` + `Upgrade` | Enables WebSocket upgrade for bidirectional communication |

## Connecting clients

### Claude Desktop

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

### Claude Code

In `.claude/settings.json` or project settings:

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

## Multi-client scaling

Each client gets its own container with isolated Odoo credentials.

### 1. Run multiple containers on different ports

```bash
# Client Alpha
docker run -d -p 127.0.0.1:8081:8080 \
  -e ODOO_URL=https://alpha.odoo.com \
  -e ODOO_DB=alpha-db \
  -e ODOO_USERNAME=alpha-user \
  -e ODOO_API_KEY=alpha-odoo-key \
  -e MCP_TRANSPORT=streamable-http \
  -e MCP_API_KEY=alpha-mcp-key \
  --name odoo-mcp-alpha \
  --restart unless-stopped \
  odoo-mcp-19:latest

# Client Beta
docker run -d -p 127.0.0.1:8082:8080 \
  -e ODOO_URL=https://beta.odoo.com \
  -e ODOO_DB=beta-db \
  -e ODOO_USERNAME=beta-user \
  -e ODOO_API_KEY=beta-odoo-key \
  -e MCP_TRANSPORT=streamable-http \
  -e MCP_API_KEY=beta-mcp-key \
  --name odoo-mcp-beta \
  --restart unless-stopped \
  odoo-mcp-19:latest
```

### 2. Route per-client in Nginx

```nginx
location /mcp/alpha {
    proxy_pass http://127.0.0.1:8081/mcp;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}

location /mcp/beta {
    proxy_pass http://127.0.0.1:8082/mcp;
    # ... same proxy settings ...
}
```

Clients connect with `https://your-domain.com/mcp/alpha` or `https://your-domain.com/mcp/beta`.

## Verification checklist

```bash
# Container running
docker ps

# Auth gate works (should return 401)
curl -X POST https://your-domain.com/mcp

# MCP protocol works
curl -X POST https://your-domain.com/mcp \
  -H "Authorization: Bearer your-mcp-api-key" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"initialize","id":1}'

# Logs look clean
docker logs -f odoo-mcp
```

## Troubleshooting

### 502 Bad Gateway from Nginx

- Verify the container is running: `docker ps`
- Check the container is listening: `curl http://localhost:8080/mcp` (should return auth error, not connection refused)
- Ensure Nginx `proxy_pass` port matches the container port

### SSE/streaming not working

- Verify `proxy_buffering off` in Nginx config
- Verify `proxy_cache off` in Nginx config
- Check for CDN/proxy layers that might buffer responses

### Authentication errors

- Verify `MCP_API_KEY` matches the Bearer token sent by the client
- MCP endpoints require `Authorization: Bearer <key>` header

---

**See also**: [[Getting-Started]] for local STDIO setup, [[Tools]] for API reference
