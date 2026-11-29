# Brainstorm 04: version 2, the AI SDLC Cockpit

This round rethinks the product from scratch. It follows [01](01-value-concepts-design.md), [02](02-board-model.md), [03](03-desktop-and-column-flows.md) and the v1 spec [specs/v1-scope.md](../specs/v1-scope.md), and it replaces the v1 model of "a ticket is a graph of the tracker's columns with block flows".

- **Name:** version 2 (v2) of the concept. The product is now called **AI SDLC Cockpit**.
- **Mockup:** [design/mockup-v2.html](../design/mockup-v2.html). Open it in a browser and click around: almost every button works. The v0.4 mockup ([design/mockup.html](../design/mockup.html)) is kept as it was.
- **Status:** brainstorm, not approved. Nothing here is code yet. The next step is to write specs and update the domain docs from it (section 8).
- **Where it disagrees with v1-scope**, this document is the newer thinking. v1-scope still wins for code until a v2 spec replaces it.

---

## 1. Why a version 2

### 1.1 The problems the product solves

The developer works in several companies and projects. The development life cycle has the same shape everywhere, and the ticket is always the unit of work, but the tools and the steps differ. AI made three things worse:

1. **Many repositories, many PRs.** It is hard to see, across repos, which PRs are open and need a review.
2. **AI sessions are a mess.** One session per ticket makes life easier.
3. **Keeping the state of each ticket in your head is hard.** With AI you work on several tickets in parallel and jump between them. Meanwhile PRs get reviewed, deployments happen and comments appear in Jira.

### 1.2 What was wrong with v1

v1 modelled a ticket as **a position on a route defined up front**: the tracker's columns, a flow of blocks in each column (`pipeline.yaml`), gates between columns, and a refresh that walks left to right and stops at the first unfinished column.

- **It cannot show the real current state.** Reality does not follow the route. A review comment arrives while the ticket is in E2E testing, a second PR appears after PM feedback, a deploy is reverted. Each of these is either invisible (the refresh stopped earlier) or needs another block type, state or gate rule.
- **You cannot define everything that could happen to a task.** A route model forces you to list every path, and the config slowly becomes a generic workflow engine.

### 1.3 What we keep from v1

- **Exactly one AI session per ticket**, embedded as the tool's real terminal UI, in the ticket's own workspace.
- **Tool agnostic.** The app is not tied to Jira, GitHub or any other product.
- **A visual UI is the main point.** A harness on top of Claude Desktop or OpenCode would give text only. The value is in seeing the lifecycle and the current state of every ticket.

### 1.4 What v2 must be

1. **All you need in one app, and nothing more.** Everything related to getting one ticket done, without a tracker, a repo browser, a deploy tool and docs open in parallel. It shows only what is needed.
2. **The UI is the product.** Simple, interesting, and readable at a glance.
3. **AI native.** The agent is the driver of the SDLC, and the app helps keep tokens low.

---

## 2. Decisions

In the order they were taken, 2026-11-25 to 2026-11-29.

