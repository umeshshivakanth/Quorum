# BMAD agents: who does what on Quorum

Checked against **BMAD Method v7.2.1** (latest on npm, released 2026-12-07) and its docs on 2026-12-11 (docs.bmad-method.org/reference/skills-and-agents, /ticket-tree, /map-your-tracker).

## Correction to our earlier setup

The work so far followed the **older BMAD v4 roles** (Analyst, PM, Architect, PO, Scrum Master, Dev, QA) and a v4 `core-config.yaml` (see `bmad-setup.md`). The current BMAD Method is different:

- There is **no Scrum Master and no QA agent** any more. Story writing moved to the **Product Owner (Sofia)**. Building, code review and end-to-end tests moved to the **Developer (Amelia)** and to skills such as `bmad-build` and `bmad-code-review`.
- Work is organised as a **Ticket Tree** (`_bmad-output/`): Program > Initiative > Epic > Story/Bug/Spike, each with its own markdown file and status.
- Sofia **syncs the tree with Jira**: she publishes epics and stories, and pulls status, assignee and blocking links back. That matches the rule "docs first, then Jira".

Nothing has been installed yet, so moving to the current structure costs only a re-layout of `docs/prd/epic-*.md` into the ticket tree.

## The agents

| Agent | Skill id | What it does | Used on Quorum |
|---|---|---|---|
| **BMad** (core) | `bmad` | Router. Recommends the next step, runs setup, status, migrate. | Next: install and `bmad status` |
| **Mary**, Business Analyst | `bmad-agent-analyst` | Explores ideas, researches markets or codebases, writes briefs. | **Done**: analysed the 60k-line WPF app (the legacy code audit behind the PRD) |
| **John**, Product Manager | `bmad-agent-pm` | Writes PRDs, specs, launch plans. | **Done**: PRD v0.1 to v0.4, decisions §13, MVP scope |
| **Winston**, System Architect | `bmad-agent-architect` | Picks the stack, writes architecture, readiness reviews, ADRs. | **Done**: architecture v0.2 (.NET 10, gRPC, Postgres 18, React 19, local Docker then cloud) |
| **Sally**, UX Designer | `bmad-agent-ux-designer` | Screens, flows, design handoff, UX audits. | **Needed before Epic 4** (front-end spec) |
| **Sofia**, Product Owner | `bmad-agent-po` | Slices epics into stories, keeps the ticket tree, tracks what's ready, **syncs with Jira**. | **Done**: readiness checklist and sharding. **Next**: epics and stories into the tree, then into Jira |
| **Amelia**, Developer | `bmad-agent-dev` | Builds stories, reviews code, adds E2E tests, wraps up epics. | Next: story 0.1 (Kite spike) |

Optional modules, not planned for Quorum: Nadia (founder advisor), Clio (creative director), Smithy (builds BMAD skills).

Useful skills: `bmad-build` (plan, code, review, verify one story), `bmad-code-review`, `bmad-qa-generate-e2e-tests`, `bmad-retrospective` (end of each epic), `bmad-shard-pro`, `bmad-advanced-elicitation`, `bmad-party-mode` (several agents debate one question).

## The loop per story

1. **Sofia** writes the story file with acceptance criteria. Status `backlog`. Publishes it to Jira as To Do.
2. **Amelia** runs `bmad-build` on it. Status goes `in-progress`, then `review` (Jira: In Progress, In Review).
3. `bmad-code-review` adds findings. You decide.
4. **Sofia** marks it `done` when you confirm (Jira: Done). Dropped work becomes Done with resolution "Won't Do".
5. At the end of an epic, `bmad-retrospective`.

## Status mapping (BMAD to Jira)

| BMAD | Jira |
|---|---|
| backlog | To Do |
| in-progress (and blocked) | In Progress |
| review | In Review |
| done | Done |
| dropped | Done, resolution Won't Do |

## Hierarchy (decided 2026-12-11)

Epic > Story only. No Feature level. The initiative (`initiative-quorum-desk`) stays local because free Jira has nothing above Epic.

## Where things live

- Ticket tree: `_bmad-output/initiative-quorum-desk/` (`tickets/tickets.toml` lists epics; each `epic-*/tickets/` holds its `tickets.toml` and `story-*.md` files).
- Jira mirror config: `_bmad/custom/ticketing-store-config.toml` (project KAN).
- Jira board index (every epic and story with its KAN key): `_bmad-output/initiative-quorum-desk/jira-board.md`. Each ticket file also carries `tracker_id`, `remote` and `tracker_status`.
- To install the BMAD v7 skills locally: `npx bmad-method install` in the repo root, then talk to Sofia (`bmad-agent-po`), e.g. "What's ready?" or "Refine story 0.1".
