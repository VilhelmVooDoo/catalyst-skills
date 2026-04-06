---
name: linkedin-followup-sequencer
description: >
  Writes timed follow-up messages for LinkedIn leads who went quiet. Escalates or exits
  gracefully. Use this skill whenever someone asks to "write follow-up messages", "re-engage
  ghosted prospects", "what do I say to someone who didn't reply", "build a follow-up sequence",
  "recover lost conversations", or "follow up with [specific person or list]". Most deals close
  on follow-up 3-5 — this skill writes all of them. Do NOT use for initial cold outreach
  (use linkedin-connection-requester) or DM funnel automation (use linkedin-dm-funnel-builder).
metadata:
  author: Catalyst GTM Agency
  version: 1.0.0
  category: linkedin-lead-gen
  dependencies: none
  schedule: on-demand (triggered when a lead goes quiet)
---

# LinkedIn Follow-Up Sequencer

Most deals close on follow-up 3-5. Most people stop after 1. The gap between "they didn't reply" and "they're not interested" is almost always timing — not fit. This skill writes the follow-up sequence that closes the timing gap gracefully.

The goal: stay present without being annoying. Add value without pitching. Create forward motion without pressure.

---

## The Core Principle

Every follow-up has a job. It doesn't exist just to bump the thread — it needs to do one of these things:

1. **Add new value** — give them a reason to engage that they didn't have before
2. **Remove friction** — make it easier to say yes (or no)
3. **Change the angle** — approach the problem from a different direction
4. **Close the loop** — give them an easy exit so they stop feeling guilty about not replying

The sequence escalates from value → relevance → directness → exit. Never pitch before you've established value.

---

## Inputs Needed

Ask the user (one AskUserQuestion call):

1. **The lead** — name, company, role, and what stage of conversation they went quiet in (just connected? After you sent a DM? After a call? After you sent a proposal?)
2. **Last message sent** — what was the last thing you said before they went quiet?
3. **Time since last contact** — days, weeks?
4. **Their ICP fit** — how strong is this lead? (Tier 1-4 from lead-scorer, or describe)
5. **What you offered or discussed** — so follow-ups can be contextual, not generic

---

## Step 1: Diagnose Why They Went Quiet

Different silence types need different approaches:

| Silence Type | What Happened | Approach |
|-------------|---------------|----------|
| **Post-connect silence** | Connected but never replied to first DM | They got busy; add value, don't repeat the ask |
| **Mid-conversation silence** | Was engaged, then stopped | Something changed; check in, don't push |
| **Post-call silence** | Had a call, never followed up on next steps | They need a nudge + easy path to yes/no |
| **Post-proposal silence** | Received your offer, went dark | Timing or budget issue; give an easy out |
| **Re-engagement** | Connected months ago, no action | Cold start; re-establish context before any ask |

Identify the silence type before writing — it determines the tone of the entire sequence.

---

## Step 2: Write the 5-Message Sequence

Adapt from the silence type, but follow this structure:

### Message 1: Value Drop (Day 3-5 after going quiet)

No mention of the previous message. Just new value.

```
Hey [First Name],

[Relevant article / post / tool / data point you came across] — thought of you given [what they're building or dealing with].

[1 sentence on why this is specifically relevant to them — not "I thought you'd find this interesting"]
```

**Rules:**
- No "just checking in" — this phrase is banned
- No reference to the previous message
- The value must be genuinely relevant — not a pretense to bump the thread

---

### Message 2: Angle Change (Day 7-10 if no reply)

Re-approach from a different angle. Reference something new about their world.

```
Hey [First Name],

Saw [a post they wrote / news about their company / something relevant that happened in their space]. [1 sentence observation that shows you've been paying attention — not flattery, something substantive]

Curious if [specific question relevant to the new angle]. Might be worth a quick conversation.
```

**Rules:**
- The new angle must be genuinely different — not the same pitch from a different direction
- The question should be easy to answer with 2-3 words

---

### Message 3: Direct Relevance Check (Day 14-17 if no reply)

First time you acknowledge directly that you've reached out before. Light, not needy.

```
Hey [First Name],

I know I've sent a couple of messages — I don't want to be the person who won't take a hint.

But I keep coming back to [specific reason this person specifically is worth pursuing — their company stage, a problem they mentioned, something they posted about]. That's why I've stayed in touch.

If [the thing you help with] isn't a priority right now, totally fine. Just let me know and I'll stop bugging you.
```

**Rules:**
- Acknowledge the silence without apologizing excessively
- Give them permission to say no — this makes them feel safe replying even if the answer is no
- The "why I stayed in touch" reason must be specific to them

---

### Message 4: Value + Soft Close (Day 21-25 if no reply)

Last value add before the exit. Make the ask clear and low-pressure.

```
Hey [First Name],

Last thing — I'm putting together [relevant resource / cohort / group / report] for [ICP profile]. Thought you should be included given [specific reason].

If you want it, [very easy action — "reply 'yes'" or "just say the word"]. If not, no worries — I'll leave you alone after this.
```

---

### Message 5: The Exit (Day 28-35 if no reply)

The genuine close. Not a fake "last message." Actually close the loop.

```
Hey [First Name],

Closing out my notes on our conversation — not going to keep reaching out after this.

If [the problem or opportunity you've been discussing] ever becomes the priority, I'm easy to find here. Good luck with [something specific to their company or role].
```

**Rules:**
- This must be a real close — don't send a 6th message
- The "good luck with" line should reference something real (their product launch, a fundraise, their team growth)
- No CTA. No ask. Just a human close.

---

## Step 3: Adapt for the Silence Type

**Post-call silence** — skip Message 1 (value drop); open with a direct recap:
```
Message 1: "Hey [Name], wanted to recap what we discussed on [day] — [2-3 bullet points of what was covered]. If [next step from call] is still something you want to explore, I can [easy specific action]. If the timing's changed, totally understand — just let me know."
```

**Post-proposal silence** — Message 3 becomes:
```
"I know proposals have a way of sitting in the inbox longer than intended. If the budget or timing has shifted, I can adjust the scope — it doesn't have to be an all-or-nothing conversation. Worth a 10-minute call to revisit?"
```

**Re-engagement (cold start)** — Message 1 re-establishes context:
```
"Hey [Name], we connected a few months back — [brief reason why you connected]. [What's changed since then that makes this relevant again]. Worth a quick conversation now?"
```

---

## Output Format

```
# Follow-Up Sequence — [Name] at [Company]
Silence type: [post-connect / mid-conversation / post-call / post-proposal / re-engagement]
Last contact: [X days ago]
Last message sent: [brief summary]

---

**Message 1 — Value Drop (send Day [X])**
[message text]

**Message 2 — Angle Change (send Day [X])**
[message text]

**Message 3 — Relevance Check (send Day [X])**
[message text]

**Message 4 — Value + Soft Close (send Day [X])**
[message text]

**Message 5 — Exit (send Day [X])**
[message text]

---

Notes:
- [Any context-specific notes on tone, timing, or what to watch for in replies]
- If they reply to any message: [instruction on how to continue the conversation]
```