| # | Topic | Decision |
|---|---|---|
| 1 | Ticket model | A ticket is a **stateful entity** that outside sources change: the tracker, the code host, CI/CD, docs and the AI session. Not a route. |
| 2 | Overview and focus | Keep **two places**: a list of all my tickets, and a page that focuses one ticket. |
| 3 | Agent autonomy | **The agent always waits for my click** before anything outward happens. Full autonomy is a far-future "God mode" (decision 26). |
| 4 | Later integrations | Docs, Slack threads, incidents and similar sources are **later**. |
| 5 | Ticket visual | A **graph of actions placed in the tracker board's columns**, with **arrows that follow time**. The vertical "branch graph", lanes, radial, loop map and goal map were explored and dropped (section 7). |
| 6 | Placement rule | An action sits in **the column its work belongs to**, not the column Jira says the ticket is in. |
| 7 | Rows | An action sits on **the row of the action its arrow comes from**, so arrows run straight across and the history reads like a timeline. |
| 8 | Arrows | **One arrow type**, thin and grey, no animation. No separate "future" or "sent back" styles. |
| 9 | Jira highlight | **Only the column of the ticket's Jira status** is highlighted. Nothing else is highlighted. |
| 10 | Jira mismatch | When Jira lags behind the work, it shows as **an action** ("Jira is ahead of the work") with an agent button ("Change status"), not as a banner. |
| 11 | Open items | There is **no separate open-items list**. Open items are actions on the graph and you act by clicking them. |
| 12 | Action content | An action card is **one line: a mark, a short text and the source tool**. Details are in the card's popover. |
| 13 | Definition of done | **Dropped.** No goals, goal rings or "done-when" conditions. A ticket is done when **no open action is left**. |
| 14 | Brief | Next to the terminal there is a **brief** with exactly: **Now** (what is happening), **Decisions**, **Blockers**, **Links**. The agent writes it. |
| 15 | Who manages actions | **Actions are managed fully by the AI.** The agent reads the tools through its own MCP tools and reports actions to the app. |
| 16 | Refresh | **No refresh.** The app does not poll anything. Actions appear when the agent adds them. |
| 17 | Tools | The tools/connectors concept is **removed**. The app only **shows the tools the AI tool can use** (its MCP servers). No connector configuration in the app. |
| 18 | Buttons | Actions carry **two kinds of buttons**: **link buttons** that open the item in its tool, and **agent buttons** that send a prompt to the ticket's session. The agent creates the buttons; the app only offers a way for the agent to define them. |
| 19 | Naming | "Events" are renamed **actions**, because they are things that relate to me as a user. |
| 20 | Projects | A project is **a tracker and a board URL**: Jira, Azure DevOps, Notion or Trello. The name comes from the tracker. Projects can be added, deleted and set as default. |
| 21 | Tabs | The second header has **Tickets**, **Pull requests** and **System design**. Pull requests and System design are **not available yet**. |
| 22 | Ticket table | Columns: **Status, Ticket, Now, Blockers, Needs me, God mode**. Filter by **Status** only. |
| 23 | Look | Dark navy, sans-serif text with monospace accents, a light blue accent. A full terminal look was tried and rejected as too heavy. |
| 24 | Product name | **AI SDLC Cockpit**, with the 🛰️ emoji. |
| 25 | Sub-header | Every page has a third header row in the same shape: **a label or a back button, a `|` divider, then square chips**. |
| 26 | God mode | A per-ticket **God mode** switch exists in the table, **coming soon**: the agent would work on the ticket without me in the loop. Far future. |

---

## 3. Core concept

### 3.1 The ticket

A ticket is a stateful entity. Its state is not configured; it is **what the agent has reported about it**. The ticket has:

- its **key and title** from the tracker, and its **tracker status** (the Jira column);
- an ordered list of **actions** (3.2);
- a **brief** (3.8);
- exactly **one AI session** with its workspace (3.9).

### 3.2 Actions

An action is one thing in the life of a ticket that matters to me. Examples: "#497 opened · api", "#510 changes asked", "Deployed to dev", "PM: page numbers missing", "Reply to Ioana", "Merge #523", "Done".

| Field | Meaning |
|---|---|
| Text | One short line, written by the agent: "#523 checks passed" |
| Source | The tool it comes from: Jira, GitHub, Confluence, Jenkins, Kubernetes, Agent, You |
| Time | When it happened: "Tue", "today 09:20", "just now"; open actions have none |
| Column | The board column its work belongs to (3.4) |
| Previous | The action or actions it follows from; this draws the arrows (3.5) |
| Detail | A few sentences shown in the popover: who, what, and the exact item |
| State | See the table below |
| Owner | For open actions: me, the agent, others, or later |
| Buttons | Link buttons and agent buttons (3.6) |
| Draft | Optional text the agent prepared, such as a reply, shown before I send it |

**States**

| State | Meaning | Look |
|---|---|---|
| Done | It happened | Grey card, "·" mark |
| New | It happened since I last opened the ticket | Amber border, "●" mark |
| Open, your move | Only I can do it | Amber border, soft amber glow, "◉" |
| Open, agent's move | The agent can do it after my click | Violet border, "◆" |
| Agent working | The agent is doing it right now | Violet border, violet glow |
| Open, waiting on others | A reviewer, the PM, a pipeline | Grey border, "…" |
| Later | Will open after earlier actions | Dashed border, "○" |
| End | The final "Done" node | Dashed; solid green when nothing is open |

When I finish an open action, it turns into a done action in place ("Replied to Ioana", "#523 merged") and the next ones open.

### 3.3 Whose move it is

Every ticket has one **Needs me** state, from its open actions:

1. **Your move** if any open action is mine.
2. Otherwise **Agent's move** (or **Agent working**) if any is the agent's.
3. Otherwise **Waiting** if any is waiting on others.
4. Otherwise **Done**.

The table shows it as a fixed-size pill with a dot, the label and the count of such actions ("Your move 2"). Tickets sort in that order.

