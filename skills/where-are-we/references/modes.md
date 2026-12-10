# Where Are We — Mode Reference & Templates

## Full Mode (`full`)

### Sources & Commands

Query applicable sources in parallel using whichever tools are available in the current harness:

| Source | What to pull | Tools / Commands |
| --- | --- | --- |
| **Jira** | Key, summary, status, assignee, epic/parent, child/linked tickets, latest relevant comments | Atlassian MCP (`getJiraIssue`, `searchJiraIssuesUsingJql`, `listJiraIssueComments`) **or** `~/fleet/bin/fleet jira issue <KEY>` / `~/fleet/bin/fleet jira search '<JQL>'` / `~/fleet/bin/fleet jira mine` |
| **GitHub PRs** | Number, title, state (open/draft/merged/closed), branch, CI checks, review status, mergeability/conflicts, unresolved review threads | `gh pr list --search "<KEY or term>" --state all --json number,title,state,isDraft,url,headRefName,baseRefName,reviewDecision,mergeable,statusCheckRollup`, `gh pr view`, `gh pr checks` |
| **GitHub Issues** | Number, title, state, labels, assignees, linked PRs | `gh issue list --search "<KEY or term>" --state all --json number,title,state,url,labels,assignees`, `gh issue view` |
| **Local Repo & Git** | Current branch, commits ahead/behind base, uncommitted/untracked changes, active worktrees, related local branches | `git rev-parse --abbrev-ref HEAD`, `git status --short`, `git log --oneline <base>..HEAD`, `git worktree list` |
| **Docs & Plans** | Goal, design decisions, acceptance criteria, phase progress | `aidlc-docs/<KEY>/state.md`, Confluence (`getConfluenceContent` or `~/fleet/bin/fleet confluence page <id>`), local design proposals / `WORKSPACE.md` |
| **Threads / Context** | Prior decisions or active parallel work (only if referenced or context is missing) | `t3_thread_search`, `t3_thread_read` |

### Full Mode Template

Omit any empty table (write a single `None found` line instead). Order rows: active/blocked first, then todo, then brief recently merged/done.

```markdown
## What We're Trying to Do
<2-4 plain-English sentences: the goal, why it matters, and what "done" looks like.>

**Overall progress:** <1-line status summary, e.g. "Backend merged, frontend PR open with 1 failing check, 1 follow-up ticket remaining.">

## Jira Tickets
| Key | Summary | Status | Assignee | Notes |
| --- | --- | --- | --- | --- |
| [AI-123](url) | Short title | In Progress | Name | Parent epic / blocker / key update |

## GitHub Issues
| Issue | Title | State | Linked To | Notes |
| --- | --- | --- | --- | --- |
| [repo#45](url) | Short title | Open | AI-123 / #48 | Key detail |

## Pull Requests
| PR | Title | State | CI & Reviews | Notes |
| --- | --- | --- | --- | --- |
| [repo#48](url) | Short title | Open (Draft) | Failing / Changes requested | Branch `feat/...`; 2 unresolved comments |

## Local Workspace
- **Repo / Branch:** `<repo>` on `<branch>` (`N` commits ahead of `<base>`)
- **Working tree:** Clean / `<N modified, M untracked>` (summarize what's in progress)
- **Worktrees / Tracking doc:** Active worktrees and link to `aidlc-docs/<KEY>/state.md` or design doc (if any)

## Key Context & Blockers
- <Recent decision, constraint, or gotcha to remember>
- <Active blocker, failing check, or open question>

## Where to Continue
1. **<Best immediate next step>** — <why this comes first and exact starting point (file, PR, or ticket)>
2. **<Second step>** — <what it unlocks>
3. **<Third step (if applicable)>** — <remaining work to reach "done">

## What This Means for Your Side
- **Your role:** <owner / reviewer / support / waiting on someone else>
- **Decisions needed:** <only choices or approvals you must make now — or "None.">
- **Safe to ignore:** <out-of-scope noise, others' work, or already-handled items — or "Nothing extra.">

---
*Sources checked: <Jira, GitHub (repo), local git, docs — note any source skipped or unavailable>.*
```

