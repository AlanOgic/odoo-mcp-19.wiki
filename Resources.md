# Resources

Resources provide read-only discovery and documentation. Use them to explore your Odoo instance before executing queries. The server exposes **28** `odoo://` resources — see `odoo://templates` for the full live list.

> Clients without resource-template support (e.g. Claude Desktop) can read any of these
> URIs through the `read_resource` tool — see [[Tools]].

## Model discovery

### odoo://models

List all models in your Odoo instance.

```
→ Returns: List of model names with descriptions
```

### odoo://model/{name}

Get information about a specific model including its fields.

```
odoo://model/sale.order

→ Returns: Model description and field list
```

The field list is the complete `fields_get` definition (~300 KB for a large model), served through the same cache as `/schema`. Prefer `/quick-schema` unless you need every attribute.

### odoo://find-model/{concept}

Translate business terms to technical model names. Resolves both single words and
**multi-word concepts** — the resolver tokenizes the phrase and matches each word
against the alias table, returning the union of known models.

```
odoo://find-model/invoice           → account.move
odoo://find-model/customer          → res.partner
odoo://find-model/quotation         → sale.order
odoo://find-model/timesheet         → account.analytic.line
odoo://find-model/customer invoice  → res.partner + account.move
```

### odoo://concepts

View all business term → model mappings.

### odoo://record/{model}/{id}

Get a specific record by its ID.

```
odoo://record/res.partner/1

→ Returns: All fields for the specified record
```

---

## Schema introspection

### odoo://model/{name}/quick-schema

**Default for schema introspection.** Ultra-compact schema with short keys — `t` (type),
`req` (required), `ro` (readonly), `rel` (relation). Roughly **60–80% smaller than `/fields`**,
so it's the most token-efficient way to learn a model's structure.

```
odoo://model/res.partner/quick-schema
```

### odoo://model/{name}/fields

Lightweight field list **with labels** — heavier than quick-schema but includes the
user-visible field names.

### odoo://model/{name}/schema

Get complete field definitions for a model (largest payload).

```
odoo://model/sale.order/schema

→ Returns:
  - Field names and types
  - Required fields
  - Relational field targets
  - Selection options
  - Default values
```

### odoo://model/{name}/workflow

State-machine view of a model: transitions, the methods that drive them, side effects, and
irreversibility flags. Six main models are hardcoded; other models get a dynamic fallback.

```
odoo://model/sale.order/workflow
```

### odoo://model/{name}/docs

Get rich documentation from Odoo metadata.

```
odoo://model/sale.order/docs

→ Returns:
  - Field labels (user-visible names)
  - Help text
  - Selection option labels (all fields in one query, ordered by sequence)
```

### odoo://bundle/{m1,m2,...}

Batch quick-schema for up to **10** models in one call.

```
odoo://bundle/res.partner,sale.order,stock.picking
```

### odoo://session-bootstrap

One-call kickoff: schemas + workflows for the common models listed in `MCP_BOOTSTRAP_MODELS`
(max 20). Useful to prime a conversation with everything it needs up front.

---

## Method discovery

### odoo://methods/{model}

Discover available methods on a model.

```
odoo://methods/sale.order

→ Returns 4 categories:
  - read_methods: search, search_read, read, formatted_read_group (read_group is deprecated in v19)
  - write_methods: create, write, unlink, copy
  - introspection_methods: fields_get, default_get
  - special_methods: action_confirm, _create_invoices, etc.
```

The `params` list of every ORM method is derived from the server's JSON-2 argument mapping, so the names it shows (`default_get(fields)`, `copy(ids, default)`, …) are the ones the API accepts. When Odoo's `api_doc` module is reachable, entries are enriched with live signatures, return types, decorators and per-parameter details, and the model's own methods are listed under `additional_methods` (parameter names only).

Since v1.17.0, `odoo://models`, `odoo://model/{name}`, `/schema`, `/docs` and `/methods` are emitted as compact JSON (no indentation) — about 25 % fewer characters, and a later hit on `read_resource`'s 15 000-character default cap.

### odoo://actions/{model}

Find all server actions for a model.

