# Prompts

Guided workflow prompts help you accomplish common tasks.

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

### quote-to-cash

Complete sales workflow from quotation to payment.

```
Use prompt: quote-to-cash
```

Guides you through:
1. Create quotation
2. Add order lines
3. Confirm order
4. Create invoice
5. Register payment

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

Create read_group reports.

```
Use prompt: aggregation-report
```

Guides you through:
- Choosing aggregators
- Setting up groupby
- Date period grouping

---

## Using prompts

In Claude Desktop, reference the prompt name:

> "Use the quote-to-cash prompt to process order 123"

> "Run ar-aging-report for all customers"

The MCP server returns the prompt content, and Claude follows the guided workflow.
