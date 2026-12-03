# Phase 3: Unified Customer Profile and Simulated CRM

Part of the **Multi-channel AI Agent** project (n8n) built during the Big Brains AI Automation Internship.

## Objective
Store customers from all communication channels in one centralized CRM, so one customer has **one profile** no matter which channel they use.

## CRM: "Multi-channel AI CRM" (Google Sheets)

### Customers tab (1 customer = 1 row)
| Field | Description |
|---|---|
| `customer_id` | Stable ID generated from the customer's email/phone |
| `name` | Customer name |
| `email` | Email address (identity key) |
| `phone` | Phone number |
| `company` | Company (optional) |
| `preferred_channel` | Latest channel used |
| `first_interaction` | First contact time |
| `last_interaction` | Latest contact time |
| `customer_status` | Customer status (e.g. Active) |

### Conversations tab (1 message = 1 row)
| Field | Description |
|---|---|
| `conversation_id` | Unique conversation entry ID |
| `customer_id` | Link to the Customers tab (foreign key) |
| `channel` | `whatsapp`, `email` or `website_chat` |
| `message_id` | Unique message ID from Phase 2 |
| `message` | Message content |
| `sender_type` | `customer` (AI replies in a later phase) |
| `timestamp` | Time of the message |
| `intent` | Filled by the AI agent in a later phase |
| `response` | Filled by the AI agent in a later phase |

Relationship: **one customer → many conversations** (one-to-many).

## Workflow Logic
```
WhatsApp / Email / Website Chat
        ▼
Normalize (Edit Fields)
        ▼
Customers: Append or Update Row (match on email)
   ├─ Customer not found → create new customer record
   └─ Customer found     → update last_interaction and preferred_channel
        ▼
Conversations: Append Row (message saved with customer_id)
```

## Identity Resolution
- The customer's **email** is the identity key
- Email is extracted from the message text for WhatsApp and Website Chat, and from the `From` header for Email
- `customer_id` is generated from the email, so the **same customer always gets the same ID**

## Test: Same Customer, Two Channels
| Step | Channel | Message |
|---|---|---|
| 1 | WhatsApp | "Hi, my email is sara.khan@gmail.com. What is the Python course fee?" |
| 2 | Website Chat | "I'm Sara (sara.khan@gmail.com), do you offer a certificate?" |

**Result:**
- Customers tab: **1 row** (one unified profile)
- Conversations tab: **2 rows** linked to the same `customer_id`

## Issues Solved
- Regex was capturing a trailing full stop in emails (`sara@gmail.com.`), which created duplicate customers. Fixed with a stricter pattern and `.toLowerCase()`
- Random `customer_id` changed on every update and broke the link between tables. Fixed by generating it from the email

## Key Learnings
- Upsert (update if found, insert if not) with Google Sheets
- Identity resolution across channels
- One-to-many relationship and foreign keys in a simple CRM design

## Files
- `workflows/phase-3-unified-customer-crm.json` : exported n8n workflow
- `../screenshots/phase-3/` : workflow canvas, Customers tab, Conversations tab, node settings, executions

## Limitations (planned improvements)
- Customers without an email (anonymous chat) are not yet matched by phone or session ID
- `first_interaction` is overwritten on update (to be preserved in a later phase)

## Status
✅ Completed

Previous: [Phase 1 & 2](../phase-1-2-foundation/)