```
odoo://actions/account.move

→ Returns: Available action_* and button_* methods
```

### odoo://tools/{query}

Search available operations by keyword.

```
odoo://tools/invoice
odoo://tools/sales

→ Returns: Matching operations from the tool registry
```

---

## Query guides

### odoo://domain-syntax

Complete domain operator reference.

**Comparison**: `=`, `!=`, `>`, `>=`, `<`, `<=`, `=?`
**List**: `in`, `not in`
**Text**: `like`, `ilike`, `=like`, `=ilike`
**Hierarchical**: `child_of`, `parent_of`
**Relational**: `any`, `not any`
**Logic**: `&`, `|`, `!`

See [[Domain Syntax]] for detailed examples.

### odoo://pagination

Guide for paginating large result sets.

```python
# Step 1: Get total count
total = execute_method("res.partner", "search_count",
    kwargs_json='{"domain": [["is_company", "=", true]]}')

# Step 2: Fetch page
execute_method("res.partner", "search_read",
    kwargs_json='{"domain": [...], "limit": 50, "offset": 100}')
```

### odoo://aggregation

Guide for `formatted_read_group` aggregation. **`read_group` is deprecated in v19** — use
`formatted_read_group`, where the param is `aggregates` (not `fields`) and `domain` /
`groupby` / `aggregates` all go in `kwargs_json`.

**Aggregators**: `sum`, `avg`, `min`, `max`, `count_distinct`, `array_agg`, `__count`

**Date grouping**: `:day`, `:week`, `:month`, `:quarter`, `:year`

```python
execute_method("sale.order", "formatted_read_group",
    kwargs_json='{"domain": [], "groupby": ["partner_id"], "aggregates": ["amount_total:sum"]}'
)
```

### odoo://hierarchical

Guide for parent/child tree queries.

**Common hierarchical models**:
- `product.category` (parent_id)
- `hr.department` (parent_id)
- `stock.location` (location_id)
- `account.account` (parent_id)

```python
# Get all descendants
execute_method("product.category", "search_read",
    kwargs_json='{"domain": [["id", "child_of", 5]]}')
```

---

## Knowledge base

### odoo://module-knowledge

View all documented module-specific methods.

### odoo://module-knowledge/{name}

Get documentation for a specific module.

```
odoo://module-knowledge/sale
odoo://module-knowledge/ai
```

### odoo://workflows

View available business workflows for `execute_workflow`.

### odoo://tool-registry

View all pre-built operations by category.

### odoo://docs/{target}

Documentation URLs and GitHub links for any Odoo model or module.

```
odoo://docs/sale.order

→ Returns: Links to Odoo documentation and source code
```

### odoo://templates

List every available resource template with its URI pattern — the authoritative full
list of the 28 resources. Useful for MCP clients that don't support `resources/templates/list`.

### odoo://server/info

Get Odoo server information (version, modules, etc.).

### odoo://server-status

The resolved safety posture at runtime — what the server actually decided after
reading the environment, not what you think you configured. New in v1.16.0.

Reports:
- Resolved mode (`permissive` / `strict` / `locked`) and the transport in use
- `read_only`, the bind host, and whether the host is the mode's default or an override
- Whether the write allowlist is enforced, and its entries
- Warnings for foot-gun combinations — `locked` with `MCP_HOST=0.0.0.0`, `locked` with
  `MCP_READ_ONLY=false`, or a redundant allowlist under read-only

Contains no credentials. The startup banner prints a one-line summary of the same
state: `[SAFETY locked · READ-ONLY · BIND 127.0.0.1 · ALLOWLIST 0 entries]`.

### odoo://model-limitations

Known model limitations and workarounds (static + runtime-detected).

Includes:
- Static limitations verified from source code analysis (e.g., `stock.move.line`)
- Runtime-detected issues discovered during operation
- Pattern summary across all models
- Global recommendations

---

## Usage pattern

Always follow this discovery flow:

```
1. odoo://find-model/{concept}        # Find the model
2. odoo://model/{name}/quick-schema   # Get field names (token-efficient)
3. odoo://methods/{model}             # Check available methods
4. execute_method(...)                # Execute with correct params
```
