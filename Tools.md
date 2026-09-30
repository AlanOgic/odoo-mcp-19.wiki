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

`confirmed=true` alone does **not** bypass the gate — the token is single-use, expires after 120s, and is bound to the exact model + method + payload seen at issue time. See [[Home]] and the README's Safety Layer section for the full classification table and the blocked, privileged and sensitive model lists. Since v1.19.0 `default_get` is gated like a write (it is not a read in Odoo), and a parameter given both in `args_json` and `kwargs_json` is rejected.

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

**Aggregate data** (`read_group` only exists on Odoo 19.0 — removed since Odoo Online 19.1; use `formatted_read_group`)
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

Execute multiple operations in one call, with progress tracking.

> **`atomic` stops the batch — it does not roll it back.** Each operation is a separate
> JSON-2 request, so there is no shared database transaction. With `atomic=true` (the
> default) the batch returns at the first failure and every operation that already
> succeeded **stays committed in Odoo**. Never rely on this to undo a partial batch.
> To make a group of writes succeed or fail together, do it inside a single Odoo call
> that Odoo itself wraps in a transaction — for example one `create` carrying
> One2many command tuples.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operations` | array | Yes | List of operation objects |
| `atomic` | boolean | No | Stop at the first failure (default: true). Completed operations are **not** reverted |
| `confirmed` | boolean | No | Set `true` to confirm a gated batch (requires `confirmation_token`) |
| `confirmation_token` | string | No | Single-use token returned by the safety gate; bound to the exact operations list |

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

- Reducing round-trips when you have many independent operations
- Long-running sequences where you want progress reported as work completes
- Sequences where stopping at the first failure is the behaviour you want

Do **not** use it when the operations must succeed or fail as a unit — see the warning above.

---

## execute_workflow

Execute pre-built multi-step workflows in a single call.

### Available workflows

Two workflows are implemented. Any other name returns `Unknown workflow`.

| Workflow | Steps | Required parameters | Aliases |
|----------|-------|---------------------|---------|
| `lead_to_won` | Convert lead → opportunity → mark won | `lead_id` | `crm_workflow`, `opportunity_won` |
| `create_and_post_invoice` | Create invoice → post it | `partner_id`, `invoice_lines` | `quick_invoice` |

### Examples

**Convert and win a lead**
```python
execute_workflow("lead_to_won", '{"lead_id": 456}')
```

**Create and post an invoice** — posting is irreversible, so this one is always gated
```python
# Step 1: returns pending_confirmation=true with a confirmation_token
execute_workflow("create_and_post_invoice",
    '{"partner_id": 123, "invoice_lines": [{"product_id": 42, "quantity": 2}]}')

# Step 2: re-call with the token from step 1
execute_workflow("create_and_post_invoice",
    '{"partner_id": 123, "invoice_lines": [{"product_id": 42, "quantity": 2}]}',
    confirmed=True, confirmation_token='<token from step 1>')
```

### Workflows are not free-form

This tool does **not** interpret natural-language descriptions. Passing a sentence such as
`"Create a purchase order for partner 5, then confirm it"` returns `Unknown workflow`, not a
generated sequence. For anything outside the two workflows above, use `execute_method` per
step, or `batch_execute` to group them into one call.

---

## configure_odoo

Interactive Odoo connection configuration using MCP user elicitation.

Walks through collecting:
1. Odoo server URL
2. Database name
3. Username

Returns environment variable instructions for configuring the server, always with `ODOO_API_KEY` — the Odoo 19 JSON-2 API accepts bearer API keys only, so password authentication is not offered (v1.17.0). Falls back gracefully when the MCP client does not support elicitation.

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
