---
name: linkedin-cta-generator
description: >
  Writes CTA variations for LinkedIn posts, profiles, and DMs. Tests urgency vs. value framing.
  Use this skill whenever someone asks to "write a CTA", "improve my call to action", "make my
  posts convert better", "what should I say at the end of my post", "write CTAs for this content",
  or "optimize my profile CTA". Also trigger when someone says their content isn't generating
  conversations or their profile isn't converting viewers to action. Every conversion point
  needs a tested CTA — this skill writes them.
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: on-demand
---

# LinkedIn CTA Generator

Small CTA changes create large pipeline shifts. The difference between "What do you think?" and "Comment 'AUDIT' for the framework" is the difference between 3 comments and 300 leads. This skill writes tested CTAs for every conversion point: posts, profiles, and DMs.

---

## The Three CTA Types

Different contexts need different CTAs. Identify which type before writing:

| Type | Context | Goal |
|------|---------|------|
| **Post CTA** | End of a LinkedIn post | Drive comments, DMs, link clicks, or saves |
| **Profile CTA** | Headline, about section, featured section | Convert a profile visitor into a lead |
| **DM CTA** | End of an outbound or follow-up DM | Get a reply, a booking, or a yes/no |

---

## Inputs Needed

Ask the user (one AskUserQuestion call):

1. **Context** — post, profile, or DM?
2. **Desired action** — what specifically should the person do? (comment, DM, book a call, click a link, reply yes/no)
3. **Offer or value hook** — what are they getting if they take the action? (a framework, a call, an audit, a playbook)
4. **ICP** — who is this for?
5. **Tone** — direct and bold, or low-pressure and value-first?

---

## Step 1: Post CTAs

Write 5 variants across these frameworks:

### Framework 1: Comment Gate (highest engagement)
Creates an action that's easy to take and triggers a DM funnel or comment notification.
```
Comment "[KEYWORD]" below and I'll DM you [specific asset].
```

### Framework 2: Direct Ask (high clarity)
States exactly what to do with no ambiguity.
```
If you want [specific outcome], DM me "[keyword]" and I'll show you how.
```

### Framework 3: Soft Ask with Value Framing (lower friction)
Reduces the "sales" feel by leading with value over ask.
```
I put together [specific asset] that [specific outcome]. DM me and I'll send it over.
```

### Framework 4: Question CTA (drives comments for algorithm)
Only use when the question is genuinely interesting to the ICP — not when it's fishing for engagement.
```
[Genuinely debatable question about the post topic that the ICP would actually answer]
```

### Framework 5: Social Proof + Action
Combines a result signal with the ask.
```
[X] [ICPs] have [done this / gotten this result]. If you want [outcome], [specific action].
```

**Evaluation criteria for each:**
- Friction level (1=easy, 5=hard commitment)
- Expected conversion rate given the post topic and ICP
- Automation-compatible? (can it trigger a DM funnel?)

Recommend the strongest 1-2 with rationale.

---

## Step 2: Profile CTAs

Write 3 variants for each profile location:

### Headline CTA
The headline has limited space — the CTA is implicit, but can be made more explicit with a micro-action.
```
[Core offer] | DM me "[keyword]" to get started
[Core offer] | Book a free call: [link]
[Core offer] | Get the free [asset]: [link]
```

### About Section CTA (closing line)
This is the most read part of the about section. One action. No options.
```
DM me "[keyword]" and I'll send you [specific asset].
Book a free [call name] at [link] — [one-line description of what they get].
Reply to this message with "[keyword]" if you want [outcome].
```

### Featured Section CTA (item title + description)
The featured section item title is the hook. The description is 150 chars to close the loop.
```
Title: [Lead magnet name — outcome-first]
Description: [What it does + micro-CTA: "Get it free — comment [keyword] on my latest post"]
```

---

## Step 3: DM CTAs

The DM CTA is the most delicate. It must create forward motion without pressure.

Write 4 variants across urgency levels:

**Level 1 — Zero pressure (best for cold or early-stage)**
```
Worth a quick conversation?
```
```
Let me know if [timing] works for you — happy to keep it to 20 minutes.
```

**Level 2 — Light urgency (best for warm leads)**
```
I have [X] spots open for [call type] this week — would [day] or [day] work?
```
```
I'm putting together [cohort / batch / group] — [specific outcome]. Want in?
```

**Level 3 — Value + ask (best for leads who've shown interest)**
```
I can show you [specific thing] in 20 minutes — no pitch, just [specific outcome]. Is that worth it?
```

**Level 4 — Binary close (best for follow-ups)**
```
Still relevant, or should I mark this as a bad time?
```
```
Quick yes or no: still dealing with [problem]?
```

---

## Output Format

```
# CTA Variations — [Context: Post / Profile / DM]

## Recommended CTAs (in priority order)

**Option 1 — [Framework name]**
[CTA text]
Why: [1 sentence on why this wins for this context]
Friction level: [1-5]
Works with automation: [Yes/No]

**Option 2 — [Framework name]**
[CTA text]
Why: [1 sentence]

**Option 3 — [Framework name]**
[CTA text]
Why: [1 sentence]

---

## A/B Test Recommendation
Run [Option 1] for [X posts/days], then switch to [Option 2].
Track: [specific metric — comment rate, DM rate, booking rate]
```

---

## What Never Works

- **"What do you think?"** — signals weak ending, produces low-quality comments
- **Multiple CTAs** — "comment, DM me, or book a call" produces zero action
- **Vague asks** — "reach out if interested" doesn't tell them what to do or why right now
- **Salesy closings** — "Don't miss this opportunity" / "Limited spots available" without proof of demand
- **Asking for a call in the first DM** — the ask comes after the relationship is established
