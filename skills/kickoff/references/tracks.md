# Tracks

Each piece of work follows one track across three stages: **Inception** (define what and why), **Construction** (build and prove), and **Operations** (release, verify, close).

Jira status transitions follow `rnd-skills:sdlc-jira` section 2. Phases marked *auto* do not pause for approval—log them in `audit.md` and move on. All `aidlc-docs/<KEY>/` files are local self-reference and are **never committed**.

Jump to: [Bug fix](#bug-fix) · [Feature](#feature) · [New project](#new-project) · [Shared operations](#shared-operations) · [Midway entry guide](#midway-entry-guide).

---

## Bug fix

**Goal:** Ship the smallest fix that solves the root cause, backed by an executable check that catches the bug.

| # | Phase | What happens | Gate | Jira status | pstack skills |
|---|---|---|---|---|---|
| B1 | Reproduce | Capture repro steps, actual vs. expected, environment, and first bad commit/PR in local `rca.md`. | Repro confirmed (or user accepts best-evidence fix) | Selected for Dev → In Progress | `sharpen`, `how` |
| B2 | Root cause | Pinpoint cause in 2–3 plain sentences (`file:line`) and why it slipped through in `rca.md`. | User agrees on cause | In Progress | `why` (for regressions) |
| B3 | Failing check | Write a focused regression test (or smallest executable repro if a test is impractical) and confirm it fails for the right reason. | *auto* when it fails as predicted | In Progress | `tdd` |
| B4 | Fix | Make the smallest change that passes the check; add a patch entry under `## Unreleased` in `RELEASES.md`; commit with `AI-23: ...` (excluding `aidlc-docs/`). | Checks and lint pass | In Progress | `tdd`, `architect` *(only if interface/data model changes)* |
| B5 | Evidence | Capture before/after test output, log, or screenshot per `rnd-skills:sdlc-jira` stage 5b. | Evidence attached | In Progress | `create-verification-skill` *(if no repeatable check exists)* |
| B6 | PR & review | Verify `aidlc-docs/` is not in diff; open PR per `rnd-skills:sdlc-jira` stages 6–7; post PR link on Jira. | Merged to `main` | Code Review → To Test | `blast-radius` + `interrogate` *(if risk-flagged or unfamiliar)*, `technical-writing`, `unslop` |
| B7–B8 | Operations | Release, DEV deploy, verify, and close (see Shared operations). | Verified & closed | To Test → Done | `reflect` *(optional)* |

- **Lite path** (size `s`, obvious local cause, no risk flag): Combine B1 and B2 into a short note in `state.md` and skip `rca.md`. Keep B3.
- **Escalate:** Switch to **Feature** if the fix requires unspecified new behaviour. File a separate ticket if the root cause sits in another team's service.

---

## Feature

**Goal:** Agree on clear behaviour and design shape first, then build and prove it in small, verifiable units.

| # | Phase | What happens | Gate | Jira status | pstack skills |
|---|---|---|---|---|---|
| F1 | Requirements | Clarify goal, testable acceptance criteria (including an outside verification check), and out-of-scope items in local `requirements.md`. Fill Jira Why, Expected, What. | User approves criteria | Backlog → Selected for Dev | **`sharpen`**, `in-your-own-words` *(if ambiguous)* |
| F2 | Design | Run **`architect` with checkpoint** into local `design.md` (ground with `how`/`why`, compare ≥2 shapes via `arena`, document usage sketch, module map, types, and rationale). Place files per `backend-structure` or `project-structure`. | User approves sketch | Selected for Dev | **`architect`** (`how`, `why`, `arena`), `interrogate` *(if risk-flagged)* |
| F3 | Units | Split work into small, ordered, testable slices in local `units.md`. Create Jira sub-tasks only if > 3 units. | User approves split | → In Progress (branch created) | — |
| F4 | Build | Build unit by unit against the approved sketch, tests first where practical. Commit `AI-23: <unit>` (never `aidlc-docs/`); tick unit in `units.md`; log sketch deviations in `audit.md`. | Checks pass per unit (*auto*) | In Progress | `tdd`, `typescript-best-practices` *(TS repos)*, `architect` Phases D–E |
| F5 | Release note | Add minor-bump entry under `## Unreleased` in `RELEASES.md`. | *auto* | In Progress | `technical-writing`, `unslop` |
| F6 | Evidence | Prove every acceptance criterion 1-to-1 with real command output, tests, or screenshots. | Every criterion proven | In Progress | `create-verification-skill` *(if no repeatable check exists)*, `benchmark-checklist` *(if perf)* |
| F7 | PR & review | Verify `aidlc-docs/` is not in diff; open PR per `rnd-skills:sdlc-jira` stages 6–7; post PR link on Jira. | Merged to `main` | Code Review → To Test | `blast-radius` + `interrogate` *(if risk-flagged or size m/l)*, `no-comments` *(optional)*, `technical-writing`, `unslop` |
| F8–F9 | Operations | Release, DEV deploy, verify, and close (see Shared operations). | Verified & closed | To Test → Done | `reflect` / `correct` *(optional)* |

- **Lite path** (size `s`, one module, no risk flag): Merge F1–F3 into a short `requirements.md` (acceptance criteria + 3-line approach) and build as one unit. Skip `architect` unless the change crosses a module boundary or adds a public interface.
- **Confluence design proposal (F2):** Write one (`rnd-skills:sdlc-jira` section 7) only for major or cross-team decisions when the lead agrees.
- **Escalate:** Switch to **New project** if the work requires creating a new repo, service, deployment, or product epic.

---

## New project

**Goal:** Agree on intent and architecture before writing code, scaffold once, then deliver each slice as its own Feature track.

| # | Phase | What happens | Gate | Jira | pstack skills |
|---|---|---|---|---|---|
| P1 | Intent & scope | Capture problem, users, success measures, constraints, out-of-scope items, and deadline in local `intent.md`. | User or lead approves | Epic holds checklist (start & due dates per `rnd-skills:sdlc-jira` §8) | **`sharpen`**, `in-your-own-words` |
| P2 | Requirements | Draft user stories with testable acceptance criteria, auth, data, scale, and cost notes in local `requirements.md`. | Approved | Stories drafted, not created yet | **`sharpen`** |
| P3 | Architecture | Run **`architect` with checkpoint** into local `design.md` (components, data flow, hosting, integrations, diagram). Write Confluence DP under `📐 Design proposals/<product>` (`rnd-skills:sdlc-jira` §7). | Lead approves; DP status Agreed | Link DP to epic | **`architect`** (`how`, `why`, `arena`), `interrogate` *(if risk-flagged)*, `technical-writing`, `unslop` |
| P4 | Units | Group stories into deliverable slices with dependencies and a walking skeleton in local `units.md`. | Approved | Create one Story per unit under epic (show list first) | — |
| P5 | Scaffold | Create repo(s) per `project-structure` with CI, lint, test harness, README, and `.env.example` (no secrets). Move local `aidlc-docs/<KEY>/` into the primary repo and add `aidlc-docs/` to `.git/info/exclude` (**never commit it**). | Builds locally; empty test passes | Scaffold story → Code Review → To Test | `create-verification-skill` |
| P6 | Build units | Run **each unit as a Feature track** (F1–F9, usually lite) under its own key and local record; track progress in this epic's Units table. | All units Done or deferred | Stories move independently | Per Feature track |
| P7 | Operations setup | Set up servers, containers, logging, deploy scripts per `server-deploy`, and first DEV deploy. | Healthy on DEV | — | — |
| P8 | Handover & close | Update Confluence 4-part docs pages, mark DP Built, close epic. | Lead confirms done | Epic → Done | `technical-writing`, `unslop`, `reflect` |

---

## Shared operations

Final two phases of **Bug fix** (B7–B8) and **Feature** (F8–F9):

| # | Phase | What happens | Gate | Jira status |
|---|---|---|---|---|
| B7 / F8 | Release & deploy | Release PR, git tag, GitHub Release, Jira version, DEV deploy (`rnd-skills:sdlc-jira` stages 9–11). | Healthy on DEV | To Test |
| B8 / F9 | Verify & close | Capture DEV evidence (`rnd-skills:sdlc-jira` stage 12), re-check criteria, add 3-line summary to `state.md` (changes, evidence, follow-ups), close ticket. | User or lead confirms | Ready For Deployment → Done |

- **Deploys belong to the lead:** Prepare everything, and deploy only when the lead explicitly says go in this conversation.
- **Follow-ups:** Log side discoveries under **Follow-ups** in `state.md` and file separate tickets—never silently expand scope.

---

## Midway entry guide

When adopting work that is already in progress (no `aidlc-docs/<KEY>/state.md` yet), map live evidence onto the track and enter at the **first incomplete gate**:

| What already exists | Mark as `Done (pre-kickoff)` | Likely entry phase | Checks to flag before continuing |
|---|---|---|---|
| Branch exists, no code yet | Branch setup | B1/B2 or F1/F2 | Run `sharpen`; decide if `architect` is needed before coding. |
| Commits or uncommitted code, no PR | Earlier planning/repro *only if evidenced*; adopt branch | B3/B4 or F4 Build | Run `sharpen` to lock Done criteria; check diff for `architect` scrap signals or scope drift (`where-are-we` `scope` mode). |
| Implementation done locally, no evidence/release note | Build (if tests pass) | B5 Evidence or F5 Release note | Check `RELEASES.md`, missing tests, and 1-to-1 acceptance proof. |
| PR open or in review | Build, Evidence *(if attached)* | B6 / F7 PR & review | Check `aidlc-docs/` is not in the PR; check CI, review comments, `blast-radius` / `interrogate` if risk-flagged. |
| PR merged to `main` | Through B6 / F7 | B7 / F8 Release & deploy | Check tag, GitHub Release, Jira version, and DEV deploy status. |

**Rules for midway adoption:**
1. Only mark a phase `Done (pre-kickoff)` when real evidence supports it (commits, tests, PR, Jira comments).
2. Never create a duplicate branch or move a Jira ticket backwards.
3. Surface missing prerequisites (like unclear acceptance criteria or tangled architecture) as **Gaps to close** in the proposal—let the user decide whether to close them now or continue.
