---
name: linkedin-dm-funnel-builder
description: >
  Creates multi-step LinkedIn DM sequences triggered by post engagement keywords. Automates
  comment-to-DM lead capture. Use this skill whenever someone asks to "build a DM funnel",
  "create a comment-triggered DM sequence", "automate comment to DM", "write DM follow-up
  messages", "build a LinkedIn automation sequence", or "turn post engagement into pipeline".
  Also trigger when someone says "I have people commenting but nothing happens after".
  Do NOT use for cold connection notes (use linkedin-connection-requester).
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: on-demand (build once, run continuously)
---

# LinkedIn DM Funnel Builder

A DM funnel converts post engagement — comments, reactions, keyword triggers — into private conversations and eventually pipeline. It automates the bridge between "someone engaged with my content" and "they're in a real conversation with me."

This skill designs the full DM sequence: the trigger mechanism, the opening message, the follow-up chain, and the offer bridge.

---

## How Comment-to-DM Funnels Work

1. **You post** a piece of content with a comment trigger: "Comment 'SEND IT' and I'll DM you the playbook"
2. **Someone comments** the trigger word
3. **An automation tool** (ManyChat, Expandi, or LinkedIn automation) detects the comment and sends a DM instantly
4. **The DM sequence** delivers the promised value, then begins a conversation
5. **You continue the conversation** manually once engagement is confirmed

The sequence this skill builds works with any LinkedIn automation tool that supports keyword triggers. The messages themselves are written for maximum reply rates.

---

## Inputs Needed

Ask the user (one AskUserQuestion call):

1. **The trigger post topic** — what content will this funnel be attached to? What does the commenter expect to receive?
2. **The lead magnet or giveaway** — what are you promising? (a framework, a template, a checklist, a report, an audit)
3. **The ICP** — who is this funnel designed for?
4. **The desired outcome** — what should happen at the end of the sequence? (booked call, replied yes/no, shared the content, visited a page)
5. **Tone** — formal/professional or conversational/direct?
6. **Do they already have automation set up?** — ManyChat, Expandi, Dripify, or manual?

---

## Step 1: Design the Trigger Post CTA

Write 3 versions of the comment-gate CTA to embed at the end of the trigger post:

**Version A — Direct**
```
Comment "[KEYWORD]" below and I'll DM you [specific thing they get].
```

**Version B — Scarcity or exclusivity**
```
First [X] people who comment "[KEYWORD]" get [specific thing]. DM incoming.
```

**Version C — Question-based**
```
If you're dealing with [specific problem], comment "[KEYWORD]" — I'll send you the [asset] we use.
```

**Rules for the keyword:**
- All caps (easier to detect with automation)
- Relevant to the topic (not random)
- Short (1-2 words max)
- Creates a micro-commitment from the commenter

Recommend the strongest version with rationale.

---

## Step 2: Write the 5-Message DM Sequence

### Message 1: The Delivery (sent immediately on keyword trigger)

This message arrives within seconds of the comment. Its only job is to deliver the promised asset and open a conversation.

```
Hey [First Name],

Thanks for commenting — here's [what you promised]:
[Link or description of the asset]

Quick question while you're here — [one specific, low-stakes question relevant to the asset topic]?
```

**Rules:**
- No pitch. Not even a hint of one.
- The question must be easy to answer with 1-2 words
- Max 3 sentences before the question
- The link should go directly to the asset, not a landing page with a form (they already opted in by commenting)

---

### Message 2: Value Add (send if no reply, Day 2-3)

Adds more value. Continues the conversation without pressure.

```
Hey [First Name],

In case you're diving into [asset topic] — here's [one additional insight, tip, or resource that relates].

[The one thing most people get wrong about this topic or the one thing from the asset they should do first.]
```

**Rules:**
- Still no pitch
- One clear piece of value
- References something in the asset so it feels like a continuation, not a new outreach

---

### Message 3: Curiosity + Light Qualification (Day 5-7 if no reply)

Opens a conversation about their situation. Still no pitch — but now you're learning about them.

```
Hey [First Name],

Curious — are you dealing with [specific problem the asset addresses] right now, or more in the planning/research phase?

Just helps me know if there's something more specific I can send your way.
```

**Rules:**
- Binary question — easy to answer
- Does not assume they're a buyer
- Creates a fork: "right now" replies get moved to a sales conversation; "planning" replies get another value touch

---

### Message 4: Gentle Offer (Day 10 if "right now" response or Day 14 if no reply)

First time you mention what you do — only if they've shown engagement signals.

**If they replied "right now" to Message 3:**
```
Got it — that's exactly the stage where [what you do] tends to have the most impact.

Happy to walk you through how we'd approach [their specific situation] in a quick 20-min call — no deck, just an honest look at what's possible.

Worth a conversation?
```

**If they haven't replied at all:**
```
Hey [First Name],

Last touch — I know timing isn't always right.

If [specific problem from asset] becomes a priority, I'm easy to find here. Happy to think through it with you.

No pressure either way.
```

---

### Message 5: Exit (Day 21 if no reply — close the loop gracefully)

```
Hey [First Name],

Wrapping up my notes on this thread — nothing else coming from me after this.

If [specific trigger problem] ever becomes the thing keeping you up at night, you know where to find me.

Good luck with [something specific to their company/role if known].
```

**Rules:**
- Genuine close — not a fake "last message" that leads to another sequence
- Leave them feeling respected, not stalked

---

## Step 3: Write the Branching Logic

Document the decision tree:

```
Comment detected → Message 1 (instant)
  ↓
No reply after 2 days → Message 2
  ↓
  Reply received:
    → "Just downloading/exploring" → Value-add reply + exit (don't push)
    → Positive/curious → Skip to Message 3 immediately
    → "Not interested" → Thank them, close the loop, do not continue
  ↓
No reply after 5 days → Message 3
  ↓
  Reply: "Right now" → Message 4A (offer)
  Reply: "Planning" → Send additional resource + check in 30 days
  No reply → Message 4B (exit offer)
  ↓
No reply Day 21 → Message 5 (final close)
```

---

## Output Format

```
# DM Funnel: [Topic/Campaign Name]

## Trigger Post CTA
Recommended: [Version A/B/C]
[CTA text]
Keyword: [KEYWORD]

---

## Message Sequence

**Message 1 — Delivery (instant)**
[message text]

**Message 2 — Value Add (Day 2-3)**
[message text]

**Message 3 — Curiosity + Qualification (Day 5-7)**
[message text]

**Message 4A — Offer (if "right now")**
[message text]

**Message 4B — Soft Exit (if no reply)**
[message text]

**Message 5 — Final Close (Day 21)**
[message text]

---

## Branching Logic
[Decision tree from Step 3]

---

## Setup Notes
- Automation tool: [recommended based on what user has]
- Keyword to trigger: [KEYWORD]
- Manually review: any reply to Message 3 before sending Message 4
```
