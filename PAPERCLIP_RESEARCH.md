# Paperclip Fork — Research & Planning

## What Is Paperclip?

Open-source AI agent orchestration platform (MIT license, 36k+ stars).
"If OpenClaw is an employee, Paperclip is the company."
Repo: https://github.com/paperclipai/paperclip

### Tech Stack
- **Frontend:** React + Tailwind CSS v4 + Radix UI
- **Backend:** Node.js 20+ / Express v5 / TypeScript
- **Database:** PostgreSQL (embedded locally, external for production)
- **ORM:** Drizzle ORM
- **Auth:** Better Auth
- **Logging:** Pino
- **Real-time:** WebSocket
- **Package Manager:** pnpm 9.15.4 (monorepo workspaces)
- **Testing:** Vitest + Playwright (E2E)

---

## Our Customization Goals

### 1. LangChain Agent Integration
- Paperclip uses adapter-based architecture (`/packages/adapters/`)
- Built-in adapters: Claude, Codex, Gemini, Cursor, OpenClaw, Bash, HTTP
- **Our path:** Write a `langchain-local` custom adapter OR use HTTP/Bash adapter wrapping a LangChain service
- Paperclip handles orchestration (tasks, scheduling, budgets); LangChain agent does the AI work

### 2. Per-Company UI Theming
- React + Tailwind + Radix UI (unstyled) = fully customizable
- Multi-company support with data isolation already exists
- Plugin system has UI extension surfaces (dashboard widgets, sidebar, detail tabs)
- **Our path:** Modify Tailwind config per company, add background images, build branding plugin

### 3. Remote Access (IP + Password)
- **Already built-in** via `authenticated` deployment mode with `public` exposure policy
- Better Auth handles session-based authentication
- Deploy on VPS/cloud, bind to IP or domain
- Also supports `private` exposure for VPN/Tailscale setups

### 4. AI Content Studio
- Org charts for agent roles (writer, editor, designer, reviewer)
- Task/ticket system for content flowing through stages
- Scheduled heartbeats for recurring content generation
- Per-agent monthly budget controls
- Full audit trails of agent output

### 5. Custom Skills & Tools
- Full plugin system: Connector, Workspace, Automation, UI types
- Plugins register custom agent tools (namespaced by plugin ID)
- Scaffold with `create-paperclip-plugin`
- MCP (Model Context Protocol) support for standardized tool contracts
- Plugins are npm packages with manifest declaring permissions

---

## Ticket/Issue System — Current State

### Hierarchy (exists today)
```
Workspace → Initiatives → Projects → Milestones → Issues → Sub-issues
```
- No Epic/Story/Task type distinction — everything is an "Issue"
- Sub-issues nest via `parentId` (multi-level)
- Projects = time-bound deliverables, Milestones = stages
- Initiatives = strategic quarter-level objectives

### Assignment Model
- **Single-assignee by design** — "clear ownership prevents diffusion of responsibility"
- Collaborative work = sub-issues with different assignees

### Comments & Discussion
- Threaded comments with `parentId` for replies
- Markdown-supported
- Comments can be resolved (`resolvedAt`)
- Both users and agents can author comments

### Workflow States (customizable per team)
| Category | Examples |
|----------|----------|
| Triage | Triage |
| Backlog | Backlog, Icebox |
| Unstarted | Todo, Ready |
| Started | In Progress, In Review |
| Completed | Done, Shipped |
| Cancelled | Cancelled, Won't Fix |

### Issue Relations
- `related` — informational link
- `blocks` / `blocked_by` — dependency management
- `duplicate` — auto-moves to Cancelled

---

## What We Need to Build

### Multi-Agent Debate System

**Design:**
```
Main Ticket: "Write blog post about AI in healthcare"
│
├── Sub-issue 1: Agent A (Proposer) — deep work
├── Sub-issue 2: Agent B (Critic) — deep work
├── Sub-issue 3: Agent C (Researcher) — deep work
│
│   Each agent does homework in their sub-issue
│   Then comments ON THE MAIN TICKET in rounds
│
├── Round 1 comments (main ticket): A proposes, B critiques, C adds data
├── Round 2 comments (main ticket): Responses, refinements
├── Round 3 comments (main ticket): APPROVE / REJECT / REVISE votes
│
└── Team Leader (assignee) posts FINAL comment = decision
    → Full audit trail on the main ticket
```

