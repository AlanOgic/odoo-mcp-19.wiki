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
# 1. Clone the repo
git clone https://github.com/AlanOgic/odoo-mcp-19.git
cd odoo-mcp-19

# 2. Create secrets file
cp .env.prod.example .env.prod

# 3. Generate an MCP API key
python3 -c "import secrets; print(secrets.token_urlsafe(32))"

# 4. Edit .env.prod with your Odoo credentials and the generated key

# 5. Build and start
docker compose -f docker-compose.prod.yml up -d --build

# 6. Verify
curl http://localhost:8080/health
# {"status":"ok","version":"1.9.0"}
```

## Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ODOO_URL` | Yes | Odoo server URL |
| `ODOO_DB` | Yes | Database name |
| `ODOO_USERNAME` | Yes | Username |
| `ODOO_API_KEY` | Yes | Odoo API key |
| `MCP_API_KEY` | Yes | Bearer token for MCP authentication |
| `ODOO_TIMEOUT` | No | Request timeout (default: 30) |
| `ODOO_VERIFY_SSL` | No | SSL verification (default: true) |

The production compose file sets `MCP_TRANSPORT=streamable-http`, `MCP_HOST=0.0.0.0`, and `MCP_PORT=8080` automatically.

## Health check

The `/health` endpoint bypasses MCP authentication and returns:

```json
{"status": "ok", "version": "1.9.0"}
```

Used by:
- **Docker HEALTHCHECK** - Automatic container health monitoring (30s interval)
- **Nginx** - Upstream health probes
- **Load balancers** - External health monitoring

Check container health with `docker ps` (shows `(healthy)` status).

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

# Health check endpoint (no auth)
location /health {
    proxy_pass http://127.0.0.1:8080/health;
    proxy_set_header Host $host;
    access_log off;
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

### 1. Create env files per client

```bash
cp .env.prod.example .env.client-alpha
cp .env.prod.example .env.client-beta
# Edit each with client-specific Odoo credentials and MCP API keys
```

### 2. Add services to docker-compose.prod.yml

```yaml
services:
  client-alpha:
    build: .
    container_name: odoo-mcp-alpha
    restart: unless-stopped
    ports:
      - "127.0.0.1:8081:8080"
    environment:
      - MCP_TRANSPORT=streamable-http
      - MCP_HOST=0.0.0.0
      - MCP_PORT=8080
    env_file:
      - .env.client-alpha
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  client-beta:
    build: .
    container_name: odoo-mcp-beta
    restart: unless-stopped
    ports:
      - "127.0.0.1:8082:8080"
    environment:
      - MCP_TRANSPORT=streamable-http
      - MCP_HOST=0.0.0.0
      - MCP_PORT=8080
    env_file:
      - .env.client-beta
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

### 3. Route per-client in Nginx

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
# Container running and healthy
docker ps  # should show (healthy)

# Health endpoint responds
curl http://localhost:8080/health

# Auth gate works (should return 401)
curl -X POST https://your-domain.com/mcp

# MCP protocol works
curl -X POST https://your-domain.com/mcp \
  -H "Authorization: Bearer your-mcp-api-key" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"initialize","id":1}'

# Logs look clean
docker compose -f docker-compose.prod.yml logs -f
```

## Troubleshooting

### Container not healthy

```bash
# Check container logs
docker compose -f docker-compose.prod.yml logs odoo-mcp

# Test health from inside container
docker exec odoo-mcp-19 python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8080/health').read())"
```

### 502 Bad Gateway from Nginx

- Verify the container is running: `docker ps`
- Check port binding: `curl http://localhost:8080/health`
- Ensure Nginx `proxy_pass` port matches the container port

### SSE/streaming not working

- Verify `proxy_buffering off` in Nginx config
- Verify `proxy_cache off` in Nginx config
- Check for CDN/proxy layers that might buffer responses

### Authentication errors

- Verify `MCP_API_KEY` matches the Bearer token sent by the client
- The `/health` endpoint does NOT require auth - use it to test connectivity
- MCP endpoints require `Authorization: Bearer <key>` header

---

**See also**: [[Getting-Started]] for local STDIO setup, [[Tools]] for API reference
