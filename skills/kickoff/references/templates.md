# Templates

Every kickoff output must be plain, scannable, and free of jargon or AI filler (apply pstack `technical-writing` and `unslop`). Format dates as `YYYY-MM-DD`.

All files under `aidlc-docs/<KEY>/` are **local self-reference only**—never stage, commit, or push them.

---

## 1. Step 3 Proposal (shown to user before "go")

Lead with plain English so the user understands the goal, what is already done, what happens next, and what `"go"` touches in under 15 seconds.

### Fresh start example

```markdown
## AI-23: Login returns 500 when email has a plus sign

**Goal:** Fix login failing with HTTP 500 for emails containing `+` (for example `a+b@x.com`). Regression since PR #41.
**Done when:** Login succeeds for `a+b@x.com`, a regression test fails before the fix and passes after, and DEV login is verified.

| Field | Value |
|---|---|
| Mode | Fresh start |
| Track | Bug fix (lite) |
| Size & risk | Size `s` · Low risk |
| Reviewer | Lead (small change) |
| Sources | AI-23, PR #41, standup 2026-11-28 |
| Due | 2026-12-04 (before Friday demo) |

### Plan

| Phase | Status | What happens | Skills |
|---|---|---|---|
| B1–B2 Reproduce & root cause | **Next** | Confirm repro and exact `file:line` in `state.md` (lite: skip `rca.md`) | `why` |
| B3 Failing check | Todo | Add focused regression test that fails before the fix | `tdd` |
| B4 Fix | Todo | Minimal code fix + `RELEASES.md` patch entry | `tdd` |
| B5 Evidence | Todo | Capture before/after test output | — |
| B6 PR & review | Todo | Open PR to `main`, link on AI-23 | `unslop` |
| B7–B8 Release, deploy & close | Todo | Tag, DEV deploy (with lead go), verify, close | — |

Skipped: `rca.md`, requirements, `architect` — local size `s` bug with no boundary change.

### Decisions needed
1. Should we also normalize uppercase emails in the same fix? **Default:** No—keep scope strictly to `+` handling.

### What "go" will do
**Local only (untracked, never committed):**
- Create `aidlc-docs/AI-23/state.md` and `audit.md`
- Add `aidlc-docs/` to `.git/info/exclude` (if not already ignored)

**Repo & Jira:**
- Create branch `AI-23-plus-sign-login` in `bfm-be` from fresh `main`
- Fill empty Why and Expected on AI-23 and post the live checklist comment
- Move AI-23 from Backlog to Selected for Development
```

### Midway adopt example

When adopting in-progress work, add an **Already done** section and enter straight at the first incomplete gate:

```markdown
## AI-42: Export filtered dashboard data as CSV

**Goal:** Let users export the current filtered dashboard view as a CSV download.
**Done when:** Export matches active filters, handles empty/special-character rows cleanly, passes automated export tests, and downloads cleanly on DEV.

| Field | Value |
|---|---|
| Mode | Midway adopt · Entering at **F4 Build** |
| Track | Feature (full) |
| Size & risk | Size `m` · Low risk |
| Branch | `AI-42-csv-export` (existing, 3 commits ahead of `main`) |
| Reviewer | Named reviewer (size `m`) |
| Sources | AI-42, local branch `AI-42-csv-export`, this chat |

### Already done (pre-kickoff)
- **Branch & Jira:** Working on `AI-42-csv-export`; AI-42 is already `In Progress`.
- **Code so far:** CSV serializer and `/api/export` route exist in 3 commits; frontend download button is uncommitted.
- **Gaps noticed:** No acceptance criteria written on AI-42 yet; no test for special characters/commas in CSV cells.

### Plan

| Phase | Status | What happens | Skills |
|---|---|---|---|
| F1 Requirements | Gap | Lock acceptance criteria in local `requirements.md` and Jira Expected | `sharpen` |
| F2 Design | Done (pre-kickoff) | Current serializer/route shape is clean (no boundary issues spotted) | — |
| F3 Units | Done (pre-kickoff) | Remaining work fits in one unit | — |
| F4 Build | **Next** | Finish button wiring + add CSV edge-case tests | `tdd` |
| F5 Release note | Todo | Add `RELEASES.md` entry under `## Unreleased` | `unslop` |
| F6 Evidence | Todo | Prove each acceptance criterion with test + download check | — |
| F7 PR & review | Todo | Run pre-PR safety check, open PR, link on AI-42 | `blast-radius`, `interrogate` |
| F8–F9 Release, deploy & close | Todo | Release, DEV deploy (with lead go), verify, close | — |

