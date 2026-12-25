---
name: haagos-plan
description: >-
  Autonomous explore-only planning pass for any repo. Reconciles an issue, work
  item, or rough feature sketch against the code, researches open questions,
  challenges blind or settles technical decisions with a peer model, and
  presents blocking decisions first. Use when asked to plan an issue, work
  item, or feature idea before building it — e.g. "plan this issue", "plan
  #123", or "plan #123 and settle with another model".
---

**Input:** An issue/work item (URL or number in the repo's tracker) or a rough feature sketch. Optional `settle` mode (or naming a peer model to co-design/settle with) runs peer challenge-and-settle at Stage 5.

**Hard rules:** Explore-only — no code changes except throwaway probes deleted once they answer. Run Stages 0–5 silently without progress check-ins; present once at Stage 6 (autonomy exists to make options better, not to quietly decide what belongs to the user). Write in plain English with short sentences and no filler.

## Stage 0 — Orient and reconcile

Learn the repo's rules first: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING`, architecture docs, ADRs, glossary, project stage (pre-production vs shipped with users, stored data, or external consumers), branch/commit/PR conventions, and issue tracker from git remote (GitHub → `gh`; Azure DevOps → `az`, or installed tracker skill; none → text/plan file). Repo conventions win on how authorized work is shaped, but never authorize code edits, external delegation, or tracker writes without user confirmation.

Read the issue and linked items, relevant docs, governing external specs (protocols, file formats, library contracts), and touched code. Survey at least one mature prior implementation before designing a new domain model or shared contract. Check open bugs in the area. Make a bug a prerequisite only if it blocks an agreed outcome. Defer the rest explicitly. Inspect the running app when UI is involved and runnable.

Before asking anything, make a numbered list of **what the code says that the issue/sketch does not** (stale references, wrong counts, disproved claims, missing capabilities). Treat issues older than a few days as stale until checked. If mostly wrong, plan to replace them.

Compare acceptance criteria with the repo's documented product scope, if any. Flag conflicts and check whether the request deliberately extends support. Keep ambiguous criteria open for Stage 3.

## Stage 1 — Enumerate, classify, order

List every unresolved question from Stage 0, then classify:
- **Fork test (mechanical):** Plan task *titles* for both answers. Largely disjoint titles, different files, or different docs → **fork**. Same titles differing in a parameter → not a fork.
- **Dependencies:** Settle gating questions first; never research dependent ends in parallel.

Run the **input-space sweep** across four axes — **Absent parts**, **User-typed variance** (name the single normalization point), **Round-trip** (generated values re-read cleanly), and **Unknown-but-legal** (passthrough vs fallback).

Skip behavior explicitly outside the agreed scope. Preserve data integrity, security and standing invariants even for unsupported inputs. Drop extra cases unless they pass the repo's triage gate. Without one, a case must be reachable without another bug and cause data corruption, a security flaw, a broken user flow or an invariant violation. Report dropped cases before kept ones.

If more than ~7 items head for Stage 3 escalation, run Stage 4's split test instead of asking a dozen questions.

## Stage 2 — Research

Fan out independent questions to subagents when available (otherwise run sequentially in the main context); keep synthesis in the main context.

- Open every brief with **whether** (what it buys, what already provides it, what is lost without it) before costing **how**.
- Require evidence (file path, spec quote, or deleted throwaway probe measurement), never preference.
- **Forks:** Research two costed branches — full depth on the recommended branch, task titles + consequences on the other. Record a runner-up only when the gap is small or it is the obvious guess.

## Stage 3 — Decide or escalate

Escalate only when one of these triggers applies.

1. **Fork** — branches lead to disjoint work.
2. **Preference with no repo evidence** — could two competent engineers who read every doc land on opposite answers without either being wrong? (Product posture, caps/limits, destructive friction.)
3. **One-way door** — data loss, destructive migration, external-system state, or anything not undone by editing code.
4. **Precedent** — first instance of a repo pattern future tasks will copy. Before escalating, run a short design pass: survey external prior art, separate forced vs chosen constraints, write the *decision rule* (when to use, when not, trigger table), and walk degenerate/concurrent cases through it; escalate the rule.
5. **Unresolvable contradiction** — repo docs disagree or a requirement conflicts with documented scope or shipped behavior and the intended change is unclear.
6. **Verification gap** — needs the user's eyes, device, or environment. Autonomy extends only as far as verification does.
7. **Disproportionate cost** — a minor benefit requires a fragile workaround, a custom replacement for a platform or library feature, or excessive test machinery. Show why. Offer a simpler fallback or the option to accept the limitation. Explain what users would lose and flag any uncertainty about that impact.

Where a simpler approach meets all requirements, prefer it. Decide questions settled by docs, specs or a clearly better option. A cheap rewrite alone needs no escalation, but never overrides a trigger.

Record every autonomous decision under **Decided without you** (one line + the reason it did not trigger escalation).

## Stage 4 — Coherence

Read the assembled plan as one artifact and fix cross-decision contradictions, orphan tasks, or stale evidence.

- Question whether every added function, type, doc passage, comment, animation, and task earns its keep; drop or escalate anything that cannot answer.
- Give each task a falsifiable check. If tests outweigh production code, simplify them first while preserving coverage of required behavior. Justify any remaining imbalance in one line.
- For any new public API, write 2–3 call-site snippets against actual consumer files (or representative caller examples when no consumers exist yet); fix casts, dummy args, null-filtering boilerplate, or redundant lookups before coding.
- **Split test:** Split only on a separable design surface (decisions/rules the rest of the plan does not need settled), never on task count.

## Stage 5 — Blind challenge / peer settle

**Peer & capability hierarchy:** If the user named a specific peer model/effort and it is unavailable or restricted, disclose it and ask before substituting. Otherwise prefer an authorized different model family (in `settle` mode or when requested) → independent fresh-context subagent → if independent delegation is unavailable or prohibited by host/privacy rules, mark independent review unavailable (never call self-review blind or peer-settled, and never count it as clean), retain normal Stage 3 escalation, present a self-contained transferable review brief, and ask whether to pause for external review or proceed. Always report which reviewer actually ran.

Both modes start with a **blind challenge**. Send only the written plan, withholding rationale and preferred answers. Ask for design problems, missing options, contradictions, open questions and an **attack list**. Have the reviewer consider built-in platform or library behavior, a simpler fallback and accepting the limitation.

- **Default.** Dispatch `haagos-challenge` in a fresh subagent, never in the author's context. If unavailable, give the same brief to a fresh subagent without the skill.
- **`settle`.** The peer runs the blind challenge on pass 1. Then use `haagos-peer-review` in `settle` mode or follow these rules inline if it's missing. Discussion only, up to 2 rounds per question, carrying evidence and open objections into each fresh round. Peers may settle a technical **fork** only when reversal is confined to unreleased code (no stored data or published/external API), and a **precedent** only with its decision rule in the plan. Escalate every other Stage 3 trigger, including disproportionate cost, and any unresolved disagreement.

Validate every finding and apply Stage 3 before revising the draft. Never drop a requirement without user approval. Fix accepted findings and carry disagreements to Stage 6. If a settlement or validated challenge selects a non-recommended fork or changes a material assumption, research that branch to full depth, revisit dependent decisions, and re-run affected coherence and challenge checks before Stage 6.

## Stage 6 — Present

Start with this short header in fixed order:
1. What changed about the issue (Stage 0, one line each)
2. Escalated forks — count only
3. Remaining decisions — count each once by its main trigger, including preferences and disproportionate cost
4. Decided without you — count only (list on request)
5. What the challenge found (including "nothing" and what it attacked; note if unavailable) — plus **Settled with peer** count in `settle` mode

Present **one blocking item per message** and wait for the user's answer. Resolve dependencies first, including whether to accept a limitation before asking how to work around it. Otherwise lead with forks, then one-way doors and precedents, then preferences.

Give each question its findings, A/B/C options with concrete input/output examples (or scenarios for architectural choices), and a recommendation with reasons. For forks, include what each branch enables, forecloses, and its **reversal cost** in a month. If the user picks a non-recommended fork or changes an assumption, research the chosen branch and re-run affected coherence and challenge checks before presenting downstream questions or the final draft.

Once open items are resolved (or immediately when zero items escalate), present the **full draft plan in chat** (not a summary or scratch-file link), every **Settled with peer** decision (one-line rationale + reversal cost for settled forks), and the intended destination (issue number + research comment, or exact plan-file path).

Ask in plain chat prose — never use an interactive question/form tool for questions, option picks, or confirmations. Ratification risk: a plan that survived challenge is easy to rubber-stamp, so never dress autonomous or peer-settled decisions as findings — keep them under distinct headings. Mockups/prototypes wait until questions settle and the user approves.

## Stage 7 — Write it down

One explicit approval of the full draft naming its destination (tracker issue + research comment, or exact plan-file path) settles Stage 6 and authorizes writing:
- **Issue input:** update the issue body and post the research comment.
- **Sketch input:** find gitignored `plans` directories (`git check-ignore`, skipping `node_modules`/`bin`/`obj`). Exactly one → propose `<short-slug>.md` there (checking for filename collisions before overwriting); zero or multiple → ask where. Never write a plan file to a tracked path without approval.

Include reconciliation, decisions with one-line rationales, dropped cases, dependencies, blockers and tasks with their checks. Name affected UI/e2e tests for renamed, moved or deleted controls. For a risky workaround the user accepts, record the fallback and when to stop patching.

Default to one branch, one commit per task and one PR. Two to five tasks is common. For longer plans, repeat Stage 4's split test.

Keep research dossiers and resolved forks (the seeds of the next ADR) apart as an append-only audit trail: one collapsed `<details>` comment on an issue (or headed comment if unsupported), or a final `## Research` section in a plan file.
