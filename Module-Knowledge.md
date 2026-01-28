# Module knowledge

Special methods documented for 13 Odoo modules. Standard ORM methods (`create`, `write`, `search_read`) work on **all** models.

## Sales - sale.order

| Method | Description |
|--------|-------------|
| `action_confirm` | Confirm quotation to sales order |
| `action_cancel` | Cancel the order |
| `action_draft` | Reset to draft |
| `action_lock` | Lock order (prevent changes) |
| `action_unlock` | Unlock order |
| `action_quotation_send` | Send quotation by email |
| `_create_invoices` | Create invoices from orders |

**Workflow**: quotation → `action_confirm` → `_create_invoices`

---

## Accounting - account.move

| Method | Description |
|--------|-------------|
| `action_post` | Post/validate invoice |
| `button_draft` | Reset to draft |
| `button_cancel` | Cancel entry |
| `action_reverse` | Create credit note |
| `action_register_payment` | Register payment |
| `action_send_and_print` | Send invoice |

**Move types**:
- `out_invoice` - Customer invoice
- `in_invoice` - Vendor bill
- `out_refund` - Customer credit note
- `in_refund` - Vendor refund
- `entry` - Journal entry

---

## CRM - crm.lead

| Method | Description |
|--------|-------------|
| `action_set_won` | Mark as won |
| `action_set_lost` | Mark as lost |
| `convert_opportunity` | Convert lead to opportunity |
| `action_schedule_meeting` | Schedule meeting |
| `action_restore` | Restore from lost |

**Parameters for `action_set_lost`**:
- `lost_reason_id`: integer
- `lost_feedback`: string

---

## Inventory - stock.picking

| Method | Description |
|--------|-------------|
| `button_validate` | Validate transfer |
| `action_confirm` | Confirm picking |
| `action_assign` | Reserve stock |
| `action_cancel` | Cancel picking |
| `action_put_in_pack` | Pack items |
| `action_split_transfer` | Split transfer |

---

## Purchase - purchase.order

| Method | Description |
|--------|-------------|
| `button_confirm` | Confirm PO |
| `button_approve` | Approve PO |
| `button_cancel` | Cancel PO |
| `action_rfq_send` | Send RFQ |
| `action_create_invoice` | Create vendor bill |

---

## Knowledge - knowledge.article

| Method | Description |
|--------|-------------|
| `article_create` | Create article (use instead of `create`) |
| `article_duplicate` | Duplicate article |

**Important**: Use `article_create(title='...')` not `create()`.

---

## Project - project.task

| Method | Description |
|--------|-------------|
| `action_assign_to_me` | Assign to current user |
| `action_open_parent_task` | Navigate to parent |

---

## HR Expense - hr.expense

| Method | Description |
|--------|-------------|
| `action_submit_expenses` | Submit for approval |
| `action_approve_expense_sheets` | Approve expense |
| `action_refuse_expense` | Refuse with reason |

---

## HR Leave - hr.leave

| Method | Description |
|--------|-------------|
| `action_approve` | Approve request |
| `action_refuse` | Refuse request |
| `action_confirm` | Confirm (employee) |

---

## Discuss - discuss.channel

| Method | Description |
|--------|-------------|
| `channel_create` | Create channel |
| `add_members` | Add members |

---

## Mail - mail.message

**Required field**: `message_type`

| Value | Description |
|-------|-------------|
| `comment` | User comment (use for chatter) |
| `notification` | System notification |
| `email` | Incoming email |

---

## Documents - documents.document

| Method | Description |
|--------|-------------|
| `document_create` | Create document (use instead of `create`) |

---

## AI Module (Enterprise)

See [[AI Module]] for complete documentation.

| Method | Description |
|--------|-------------|
| `get_direct_response` | Generate AI response |
| `open_agent_chat` | Open chat window |
| `create_from_urls` | Create RAG sources |
