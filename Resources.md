# Resources

Resources provide read-only discovery and documentation. Use them to explore your Odoo instance before executing queries. The server exposes **38** `odoo://` resources — see `odoo://templates` for the full live list.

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

→ Returns: Every non-binary field of the record
```

Binary fields (`image_*`, `avatar_*`, attachments…) are excluded since v1.18.0 — a partner
carried ~550 KB of base64 images, and the 15 000-char `read_resource` cap cut the JSON in the
middle of a blob. Their names are listed under `_omitted_binary_fields`; read them
separately with `execute_method(model, "read", kwargs_json='{"fields": ["image_1920"]}')`.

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
  - read_methods: search, search_read, read, formatted_read_group (read_group: Odoo 19.0 only, removed since 19.1)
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

Guide for `formatted_read_group` aggregation. **`read_group` only exists on Odoo 19.0 — removed since Odoo Online 19.1** (404) — use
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

View the business processes the installed modules support (sales, CRM, invoicing) and the server actions bound to models; each step is an `execute_method` call.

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

## API reference (v1.18.0)

Static references transcribed from the Odoo 19 source and developer docs — each payload names
the file it was transcribed from. Read them when a call answers 403/404/422 or before writing
relational, date or chatter payloads.

### odoo://api/json2-protocol

The `/json/2` contract: URL grammar, body keys (`ids`, `context`, named parameters only — no
positional arguments exist), the five-key error body (`name`, `message`, `arguments`, `context`,
`debug`), a status-code table (403 for private / `@api.private` methods, 404 for unknown model or
method, 422 for a signature mismatch, `ids` on an `@api.model` method or a `UserError`), the
one-transaction-per-call rule, and the fact that Odoo core defines no rate limit — a 429 comes
from the hosting layer.

### odoo://api/version-drift

Every ORM rename since Odoo 15.2 with its replacement, JSON-2 impact and PR link: `name_get` →
`display_name`, `args` → `domain`, `read_group` → `formatted_read_group`, `check_access_rights` →
`has_access` (callable on 19.0 only, removed since 19.1), `group_operator` → `aggregator`, `search_fetch` is
`@api.private`, dynamic dates in 19.0… Since v1.19.0 it also covers what changed after 19.0: removed methods
and domain operators (19.1), `ir.attachment.datas` → `raw` (19.3), `ir.access` and the mandatory `rpc` key
scope (19.4), binary fields read as a dict (20.0).

### odoo://api/x2many-commands

The seven literal `[code, id, value]` triples accepted over RPC (`Command.link()` and the constant
names do not exist in JSON), with worked examples and the `[3, id, 0]` caveat: on a one2many whose
inverse has `ondelete='cascade'` (e.g. `sale.order.line.order_id`) it deletes the line.

### odoo://api/datetime

Server formats (`YYYY-MM-DD`, `YYYY-MM-DD HH:MM:SS`, no `T`, no offset), UTC storage with
client-side timezone conversion, the 19.0 dynamic domain values (`"today"`, `"-3d +1H"`,
`"=monday -1w"`) and the 17.3 date parts (`"date.month_number"`).

### odoo://api/mail-thread

The keyword-only `message_post` signature (`body_is_html`, `subtype_xmlid`, `partner_ids`;
returns `[message_id]`), the context keys that silence notifications on bulk writes
(`mail_notrack`, `tracking_disable`, `mail_create_nosubscribe`, `mail_create_nolog`,
`mail_notify_force_send`…), followers and the `activity_schedule` / `activity_feedback` helpers.

### odoo://api/security-model

How access rights (additive), record rules (default-allow; global rules AND, group rules OR) and
field groups (vanish from `fields_get`) compose, and the callable checks: `has_access`,
`has_group`. `check_access` is `@api.private`.

### odoo://api/web-read

The nested `specification` of `web_read`, `web_search_read`, `web_name_search` and `web_save` —
one call reads a record and its relations at any depth. `web_save` is a real write.

### odoo://api/xmlids

`ir.model.data.check_object_reference(module, xml_id)` as the only public XML-id resolver
(`env.ref()` does not exist over JSON-2), plus the constraints on custom models (`x_` prefix,
`state='manual'`, no methods) and fields (no computed fields via `ir.model.fields`).

### odoo://api-index

Live catalogue built from `/doc-bearer/index.json`: installed modules in dependency order and
every model readable by the API user with its field and method counts. Compacted from ~2.4 MB to
~90 KB, cached 5 minutes per `(url, username)` so registry users never share a group-filtered
index. Needs `api_doc.group_allow_doc`; otherwise returns an actionable error pointing at
`odoo://models`.

### odoo://session

Who the API key is: `uid`, `login`, `lang`, `tz`, current company, allowed companies and installed
languages (`res.users/context_get` + `res.lang/get_installed`). Read it before interpreting
datetimes (UTC → `tz`) or passing `allowed_company_ids` / `lang` in a context.

---

## Usage pattern

Always follow this discovery flow:

```
1. odoo://find-model/{concept}        # Find the model
2. odoo://model/{name}/quick-schema   # Get field names (token-efficient)
3. odoo://methods/{model}             # Check available methods
4. execute_method(...)                # Execute with correct params
```
