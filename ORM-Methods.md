# ORM methods

Complete reference for 30 documented ORM methods. All methods work on any Odoo model.

## Search methods

### search

Find record IDs matching a domain.

```python
execute_method("res.partner", "search",
    kwargs_json='{"domain": [["is_company", "=", true]], "limit": 100}')
# Returns: [1, 5, 12, 23, ...]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `domain` | list | `[]` | Filter conditions |
| `offset` | int | `0` | Records to skip |
| `limit` | int | `100` | Max records (capped at 1000 by `execute_method`) |
| `order` | str | `None` | Sort order |

### search_count

Count matching records without loading them.

```python
execute_method("res.partner", "search_count",
    kwargs_json='{"domain": [["customer_rank", ">", 0]]}')
# Returns: 142
```

Use for pagination totals and dashboard metrics.

### search_read

Search and read in one call - most efficient for filtered data.

```python
execute_method("res.partner", "search_read",
    kwargs_json='{"domain": [["is_company", "=", true]], "fields": ["name", "email"], "limit": 10}')
# Returns: [{"id": 1, "name": "...", "email": "..."}, ...]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `domain` | list | `[]` | Filter conditions |
| `fields` | list | `None` | Fields to return (None = all) |
| `offset` | int | `0` | Records to skip |
| `limit` | int | `100` | Max records (capped at 1000 by `execute_method`) |
| `order` | str | `None` | Sort order |
| `load` | str | `'_classic_read'` | Many2one format |

### read

Read specific records by ID.

```python
execute_method("res.partner", "read",
    args_json='[[1, 2, 3]]',
    kwargs_json='{"fields": ["name", "email"]}')
```

### formatted_read_group

Aggregate data with grouping. **`read_group` only exists on Odoo 19.0 — removed since Odoo Online 19.1** (404) — use
`formatted_read_group`, where the param is `aggregates` (not `fields`) and `domain` /
`groupby` / `aggregates` all go in `kwargs_json`.

```python
execute_method("sale.order", "formatted_read_group",
    kwargs_json='{"domain": [["state", "=", "sale"]], "groupby": ["partner_id"], "aggregates": ["amount_total:sum"]}')
```

**Aggregators**: `sum`, `avg`, `min`, `max`, `count_distinct`, `__count`

**Date grouping**: `groupby: ["date_order:month"]`

---

## Write methods

### create

Create new records.

```python
# Single record
execute_method("res.partner", "create",
    args_json='[{"name": "New Partner"}]')

# Batch create (recommended)
execute_method("res.partner", "create",
    args_json='[[{"name": "Partner 1"}, {"name": "Partner 2"}]]')
```

**Relational commands for One2many**:
- `(0, 0, {values})` - Create and link new record
- `(4, id, 0)` - Link existing record (Many2many)
- `(6, 0, [ids])` - Replace all links (Many2many)

### write

Update existing records.

```python
execute_method("res.partner", "write",
    args_json='[[1, 2, 3], {"active": false}]')
```

**Relational commands**:
- `(0, 0, {values})` - Create new linked record
- `(1, id, {values})` - Update linked record
- `(2, id, 0)` - Delete linked record
- `(3, id, 0)` - Unlink without delete (Many2many)
- `(4, id, 0)` - Link existing (Many2many)
- `(5, 0, 0)` - Unlink all (Many2many)
- `(6, 0, [ids])` - Replace all (Many2many)

### unlink

Delete records.

```python
execute_method("res.partner", "unlink",
    args_json='[[1, 2, 3]]')
```

### copy

Duplicate a record.

```python
execute_method("sale.order", "copy",
    args_json='[[1]]',
    kwargs_json='{"default": {"date_order": "2025-01-15"}}')
```

---

## Introspection methods

### fields_get

Get field definitions.

```python
execute_method("res.partner", "fields_get")
# Returns: {"name": {"type": "char", "required": true, ...}, ...}
```

### default_get

Get default values for new records.

```python
execute_method("sale.order", "default_get",
    args_json='[["partner_id", "date_order", "company_id"]]')
```

### name_search

Autocomplete search for Many2one fields.

```python
execute_method("res.partner", "name_search",
    kwargs_json='{"name": "john", "limit": 10}')
# Returns: [(1, "John Doe"), (5, "Johnny Smith"), ...]
```

### name_create

Quick create with just a name.

```python
execute_method("res.partner", "name_create",
    args_json='["New Partner"]')
# Returns: (id, "New Partner")
```

### has_access

Check user permissions (access rights **and** record rules combined, since 18.0).

```python
execute_method("account.move", "has_access",
    args_json='[[15], "write"]')
# Returns: true/false — empty ids ([]) checks at model level
```

`check_access_rights` / `check_access_rule` answer on Odoo 19.0 only (`@api.deprecated`) and are removed
since Odoo Online 19.1 (404) — use `has_access`;
`check_access` raises instead of returning and is `@api.private` (403 over JSON-2).
See `odoo://api/security-model` and `odoo://api/version-drift`.

---

## Recordset methods

These methods work on recordsets (after browse/search):

| Method | Description |
|--------|-------------|
| `exists()` | Filter to records that exist |
| `ensure_one()` | Verify exactly one record |
| `filtered(func)` | Filter by function or field |
| `mapped(func)` | Map to values or related records |
| `sorted(key)` | Sort recordset |
| `grouped(key)` | Group into dict of recordsets |

---

## Environment methods

| Method | Description |
|--------|-------------|
| `with_context(**kw)` | Change context |
| `with_user(user)` | Change user |
| `with_company(company)` | Change company |
| `sudo()` | Bypass access rights |

---

## Archive methods

| Method | Description |
|--------|-------------|
| `action_archive()` | Set active=False |
| `action_unarchive()` | Set active=True |

Works on models with an `active` field.
