# pstack inside kickoff

Kickoff owns the track, the phase gates, and the local record. pstack (`cursor-plugins/pstack`) supplies the engineering skills inside each phase—especially **`sharpen`** (framing every task before work starts or resumes midway) and **`architect`** (designing boundaries, types, and module shapes before code).

## How to run a pstack skill

- **Location:** `<pstack>` is the newest version folder under `~/.claude/plugins/cache/cursor-plugins/pstack/`. Each skill lives at `<pstack>/skills/<name>/SKILL.md`.
- **Claude Code adapter:** Once per session in Claude Code, read `<pstack>/docs/harness/claude-code.md` to map pstack's Cursor tool names (`Task`, `readonly`, model slugs) to Claude Code.
- **How to invoke:** Read `<pstack>/skills/<name>/SKILL.md` directly and follow it. Do not call the `Skill` tool for pstack skills—most set `disable-model-invocation: true` and will be rejected. When telling the user to invoke a pstack skill themselves, write `/pstack:<name>` (for example, `/pstack:setup-pstack`).
- **Models:** `architect`, `arena`, `how`, `why`, and `interrogate` read runner models from `~/.claude/rules/pstack-models.md`. If that file is missing, use the skill defaults and mention `/pstack:setup-pstack` once.
- **If pstack is not installed:** Do the phase inline using `references/tracks.md` and note it once.

---

## Core skill 1: `sharpen` (every kickoff & midway adopt)

Run `sharpen` during Step 2 (Classify & frame) on **every** kickoff—both fresh starts and midway adoptions—and again at F1/P1 if scope is still fuzzy.

Apply these four checks from `<pstack>/skills/sharpen/SKILL.md`:

1. **Real goal:** Separate what the user is really after from the surface phrasing of the ticket or message.
2. **Expert approach:** Ask how a senior engineer would tackle this—which raw code/logs/history to inspect (`how`, `why`), which real method fits (`architect`, `tdd`, `blast-radius`), and what trap to avoid.
3. **Right level of spec:** Loosen constraints that do not serve the goal as readily as you add ones that do. Leave genuine user decisions open in **Decisions needed** with a recommended default instead of deciding them silently.
4. **Outside check (required):** Lock in at least one concrete outside check that proves the result works (a failing-then-passing test, a live reproduction command, an API response check, or a UI verification script). Put it directly under **Done when** in the proposal and `state.md`.

**Quiet execution:** Follow `sharpen`'s rule—fold these improvements directly into your proposal and questions without narrating *"I am running sharpen"* and never hand back a rewritten prompt.

When the request is genuinely ambiguous or sources conflict, pair `sharpen` with **`in-your-own-words`**: restate the problem and goal in plain sentences so the user can confirm before locking the track.

---

## Core skill 2: `architect` (design & structural changes)

`architect` sketches caller usage, types, signatures, and module boundaries before writing implementation code. It grounds itself in existing code (`how` and `why`), designs at least two structurally distinct options in `arena`, screens them against `design-red-flags.md`, compares interface depth, and synthesizes one clean sketch.

### When `architect` runs

| Situation | Run `architect`? |
|---|---|
| **Feature (full path) — F2 Design** | **Always.** |
| **New project — P3 Architecture** | **Always.** Skip Phase A (`how`) only if genuinely greenfield with no existing service to integrate. |
| **Feature (lite path)** | Skip when strictly local inside one file/module. **Run it anyway** if the change introduces a new module, crosses a boundary, alters a public interface/schema, or the user asks. |
| **Bug fix — B4 Fix** | Skip for local fixes. **Stop and run it** if the fix changes module ownership, a public interface, or a data model. |
| **Midway adopt** | Inspect the current diff first. If the in-progress code is crossing boundaries without a clean shape or showing scrap signals below, flag it in the proposal and offer to run `architect` (starting from Phase A `how` over what exists) before writing more code. |
| **New project — P6 units** | Only if a unit adds a module or interface not settled in P3. |

### Mapping `architect` to kickoff gates

`architect`'s Phase C checkpoint is opt-in by default. Inside kickoff, **always run `architect` with checkpoint** so it pauses for human approval before implementation:

