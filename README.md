# Skills

Reusable AI agent skills — built once, deployed across every project.

## Structure

```
skills/
├── project-scaffolding/     ← Monorepo templates, init scripts
├── api-patterns/            ← Typed API contracts, Hono route templates  
├── scoring-engines/        ← Golf/sport scoring, handicap, payout logic
├── testing/                ← Test harnesses, CI configs, QA orchestration
├── data-ingestion/         ← Resort/restaurant/wellness collection patterns
├── ui-patterns/            ← Multi-theme systems, voting screens, tracker themes
├── agent-coordination/     ← PM↔sub-agent protocols, daily logging, task tracking
└── deployment/             ← Hosting configs, env setup, publish workflows
```

## Usage

Each skill follows the Agent Skills spec — `SKILL.md` frontmatter + instructions, with optional `scripts/`, `references/`, and `assets/` directories.

Reference a skill in any project by its category path, e.g. `Skills/scoring-engines/golf-scoring-engine/`.

## Origin

Seeded from the Group Trip OS build (`aariv-collab/group-trip-os`). Maintained by Brandon's agent team.
