# Team Roster

> Single source of truth for who (and what) is working across all projects.
> Last updated: 2026-09-01

---

## The principle

**A few specialists, not a bunch of agents.** Everything here rolls up to one of the
seven role specialists below. Anything that doesn't map to a specialist is either a
utility (automation) or a skill (instruction file), not an "agent."

---

## 1 · Specialists (role definitions)

Reusable prompts in `Agents/`. Feed to Claude Code when starting a project.
**These are the team.** Seven of them. That's the whole roster.

| Role | File | Owns |
|---|---|---|
| **PM** | `pm-agent.md` | Entry point — coordinates all others, scopes work, tracks status |
| **Tech Lead** | `tech-lead-agent.md` | Architecture, technical direction, code review |
| **Design** | `design-agent.md` | Visual direction, UX, design system |
| **Frontend** | `frontend-agent.md` | React/UI implementation |
| **Data** | `data-agent.md` | Data models, ingestion, schemas |
| **QA** | `qa-agent.md` | Testing, error detection, quality loop |
| **COO** | `coo-agent.md` | Deployment, hosting, go-live, operations |

---

## 2 · Running automations

Scheduled tasks in Zo. These are **utilities**, not additional team members —
each should ideally roll up to a specialist's domain.

### Active (5)

| Title | Schedule | Channel | Working on |
|---|---|---|---|
| Morning & Evening Brief | Daily · 8am & 7pm | SMS | Combined personal + project PM — life priorities + group-trip-os status |
| Monitor GitHub Project | Daily · 12pm | SMS | Midday group-trip-os check-in (PM domain) |
| Weekly Incubator Pipeline | Weekly · Sun 8pm | — | Incubator: prototype micro-startups, validate, scale winners (PM/COO domain) |
| Incubator Scout Digest | Weekly · Fri 4pm | — | Research scout for incubator ideas (Data domain) |
| Calendar Snapshot Refresh | Daily · 6am | — | Refreshes dashboard calendar (utility) |

### Paused (2)

| Title | Schedule | Why paused |
|---|---|---|
| PB&J Daily Check-In | Daily · 8am | PB&J business shelved |
| Daily Learning Reminder | Daily · 7pm | On hold |

---

## 3 · Business teams (per project)

Project-specific lean teams, each a *subset* of the seven specialists.

| Project | Team | Note |
|---|---|---|
| Group Trip OS | CEO + COO + SDR (3, lean) | From DAILY.md decision |
| Growth OS | outbound-agent + lead-intake | Marketing agent skills (see `growth-os/skills/`) |
| Paola Collabs | COO + Data | Outreach tracking + YouSpot CRM test |

---

## Efficiency notes

- **Bottleneck:** CEO decisions (blockers repeatedly "needs CEO"). → recurring 15-min CEO review cadence.
- **Redundancy:** "Morning & Evening Brief" and "Monitor GitHub Project" both cover project status. Consider merging into one PM automation.
- **Healthy:** QA passes all 302 tests; data collection automated; builds fast.

---

*Keep this file in sync by editing it, then `git commit`. The dashboard reads from here.*