### 3.4 Placement in the board's columns

- The graph's columns are **the tracker board's own columns** (To do, In progress, Code review, E2E testing, Done in the example). A column the ticket never uses is shown dimmed.
- **An action sits in the column its work belongs to.** A fix PR opened after PM feedback sits in "In progress" even if Jira still says "E2E testing". This is how the graph shows the real state.
- **Only the Jira status column is highlighted** (blue tint, blue header).
- **When the work and Jira disagree**, the agent adds an action in the Jira column: "Jira is ahead of the work" or "Jira is behind the work", with the agent button **Change status**. Clicking it sends the prompt; the agent moves the Jira status; the highlight moves.

### 3.5 Timeline arrows and rows

- **Arrows follow time**: from an action to the action that came from it.
- **Row alignment**: an action takes the row of the action its arrow comes from (or the next row if it is in the same column), and never a row above the last action in its column. So "Deployed to dev" sits on the same row as "#510 merged", and arrows mostly run straight across.
- **Work going back**: when an action points to an earlier column (PM feedback in E2E testing leads to a new PR in In progress), the arrow leaves the card to the side, runs in the gap above the target row, and enters the target from the top. Same arrow style.
- **One arrow style**: thin grey line with a small head, no dashes, no animation.
- **Time column**: a slim column to the left of the graph shows the day where it changes (Mon, Tue, Wed, Thu, **today** in amber, **next** dashed) with a small dot on a thin line.

### 3.6 Buttons on actions

Clicking an action opens a popover: state tag, source, time, text, detail, an optional draft, and buttons.

| Kind | Look | What it does |
|---|---|---|
| **Link button** | Grey, "↗ Open in GitHub" | Opens the item in its tool |
| **Agent button** | Violet, "◆ Change status", "◆ Post to Jira", "◆ Merge #523", "◆ Send to session" | Types a prompt into the ticket's Claude Code session. The agent does the work with its own tools and reports back |
| **Ask the agent** | Violet outline, on done actions | Asks the session about that action |

- **The agent creates the buttons**, with their labels and prompts. The app does not know what "merge" or "change status" means; it only offers the agent a way to attach buttons to actions and runs them by typing the prompt into the session.
- **Nothing outward happens without my click.** Posting, merging, moving the Jira status and reminding a reviewer are all agent buttons.
- Example of an agent button run, as seen in the terminal:

```
> Move DIG1-440 to Code review in Jira
  jira.transition_issue(DIG1-440, "Code review")  done
```

### 3.7 Actions are managed by the AI

- The agent reads the tools through **its own MCP servers** (GitHub, Atlassian for Jira and Confluence, Kubernetes, Jenkins in the example).
- It **reports actions to the app** through the app's interface for agents (today's `sdlc` MCP server, extended). It also updates existing actions (for example "Ana started reviewing #523") and the brief.
- **The app does not poll** and has no Refresh button. The header shows "actions from Claude Code · last 09:12"; when the agent adds an action, a violet dot pulses, the line says "Claude Code is adding an action", and a toast names the ticket.
- **Tools are not configured in the app.** The AI dropdown lists "Tools Claude Code can use", read from its MCP servers.
- **Why**: linking each tool's items to tickets was the hardest part to make generic (section 7.5). The agent already knows how to read every tool and how to recognise that a branch, a page or a deployment belongs to a ticket. The app stays small and tool agnostic.
- **Token budget**: the agent works from the brief and from new actions only, not from raw tool output each time. The brief header in the mockup showed its size (for example 210 tokens); keeping the brief short is part of the design.

### 3.8 The brief

Next to the terminal, written and kept up to date by the agent:

| Section | Content |
|---|---|
| **Now** | Two or three sentences: what is happening with this ticket right now |
| **Decisions** | Decisions already taken, as short lines with ✓ |
| **Blockers** | What stops progress, as short lines with "!", or "None" |
| **Links** | Link buttons to the ticket, PRs, pages, environments |

"Now" and "Blockers" are also columns of the tickets table. They change when actions change: when Ana approves #523 the blocker disappears and "Now" says the PR is ready to merge.

### 3.9 One AI session per ticket

- The ticket page embeds the ticket's **Claude Code session** (terminal, input line, status "idle" or "working").
- Agent buttons type their prompt into this session. I can also type into it directly.
- When the ticket is done, the session ends and its transcript is kept.

### 3.10 Projects

