# haagOS skills

Three agent-agnostic skills that find your blind spots before the plan is written, and check your implementation with a second model before it ships.

| Skill | What it does | Side effects |
| --- | --- | --- |
| [`haagos-plan`](skills/haagos-plan/SKILL.md) | Turns an issue, or an idea you discussed in the session, into a plan. Checks it against the code, researches open questions, challenges blind or settles technical calls with a peer, and brings you the decisions that are really yours. | Explore-only; writes to tracker or ignored plan file only after you approve the draft and target. |
| [`haagos-challenge`](skills/haagos-challenge/SKILL.md) | Adversarial review of a plan, issue, design draft or idea. Finds design problems, the option nobody wrote down, contradictions and open questions, with evidence. Runs blind on its own session's work. | Discussion-only; writes to tracker or plan file only after you settle and confirm. |
| [`haagos-peer-review`](skills/haagos-peer-review/SKILL.md) | Cross-model review of code diffs, branches or PRs (`review`), and convergence rounds on named open questions (`settle`). Validates every claim against code and tests before acting. | Read-only by default; edits code or publishes only when explicitly authorized. |

All three work in any repo. They read the repo's own rules first (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING`, ADRs, glossary). Repo rules govern how work is judged and formatted, without expanding permission to edit, publish, or skip user decisions.

## Why these exist

For a few months, most of my sessions with coding agents started the same way: an issue, or just an idea, feature or bug I had talked through in the session. Then, before any plan was worth reading, I typed the same sentences again and again:

*Explore the code. Make suggestions. Do research on that topic. Challenge me on that. List the options, give your recommendation and rationale. Present the options one at a time.*

More recently, a second pattern emerged once I started running multiple model families side by side: letting two different models settle technical questions before bothering me, and having a second model review my PRs for hard-to-undo decisions and API ergonomics — while forcing the lead agent to validate every claim instead of blindly applying suggestions.

These three skills are those habits, written down once and sharpened over real sessions. Most of all, they don't treat what I — or another model — wrote as already right.

## Where they fit

```text
grill session or issue  →  haagos-plan (optional settle)  →  haagos-challenge (repeat as decisions change)  →  build  →  haagos-peer-review
```

Matt Pocock's [skills](https://github.com/mattpocock/skills) are excellent at the step before this. `grill-with-docs` finds out what you want and keeps the glossary and ADRs in line while it does. `to-spec` turns that conversation into an issue. But an interview can only surface what you know to ask about, and a spec is a synthesis of your answers. In my experience the plan that comes out still has blind spots: things the code already answers or contradicts, questions with well-known general answers, and decisions that don't fit together.

`haagos-plan` takes over there. It checks the issue or session against the code, answers what it can by itself with evidence, attacks its own result (or settles reversible technical questions with a second model), and only then brings you the questions that are really yours. Once built, `haagos-peer-review` brings in a different model family to judge the implementation before it merges.

## How `haagos-plan` works

Stages 0 to 5 run without you. You see the plan once, at stage 6. The autonomy is not there to save round-trips. It is there to make the options better before you see them.

**0 — Reconcile.** Issues go stale, and many are a few sentences long. The first output is a numbered list of what the code says that the issue leaves out or gets wrong. If an acceptance criterion goes beyond the product's documented scope, the agent checks whether you're deliberately extending it.

**1 — Forks, gates and the input sweep.** Is an open question a *fork* (the two answers lead to different work) or just a parameter? Does it *gate* another question (its answer changes what the other one means)? Those go first. Then a sweep over inputs (missing parts, user-typed variants, round-trips, unknown-but-legal values) reports dropped cases before kept ones. An editor might skip custom layout for a particular script and still have to save and reload every character intact.

**2 — Research.** Many technical questions already have good answers at a general level. One subagent per question (when available), and every brief starts with *whether* the thing should exist at all before *how* to build it. Answers need evidence: a file, a spec quote, a measurement.

**3 — Decide, or escalate.** The agent brings you forks, preferences with no evidence in the repo, one-way doors, precedents, real contradictions, things only you can verify and **disproportionate costs**. If keeping a cursor a few pixels shorter means tracking every tap and keystroke, you get to weigh that cost against living with the taller cursor. Every autonomous decision goes on a **Decided without you** list with its reason.

**4 — Coherence.** The whole plan is read as one thing. Every added piece has to earn its keep, new public APIs are exercised with 2–3 real or representative call-site snippets, and the split test extracts only separable design surfaces.

**5 — Blind challenge or peer settle.** By default, `haagos-challenge` runs in a fresh subagent with only the written plan. In `settle` mode, a peer from another model family runs that blind challenge first (with an attack list), then settles reversible technical forks (confined to unreleased code) and documented precedents over up to 2 rounds per question. All other triggers and unresolved disagreements still come to you. Even unanimous peers need your approval to relax a requirement.

