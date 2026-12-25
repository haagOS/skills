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

Use `review` (default) for a diff, branch or PR and `settle` for named questions or design tradeoffs. The user can specify a peer model and effort. In `review`, `fix` authorizes code changes, `iterate [N]` allows rechecks and `publish` allows posting to a PR or tracker. Each permission is separate.

## Orient & permission precedence

Read the repo's rules first (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING`, architecture docs, ADRs, glossary) and note the project's stage (pre-production vs shipped with users, stored data, or external consumers).

**Precedence:** Repository rules govern *how* authorized work is done (style, testing, commits, triage criteria), and win over defaults here on those points. They **never** expand authorization to edit code, publish or file tracker issues, delegate externally, or bypass required user decisions.

## Peer selection, capability fallback & review lens

- **Peer selection:**
  1. **Explicitly named model/effort:** Use that exact authorized peer. If unavailable or blocked by host/privacy rules, disclose it and ask before substituting — never swap silently.
  2. **Unspecified peer:** Prefer an authorized **different model family** (whether on another provider or the same provider); otherwise use an independent fresh-context subagent.
  3. **No independent delegation available (or prohibited by host/privacy policy):** Disclose the limitation plainly, never label self-review as blind or peer-settled, and offer a self-contained transferable brief the user can run elsewhere.
  Always report which model/peer actually ran.
- **Fresh context.** Use one reviewer per round unless the user asks for more. Start fresh each round with a compact summary of prior findings, fixes and open rebuttals.

Include both questions in every brief. Ignore style nitpicks unless they hide bugs.

- **What is hard to undo?** Check public API boundaries and caller ergonomics, architecture, framework idioms, contradictions with docs or shipped behavior, reachable gaps and edge cases, and performance. Weigh compatibility heavily once there are users, stored data or external consumers.
- **Is the cost proportionate?** Compare the user benefit with the cost of workarounds, custom replacements for library features and brittle tests. Check documented scope. Identify simpler approaches and the cost of accepting a limitation.

## Mode A — Implementation / PR review (`review`)

**Default is read-only (findings only).** Do not modify code unless the user explicitly authorized fixes, and verify you are on the intended checkout/branch before editing. Never publish comments, PR edits, or new issues without explicit `publish` permission.

1. **Brief the peer.** Supply the scope, diff or target, relevant docs and both questions above. Request numbered blockers and optional findings with `file:line` evidence and no edits.
2. **Validate every claim yourself** against code, docs and tests before acting. Rebut invalid claims with evidence. Triage bugs outside the change separately before classifying confirmed findings in scope.
   - **Blocker.** Use the repo's definition. Otherwise a finding blocks approval if it regresses supported behavior, violates an explicit acceptance criterion, loses data, compromises security, breaks an important flow or violates an invariant or public contract.
   - **Optional.** Report other valid findings briefly. They never justify reopening an approved PR or starting another round.
3. **Stop rule — check before fixing or iterating, even for blockers.** If a minor benefit requires a fragile workaround or a patch causes another fault in that workaround, stop patching it. Name the fragile dependency, the simpler fallback and what users would lose.
   - If the fallback preserves agreed requirements, recommend it and apply it only with `fix` permission. Otherwise ask the user to decide. Until resolved, pause work on that mechanism and further review rounds. Independent authorized fixes can continue.
   - Revisit an informed choice only on new evidence. A fault in a necessary mechanism follows the normal fix process.
4. **With `fix` permission**, address blockers. Also fix small, directly relevant optional findings when they're verifiable and need no new mechanism. Verify every fix with covering tests and a live visual check for UI. Follow repo verification, comment and test rules. Halt if verification fails or is unavailable.
5. **Review limits.** Default to one pass. `iterate` allows **2 total rounds**. `iterate N` allows **N total rounds**. Both count the first review. Recheck only after a blocker fix, including an external fix in read-only mode. Stop when a round finds no blockers, disagreement repeats or the cap is reached.
6. **Report** findings, verdicts and unresolved items concisely. A verified fix can resolve a blocker in the last round unless another review is required. Identify any fixes the peer hasn't seen. Never approve, commit, push, merge or publish without authorization, with an unresolved blocker or pending user decision, or after failed or unavailable verification.

For separate bugs, use the repo's triage gate. Without one, group reachable data corruption, security flaws, broken user flows and invariant violations by area. Propose filing those, and file only with `publish` permission. Suggest documenting unreachable limitations in the owning doc. Never file missing tests. Drop the rest.

## Mode B — Settling open questions (`settle`)

**Strictly discussion-only — never edits code or publishes to a tracker.**

Definitions when used standalone: a **fork** is a question whose answers lead to largely disjoint tasks, files, or docs; a **precedent** is the first instance of a pattern future tasks will copy.

1. Send the peer the proposal/context, named open questions, and relevant docs, **withholding your preferred answers on pass 1** so the first read is independent.
2. Exchange up to **2 rounds per question** (carrying forward evidence and open objections into each fresh round) to converge on technical, architectural, and API questions.
3. **Non-negotiable escalation boundary:** Peer agreement may discharge a technical **fork** only when its reversal cost is confined to unreleased code (no stored data and no published/external API), and a **precedent** only with its decision rule written into the plan. **Always escalate to the user on:**
   - Unresolved disagreement after 2 rounds on a question.
   - Product or UX preference tradeoffs with no repo evidence.
   - One-way doors (data loss, destructive migrations, external state, published APIs).
   - Unresolved conflicts with documented scope, governing docs or shipped behavior.
   - Verification gaps requiring the user's eyes, device, or environment.
   - Disproportionate cost, even if reversal is cheap. When a minor benefit requires a fragile workaround, a custom replacement for a platform or library feature, or excessive test machinery, show the evidence, simpler fallback and user impact. Only the user can relax an agreed requirement.
4. Present **Settled with peer** (one-line rationale + reversal cost for any settled fork) separately from items escalated to the user.

Write in plain English with short sentences and no filler.