| `architect` phase | Kickoff phase | What happens |
|---|---|---|
| **A. Ground** | F2 / P3 (or midway check) | Run `how` over every subsystem touched; run `why` if redefining ownership or layering. |
| **B. Sketch** | F2 / P3 | Run `arena` (`architect/references/runner-prompt.md`) for ≥2 distinct whole-shape candidates. Screen against `design-red-flags.md` and prefer deep interfaces with narrow public surfaces. Synthesize into one sketch. |
| **C. Agree (checkpoint)** | Design gate | **Stop before coding.** Write the usage sketch, module map, type sketch, and rationale (`rationale-template.md`: why this won and what was rejected) into local `aidlc-docs/<KEY>/design.md`. For risk-flagged work, run `interrogate` on the sketch before asking for sign-off. |
| **D. Implement** | F4 / P6 (or B4) | Fill in code against the approved sketch. Treat deviations (unexpected parameters, broken boundaries) as signal to raise at the gate—never absorb them silently. |
| **E. Scrap** | Anytime during Build | If building hits scrap signals, **stop**, tell the user, log it in `audit.md`, re-run `how`, apply `subtract-before-you-add`, and re-run Phase B (`arena`). Valid completed units stay checked off. |

**Scrap signals** (a *pattern*, not a single edge case):
- The same shape of workaround appearing across unrelated code.
- Multiple unrelated edge cases needing special-case branches.
- Type escape hatches (`any`, casts, optional fields that are always set in practice).
- Reached for a lock when the design said state was not shared.
- Callers needing to know an abstraction's internal rules.
- Two or more independent Phase D deviations of the same shape.

**Important notes:**
- **Cost disclosure:** `architect` spawns parallel subagents via `arena`. Mention this explicitly in the Step 3 proposal whenever `architect` is in the track so "go" approves it.
- **No `aidlc-docs/` commits:** `architect` Phase C allows landing *source-code type/interface stubs* as a scaffold commit if desired, but `aidlc-docs/<KEY>/design.md` itself stays local and untracked forever.

---

## Full pstack toolkit by phase

| Phase | Skill | When to use it |
|---|---|---|
| **Step 1–2 Intake & Classify** | **`sharpen`** | **Always.** Frame the real goal, right-size the spec, pick an outside check. |
| **Step 2 Ambiguous / conflicting ask** | `in-your-own-words` | Restate the problem and goal plainly before proposing a track. |
| **Step 1 Midway / Step 6 Resume** | `recall` | Rebuild context across earlier chats and shared history after a gap. |
| **Step 1–2 / F2 / P3 Code orientation** | `how` | Understand subsystem flow and where new code belongs before editing. |
| **B1–B2 Root cause / F2 Ownership change** | `why` | Trace git, PR, ticket, and doc history behind a regression or existing shape. |
| **F2 / P3 Design (and structural changes)** | **`architect`** | Ground (`how`/`why`), compare ≥2 shapes (`arena`), checkpoint before coding. |
| **B3–B4 / F4 Test-first build** | `tdd` | Focused failing-then-passing regression test when a cheap local test path exists; otherwise the closest executable check (never brittle mock tests). |
| **F4 / P6 TypeScript repos** | `typescript-best-practices` | Apply when editing `.ts` or `.tsx` codebases. |
| **B5 / F6 / P5 Repeatable proof** | `create-verification-skill` / `maintain-verification-skill` | Build or update a reusable app verification script when a repo has none. |
| **Performance work** | `benchmark-checklist` | Vet numbers before reporting or acting on a perf claim. |
| **B6 / F7 Pre-PR safety check** | `blast-radius` | Risk-flagged, unfamiliar, or cross-cutting diffs: find breakage grep misses and prove the one safety fact by running code. |
| **F2 / P3 sketch & B6 / F7 Pre-PR review** | `interrogate` | Multi-model adversarial review on risk-flagged or medium/large changes. |
| **B6 / F7 Pre-PR cleanup** | `no-comments` | Optional pass to strip noisy or obvious comments before review. |
| **Proposals, Jira, PRs, Confluence** | `technical-writing` + `unslop` | Keep kickoff outputs, PR bodies, tickets, and docs plain, scannable, and free of AI filler. |
| **Midway handoff / multi-step catch-up** | `ketchup` | Summarize what changed and list every decision waiting on the user in plain words. |
| **B8 / F9 / P8 Close** | `reflect` / `correct` | Optional: turn session lessons into skill edits (`reflect`) or permanent repo guardrails (`correct`). |

---

## Do not stack competing playbooks

Kickoff is the playbook, and `aidlc-docs/<KEY>/` is the local record. Do **not** layer `poteto-mode`, `figure-it-out`, or `show-me-your-work` on the same piece of work—they create competing step lists and duplicate logs.
