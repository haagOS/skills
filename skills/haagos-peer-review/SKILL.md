---
name: haagos-peer-review
description: >-
  Cross-model review of implementations, diffs, branches, or PRs, plus
  question-settling loops on named open decisions in any repo. Use when asked
  to have another model review or judge code or PRs, validate review claims
  and apply fixes, run iterative review rounds, or settle open technical
  questions with a peer agent. For adversarial review of a plan or design
  draft, use haagos-challenge instead.
---

**Input:** Target (diff, branch, or PR for `review`; named open questions or design tradeoffs for `settle`), optional peer model/effort, mode (`review` default, or `settle`), and optional explicit permissions (`fix` to apply validated code changes, `iterate [N]` for re-review rounds, `publish` to post to a PR or tracker, or other follow-on actions).

## Orient & permission precedence

Read the repo's rules first (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING`, architecture docs, ADRs, glossary) and note the project's stage (pre-production vs shipped with users, stored data, or external consumers).

**Precedence:** Repository rules govern *how* authorized work is done (style, testing, commits, triage criteria), and win over defaults here on those points. They **never** expand authorization to edit code, publish or file tracker issues, delegate externally, or bypass required user decisions.

## Peer selection, capability fallback & review lens

- **Peer selection:**
  1. **Explicitly named model/effort:** Use that exact authorized peer. If unavailable or blocked by host/privacy rules, disclose it and ask before substituting — never swap silently.
  2. **Unspecified peer:** Prefer an authorized **different model family** (whether on another provider or the same provider); otherwise use an independent fresh-context subagent.
  3. **No independent delegation available (or prohibited by host/privacy policy):** Disclose the limitation plainly, never label self-review as blind or peer-settled, and offer a self-contained transferable brief the user can run elsewhere.
  Always report which model/peer actually ran.
- **Fresh context per round:** Start a fresh peer context for every new review or re-check round; carry forward a compact summary of prior findings, applied fixes, and open rebuttals.
- **Irreversibility lens** (include in every brief): focus on hard-to-undo decisions, public/library API boundaries and caller ergonomics, architecture, framework idioms and best practices, contradictions against repo docs or shipped behavior, gaps, edge cases, and performance. Compatibility weighs heavily only once the project has users, stored data, or external consumers. Ignore style nitpicks unless they hide bugs.

## Mode A — Implementation / PR review (`review`)

**Default is read-only (findings only).** Do not modify code unless the user explicitly authorized fixes, and verify you are on the intended checkout/branch before editing. Never publish comments, PR edits, or new issues without explicit `publish` permission.

1. Send the peer a self-contained brief (scope, diff/branch/PR, relevant docs, and the irreversibility lens) asking for numbered findings with `file:line` evidence and no edits.
2. **Validate every claim yourself** against code, docs, and tests before acting. Never cave to authority — only to evidence. Classify each finding:
   - **Valid:** report (and fix only if authorized).
   - **Invalid:** rebut with evidence; never change code just to appease a reviewer.
   - **Out of scope:** classify using the repo's triage gate (if none: reachable data corruption, broken user flows, or invariant violations — consolidated per area; never file missing tests; unreachable limitations become a sentence in the owning doc; drop the rest). **Propose** filing survivors — file only with `publish` permission.
3. **If authorized to fix:** apply valid fixes, verify each (covering tests + live/visual check for UI), and follow the repo's verification/comment/test gates. Halt if a fix cannot be verified.
4. **Iterate (`iterate [N]`, default cap 3 rounds):**
   - With `fix` authorized: if substantive fixes landed (especially touching public APIs or architecture), run a fresh review round carrying forward prior findings, applied fixes, and open rebuttals.
   - In read-only mode: run a single pass unless the user asked for multiple independent peers or re-checks after external edits.
   - Stop when a round returns clean/nitpicks-only, verification is unavailable, disagreement repeats, or the round cap is reached.
5. Report all findings, verdicts, and any unresolved items concisely. Never execute follow-on actions (commit, push, merge, publish) after failed verification or unresolved blocking findings.

## Mode B — Settling open questions (`settle`)

**Strictly discussion-only — never edits code or publishes to a tracker.**

Definitions when used standalone: a **fork** is a question whose answers lead to largely disjoint tasks, files, or docs; a **precedent** is the first instance of a pattern future tasks will copy.

1. Send the peer the proposal/context, named open questions, and relevant docs, **withholding your preferred answers on pass 1** so the first read is independent.
2. Exchange up to **2 rounds per question** (carrying forward evidence and open objections into each fresh round) to converge on technical, architectural, and API questions.
3. **Non-negotiable escalation boundary:** Peer agreement may discharge a technical **fork** only when its reversal cost is confined to unreleased code (no stored data and no published/external API), and a **precedent** only with its decision rule written into the plan. **Always escalate to the user on:**
   - Unresolved disagreement after 2 rounds on a question.
   - Product or UX preference tradeoffs with no repo evidence.
   - One-way doors (data loss, destructive migrations, external state, published APIs).
   - Unresolvable contradictions between governing docs or shipped behavior.
   - Verification gaps requiring the user's eyes, device, or environment.
4. Present **Settled with peer** (one-line rationale + reversal cost for any settled fork) separately from items escalated to the user.

Write in plain English with short sentences and no filler.
