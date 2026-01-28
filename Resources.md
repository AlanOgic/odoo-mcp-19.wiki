# Resources

Resources provide read-only discovery and documentation. Use them to explore your Odoo instance before executing queries.

## Model discovery

### odoo://models

List all models in your Odoo instance.

```
→ Returns: List of model names with descriptions
```

### odoo://find-model/{concept}

Translate business terms to technical model names.

```
odoo://find-model/invoice     → account.move
odoo://find-model/customer    → res.partner
odoo://find-model/quotation   → sale.order
odoo://find-model/timesheet   → account.analytic.line
```

### odoo://concepts

View all business term → model mappings.

---

## Schema introspection

### odoo://model/{name}/schema

Get complete field definitions for a model.

```
odoo://model/sale.order/schema

→ Returns:
  - Field names and types
  - Required fields
  - Relational field targets
  - Selection options
  - Default values
```

### odoo://model/{name}/docs

Get rich documentation from Odoo metadata.

```
odoo://model/sale.order/docs

→ Returns:
  - Field labels (user-visible names)
  - Help text
  - Selection option labels
```

---

## Method discovery

### odoo://methods/{model}

Discover available methods on a model.

```
odoo://methods/sale.order

→ Returns 4 categories:
  - read_methods: search, search_read, read, read_group
  - write_methods: create, write, unlink, copy
  - introspection_methods: fields_get, default_get
  - special_methods: action_confirm, _create_invoices, etc.
```

### odoo://actions/{model}

Find all server actions for a model.

```
odoo://actions/account.move

→ Returns: Available action_* and button_* methods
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

Guide for `read_group` aggregation.

**Aggregators**: `sum`, `avg`, `min`, `max`, `count_distinct`, `array_agg`, `__count`

**Date grouping**: `:day`, `:week`, `:month`, `:quarter`, `:year`

```python
execute_method("sale.order", "read_group",
    args_json='[[]]',
    kwargs_json='{"fields": ["amount_total:sum"], "groupby": ["partner_id"]}'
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

---

## Usage pattern

Always follow this discovery flow:

```
1. odoo://find-model/{concept}     # Find the model
2. odoo://model/{name}/schema      # Get field names
3. odoo://methods/{model}          # Check available methods
4. execute_method(...)             # Execute with correct params
```
