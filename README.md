# Phase 1: n8n Setup and Multi-channel Architecture

## Objective
Set up the n8n environment and design the architecture that connects multiple communication channels to one centralized AI system.

## Fictional Business: EduNova Academy
An online education platform offering programming, AI and automation courses.

| # | Service | Price |
|---|---|---|
| 1 | Python Programming Course | $49 |
| 2 | AI & Automation (n8n) Course | $79 |
| 3 | Web Development Bootcamp | $99 |
| 4 | 1-on-1 Mentorship | $30/hour |
| 5 | Certificate Program | $20 |

Support hours: Mon-Sat, 9 AM - 6 PM

## Communication Channels
| Channel | n8n Node | Note |
|---|---|---|
| Website Chat | Chat Trigger | Hosted chat |
| Email | Gmail Trigger | Polls every minute |
| WhatsApp | Webhook | Simulated using POST requests |

## Architecture
Website Chat / Email / WhatsApp → n8n Triggers → Normalize Data → Customer ID → AI Agent → Reply (same channel) → CRM Database

![Architecture](../docs/architecture.png)

## What I Built
- Created the n8n project **Multi-channel AI Agent** on n8n Cloud
- Built 3 independent test workflows, one per channel
- Normalized each channel into one common format:
  `channel | sender_id | name | email | phone | message | timestamp`
- Merged the 3 channels into one master intake workflow
- Stored messages in Google Sheets (EduNova CRM)

## Key Learnings
- Every channel sends data in a different format, so **normalization** is essential
- **Test URL vs Production URL** in webhooks
- **Schema consistency**: all sources must produce the same fields, even when some are empty
- Manual Mapping vs JSON mode in the Edit Fields node

## Files
- `workflows/` : exported n8n workflow JSON files
- `../screenshots/phase-1/` : execution and output proofs

## Status
✅ Completed
