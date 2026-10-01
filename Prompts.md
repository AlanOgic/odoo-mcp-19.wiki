# Prompts

Guided workflow prompts help you accomplish common tasks. There are **19** prompts: 12 generic guided workflows plus 7 `cyanview-*` workflow skill prompts.

## Discovery prompts

### odoo-exploration

Discover your Odoo instance capabilities.

```
Use prompt: odoo-exploration
```

Returns overview of installed modules, available models, and key features.

### search-records

Search for records in a model.

```
Use prompt: search-records
```

Takes a `model` parameter (default: `res.partner`). Guides you through schema introspection and then executing a search_read query.

### odoo-api-reference

Quick API reference card.

```
Use prompt: odoo-api-reference
```

Returns summary of tools, resources, and common patterns.

---

## Business workflow prompts

### ar-aging-report

Accounts receivable aging analysis.

```
Use prompt: ar-aging-report
```

Generates aging buckets (current, 30, 60, 90+ days) by customer.

### inventory-check

Stock levels analysis.

```
Use prompt: inventory-check
```

Shows:
- Current stock by location
- Low stock alerts
- Incoming/outgoing movements

### crm-pipeline

Sales pipeline analysis.

```
Use prompt: crm-pipeline
```

Displays:
- Opportunities by stage
- Expected revenue
- Win/loss rates

### customer-360

Complete customer view.

```
Use prompt: customer-360
```

Aggregates:
- Contact information
- Sales history
- Open invoices
- Support tickets
- Recent communications

### daily-operations

Operations dashboard.

```
Use prompt: daily-operations
```

Overview of:
- Pending deliveries
- Orders to invoice
- Low stock alerts
- Overdue tasks

---

## Query builder prompts

### domain-builder

Interactive domain filter construction.

```
Use prompt: domain-builder
```

Helps you build complex domain filters step by step.

### hierarchical-query

Guide for parent/child tree queries.

```
Use prompt: hierarchical-query
```

Examples for querying:
- Product categories
- Department hierarchies
- Account structures

### paginated-search

Pagination patterns.

```
Use prompt: paginated-search
```

Shows how to:
1. Get total count
2. Calculate pages
3. Fetch each page

### aggregation-report

Create `formatted_read_group` reports (`read_group` only exists on Odoo 19.0 — removed since Odoo Online 19.1).

```
Use prompt: aggregation-report
```

Guides you through:
- Choosing aggregators
- Setting up groupby
- Date period grouping

---

## Cyanview workflow skill prompts (7)

These prompts serve curated Cyanview workflow skills (bodies loaded from packaged `skills/*.md`). In **multi-user mode** each one is gated per user against the `user_skills` allowlist — `list_prompts` is filtered and `get_prompt` is re-enforced, failing closed without an access token. Generic prompts stay visible to everyone.

Since v2.0.1 every prompt that queries Odoo opens on a **Step 0 — Identify the user**: it reads `odoo://session` and the caller's `res.users` record, then uses `USER_ID` (a `res.users` id) and `USER_PARTNER_ID` (a `res.partner` id) wherever the workflow filters or writes on the current user. Each colleague therefore gets results for their own Odoo account. If the session is not authenticated, the prompt stops rather than guessing an identity.

The prompts name this server's tools without a client prefix (`execute_method`, `read_resource`, `batch_execute`): each client exposes the server under its own prefix, and the bare name resolves in all of them.

| Prompt | Purpose |
|--------|---------|
| `cyanview-quote` | Build a Cyanview sales quotation |
| `cyanview-rma` | Manage an RMA / repair order |
| `cyanview-customer-360` | Full 360° customer briefing |
| `cyanview-serial-tracker` | Trace a device by serial number |
| `cyanview-project-designer` | Design a camera-control system |
| `cyanview-shipping-watchdog` | Audit unshipped / overdue orders |
| `cyanview-inventory-watchdog` | Monitor stock levels and reorders |

---

## Using prompts

In Claude Desktop, reference the prompt name:

> "Run ar-aging-report for all customers"

> "Use the inventory-check prompt for product 42"

The MCP server returns the prompt content, and Claude follows the guided workflow.