### What "go" will do
**Local only (untracked, never committed):**
- Create `aidlc-docs/AI-42/state.md` and `audit.md` capturing pre-kickoff state
- Add `aidlc-docs/` to `.git/info/exclude` (if not already ignored)

**Repo & Jira:**
- Keep existing branch `AI-42-csv-export` and Jira status `In Progress` (no backwards moves)
- Post the live checklist comment on AI-42 and fill missing Expected criteria
```

*(Note: For any track that includes `architect`, add one clear bullet under **What "go" will do** or under the F2/P3 row noting that `architect` launches parallel subagents via `arena`.)*

---

## 2. Local `aidlc-docs/<KEY>/state.md` (never committed)

```markdown
# <KEY>: <plain title>

> Local self-reference only. Do not commit this file.

| Field | Value |
|---|---|
| Track | Feature (full) · Size `m` · Low risk |
| Current phase | F4 Build |
| Owner / Reviewer | <name> / <name> |
| Jira | <link> (In Progress) |
| GitHub | branch `<branch>`, PR <link or none> |
| Sources | <links, meetings, chat dates> |
| Started / Updated / Due | 2026-12-01 / 2026-12-02 / 2026-12-05 |

## Goal
<1–2 plain sentences: what problem this solves and for whom.>

## Done when
- <Concrete acceptance criterion or outside verification check>
- <Concrete acceptance criterion or outside verification check>

## Phases

| Phase | Status | Note |
|---|---|---|
| F1 Requirements | Done | Approved 2026-12-01 (`requirements.md`) |
| F2 Design | Done | `architect` sketch approved 2026-12-01 (`design.md`) |
| F3 Units | Done | 2 units (`units.md`) |
| F4 Build | **Current** | Unit 1 done; working on unit 2 |
| F5 Release note | Todo | — |
| F6 Evidence | Todo | — |
| F7 PR & review | Todo | — |
| F8 Release & deploy | Todo | — |
| F9 Verify & close | Todo | — |

Skipped: none.

## Decisions
- 2026-12-01: <Decision and short reason>

## Units
*(Include only for multi-unit features and new projects.)*

| # | Unit | Key | Status |
|---|---|---|---|
| 1 | <slice name> | AI-42 | Done |

## Follow-ups
*(Include only when out-of-scope issues are discovered.)*
- `<KEY>` <one-line summary>
```

---

## 3. Local `aidlc-docs/<KEY>/audit.md` (never committed)

Append-only log. One row per approval, phase transition, reclassification, design scrap, or midway correction.

```markdown
# <KEY> audit

| Date | Phase | Event | By | Source |
|---|---|---|---|---|
| 2026-12-01 | — | Track proposed (Feature full); approved "go" | <name> | chat |
| 2026-12-01 | F2 | `architect` sketch approved at design gate | <name> | chat |
```

---

## 4. Jira checklist comment

Post once at kickoff (after `"go"`). On updates, **edit the same comment** (`addOrEditJiraIssueComment` with its ID) so Jira has one clean live view. Do not reference local `aidlc-docs/` paths here—teammates cannot see untracked local files.

```
Track: Bug fix (lite) · Size s · Branch: AI-23-plus-sign-login

Inception:    ✅ Reproduce & root cause
Construction: 👉 Failing check  ·  ⬜ Fix  ·  ⬜ Evidence  ·  ⬜ PR & review
Operations:   ⬜ Release & deploy  ·  ⬜ Verify & close

Last update (2026-12-01): Root cause confirmed — auth/email.py strips "+" from addresses.
```

---

## 5. Active-track footer (end of phase replies)

Keep turn footers compact so chat stays readable. Show the full Plan table only at Step 3, phase gates, or Step 6 Resume.

```markdown
---
**AI-23** (`Bug fix lite`) · **Done:** Reproduce, Root cause · **Now:** Failing check · **Next:** Fix
```

---

## 6. Local phase docs (never committed)

Create only the docs the chosen track uses. Start each file with `# <KEY>: <phase name>` and `Status: draft | approved YYYY-MM-DD`.

| File | Sections |
|---|---|
| `rca.md` | Repro steps, Actual vs. expected, Environment, Root cause (`file:line`), Why missed, Fix approach |
| `requirements.md` | Goal, Users, Acceptance criteria (testable bullets + outside check), Out of scope, Open questions |
| `design.md` | Usage sketch, Module map, Type sketch, Rationale & rejected alternatives (`architect`), Risks, Diagram link *(P3 adds components, data flow, hosting, integrations)* |
| `units.md` | Table: `#`, `Unit`, `Depends on`, `Key`, `Status` |
| `intent.md` | *(New project)* Problem, Users, Success measures, Constraints, Out of scope, Deadline |