**6 — Present.** A short header first, then one decision at a time (blocking ones first, each with concrete examples and reversal cost for forks; picking a non-recommended fork triggers replanning). Then the full draft plan and peer rationales in chat, naming the target destination.

**7 — Write it down.** Each task gets a check that can fail. The agent simplifies oversized tests before justifying what remains. If you choose a risky workaround, the plan records a fallback and when to stop patching. One approval of the full draft naming its target writes the plan into the issue (with research in a collapsed comment) or a gitignored `plans/` file (checking for collisions).

## What you get

- **Your blind spots, raised relentlessly.** You know what you want, but not everything the code, the docs or the wider world already says about it.
- **Answers backed by evidence.** What the agent can find out by itself, it does, citing the file, quote or measurement behind each answer.
- **A plan that holds together.** Less likely to contradict the docs, the code, or itself — and exercised at real call sites before coding starts.
- **Transparent autonomy.** Autonomous and peer-settled decisions are counted and listed separately from findings. Nothing is smuggled in.
- **Less noise.** Edge cases have to earn their place. The plan says what it dropped instead of turning every case into a test or a ticket.

## `haagos-challenge` on its own

`haagos-challenge` is its own skill so you can run it anytime on a plan, issue, design doc or pasted idea. It asks what you'd lose by using built-in behavior, choosing a simpler fallback or accepting a limitation. It tests runnable shipped behavior with concrete inputs, checks that plan verifications can actually fail, and always ends with an attack list so "nothing found" means something.

## How `haagos-peer-review` works

Use `haagos-peer-review` for **code diffs, branches, and PRs** (`review`) or for **settling named open questions** (`settle`) with another model family:

- **Irreversibility and proportionality.** The peer examines hard-to-undo choices, API ergonomics, architecture, framework idioms, contradictions, gaps and performance. It also asks whether the benefit warrants the code and tests.
- **Blockers and optional findings.** The lead agent checks every claim against code, docs and tests, rebuts invalid claims and triages unrelated bugs separately. With `fix`, it addresses blockers and small, directly relevant optional corrections that need no new mechanism.
- **When to stop.** Before fixing even a blocker, the agent checks whether a minor benefit needs a fragile workaround or a patch has introduced another fault in it. It explains the fallback and asks you to decide if that would change the requirements.
- **Review limits.** The default is one read-only pass with one reviewer. `iterate` allows up to two rounds and `iterate N` allows up to N, counting the first review. Only blocker fixes warrant another round. Each starts in a fresh context with the prior findings, fixes and open rebuttals. The lead verifies the final fixes and flags any the peer hasn't seen. Publishing still needs separate permission.
- **Graceful fallback.** If your host cannot delegate to another model family or independent subagent, the skill says so plainly and hands you a self-contained brief to run elsewhere. It never calls self-review blind or peer-settled.

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI (handles each agent's install path automatically; install all or pick one with `--skill`):

```bash
npx skills add haagOS/skills
npx skills add haagOS/skills --skill haagos-peer-review
```

As a Claude Code plugin:

```text
/plugin marketplace add haagOS/skills
/plugin install haagos@haagos
```

Or copy the folders under `skills/` into your agent's skills directory (for example `.agents/skills/` for agents supporting the open Agent Skills path such as Codex, Antigravity, and GitHub Copilot, or `~/.claude/skills/` for Claude Code).

**Standalone use:** Each skill works on its own. Without sibling skills installed, `haagos-plan` falls back to inline blind-challenge and 2-round settlement rules.

Issue trackers: GitHub (`gh`) and Azure DevOps (`az`) are detected from the git remote. Without a tracker, the input is the session or a gitignored plan file.

## Usage

Explicit skill invocations:

| Host | Invocation |
| --- | --- |
| Claude Code (standalone) | `/haagos-plan #42`, `/haagos-challenge #42`, `/haagos-peer-review PR #42` |
| Claude Code (plugin) | `/haagos:haagos-plan #42`, `/haagos:haagos-challenge #42`, `/haagos:haagos-peer-review PR #42` |
| Codex | `$haagos-plan #42`, `$haagos-challenge #42`, `$haagos-peer-review PR #42` |

In hosts that auto-discover skills from your skills directory, natural-language prompts also match the skill descriptions:

```text
Plan issue #42
Plan #42 and settle technical questions with another model (e.g. a different provider's flagship)
Challenge the plan on #42
Have another model review PR #42 — validate claims and fix valid ones
Settle the caching vs polling tradeoff with another model
```

`haagos-challenge` switches to blind mode by itself when it reviews a plan written in the same session.

## License

[MIT](LICENSE)
