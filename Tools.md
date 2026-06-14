# Tools

The MCP server exposes 5 tools. All discovery happens through [[Resources]].

| Tool | Purpose |
|------|---------|
| `execute_method` | Call any method on any Odoo model |
| `batch_execute` | Multiple operations with progress tracking |
| `execute_workflow` | Pre-built multi-step workflows |
| `configure_odoo` | Interactive connection setup (MCP elicitation) |
| `read_resource` | Read any `odoo://` resource by URI |

## execute_method

Execute any Odoo method on any model.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `model` | string | Yes | Technical model name (e.g., `res.partner`) |
| `method` | string | Yes | Method to execute (e.g., `search_read`) |
| `args_json` | string | No | Positional arguments as JSON array |
| `kwargs_json` | string | No | Keyword arguments as JSON object |
| `resolve_json` | string | No | Many2one name→ID auto-resolution map (JSON object) |
| `confirmed` | boolean | No | Set `true` to confirm a gated operation (requires `confirmation_token`) |
| `confirmation_token` | string | No | Single-use token returned by the safety gate; required alongside `confirmed=true` |

### Safety layer

Dangerous operations (writes to sensitive models, irreversible actions, cascade side effects) are gated. When the safety layer triggers, the call returns `pending_confirmation=true` with the classification and a single-use `confirmation_token` in the `hint` field. The caller must re-call with **both** `confirmed=true` **and** that token.

`confirmed=true` alone does **not** bypass the gate — the token is single-use, expires after 120s, and is bound to the exact model + method + payload seen at issue time. See [[Home]] and the README's Safety Layer section for the full classification table and blocked/sensitive model lists.

```python
# Step 1: triggers the gate, returns confirmation_token in hint
result = execute_method("sale.order", "action_confirm", args_json='[[15]]')

# Step 2: re-call with confirmed=true AND the token from step 1
execute_method("sale.order", "action_confirm", args_json='[[15]]',
    confirmed=True, confirmation_token='<token from step 1>')
```

### Examples

**Search and read partners**
```python
execute_method(
    model="res.partner",
    method="search_read",
    kwargs_json='{"domain": [["is_company", "=", true]], "fields": ["name", "email"], "limit": 10}'
)
```

**Create a record**
```python
execute_method(
    model="res.partner",
    method="create",
    args_json='[{"name": "New Partner", "email": "test@example.com"}]'
)
```

**Update records**
```python
execute_method(
    model="res.partner",
    method="write",
    args_json='[[1, 2, 3], {"active": false}]'
)
```

**Aggregate data** (`read_group` is deprecated in v19 — use `formatted_read_group`)
```python
execute_method(
    model="sale.order",
    method="formatted_read_group",
    kwargs_json='{"domain": [], "groupby": ["partner_id"], "aggregates": ["amount_total:sum"]}'
)
```

**Resolve a Many2one by name** (no need to know the ID)
```python
execute_method(
    model="res.partner",
    method="write",
    args_json='[[1], {"name": "ACME Corp"}]',
    resolve_json='{"user_id": {"model": "res.users", "search": "John"}}'
)
```

### Best practices

1. **Always introspect first** - Use `odoo://model/{name}/quick-schema` before querying
2. **Specify fields** - Don't fetch all fields when you only need a few
3. **Use limits** - Default is 100, max is 1000
4. **Many2one = ID** - Pass numeric IDs, or use `resolve_json` to resolve a name to its ID

---

## batch_execute

Execute multiple operations in a single transaction.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operations` | array | Yes | List of operation objects |
| `atomic` | boolean | No | Rollback all on error (default: true) |

### Operation format

Each operation is an object with:
- `model`: Target model
- `method`: Method to call
- `args_json`: Positional arguments
- `kwargs_json`: Keyword arguments

### Example

```json
{
  "operations": [
    {
      "model": "res.partner",
      "method": "create",
      "args_json": "[{\"name\": \"New Customer\"}]"
    },
    {
      "model": "res.partner",
      "method": "search_read",
      "kwargs_json": "{\"limit\": 5}"
    }
  ],
  "atomic": true
}
```

### When to use

- Creating related records that must succeed together
- Multi-step operations that should rollback on failure
- Reducing API round-trips for performance

---

## execute_workflow

Execute pre-built multi-step workflows in a single call.

### Available workflows

| Workflow | Description | Parameters |
|----------|-------------|------------|
| `lead_to_won` | Create lead → Convert → Mark won | `lead_id` |
| `create_and_post_invoice` | Create invoice → Post it | `partner_id`, `lines` |

### Examples

**Convert and win a lead**
```python
execute_workflow("lead_to_won", '{"lead_id": 456}')
```

### Custom workflows

Describe a workflow in natural language:
```python
execute_workflow(
    "Create a purchase order for partner 5 with product 10 qty 100, then confirm it",
    '{}'
)
```

---

## configure_odoo

Interactive Odoo connection configuration using MCP user elicitation.

Walks through collecting:
1. Odoo server URL
2. Database name
3. Authentication method (API key or password)
4. Username

Returns environment variable instructions for configuring the server. Falls back gracefully when the MCP client does not support elicitation.

```
Use tool: configure_odoo
```

No parameters required.

---

## read_resource

Read any `odoo://` resource by its URI. This is a **bridge** for clients (e.g. Claude Desktop) that don't support MCP resource templates — it exposes the same handlers as the [[Resources]] surface through a regular tool call.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `uri` | string | Yes | Any `odoo://` URI (e.g. `odoo://model/sale.order/quick-schema`) |

### Example

```python
read_resource("odoo://model/res.partner/quick-schema")
read_resource("odoo://session-bootstrap")
```

---

## Choosing the right tool

| Use case | Tool |
|----------|------|
| Single query or operation | `execute_method` |
| Multiple related operations | `batch_execute` |
| Complete business process | `execute_workflow` |
| Configure the Odoo connection interactively | `configure_odoo` |
| Read an `odoo://` resource (no template support) | `read_resource` |
| Discovery and introspection (template-capable clients) | [[Resources]] (not a tool) |