- A project is **one tracker board**: Jira, Azure DevOps, Notion or Trello, plus the board URL.
- The **project name comes from the tracker**. The mockup guesses it from the URL (`…/projects/PAY/boards/12` becomes "PAY").
- **Manage projects** (at the bottom of the project dropdown): the list of projects with tracker, URL, a **Default** badge or **Set as default**, **Open** and **Delete**. Deleting the last project is refused. Below it, **Add a project**: pick the tracker, paste the URL, **Add project**.
- Claude Code reads the board through its own tool for that tracker.

### 3.11 God mode (far future)

A per-ticket switch, shown disabled with "soon" in the table header. When on, the agent would work the ticket without waiting for my clicks. Not designed further on purpose.

---

## 4. Screens

### 4.1 Layout of every screen

1. **Header** (one row):
   - **🛰️ AI SDLC Cockpit**.
   - **Project** dropdown: "PROJECT · Deck Builder · jira ▾". Lists projects (✓ on the current one, "default" on the default one) and ends with **Manage projects →**.
   - **AI** dropdown: "AI · ● Claude Code ▾". Shows status (connected), version, and "Tools Claude Code can use" as chips.
   - On the right, the agent line: "actions from Claude Code · last 09:12".
2. **Tabs**: **Tickets**, **Pull requests** (soon), **System design** (soon). Tabs are filled shapes with the **top-right corner cut**. Unavailable tabs are greyed, show "soon", and only toast "not available yet".
3. **Sub-header**, the same shape everywhere: a text label or a back button, a `|` divider, then square chips (radius 6px).
   - Tickets: `Status | Any · To do · In progress · Code review · E2E testing · Done` with counts.
   - Ticket page: `← All tickets | DIG1-440 · DIG1-461 · DIG1-470` (ids only).
4. Page content.

### 4.2 Tickets page

A table in one shared grid, so columns size to their content: Status and the last two columns are as narrow as possible, the text columns share the rest.

| Column | Content |
|---|---|
| **Status** | The Jira status as a small blue tag |
| **Ticket** | The key as a link to Jira ("DIG1-440 ↗") and the title, which opens the ticket page |
| **Now** | The brief's "Now" text; clicking it opens the ticket |
| **Blockers** | The brief's blockers with "!", or "None" |
| **Needs me** | Fixed-width pill: dot, label, count |
| **God mode** | Header "GOD MODE · soon"; a centered, disabled switch per row |

Rows sort by Needs me (your move, agent, waiting, done). Hovering a row highlights it. The Status chips filter the rows.

### 4.3 Ticket page

