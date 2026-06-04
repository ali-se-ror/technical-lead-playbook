# technical-lead-playbook

> Practical playbook for leading software projects and engineering teams — discovery, architecture reviews, sprint planning, code review, release management, incidents, and postmortems.

![Engineering](https://img.shields.io/badge/Engineering-Leadership-1f6feb)
![SaaS](https://img.shields.io/badge/SaaS-Operations-635BFF)
![Status: Active](https://img.shields.io/badge/Status-Active-success)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

---

## Why this repository exists

A technical lead is not a senior engineer with bigger PRs. The job is different. The leverage is different. The failure modes are different.

This is the playbook I have refined leading engineering for SaaS, AI, and marketplace products — including [Riax AI](https://joinriax.ai), [Qore Portal DBE](https://dbe.qoreportal.com/), [Diamond Board of Trade](https://app.diamondboardoftrade.org/about), and [Skillsoniq](https://skillsoniq.com). It is what I hand to new tech leads on day one and what I check myself against on day 365.

It is opinionated and prescriptive. Where there is a tradeoff, I name the tradeoff and pick a side.

---

## Table of contents

1. [The role](#the-role)
2. [Folder structure](#folder-structure)
3. [Discovery process](#discovery-process)
4. [Architecture reviews](#architecture-reviews)
5. [Sprint planning](#sprint-planning)
6. [Code review standards](#code-review-standards)
7. [Git workflows](#git-workflows)
8. [Merge request standards](#merge-request-standards)
9. [Documentation standards](#documentation-standards)
10. [Risk management](#risk-management)
11. [Technical debt management](#technical-debt-management)
12. [Release management](#release-management)
13. [Production incidents](#production-incidents)
14. [Postmortems](#postmortems)
15. [Team communication](#team-communication)
16. [Scaling engineering teams](#scaling-engineering-teams)
17. [Future enhancements](#future-enhancements)
18. [Contributing](#contributing)
19. [License](#license)

---

## The role

A tech lead's job, in order of impact:

1. **Make the right things get built** — discovery, scoping, sequencing.
2. **Make sure they get built well** — architecture, code review, quality gates.
3. **Make sure they ship** — release management, unblocking, incident handling.
4. **Make the engineers around you stronger** — mentorship, feedback, growth.
5. **Write code** — yes, still, but no longer the highest-leverage thing you do.

If you are spending >60% of your time coding, you are not leading. If you are spending <20%, you are losing touch with the system you are leading.

---

## Folder structure

```
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── docs/
│   ├── 01-discovery.md
│   ├── 02-architecture-reviews.md
│   ├── 03-sprint-planning.md
│   ├── 04-code-review.md
│   ├── 05-git-workflows.md
│   ├── 06-merge-requests.md
│   ├── 07-documentation.md
│   ├── 08-risk.md
│   ├── 09-tech-debt.md
│   ├── 10-releases.md
│   ├── 11-incidents.md
│   ├── 12-postmortems.md
│   ├── 13-communication.md
│   └── 14-scaling-teams.md
├── templates/
│   ├── architecture-decision-record.md
│   ├── rfc.md
│   ├── postmortem.md
│   ├── incident-comms.md
│   ├── pr-template.md
│   └── sprint-review.md
└── examples/
    ├── adr-001-auth.md
    ├── postmortem-stripe-outage.md
    └── rfc-multi-tenancy.md
```

---

## Discovery process

Most engineering failures are scoping failures, not execution failures. Discovery is where you prevent them.

### Discovery has three artifacts

```mermaid
flowchart LR
  Idea[Idea / Request] --> D1[Problem Brief]
  D1 --> D2[Solution Brief]
  D2 --> D3[Architecture Sketch]
  D3 --> Plan[Sprint Plan]
```

**1. Problem brief (founder/PM writes, you challenge):**
- Who is the user? Specifically?
- What are they trying to do?
- What is the cost of *not* solving this for them?
- What does success look like, measured?
- What is out of scope?

**2. Solution brief (you write):**
- The shape of the solution in plain English.
- 2-3 alternatives considered, with the rejection reason.
- Riskiest assumption — and how we will test it cheaply.

**3. Architecture sketch:**
- One diagram. Boxes and arrows.
- Data model changes (table-level, not column-level yet).
- New dependencies (services, vendors, libraries).
- Performance / cost / security implications.

If any of these three cannot be written in under a page, the work is not understood yet. Do not let it into a sprint.

---

## Architecture reviews

A weekly 30-minute meeting. Async by default; sync when a decision is in flight.

### Format

1. **Author posts an RFC** (see `templates/rfc.md`) 48 hours before.
2. **Reviewers comment in writing.** Live discussion only happens on unresolved threads.
3. **Decision is recorded as an ADR** (Architecture Decision Record) with date, context, decision, and consequences.
4. **ADRs live in the repo**, numbered, immutable once accepted. Reversed decisions get a new ADR that references the prior one.

### What goes through review

- New external dependencies.
- Changes to authentication, authorization, or tenancy.
- New AWS services or accounts.
- Schema changes affecting > 1M rows.
- Anything that touches billing.
- Anything labeled "temporary" that will live more than a quarter.

### What does NOT need review

- Library upgrades that pass tests.
- Refactors within a single bounded context.
- Internal tooling.
- Anything fully reversible within an hour.

The point is to **slow down hard-to-reverse decisions, not to gatekeep work**.

---

## Sprint planning

Two-week sprints. Adjustable to one-week for tight launches. I have never seen monthly sprints work in SaaS.

### Cadence

```mermaid
gantt
  title Two-week sprint
  dateFormat YYYY-MM-DD
  section Week 1
  Planning (Mon AM)          :a1, 2026-06-01, 1d
  Build                      :a2, after a1, 4d
  section Week 2
  Build                      :a3, 2026-06-08, 3d
  Code freeze + QA           :a4, after a3, 1d
  Demo + retro (Fri PM)      :a5, after a4, 1d
```

### Planning meeting

- **30 minutes, not 2 hours.** Long planning is a symptom of bad discovery upstream.
- **Stories arrive estimated and acceptance-criteria'd.** Planning is for sequencing and ownership, not refinement.
- **Capacity is honest.** Vacation, on-call, support load — subtract before promising.
- **Carry-over is examined, not normalized.** Same story rolling into a third sprint is a process failure.

### Story shape

Every story has:
1. **Why** — the user problem or business outcome.
2. **What** — the behavior, observable from outside.
3. **Acceptance criteria** — checkbox list, testable.
4. **Out of scope** — written explicitly.
5. **Estimate** — t-shirt size or points, team-agreed scale.

If you cannot write all five for a story, it is not ready to be worked on.

---

## Code review standards

Code review is the highest-leverage activity in the engineering process and the most-fumbled.

### The reviewer's job

In priority order:

1. **Is this the right thing to build?** (Should rarely surface here — discovery should have caught it.)
2. **Will it work?** Correctness, edge cases, race conditions.
3. **Is it safe?** Auth, tenant isolation, PII, secrets, injection.
4. **Will the on-call understand it at 3am?** Naming, structure, observability.
5. **Is it consistent with the codebase?** Patterns, naming, file layout.
6. **Is it efficient?** N+1s, unnecessary work, premature optimization.
7. **Style.** Last. Automate it (Rubocop, Prettier) so humans never debate it.

### Review etiquette

- **First response within 4 working hours.** A PR sitting for a day is a deploy not shipped.
- **Comments are suggestions unless prefixed `blocking:`.** Reduces hostility, sharpens what actually matters.
- **Reviewer pulls the branch and runs it** for non-trivial UI changes. Do not rubber-stamp behavior you have not seen.
- **Praise specific things.** "Loved this extraction" is feedback too.
- **Disagreements escalate to sync** after one round of written back-and-forth. Do not let a thread run to 30 comments.

### The author's job

- **Self-review before requesting review.** Read your own diff first.
- **Small PRs.** < 400 lines changed when possible. Split aggressively.
- **Write the PR description as if to a stranger** — what changed, why, how to test, screenshots for UI.
- **Reply to every comment**, even if just "agreed, fixed in `abc123`."
- **Do not merge your own PR** without explicit approval, except for trivial fixes.

---

## Git workflows

**Trunk-based development.** I have tried GitFlow on three teams and abandoned it on three teams.

```mermaid
gitGraph
  commit
  branch feature/x
  checkout feature/x
  commit
  commit
  checkout main
  merge feature/x
  commit
  branch feature/y
  checkout feature/y
  commit
  checkout main
  merge feature/y
```

### Rules

- **`main` is always shippable.** If `main` is broken, the team stops what it is doing and fixes it.
- **Short-lived branches.** Hours to days, not weeks. Long branches = merge conflicts = deferred risk.
- **Squash-merge by default.** One PR = one commit on `main` with a meaningful message.
- **Hotfixes branch from `main` and merge back the same day.** No "hotfix branches living forever."
- **Feature flags > long branches.** If a feature needs to hide for a quarter, ship the code disabled.

### Commit messages

```
type(scope): one-line summary

Why this change is needed.

What the change actually does, if not obvious.

Closes #1234
```

Types I use: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`, `ops`.

---

## Merge request standards

Every PR uses a template (`templates/pr-template.md`):

```markdown
## Summary
What changed, in 2-3 sentences.

## Why
The user problem or business reason.

## How to test
1. ...
2. ...

## Screenshots / recordings
(UI changes only)

## Risk
What could go wrong. What we did to mitigate.

## Rollout
Feature flag? Migration ordering? Anything special?

## Checklist
- [ ] Tests added / updated
- [ ] Docs updated
- [ ] No new ESLint / Rubocop warnings
- [ ] No new Brakeman / npm audit findings
- [ ] Tenant scoping verified (if applicable)
- [ ] Telemetry / logs added for new behavior
```

The checklist is not bureaucracy. Each checkbox represents an incident I have personally seen happen because someone skipped it.

---

## Documentation standards

A pragmatic hierarchy:

| Level | Lives where | Audience | Update cadence |
|---|---|---|---|
| **Code comments** | Source | Future readers of this file | With the code |
| **Module READMEs** | Source tree | Engineers in that area | When the module changes shape |
| **ADRs / RFCs** | `/docs/adr` in repo | Anyone investigating "why X" later | Append-only |
| **Runbooks** | Wiki or repo | On-call | After every incident that exposed a gap |
| **Onboarding** | Wiki | New hires | Quarterly review |
| **External docs** | Docs site | Customers / integrators | With every API change |

**Rules:**

- **Documentation that is not in the developer's workflow will rot.** Prefer repo-local docs to a separate wiki for engineering content.
- **Every runbook has a "last verified" date.** Older than 6 months → re-verify or delete.
- **Diagrams are Mermaid in markdown**, not exported PNGs. Diffable, editable, lives with the code.
- **Onboarding is a doc plus a checklist of working code paths to run.** Reading is not learning.

---

## Risk management

I track risks on a single page per project. Three columns: **what could go wrong**, **how likely / how bad**, **what we are doing about it**. That is it.

| Risk | Likelihood × Impact | Mitigation |
|---|---|---|
| Stripe webhook integration delays revenue recognition | Med × High | Idempotency layer, replay tooling, nightly reconciliation |
| OpenAI rate limit during launch peak | High × Med | Cheaper model fallback, backpressure, queue depth alarm |
| Tenant data leak via misconfigured query | Low × Critical | Automated scope tests, RuboCop cop, code review checklist |
| Key engineer unavailable | Med × Med | Pair on critical paths, runbooks, no single-keeper systems |

**Reviewed every sprint.** Risks resolved get archived with a note. Risks worsened get attention this sprint or are explicitly accepted in writing.

---

## Technical debt management

Tech debt is not an excuse to refactor what you find ugly. It is a budgeting problem.

### Three buckets

1. **Friction debt.** Slows engineers down today. Pay it down continuously, ~10-20% of capacity.
2. **Risk debt.** Will cause an incident, eventually. Schedule explicitly with a deadline.
3. **Strategic debt.** Taken knowingly to ship faster. Documented, tracked, paid back on a known trigger.

### Rules

- **Every "we should refactor X" is an issue, with cost-of-doing-nothing written down.** Otherwise it is a vibe, not a plan.
- **Debt paydown work is on the sprint board with the same shape as feature work.** No "20% time" myth.
- **Big refactors are sequenced behind product wins.** Earn the right to refactor by shipping value first.
- **No rewrites.** Migrate, strangler-fig, replace incrementally. Big-bang rewrites have a near-100% failure rate in my experience.

---

## Release management

### Deployment cadence

- **Staging: every merge.** Automatic.
- **Production: at least daily.** More often if changes are small.
- **No Friday afternoon deploys.** Not because Friday code is worse, but because nobody is around to fix Saturday.

### Release rituals

```mermaid
flowchart LR
  Merge[Merge to main] --> Stage[Auto-deploy staging]
  Stage --> Verify[Verify staging - 5 min smoke]
  Verify --> Approve[Click 'deploy prod']
  Approve --> Canary[Canary 10%]
  Canary --> Watch[Watch metrics 10 min]
  Watch --> Full[Full rollout]
  Full --> Announce[Post in #releases]
```

- **Every deploy posts to `#releases`** with diff summary, deployer, and a link to roll back.
- **Migrations run before app deploys** and are always backwards-compatible with the prior app version.
- **Feature flags for anything user-facing**, defaulted off, ramped deliberately.
- **Rollback is one command, tested monthly.** "We never roll back" is a tech debt confession.

---

## Production incidents

### Severity levels

| Sev | Definition | Response |
|---|---|---|
| **SEV1** | Product down or losing money for many customers | Page on-call. War room. CEO informed. |
| **SEV2** | Major feature broken, or losing money for some customers | Page on-call. Sync ops. |
| **SEV3** | Degraded experience, workaround exists | Ticket. Address this sprint. |
| **SEV4** | Annoyance | Backlog. |

### Incident roles (SEV1/SEV2)

```mermaid
flowchart LR
  IC[Incident Commander<br/>decides + comms]
  Ops[Operations Lead<br/>hands on keyboard]
  Scribe[Scribe<br/>timeline + actions]
  Comms[Comms Lead<br/>customers + status page]
  IC --> Ops
  IC --> Scribe
  IC --> Comms
```

**The IC is not the most senior engineer in the room. The IC is whoever is calmest and has cycles to coordinate.** They do not type into prod.

### The 5 questions

In an active SEV, every 15 minutes the IC asks:

1. What do we know is broken?
2. What do we *not* know?
3. What are we doing right now?
4. What is the next thing we will try?
5. Who needs to be told what?

---

## Postmortems

Blameless. Always. Within 5 business days of resolution.

### Template

```markdown
# Postmortem — [Incident]

**Date:** 2026-06-01
**Duration:** 47 minutes
**Severity:** SEV1
**Authors:** ...

## Summary
Two sentences: what happened, what the customer saw.

## Impact
- Users affected: ...
- Revenue impact: ...
- Data loss: ...

## Timeline
- 14:02 — first symptom in logs
- 14:08 — alert fires
- 14:11 — on-call ack
- 14:23 — root cause hypothesis confirmed
- 14:35 — fix deployed
- 14:49 — fully recovered

## Root cause
The actual technical reason. Not "human error" — go deeper.

## Contributing factors
The conditions that made this incident possible or worse than it had to be.

## What went well
Detection time, response coordination, communication — give credit.

## What went poorly
The specific friction points. Tools, gaps, assumptions.

## Action items
| Action | Owner | Due | Severity |
|---|---|---|---|
| Add alarm on X | A | 2026-06-08 | P1 |
| Document Y in runbook | B | 2026-06-15 | P2 |

## Lessons
1-3 transferable insights, even for people outside the incident.
```

### Rules

- **No names assigned to mistakes.** "The deploy went out without the migration" — not "Alex shipped without the migration."
- **Action items are tracked and closed.** A postmortem with abandoned action items is theater.
- **Read postmortems publicly in engineering all-hands.** Normalize the practice.

---

## Team communication

### Default channels

| Type | Channel | Cadence |
|---|---|---|
| Engineering all-hands | Sync, 30 min | Weekly |
| Standups | Async in Slack thread | Daily |
| 1:1s | Sync, 30 min | Weekly with each direct |
| Sprint review / demo | Sync, 45 min | End of sprint |
| Retro | Sync, 45 min | End of sprint |
| Architecture review | Async w/ optional sync | Weekly |
| Incidents | Dedicated war room channel + voice | As needed |

### Defaults I enforce

- **Async first.** Meetings are for decisions and bonding, not status.
- **Decisions in writing.** A decision in a Slack thread that has no doc is a decision that will be re-litigated.
- **No meeting without an agenda.** Cancel if no agenda by 24h before.
- **No meeting without a written outcome within 24h after.**
- **DMs are for personal context. Decisions happen in channels.** Otherwise institutional memory walks out the door when people do.

---

## Scaling engineering teams

The shape of the org has to change at predictable inflection points:

| Team size | Shape | What breaks |
|---|---|---|
| 1-3 | Everyone owns everything | Nothing yet |
| 4-7 | One team, lightweight roles | Standups get long; specialization emerges |
| 8-15 | 2 teams, dedicated leads | Cross-team coordination overhead spikes |
| 16-30 | Multiple teams, platform team emerges | Internal tooling debt becomes visible |
| 30+ | Org boundaries become product boundaries | Roadmap conflicts; need formal planning rituals |

### Hiring shape I aim for

A healthy engineering team is **roughly two-thirds mid/senior, one-third junior**, with a deliberate pipeline from junior to senior. Mostly-senior teams stagnate. Mostly-junior teams ship slop. The mix matters.

### Career growth

- **Track 1: Individual Contributor.** Senior → Staff → Principal. Impact through depth and influence.
- **Track 2: Management.** Lead → Manager → Director. Impact through people.
- **Move between tracks is normal.** A bad manager is often a great senior IC trapped.

Every engineer should know **what their next level looks like**, in writing, with examples. If they don't, that is a leadership failure.

---

## Future enhancements

- Worked examples of every template (RFCs, ADRs, postmortems) with realistic content
- Decision logs from real projects (sanitized)
- Onboarding playbook for a new tech lead's first 90 days
- Hiring playbook — interview loops, rubrics, calibration
- Performance review playbook
- Compensation framework conversation guide

---

## Contributing

This playbook is opinionated and contextual. If you have led engineering teams and disagree with something here, I want the disagreement — open an issue with the context (team size, product type, stage). The point is to surface what is actually load-bearing, not to defend the current text.

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — see [LICENSE](LICENSE).

---

## Author

Written by an engineer who has led teams shipping SaaS, AI, and marketplace products to real customers. Reach out via the projects linked in the introduction.
