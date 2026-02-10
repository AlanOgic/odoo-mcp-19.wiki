# Tools

The MCP server exposes 4 tools. All discovery happens through [[Resources]].

## execute_method

Execute any Odoo method on any model.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `model` | string | Yes | Technical model name (e.g., `res.partner`) |
| `method` | string | Yes | Method to execute (e.g., `search_read`) |
| `args_json` | string | No | Positional arguments as JSON array |
| `kwargs_json` | string | No | Keyword arguments as JSON object |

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

**Aggregate data**
```python
execute_method(
    model="sale.order",
    method="read_group",
    args_json='[[]]',
    kwargs_json='{"fields": ["amount_total:sum"], "groupby": ["partner_id"]}'
)
```

### Best practices

1. **Always introspect first** - Use `odoo://model/{name}/schema` before querying
2. **Specify fields** - Don't fetch all fields when you only need a few
3. **Use limits** - Default is 100, max is 1000
4. **Many2one = ID** - Always pass numeric IDs, never name strings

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
| `quote_to_cash` | Confirm order → Create invoice → Post invoice | `order_id` |
| `lead_to_won` | Create lead → Convert → Mark won | `lead_id` |
| `create_and_post_invoice` | Create invoice → Post it | `partner_id`, `lines` |
| `stock_transfer` | Create transfer → Confirm → Validate | `picking_type_id`, `moves` |

### Examples

**Complete a sale**
```python
execute_workflow("quote_to_cash", '{"order_id": 123}')
```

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

## Choosing the right tool

| Use case | Tool |
|----------|------|
| Single query or operation | `execute_method` |
| Multiple related operations | `batch_execute` |
| Complete business process | `execute_workflow` |
| Interactive connection setup | `configure_odoo` |
| Discovery and introspection | [[Resources]] (not a tool) |