- **Title row**: key link and title. Nothing else (no Jira tag, no goals).
- **Graph**: the time column on the left, then the board's columns with the Jira column highlighted, action cards, and arrows. Cards animate in one after another when the page opens; switching tickets from the sub-header morphs the cards to their new places.
- **Popover** on click: tag (Action, New, Done, Your move, Agent's move, Waiting, Later), source chip, time, close; text; detail; draft if any; buttons (3.6).
- **Bottom row**: the Claude Code terminal on the left (about three fifths) and the brief on the right.

### 4.4 Visual style

| Token | Value |
|---|---|
| Background | `#0B0E14`, surfaces `#0E121A`, `#11151D`, `#161B25` |
| Borders | `#1E2430`, `#232A36`, `#2E3746` |
| Text | `#E6EAF0`, secondary `#98A2B3`, muted `#64707F` |
| Accent (Jira, links, active tab) | `#8EC5FF`, `#B8D9FF` on `#14233A` |
| Your move, new | Amber `#F5B544` |
| Agent | Violet `#B59CFF` |
| Waiting | Grey `#98A2B3` |
| Done | Green `#4ADE80` |
| Fonts | Inter for text, JetBrains Mono for ids, tags, labels and the terminal |
| Radii | 6px chips and cards, 8px buttons, 10–14px panels and dialogs |

Motion: views slide in, table rows slide in, action cards pop in with a short stagger, open "your move" actions glow softly, toasts rise from the bottom right. No scanning or loading animations.

### 4.5 Not designed yet

- **Pull requests**: all PRs across the project's repos from my point of view. The user will provide a separate prompt.
- **System design**: not discussed yet.
- **Starting a ticket**: the "agent proposes the definition of done" screen was dropped with the definition of done. How a ticket starts in v2 (first actions, first brief) is open (section 9).

---

## 5. Example tickets in the mockup

All three are in one Deck Builder board with the columns To do, In progress, Code review, E2E testing, Done.

### 5.1 DIG1-440 Export deck as PDF (feature in api and web, with PM feedback)

- Jira status: E2E testing. Needs me: your move.
- History: assigned (Mon) → #497 opened in api and #510 opened in web (Tue) → #497 approved and merged; #510 changes asked, fixed by the agent, merged (Wed) → deployed to dev by Jenkins, running in dev on Kubernetes, validated by me (Thu).
- Then **the PM commented in Jira** (today 09:20): page numbers are missing. The work went back: the agent opened **#523 web fix** in In progress, its checks passed.
- Open: **Jira is ahead of the work** (◆ Change status), **Reply to Ioana** (draft, ◆ Post to Jira), **Review from Ana on #523** (waiting, ◆ Post a reminder), then later: Merge #523, Fix deployed to dev, PM checks the fix, Released to prod, Done.
- Clicking through: reminder → Ana approves → **Merge #523** opens → merge → deployed to dev → PM check opens. The brief and the blockers update at each step.

### 5.2 DIG1-461 Research: offline export options (research, output is a Confluence page)

- Jira status: In progress. Needs me: your move.
- History: page drafted by the agent, spike #540 opened, options edited by me, benchmarks run, spike closed and kept as reference, findings in the page, page shared for comments, PO asks about timing, 3 architect comments.
- Open: **Jira is behind the work** (◆ Change status), **Answer the comments** (agent's move, ◆ Send to session), then Page approved, Decision in Jira, Done.
- About 6 seconds after the mockup opens, **the agent adds a Jira action**: "PO: decision needed by Friday". "Now" changes and a deadline appears in Blockers.

### 5.3 DIG1-470 BigQuery read access for report-service (configuration, done)

- Jira status: Done. Needs me: done.
- History: assigned, data owner approved in Jira, #88 opened with an IAM binding, terraform plan, review requested, platform approved, #88 merged, terraform apply in prod (Jenkins), read access verified by the agent with a test query, moved to Done. The Done node is green.

About 16 seconds after opening, the agent also updates DIG1-440: "Ana started reviewing #523".

---

## 6. What the agent interface needs (first sketch)

The app exposes tools to the agent (today the `sdlc` MCP server). For v2 it needs roughly:

| Tool | Does |
|---|---|
| `report_action(ticket, action)` | Adds an action: text, source, time, column, previous actions, detail, state, owner, draft, link, buttons |
| `update_action(ticket, action_id, patch)` | Changes an action: state, owner, text, buttons. Used when something opens, completes or changes ("Ana started reviewing") |
| `set_brief(ticket, brief)` | Replaces the brief: now, decisions, blockers, links |
| `get_ticket(ticket)` | Returns the ticket's actions and brief, so the agent starts from the app's state, not from scratch |
| `set_columns(project, columns)` | Gives the board's columns and the ticket's tracker status, read from the tracker |

- A **button** is `{ kind: link | agent, label, url | prompt }`. Agent buttons carry the full prompt the app will type.
- Every action should carry **a link to its source item**, so I can always check what the agent claims.
- The existing safety rules stay: outward actions only after my click (the agent button), and the tool's own permission prompts still apply.

---

## 7. Explored and dropped

Kept here so the next sessions do not repeat them.

1. **v1 column flows with gates and a left-to-right refresh** (v1 spec). Too rigid; see 1.2.
2. **Facet lanes** (one lane per source: Jira, each PR, environments, agent). Rows grow with every new source.
3. **Overview variants**: "whose move" board, goal rings, today stream. Replaced by ticket rows, then by the table.
4. **Focus variants**: now-in-the-middle graph (too big), goal map, story feed, loop map with generic stages (cannot cover every kind of ticket, for example a research ticket whose output is a Confluence page), radial "now" view, vertical and horizontal branch graphs. The branch graph led to the final design: branches became actions in the board's columns.
5. **Tools as connectors with linking rules.** A tools page and an "add tool" dialog with four ways to link a tool's items to a ticket: ticket key in a field (branch name, as in the PoC), following a chain from something already linked (PR → merge commit → build version → Spinnaker deployment), linked from the ticket, or suggested by the agent; plus mapping each tool's events to board columns. Dropped for decision 15: the agent does the linking. The four ways are still useful **as instructions for the agent**.
6. **Refresh** with per-source lights, parallel fetching and locked views. Dropped for decision 16.
7. **Definition of done** proposed by the agent at the start, goal rings and goal bars, "goal met" marks. Dropped (decision 13).
8. **A "Jira is behind" banner**, "work is here" column highlights, "JIRA" and "WORK" tags. Replaced by the Jira column highlight and a mismatch action.
9. **Folding finished actions** into "N done" stacks. Not needed once cards became one-line.
10. **Legends** for needs-me states, action states and arrow styles. Removed: the UI should not need them.
11. **Animated, dashed and amber arrows**. Replaced by one simple arrow.
12. **A full terminal look** (monospace everywhere, box-drawing). Too heavy; the current style keeps only monospace accents.
13. **A mock PR list and PR page.** Removed until the PR tab gets its own prompt.
14. **People** and "since you last looked" sections in the brief. Removed for the four sections in 3.8.

---

## 8. Implications for specs and domain models

For the next session, which writes specs and updates `docs/domains/`.

### 8.1 What v2 replaces in v1

| v1 part | In v2 |
|---|---|
| `pipeline.yaml` column flows, block types, `done_when` checks, gates | Gone. Columns come from the tracker through the agent; actions are reported, not computed |
| Refresh engine, early stop, attention computed from block states | Gone. Needs me is computed from open actions |
| `ticket`, `change`, `delivery` domains calling Jira, GitHub, GitHub Actions, kubectl and git directly | Not needed for the product's core: the agent reads the tools. Some may survive as agent-side helpers or disappear |
| `attestation` (pinned human ticks) | Becomes an ordinary "your move" action ("Validated in dev"), if still needed |
| Pipeline editor | Gone |
| `projects/<name>/project.yaml` with repos, envs and links | Reduced to the project: tracker, board URL, default flag; repos and workspaces may stay for the session |

### 8.2 What stays

- The **`session` domain**: one Claude Code session per ticket, PTY, hooks, resume, workspace with worktrees, the agent token, the `sdlc` MCP server (extended per section 6).
- The **desktop shell**: Electron, the sandboxed renderer, the bridge contract.
- The **`core`** shared kernel.

### 8.3 Likely domains

| Domain | Owns |
|---|---|
| `project` | Projects: tracker kind (Jira, Azure DevOps, Notion, Trello), board URL, name, default, board columns |
| `ticket` | Tickets of a project: key, title, tracker status, brief |
| `action` | Actions of a ticket: the model in 3.2, states, owners, buttons, row and arrow data; Needs me |
| `session` | As today, plus running agent buttons by typing their prompt |
| `cockpit` | Combined: the screens (tickets table, ticket page, dialogs), the layout of the graph |

Whether `ticket` and `action` are one domain or two is open.

### 8.4 Specs to write

1. Projects: add, delete, default, tracker kinds, board columns.
2. Actions: model, states, owners, the agent interface (section 6), storage.
3. Ticket page: graph layout (placement, rows, arrows, time column), popover, buttons.
4. Tickets table: columns, sorting, Status filter.
5. Brief: content, update rules, token budget.
6. Header, tabs and sub-header: shared layout, AI dropdown with the AI tool's tools.
7. Later: Pull requests tab, System design tab, God mode.

---

## 9. Open questions

1. **How does the agent notice changes without polling?** Options: a project-level watcher agent, the ticket sessions checking on their own, the tools' webhooks reaching the agent, or a schedule. This decides token cost and freshness.
2. **Trust.** Actions come from the AI. How do we keep them correct: required source links, a "verify" button, the agent re-reading before outward actions?
3. **Starting a ticket.** What happens when a ticket enters the sprint: does the agent create the first actions and brief right away?
4. **Where actions are stored**: SQLite in the app (as v1's cache), or rebuilt from the agent's transcript.
5. **Board columns**: read once when a project is added, or kept in sync by the agent.
6. **The Pull requests tab**: the user will give a separate prompt.
7. **System design tab**: purpose not discussed yet.
8. **God mode**: far future; what the agent may do alone.
9. **Several AI tools**: v2 shows Claude Code only; the model should not depend on it.

---

## 10. Glossary

| Term | Meaning |
|---|---|
| Action | One thing in a ticket's life that matters to me; reported by the agent; shown as a one-line card |
| Open action | An action that still needs someone: me, the agent, or others |
| Needs me | A ticket's state from its open actions: Your move, Agent's move, Agent working, Waiting, Done |
| Agent button | A button on an action that types a prompt into the ticket's session |
| Link button | A button on an action that opens the item in its tool |
| Brief | Now, Decisions, Blockers, Links, written by the agent |
| Jira column | The board column of the ticket's tracker status; the only highlighted column |
| Placement rule | An action sits in the column its work belongs to |
| God mode | Far-future switch: the agent works a ticket without me |
