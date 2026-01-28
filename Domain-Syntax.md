# Domain syntax

Build search filters using Odoo's domain language.

## Basic syntax

A domain is a list of conditions:

```python
[("field", "operator", value)]
```

Multiple conditions are AND by default:

```python
[("is_company", "=", True), ("country_id.code", "=", "US")]
# Both conditions must match
```

## Comparison operators

| Operator | Description | Example |
|----------|-------------|---------|
| `=` | Equals | `["state", "=", "draft"]` |
| `!=` | Not equals | `["state", "!=", "cancel"]` |
| `>` | Greater than | `["amount", ">", 1000]` |
| `>=` | Greater or equal | `["date", ">=", "2024-01-01"]` |
| `<` | Less than | `["qty", "<", 10]` |
| `<=` | Less or equal | `["priority", "<=", 2]` |
| `=?` | Equals if set | `["partner_id", "=?", False]` |

## List operators

| Operator | Description | Example |
|----------|-------------|---------|
| `in` | Value in list | `["state", "in", ["draft", "sent"]]` |
| `not in` | Value not in list | `["state", "not in", ["cancel"]]` |

## Text operators

| Operator | Description | Example |
|----------|-------------|---------|
| `like` | Pattern match (case-sensitive) | `["name", "like", "test"]` |
| `ilike` | Pattern match (case-insensitive) | `["email", "ilike", "@gmail"]` |
| `=like` | Exact pattern (manual wildcards) | `["code", "=like", "SO%"]` |
| `=ilike` | Exact pattern (case-insensitive) | `["name", "=ilike", "john%"]` |
| `not like` | Negated like | `["name", "not like", "test"]` |
| `not ilike` | Negated ilike | `["email", "not ilike", "spam"]` |

**Note**: `like` and `ilike` automatically add `%` wildcards. Use `=like` for manual control.

## Hierarchical operators

| Operator | Description | Example |
|----------|-------------|---------|
| `child_of` | Record or descendants | `["category_id", "child_of", 5]` |
| `parent_of` | Record or ancestors | `["id", "parent_of", 10]` |

Works on models with `parent_id` field.

## Relational operators

| Operator | Description | Example |
|----------|-------------|---------|
| `any` | Any related record matches | `["order_line", "any", [["product_id", "=", 1]]]` |
| `not any` | No related record matches | `["invoice_ids", "not any", [["state", "=", "posted"]]]` |

Works on One2many and Many2many fields.

## Logic operators

Use prefix notation (Polish notation):

| Operator | Description | Example |
|----------|-------------|---------|
| `&` | AND (default) | `["&", ("a", "=", 1), ("b", "=", 2)]` |
| `\|` | OR | `["\|", ("state", "=", "draft"), ("state", "=", "sent")]` |
| `!` | NOT | `["!", ("active", "=", False)]` |

## Dot notation

Access related fields:

```python
["partner_id.country_id.code", "=", "US"]
["order_id.partner_id.is_company", "=", True]
```

## Complex examples

### OR condition

```python
["|", ("state", "=", "draft"), ("state", "=", "sent")]
```

### Multiple OR

```python
["|", "|", ("state", "=", "draft"), ("state", "=", "sent"), ("state", "=", "sale")]
```

### AND with OR

```python
["&",
    ("is_company", "=", True),
    "|",
        ("country_id.code", "=", "US"),
        ("country_id.code", "=", "CA")
]
# Companies in US or Canada
```

### Negation

```python
["!", ("active", "=", False)]
# Same as: ("active", "=", True)
```

### Any (relational)

```python
["order_line", "any", [
    ("product_id.categ_id", "child_of", 5)
]]
# Orders with any line in category 5 or descendants
```

### Date range

```python
["&",
    ("date_order", ">=", "2024-01-01"),
    ("date_order", "<", "2024-02-01")
]
```

## Common patterns

### Active records only

```python
[("active", "=", True)]
```

### This month

```python
["&",
    ("date", ">=", "2024-01-01"),
    ("date", "<=", "2024-01-31")
]
```

### Not empty

```python
[("email", "!=", False)]
```

### Current user's records

```python
[("user_id", "=", uid)]  # uid from context
```

### Children of category

```python
[("categ_id", "child_of", parent_category_id)]
```