**Key decisions:**
- Sub-issues = where each agent does private homework
- Main ticket comments = the public debate floor
- Team leader (assignee) = owns the final output
- Not all tickets are debates — it's one mode triggered by label/type

### Ticket Modes
| Mode | How It Works |
|------|-------------|
| **Normal** | Single assignee, standard workflow (default, unchanged) |
| **Collaborative** | Multiple participants, comments for coordination |
| **Debate** | Structured rounds, voting, team leader finalizes |

### Participant System (new field)
- `assigneeId` = who owns the output (unchanged)
- `participantIds[]` = agents notified and allowed to comment
- Agents with participant role wake up on new comments
- Empty for normal tickets

### Epic/Story/Task Hierarchy (enhancement)
Add issue type labels on top of existing sub-issue nesting:
- **Epic** — top-level container
- **Story** — user-facing feature
- **Task** — implementation work
- **Subtask** — atomic unit
- Plus board views that group/filter by type

---

## Logging & Storage

### Where Logs Are Stored

**Layer 1 — Agent Run Logs (largest)**
| Storage | When | Location |
|---------|------|----------|
| Local file | Dev/default | `./data/run-logs/` |
| Object store | Production | S3 / R2 / GCS bucket |
| Postgres | Fallback | In DB, strict size caps |

**Layer 2 — Lightweight Metadata in PostgreSQL**
- `heartbeat_runs` — exit codes, token usage, error codes
- `heartbeat_run_events` — lifecycle events with sequence numbers
- `activity_log` — wakeup requests, heartbeat start/finish/fail
- `agent_runtime_state` — session IDs, token counts, costs
- Inline excerpts capped at 32KB

**Layer 3 — Application Logs**
- Pino logger writes to stdout
- In Docker = container logs

### Retention
- `RunLogStore` retention configurable (7/30/90 days)
- Deleted logs return `log_unavailable` with metadata/excerpts
- Postgres stores small excerpts only (32KB cap)

### What's Missing (we need to add)
- No automatic disk-full handling
- No built-in log rotation for file-based storage
- No DB vacuuming policy for old entries
- No storage alerts

### Our Plan
```
├── Use S3/R2 for run logs (not local files)
├── Add cron/plugin to prune:
│   ├── activity_log entries older than X days
│   ├── heartbeat_run_events older than X days
│   └── orphaned log references
├── Set RunLogStore retention to 30-90 days
├── Add disk usage health check endpoint
└── Debate comments = small text in Postgres (not a concern)
```

---

## Branching Strategy

```
upstream/main (paperclipai/paperclip)
    ↓  (pull every 2-4 weeks or on releases)
source_branch  ← clean mirror of upstream, tag each pull
    ↓  (merge + resolve conflicts)
alpha          ← our customizations + upstream merged
    ↓  (tested & stable)
prod           ← production-ready
```

**Tagging:** Tag each merge point for easy rollback
- `source_branch`: `v0.upstream-YYYY.MM.DD`
- `alpha`: `v0.1-alpha`, `v0.2-alpha`, ...
- `prod`: `v1.0`, `v1.1`, ...

---

## Security Notes
- Keep dependencies updated (`pnpm audit`)
- Never expose `local_trusted` mode to internet
- Use `authenticated` + `public` mode for remote access
- Capability-gated plugin system prevents undeclared API access

---

## Supported AI Providers (built-in)
| Provider | Adapter |
|----------|---------|
| Claude (Anthropic) | claude-local |
| Gemini (Google) | gemini-local |
| Codex (OpenAI) | codex-local |
| OpenCode | opencode-local |
| Cursor | cursor-local |
| Pi (Inflection) | pi-local |
| OpenClaw | openclaw-gateway |
