---
name: linkedin-connection-requester
description: >
  Writes personalized LinkedIn connection request notes based on the target profile — no templates.
  Use this skill whenever someone asks to "write connection request notes", "personalize outreach",
  "write connection messages for a prospect list", "scale outreach without sounding robotic", or
  "generate connection notes for [list of people]". Works for single profiles and batches.
  Do NOT use for DM sequences after connecting (use linkedin-dm-funnel-builder) or
  cold email (use a separate email skill).
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: on-demand (batch or single)
---

# LinkedIn Connection Requester

A connection request note has one job: get accepted. It does not pitch. It does not explain your service. It does not use a template the recipient has seen 50 times. It creates a brief, specific, human reason to connect — nothing more.

This skill writes notes that feel handwritten, not automated. Acceptance rates on non-personalized notes average 30%. Well-personalized notes average 65%+.

---

## Inputs Needed

For each prospect, you need at least 2 of the following signal sources:

- **LinkedIn profile URL** (ideal — pull their headline, about, recent posts, experience)
- **Recent post or comment they wrote** — a specific thing they said publicly
- **Company or role context** — what they do, what stage they're at, what their team is building
- **Shared context** — mutual connections, events attended, content they engaged with
- **ICP relevance signal** — why this person specifically fits the outreach goal

If the user provides a list of profiles, ask for the batch size and the outreach goal (what should the accepted connection enable?).

---

## The Rules

**What a good connection note IS:**
- Specific to this person — references something real (a post, a role, a company milestone)
- Short — under 200 characters (LinkedIn's hard limit is 300; stay under 200 to leave room for mobile display)
- Curious, not salesy — creates a reason to connect without making an ask
- Human — sounds like it was written by a person who actually looked at their profile

**What a good connection note IS NOT:**
- A pitch — never mention your service, offer, or what you can do for them
- A template — if you could send it to 100 people without changing a word, it fails
- Flattery — "I love your content" without specificity is invisible noise
- An ask — no "would love to chat", no "book a call", no "reply if interested"

---

## Step 1: Profile Research

For each prospect, extract the following before writing:

1. **One specific thing they've done or said recently** — a post topic, a company announcement, a career move, a comment on someone else's content
2. **What they're building toward** — their current role focus, company stage, or stated goal
3. **A shared lens** — an industry perspective, a challenge, or a topic you both operate in
4. **The human detail** — something that makes them a person, not just a title (career change, something they're proud of, a niche they own)

If you only have a LinkedIn URL, use WebFetch or the LinkedIn MCP tools to pull their recent posts and profile data.

---

## Step 2: Write the Note

Use one of these five note structures based on the strongest signal available:

### Structure 1: Specific Post Reference
Use when: They've recently written or shared something you can reference specifically.
```
[First name], saw your post on [specific topic — 3-5 words]. [One sentence reaction that adds perspective or shows you actually read it]. Would be good to be connected.
```
Example: "Sarah, saw your post on pipeline velocity benchmarks. The point about SDR ramp time rarely factoring in data quality was the part most people miss. Would be good to be connected."

### Structure 2: Career Move or Milestone
Use when: They've recently changed roles, raised funding, launched something, or hit a milestone.
```
[First name], congrats on [specific milestone]. [One sentence showing you understand what that means for their work]. Good to be connected as you [what they're building].
```
Example: "Marcus, congrats on the Series A. Scaling a GTM team from 3 to 12 in that window is where the playbook really gets tested. Good to be connected as you build it out."

### Structure 3: Shared Context
Use when: Mutual connection, shared event, shared audience, or shared challenge.
```
[First name], [mutual connection / shared context] — [one sentence on why that makes the connection relevant]. Good to be in each other's networks.
```
Example: "Jordan, noticed we're both connected to Ben Gruber and both working in the fintech GTM space. Good to be in each other's networks."

### Structure 4: Perspective Share
Use when: They're in a space where you have a POV worth sharing, and you want to create a conversation anchor.
```
[First name], been watching [what they're building/doing] closely — [one sentence with a genuine observation, not flattery]. Would be good to be connected.
```
Example: "Claire, been watching how you're positioning [Company] in the mid-market segment closely — most companies at that stage over-invest in inbound before the motion is proven. Would be good to be connected."

### Structure 5: Simple ICP Signal (lowest context required)
Use when: You have limited information but a clear reason they fit.
```
[First name], [one observation about their role or company] — [one sentence why that makes the connection relevant to you]. Good to be connected.
```
Example: "Tom, building a content-led GTM motion at a pre-Series B company is a specific window that most agencies never quite get right. Good to be connected."

---

## Step 3: Quality Check

Before finalizing, verify each note passes:

- [ ] Under 200 characters (hard check — count them)
- [ ] References something specific to this person (not a template phrase)
- [ ] No mention of services, offers, or asks
- [ ] Ends with a neutral connection close ("good to be connected" / "good to have you in my network")
- [ ] First-name only, no last name
- [ ] No exclamation points

If any check fails, rewrite before delivering.

---

## Output Format

For single prospect:
```
[Name] — [Company]
Note: [connection request text]
Character count: [X]/300
Signal used: [what specific piece of info informed this note]
```

For batch (list format):
```
| Name | Company | Connection Note | Chars | Signal |
|------|---------|-----------------|-------|--------|
| [name] | [co] | [note] | [X] | [signal type] |
```

After the batch, add:
**Notes that need more research:** [list any where signal was too thin to personalize well]

---

## Scaling Notes

When writing for a batch of 20+ prospects:
- Group by signal type (post reference / career move / shared context) — write the best example of each first, then adapt
- Flag any where the only available signal is their job title — these need more research before sending
- Never reuse the same opening phrase in the same week's batch — vary the structure

The goal is that each recipient feels like the only person who got this note. Even at 100/week, that standard is achievable if the research is there.
