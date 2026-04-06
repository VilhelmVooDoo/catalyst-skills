---
name: contributor-research
description: >
  Run full onboarding research on a company and a content contributor (person). Produces a structured 6-section Research Report with executive summary, company overview, recent news, person profile, strategic context, and actionable insights. Use this skill whenever someone asks to research a company and a person together, prepare for a contributor onboarding, do deep research before a call, run the contributor research workflow, build a research dossier, or phrases like "research [company] and [person]", "prep me on [name] at [company]", "run contributor research for", "onboarding research for", "build a research report for", "who is [name] and what does [company] do". Even if the request is vague like "do the research on this contributor" — use this skill.
---

# Contributor Research

This skill produces a comprehensive research report on a company and a key person (typically a content contributor). It mirrors a 7-step research pipeline: scrape → enrich → news search → deep company research → deep person research → synthesize report.

The output is a structured 6-section Research Report that Catalyst uses during contributor onboarding to understand the prospect's business context, positioning, and strategic fit before a call or engagement.

---

## Inputs

The user should provide some combination of the following. All are optional but the more provided, the richer the report:

- **name** — The person's full name (e.g., "Daniel Lev")
- **company_url** — The company's website URL (e.g., "https://coinflow.cash/")
- **linkedin_profile** — The person's LinkedIn URL (e.g., "https://www.linkedin.com/in/daniel-m-lev/")
- **onboarding_conversation** — Any prior notes or conversation context about this person/company
- **date** — Date for the report header (defaults to today's date if not provided)
- **knowledgebase** — Any internal Catalyst context about this prospect or category

If the user provides less than company_url + name, ask for at minimum those two before proceeding. Everything else you can research.

---

## Step 0: Intake Questions

Before starting any research, ask the following questions using the `AskUserQuestion` tool. Group them into no more than 2 tool calls to avoid overwhelming the user.

**Call 1 — Core inputs (ask all at once as a multi-question block):**

1. **LinkedIn URL** — Do you have the person's LinkedIn profile URL? (e.g., linkedin.com/in/benhgruber). If yes, paste it. If no, what's their full name and company so we can look them up?
2. **Company URL** — What's the company website? (e.g., pageai.co)
3. **Existing context** — Do you have an existing brand brief, onboarding notes, or prior research on this person/company I should read first? If yes, where is the file?
4. **Purpose** — What is this research for? (Options: new client pitch call / contributor onboarding / content strategy planning / other — describe)

**Call 2 — ICP and content context (ask only if not already clear from existing files):**

5. **Their ICP** — Who are their customers? Describe the buyer: role, industry, company size, and geography if relevant. The more specific the better — this shapes the ICP psychographic section of the report.
6. **Content baseline** — Is the contributor currently posting on LinkedIn? If yes, roughly how often and what topics? If no, is this a cold start?
7. **Known pain points** — Are there any specific challenges, angles, or questions you want the research to address? (e.g., "We're not sure how to position them vs. Competitor X" or "We need a strong hook for a cold outreach email")
8. **Existing client?** — Is this an existing Catalyst client or a new prospect?

Use the answers to inform every subsequent research step. If the user is in a hurry and only answers the Call 1 questions, proceed — but flag any gaps in the report where ICP context was unavailable.

---

## Research Process

Work through these 7 steps in order. Each step feeds into the next. Be thorough — this is a pre-call dossier, not a quick summary.

### Step 1: Scrape Company Website
Use WebFetch on the company_url. Extract:
- What the product or service actually does (not just marketing language — get specific)
- Target customer and use case
- Business model signals (pricing pages, "for enterprise", etc.)
- Team or about page
- Any notable investors or partners mentioned on-site

If the URL fails or is unavailable, note this and proceed with web search.

### Step 2: Enrich Company Data
Run targeted WebSearches to fill in what the website doesn't tell you:
- Funding history (Crunchbase, TechCrunch, press releases)
- Employee count / growth trajectory (LinkedIn company page)
- Founder backgrounds
- Competitive positioning — who are they up against?
- Any notable enterprise clients or case studies mentioned publicly
- Company age and founding story

Search queries to consider:
- `"[company name]" funding raised`
- `"[company name]" crunchbase`
- `"[company name]" competitors`
- `site:linkedin.com/company/[company-slug]`

### Step 3: Enrich Person Data
Use the **LinkedIn researcher connector** as the primary source for person data. This gives richer, more reliable results than scraping.

**3a. Profile lookup** — Call `search_linkedin_for_profile` with the person's name, company, and/or LinkedIn URL if provided:
- If a `linkedin_profile` URL was provided, pass it as `linkedInProfileUrl`
- If a LinkedIn username is identifiable from the URL (e.g. `daniel-m-lev` from `/in/daniel-m-lev/`), pass it as `linkedInUsername`
- Otherwise pass `firstName`, `lastName`, and `company`

Extract from the profile result:
- Current title and company
- Full career history (previous roles, companies, tenures)
- Education
- Follower / connection count
- Summary / about section
- Skills and endorsements

**3b. Recent posts** — Call `get_linkedin_person_posts` with the person's LinkedIn profile URL to surface:
- Their posting frequency and recency
- Content themes and topics they write about
- Engagement signals (likes, comments on recent posts)
- Whether they already have an active personal brand or are dormant

If the LinkedIn connector returns no results (person not found or profile private), fall back to:
- WebFetch on the linkedin_profile URL
- WebSearch: `"[person name]" "[company name]"` and `"[person name]" interview OR podcast OR keynote`

### Step 4: Search Recent Company News
Find what's happened in the last 3-6 months:
- Funding announcements
- Product launches or major updates
- Partnership announcements
- Executive hires or departures
- Press coverage and media narrative
- Any controversy or notable challenges

Search queries to consider:
- `"[company name]" 2025 OR 2026`
- `"[company name]" announcement`
- `"[company name]" news site:techcrunch.com OR site:forbes.com OR site:businesswire.com`

### Step 5: Deep Research on Company
Synthesize everything from Steps 1–4 into a clear picture of:
- What problem they solve and how
- Where they are in their growth stage
- What's driving momentum (or headwinds)
- Their narrative in the market — how they describe themselves vs. how others describe them
- Strategic priorities based on recent moves

### Step 6: Deep Research on Person
Synthesize the person data — especially the LinkedIn profile and posts from Step 3 — into a clear profile:
- Their professional identity and how they present themselves publicly
- Content voice and posting cadence: Are they already publishing? What topics? How does the audience respond?
- Follower count and content engagement as a proxy for current brand strength (cold start vs. already building)
- What they're building toward — personal brand, career ambition, company mission
- Any obvious gaps or opportunities where Catalyst's content/GTM services would create immediate value
- Potential conversation angles: reference specific post topics or themes if found

### Step 7: Synthesize Research Report
Combine all research into the final structured report below. The ICP Psychographic Profile (Section 6) should be built from a combination of:
- What the intake questions told you about the contributor's customer
- Industry knowledge about that buyer persona
- Any clues in the contributor's own content about who they're writing for and what resonates
- Market context gathered in Steps 2 and 4

Do not write a generic ICP section. If you don't have enough specificity on the customer, flag it and make reasonable inferences based on the company's product, pricing, and category — then note the assumptions clearly.

---

## Output Format

ALWAYS produce the report using this exact structure. Do not skip sections. If data is unavailable for a section, note "Insufficient public data" and explain what was attempted.

```
# RESEARCH REPORT: [COMPANY NAME] AND [PERSON NAME]

**Date:** [date]
**Prepared by:** [Your Agency Name]

---

## 1. Executive Summary

[2–3 paragraph overview of the company and person. Who they are, what they do, why they matter, and what makes this prospect interesting for Catalyst.]

**Key Takeaways:**
- [Takeaway 1]
- [Takeaway 2]
- [Takeaway 3]
- [Takeaway 4]

---

## 2. Company Overview

**Company:** [Name]
**Website:** [URL]
**Founded:** [Year or "Unknown"]
**Stage:** [Seed / Series A / Series B / Growth / etc.]
**Funding:** [Total raised or "Bootstrapped / Unknown"]
**Team Size:** [Approximate headcount or "Unknown"]
**Headquarters:** [Location or "Unknown"]

[3–4 paragraphs covering: what the company does, who they serve, how they make money, their competitive positioning, and notable traction signals.]

---

## 3. Recent Developments

[3–5 bullet points with dates where available covering: funding rounds, product news, partnerships, press coverage, executive changes, and market narrative. Flag anything time-sensitive or momentum-relevant.]

---

## 4. Key Person Profile

**Name:** [Full name]
**Title:** [Current role]
**Company:** [Company name]
**LinkedIn:** [URL if provided]
**Background:** [1–2 sentences on their career trajectory]

[2–3 paragraphs covering: their professional background, what they've built or led, their communication style and content presence, and what drives them professionally. Include follower counts or engagement signals if visible.]

---

## 5. Strategic Context

[2–3 paragraphs covering: how this company fits in their category, who the main competitors are, what the tailwinds and headwinds look like, and where Catalyst's GTM or content services could create real value for this person/company.]

---

## 6. ICP Psychographic Profile

**Who is reading this content?**
[1 sentence describing the specific person who would follow this contributor on LinkedIn — role, company type, seniority.]

**What they do day-to-day:**
[2–3 sentences on what their actual job looks like, what decisions they own, what their biggest time drains are.]

**Operational pain points:**
[The concrete, functional problems they face at work — the bottlenecks, the risks, the stuff that makes their job harder. Be specific to their industry and role, not generic.]

**Emotional and psychological drivers:**
[What keeps them up at night. What they're afraid of professionally. What they wish they could tell their boss or team. What success feels like to them. This is where the real content leverage lives — speak to this layer and they stop scrolling.]

**How they relate to technology:**
[Are they early adopters or skeptics? What's their threshold for trying something new? What objections do they lead with? What would make them trust a vendor in this space?]

**What they want to be known for:**
[Their professional identity and ambitions. How they want peers to see them. What "winning" looks like in their world.]

**Content consumption habits:**
[Where they spend their attention — which publications, communities, events matter to them. What kind of LinkedIn content gets engagement from this ICP. What registers as credible vs. hype in their eyes.]

**Decision-making profile:**
[Who makes the buying decision (them alone? committee?). What the evaluation process looks like. What proof points matter most. What accelerates or kills a deal.]

---

## 7. Actionable Insights

1. [Specific, concrete insight or recommended outreach angle — e.g., "Daniel has been vocal about fintech compliance challenges; lead with Catalyst's work helping regulated fintech companies build credibility through content"]
2. [Second insight]
3. [Third insight]
4. [Fourth insight]
5. [Fifth insight]
```

---

## Quality Bar

This report will be read before a real onboarding call. It should feel like a briefing document from a sharp research analyst — specific, grounded in sourced facts, free of filler. Avoid:
- Generic statements that could apply to any company ("they are a leading provider of...")
- Unverified claims presented as facts
- Vague actionable insights ("consider reaching out about content")

If you cannot find enough data to write a meaningful section, say so clearly rather than padding with generalities.
