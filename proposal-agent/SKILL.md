# Skill: Proposal Agent

Turn a discovery call transcript into a client-ready proposal deck in one command.

## What It Does

Runs a 4-stage pipeline:

1. **Extract** — Parses the transcript into structured intelligence (pain points, quotes, metrics, ICP, buyer personality)
2. **Research** — Fetches the company website + web search for product details, customers, funding, competitors
3. **Strategize** — Cross-references extraction + research against Catalyst's services and past proposals → produces a proposal brief for human review
4. **Build** — Generates all 11 JSX slide files, writes index.jsx, and updates App.jsx

A human review gate runs between Stage 3 and Stage 4. You see the full brief summary and approve before the deck is built.

## How to Run

From `Skills/deploy-skill/`:

```bash
# Full run — transcript from file
npx tsx ../proposal-agent/run.ts \
  --transcript=path/to/transcript.md \
  --url=https://company.com \
  --contact="Nick Hershey, CEO"

# Full run — paste transcript inline (Ctrl+D to finish)
npx tsx ../proposal-agent/run.ts \
  --url=https://company.com \
  --contact="Nick Hershey, CEO"

# Brief only — review strategy without building deck
npx tsx ../proposal-agent/run.ts \
  --transcript=path/to/transcript.md \
  --url=https://company.com \
  --brief-only

# Skip research (faster, transcript-only)
npx tsx ../proposal-agent/run.ts \
  --transcript=path/to/transcript.md \
  --skip-research

# Auto-approve (skip human gate, build immediately)
npx tsx ../proposal-agent/run.ts \
  --transcript=path/to/transcript.md \
  --auto-approve

# Re-run build from a saved brief
# Edit Outputs/proposal-brief-<slug>-<date>.json then:
npx tsx ../proposal-agent/run.ts \
  --transcript=dummy.md \
  --auto-approve
```

## Flags

| Flag | Description |
|------|-------------|
| `--transcript=<path>` | Path to transcript file. If omitted, paste via stdin. |
| `--url=<url>` | Company website. Used for Stage 2 research. |
| `--contact=<name>` | Primary contact name + role. |
| `--skip-research` | Skip web research, use transcript only. |
| `--brief-only` | Run through Stage 3, print brief, exit. |
| `--auto-approve` | Skip human gate and build immediately. |

## What Gets Built

11 JSX slides in `Projects/deck-studio/src/decks/<deck-slug>/`:

| # | Slide | Background |
|---|-------|-----------|
| 0 | TitleCover | Pine |
| 1 | TheSituation | Beige |
| 2 | PainPoints | Pine |
| 3 | TheOpportunity | Beige |
| 4 | ProcessPhases | Pine |
| 5 | Deliverables | Pine |
| 6 | SuccessMetrics | Beige |
| 7 | WhyClient | Pine |
| 8 | ProvenResults | Beige |
| 9 | Investment | Pine |
| 10 | NextSteps | Pine |

App.jsx is automatically updated to point to the new deck.
Brief JSON is saved to `Outputs/proposal-brief-<slug>-<date>.json`.

## After Build

1. `cd Projects/deck-studio && npm run dev` — preview at localhost:5173
2. Review slides, make edits to JSX as needed
3. When ready: deploy to Vercel (see Deck Studio deploy workflow in memory)

## Proposals Knowledge Base

Past proposals are stored in `Skills/proposal-agent/proposals/` as YAML files.
Each new engagement should have a YAML entry added after the proposal is sent.
The agent reads all YAMLs in Stage 3 to pattern-match strategy.

### Adding a New Proposal Entry
Create `Skills/proposal-agent/proposals/<client-slug>.yaml` with:
- client, contact, vertical, deal amount/structure
- pain_points, angle, hook, case_studies_used
- outcome (pending/won/lost + reason)
- notes (what was distinctive, what worked, what to do differently)

## File Structure

```
Skills/proposal-agent/
  SKILL.md          — this file
  run.ts            — orchestrator (entry point)
  stages/
    extract.ts      — Stage 1: transcript → structured JSON
    research.ts     — Stage 2: web research + enrichment
    strategize.ts   — Stage 3: proposal brief generation
    build.ts        — Stage 4: JSX deck generation
  prompts/
    extract.md      — extraction system prompt
    strategize.md   — strategy brief generation prompt
    build-slide.md  — per-slide JSX generation system prompt
  proposals/        — knowledge base of past proposals (YAML)
  context/
    catalyst-services.md    — Catalyst services, products, pricing, case studies
    slide-architecture.md   — 11-slide spec, component patterns, writing rules
```

## Improving the Agent

- **Better case study matching**: Add more detail to `proposals/` YAML entries as deals close. Include outcome + what made the angle work.
- **New slide types**: Add specs to `buildSlideSpecs()` in `stages/build.ts`.
- **Better research**: Improve `stages/research.ts` with LinkedIn scraping or Crunchbase API.
- **Slide QA**: Add a validation pass that checks each generated JSX compiles before writing.