---

## Scope Mode (`scope`)

### Flow

```mermaid
flowchart TD
    A["1. Goal: read sources"] --> B["2. Done: check evidence"] --> C["3. Scope: classify changes"]
    C --> D{"Out of scope, conflict, or unclear?"}
    D -- yes --> S["Report, then STOP and ask"]
    D -- no --> E{"Same fix tried 3 times?"}
    E -- yes --> F["Report, then STOP and diagnose or ask"]
    E -- no --> G{"All requirements met?"}
    G -- yes --> H["Report done, verify, hand back"]
    G -- no --> I["Report, then do Next #1"]
```

### Goal Sources

Read applicable sources directly; skip the rest:

| Source | Read | Tool / Command |
| --- | --- | --- |
| **Conversation** | First request and later corrections | Thread history or compacted summary |
| **Jira** | Description, acceptance criteria, status, comments, epic, links | `getJiraIssue`, `listJiraIssueComments` (`cloudId` top level; Infomina `cloudId` in `rnd-skills:sdlc-jira`) or `~/fleet/bin/fleet jira issue <KEY>` |
| **GitHub PR** | Body, reviews, inline comments, linked issues, checks | `gh pr view --json title,body,reviews,comments,closingIssuesReferences`, `gh api repos/{o}/{r}/pulls/<n>/comments`, `gh pr checks` |
| **Confluence** | Design page and comments | `getConfluenceContent` or `~/fleet/bin/fleet confluence page <id>` |
| **Meetings / threads** | Referenced decisions and action items | `get_meeting`, `get_meeting_action_items`, `t3_thread_read` |

### Scope Mode Template

Omit empty sections, keep cells short, and use no emojis.

````markdown
## Goal
<one sentence> | Sources: <Jira, PR, Confluence, meeting>

## Where We Are
```mermaid
flowchart LR
    G(["Goal"]) --> S1["Add endpoint"] --> S2["Write tests"] --> S3["Address review"] --> S4["Deploy"] --> E(["Done"])
    S2 -.-> X["Refactored auth"]
    classDef done fill:#d1f0d1,stroke:#2e7d32,color:#1b1b1b
    classDef current fill:#cfe3ff,stroke:#1565c0,stroke-width:3px,color:#1b1b1b
    classDef todo fill:#f2f2f2,stroke:#9e9e9e,color:#1b1b1b
    classDef outscope fill:#ffe0cc,stroke:#e65100,stroke-dasharray:4 3,color:#1b1b1b
    class S1,S2 done
    class S3 current
    class S4 todo
    class X outscope
```

| Step | Status | Note |
| --- | --- | --- |
| <step> | done / current / todo / blocked | <short note, gap, or conflict> |

## Done
| Change | Requirement | Status |
| --- | --- | --- |
| <change> | <requirement> | verified / unverified |

## Next
| # | Step | Closes |
| --- | --- | --- |
| 1 | <step> | <requirement or gap> |

## Out of Scope
| Change | Why | Option |
| --- | --- | --- |
| <change> | <why out of scope> | keep / split / drop |

## What This Means for Your Side
- **Your role:** <owner / reviewer / support / waiting on someone else>
- **Decisions needed:** <only choices or approvals you must make now — or "None.">
- **Safe to ignore:** <out-of-scope noise, others' work, or already-handled items — or "Nothing extra.">

**Questions:** <only what blocks the next step>

**Decision:** CONTINUE | STOP (waiting on user)
````

### Diagram Rules
- One node per requirement step in goal order; mark exactly one `current` (others `done` or `todo`).
- Hang out-of-scope work off its source step with `-.->` and class `outscope`; put blocking questions in `{decision}` nodes.
- Keep labels short and quote any label with punctuation (`S1["Fix /login 500"]`). Follow the Decision line after reporting.
