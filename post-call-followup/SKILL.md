---
name: post-call-followup
description: >
  Processes post-call commitments and drafts follow-through artifacts for human-in-loop approval.
  Use when Will has finished a call and needs to send material, write a follow-up email, build a
  proposal, or complete any other commitment made during the call. Trigger when working with
  Circleback webhooks, #followups Slack messages, or any follow-up action from a sales or client call.
---

## Overview

Turns call commitments into drafted follow-ups without requiring Will to start from scratch.
Two inputs feed the same pipeline: Circleback (auto) and manual Slack messages (fallback).

**Flow:**
1. Commitment captured → Claude drafts artifact → posted to Slack `#followups`
2. Will reacts ✅ → Notion doc created + Attio task set
3. Will reacts ❌ → discarded

## Instructions

### Running the service

```bash
cd Skills/post-call-followup
npm install      # first time only
npm start        # runs on port 3001
```

Runs persistently. On the DO Droplet: `pm2 start index.ts --interpreter tsx`

### Environment variables required

Add to `Skills/.env.local`:
```
SLACK_BOT_TOKEN=xoxb-...
SLACK_FOLLOWUPS_CHANNEL_ID=C...
```
`CIRCLEBACK_WEBHOOK_SECRET` and `ATTIO_API_KEY` already present.

### Slack App setup (one-time)

1. Go to https://api.slack.com/apps → Create New App → From scratch
2. App name: **Follow-Through** | Workspace: Catalyst
3. OAuth & Permissions → Bot Token Scopes: `channels:history`, `channels:read`, `reactions:read`, `reactions:write`, `chat:write`
4. Install to workspace → copy **Bot Token** (`xoxb-...`) → add to `.env.local`
5. In Slack: invite the bot to `#followups` with `/invite @follow-through`
6. Copy the `#followups` channel ID (right-click channel → Copy link, last segment) → add to `.env.local`

### Circleback webhook setup (one-time)

In Circleback → Settings → Integrations → Webhooks:
- URL: `http://143.110.239.252:3001/webhook/circleback`
- Events: Meeting completed / Action items created

### Manual Slack usage

Post any commitment in `#followups`:
```
send the GTM strategy deck to Nick Hershey by Friday
follow up with Ben at Page about the research brief
send proposal to Acme Corp — they want pricing by EOW
```
The bot will reply with a draft within 3 minutes.

### Reaction controls on bot drafts

| Reaction | Action |
|----------|--------|
| ✅ | Approve → creates Notion doc + Attio task |
| ❌ | Discard → no records created |
| ✏️ | Edit → reply in thread with your corrections, re-post manually |

## Artifact types

| Type | When used | Output |
|------|-----------|--------|
| `follow-up-email` | Promised to email someone | Full email body + subject |
| `send-material` | Promised to send a specific doc/deck | Email with attachment note |
| `proposal` | Need to build a new proposal | Brief for deck-studio |
| `meeting-recap` | Promised to send a recap | Structured recap email |
| `task` | General to-do, no draft needed | Task description only |

## Key constants

```
INTERNAL_DOCS_DB = 2a971f4be48180fbbd86f28d2a5fa8e9
PORT             = 3001
POLL_INTERVAL    = 3 minutes (Slack manual messages)
REACTION_POLL    = 1 minute (approval checking)
CONTACT_CACHE    = 30 minutes (Attio contact list)
CLAUDE_MODEL     = claude-haiku-4-5-20251001
```

## Common issues

**Bot not picking up manual messages**
- Confirm `SLACK_FOLLOWUPS_CHANNEL_ID` is correct (should start with `C`)
- Confirm bot is invited to `#followups`
- Messages already marked 👀 are skipped — that's intentional

**Circleback webhooks not arriving**
- Confirm the DO Droplet IP is reachable on port 3001 (`curl http://143.110.239.252:3001/health`)
- Check Circleback webhook logs for delivery errors

**Contact not matched**
- The Attio contact list refreshes every 30 min — restart service if contact was added recently
- Bot posts ⚠️ warning but still drafts — you can assign manually in Attio

**Notion doc creation fails**
- Usually a property name mismatch — check INTERNAL_DOCS_DB schema hasn't changed
