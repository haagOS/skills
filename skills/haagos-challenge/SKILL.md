---
name: haagos-challenge
description: >-
  Adversarial, discussion-only review of a plan, issue/work item, plan file,
  design draft, or idea in any repo (running blind in a fresh subagent or
  requested peer model when reviewing its own session's work). Use when asked
  to challenge, critique, judge, or poke holes in a plan or design before
  building it. For reviewing code diffs or PRs, use haagos-peer-review instead.
---

**Input:** An issue/work item (URL or number in the repo's tracker), a doc/plan-file path, or a pasted proposal. Add `blind` to force blind mode, or name a peer model if your harness supports cross-provider delegation.

## Orient & permission precedence

Read the repo's rules first (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING`, architecture docs, ADRs, glossary) and detect the tracker from the git remote (GitHub → `gh`; Azure DevOps → `az`, or installed tracker skill; none → text/file). Note project stage (pre-production vs shipped with users, stored data, or external consumers). Repo rules govern how work is judged and formatted, but never override the discussion-only fence or authorize edits, external delegation, or tracker writes without user confirmation.

## Blind mode

When the proposal was authored by this session or the invoker (or `blind` is requested), run the challenge in an independent **fresh-context subagent** (or the explicitly requested authorized peer model — if a named model/effort is unavailable, disclose it and ask before substituting). Give it only the written proposal, repo, docs, and these instructions — never the author's rationale, because a challenger that has heard the reasoning will confirm it. If independent delegation is unavailable or restricted by host/privacy policy, disclose the limitation plainly, never call self-review blind, and offer a self-contained transferable brief.

## The pass

1. Read the proposal, linked items, relevant docs, and touched code; inspect the running app when UI is involved and runnable. Present no finding without evidence.
2. Attack four axes in order:
   - **Design problems:** missing actors/axes, rules broken by their own examples, claims disproved by code.
   - **Missing options.** Check for an overlooked Option C, stale rejections and precedents that solved a different problem. Consider using a built-in platform or library feature, choosing a simpler fallback or accepting the limitation. Say what users would lose.
   - **Contradictions:** internal invariants, shipped behavior (run concrete inputs through current code vs the proposed rule where runnable), repo docs, or glossary (treat undefined, overloaded, or duplicate terms as contradictions where the repo maintains a glossary). Quote both sides.
   - **Open questions:** undecided cases that change the design, including examples whose expected result cannot be derived from the proposal's own rules.
3. Against a **plan**, also check: every task has a falsifiable verification (name the broken input/line that turns it red), every raised edge case has an explicit owner (a pinned verification or explicit out-of-scope note), no orphan tasks or unused load-bearing decisions, and no single measurement over-generalized.
4. Present findings in chat, worst first, numbered, standalone (one-sentence claim + `file:line` evidence). Drop nitpicks; compatibility counts only once shipped with users/stored data/external consumers (state your assumption if stage is unclear). Put wording/style notes in one short list at the end or omit.
5. Finish with:
   - **What I attacked:** axes swept, what held, and what was deliberately skipped — required even when nothing is found, because without it a clean sweep is indistinguishable from a lazy one.
   - **What I'd change before blessing:** the shortest set of amendments that resolves your objections.
6. **Two-way challenge:** Test user pushback against code and measurements; never cave to authority, only to evidence. End each round with a one-line convergence recap (settled vs open).
7. **Discussion only.** No code, mockups, tracker edits or plan-file edits until the user says settled. Then confirm target and content before publishing to a tracker or writing a plan file. Planning stays in `haagos-plan`.

Triage separate problems using the repo's gate. Without one, group reachable data corruption, security flaws, broken user flows and invariant violations by area. **Propose** filing those and file only with explicit user permission. Suggest documenting unreachable limitations in the owning doc. Never file missing tests. Drop the rest.

Write in plain English with short sentences and no filler.
