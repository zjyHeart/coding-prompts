# 🧰 Coding Prompt Templates (Copy & Paste)

[中文](README.md) · [AI Collaboration & Engineering Principles](PRINCIPLES.en.md) · [Elicitation vs. Verification Loops](COMPLEX_TASKS.en.md)

> Personal notes on coding prompts, updated periodically through retrospectives. Synthesized from personal development retrospectives and *10 Prompts I Love Using Most to Direct Coding Agents* (Chinese) — deduplicated and kept in ready-to-copy form.

## Quick Lookup

| What you're doing | Use this prompt |
| --- | --- |
| Suspect you asked the wrong question / mistook a symptom for the cause | 1. Challenge the Problem Framing |
| Requirements are fuzzy; want to align before seeing proposals | 2. Align First, Then 3 Options |
| Before locking in a major change or architecture | 3. Adversarial Plan Review |
| Cross-module / plugin boundary / foundational design | 4. Second- & Third-Order Effects |
| Stuck on conventional approaches; want ideas from other domains | 5. Cross-Domain Analogies |
| Complex bug / suspect the previous fix was just a patch | 6. Root-Cause Bug Investigation |
| Worried a single agent missed something or hallucinated | 7. Cross-Agent Verification |
| Suspect the agent claimed "fixed" without actually running anything | 8. Demand Evidence |
| Output is too long or noisy / hard to scan conclusions | 9. De-Noise & Distill |
| Check issue quality before claiming or publishing | 10. Issue Review |
| Draft PR is about to go to review or merge | 11. Pre-Merge PR Self-Check |
| Want to delete dead code, old shims, or legacy baggage | 12. Audit Legacy Baggage |
| Code feels hard to follow or over-abstracted | 13. Simplify from a Newcomer's View |
| Merges/builds have slowed down / hunting bottlenecks | 14. Slow PR Investigation |
| Wrapping up a sprint and want fewer repeat mistakes | 15. Retrospective & Guardrails |

## Before Coding · Framing & Design

### 1. Challenge the Problem Framing

*When changes feel increasingly awkward and you suspect you're treating a symptom instead of the root cause.*

```txt
Do not assume my problem framing is right. First analyze the underlying need I am actually trying to solve, and check whether I am mistaking a symptom for a root cause or a means for an end. If there is a more worthwhile problem to solve, call it out directly.
```

### 2. Align First, Then 3 Options

*For new features or major refactors when you don't want the agent guessing.*

```txt
Start by asking clarifying questions to align on my preferences and constraints. Then propose 3 distinct options with clear trade-offs and when each one fits best.
```

### 3. Adversarial Plan Review

*Use once before major changes. Combines steel-manning the opposition, blast-radius check, and a `main` behavior diff table.*

```txt
Assume the current plan is wrong. From the perspective of the strongest critic, find evidence, counterexamples, edge cases, and hardcoded assumptions that would break it.
At the same time, assess its impact on other modules and existing behavior on `main`, and output a table:
"Scenario | Original `main` Behavior | New Behavior | Intentional or Accidental".
Finally, re-evaluate: is there a simpler, more fundamental solution? Do not edit code yet.
```

### 4. Second- & Third-Order Effects

*Use only for core foundations, retrieval, or cross-module/plugin boundaries. Skip for small isolated bugs.*

```txt
Do not stop at the direct effect of this change. Trace out its second- and third-order effects, especially on other modules, user behavior, system complexity, and long-term maintenance cost.
```

### 5. Cross-Domain Analogies

*When local thinking goes in circles and you want a cleaner, proven design.*

```txt
Are there analogous solutions in other domains or disciplines? Think broadly across domains to find the optimal design.
```

## While Working · Debugging & Verification

### 6. Root-Cause Bug Investigation (Diagnose First, Don't Edit)

*For complex bugs, suspected band-aid patches, or when aligning with a reference implementation.*

```txt
Do not edit code yet. Investigate from first principles and find the root cause—do not work around it with patches or hardcoded conditions.
Compare against the latest `main` and the existing behavior of [reference implementation / open-source project], then propose the minimal fix, blast radius, and verification steps. Wait for my confirmation before making changes.
```

### 7. Cross-Agent Verification

*Two-step workflow: ask the first agent for a falsifiable handoff checklist, then pass it to a second agent to audit line by line.*

**① Send to the first agent (generate handoff checklist)**

```txt
Summarize this round's findings as a handoff checklist for another agent to verify. Skip pleasantries and step-by-step narration; list only:
1. Files, key functions, and line numbers modified or inspected (or current branch and commit)
2. Core conclusions and key assumptions (flag anything speculative or uncertain)
3. Impact on existing `main` behavior (what changed, and whether intentional or accidental)
4. What was tested (exact command / environment / result) and what was not tested (and why)
```

**② Send to the second agent (audit item by item)**

```txt
Below are another agent's review/fix findings. Do not take them at face value. Verify each claim against the source code and categorize as:
1. Confirmed (with file paths, line numbers, or runtime evidence)
2. False positive (why it does not hold)
3. Missed issues or side effects
4. Untested items (clearly separate static code reasoning from actually running tests or checking on a real device/app)
```

### 8. Demand Evidence (Anti Fake-Done)

*When the agent says "fixed / tests pass" and you're not fully convinced.*

```txt
Which conclusions came purely from static code reading, and which were actually verified by unit tests, simulated inputs, or real-device/UI screenshots? What still hasn't been tested, and why? List every item explicitly.
```

### 9. De-Noise & Distill

*When making a decision from a long investigation, writing a PR description, or replying to review comments.*

```txt
Rewrite this in plain, direct language: state only the core cause, the impact of the change, and the decision needed from me. Drop the extra detail.
```

## PRs, Issues & Repo Health

### 10. Issue Review

*Read-only check: audit issue accuracy, duplicates, redaction, and acceptance criteria before claiming or publishing.*

```txt
Perform a read-only review of Issue #<number>. Do not edit the issue or code. Compare against the latest `main`, current codebase, and open PRs, then output a table: "Check | Verdict (Pass / Issue / Needs Verification) | Evidence | Suggested Fix":

1. Duplicate or already fixed: Does an existing issue, open PR, or latest `main` already cover the same problem?
2. Facts & root cause: Does the described symptom actually exist in current code? Are the cited causes, files, line numbers, versions, or repro steps wrong or stale? Distinguish static code checks from actual reproduction/testing.
3. Comments & scope: Were new requirements from comments (especially maintainers) missed? Are multiple unrelated problems bundled into one issue?
4. Evidence & redaction: Does each issue item have visible, properly matched screenshot descriptions (no bare local paths or dead links)? Is the source labeled (real asset / synthetic / simulated input / real device)? Is there any leaked customer info, account data, local private path, or secret?
5. Acceptance criteria: Are the `- [ ]` checkboxes specific, testable, and well-bounded (no vague phrases like "optimize" or "make smoother")?

Finish with 2–3 plain sentences telling me whether this issue is ready to claim/publish and what key piece is missing.
```

*Optional follow-up (append when preparing to claim and fix): If valid, also assess the minimal fix scope, whether it should be split, and which existing `main` behaviors could be affected.*

### 11. Pre-Merge PR Self-Check

*Before marking a draft PR ready for review or merging.*

```txt
Verify whether this branch is based on the latest `main`. Check every acceptance criterion one by one and list all untested items with reasons.
Explicitly list every deviation from existing `main` behavior (labeled intentional or accidental).
Close with a few plain sentences: what is the biggest risk in this PR?
```

### 12. Audit Legacy Baggage

*Before a refactor or during periodic cleanup to spot obsolete compatibility layers and dead designs.*

```txt
Deeply analyze the repository's Git history, key PRs, and architectural evolution. Identify which designs are intentional, which are legacy leftovers, and which were introduced to solve problems that no longer exist. Call out historical baggage that can be safely removed.
```

### 13. Simplify from a Newcomer's View

*When code gets harder to change and you suspect over-abstraction.*

```txt
Suppose a very strong engineer with zero prior context takes over this project tomorrow. Assess the cognitive load required to understand it. Point out confusing names, over-abstractions, unclear responsibilities, and code that demands heavy tribal knowledge, then propose a simplification plan.
```

### 14. Slow PR Investigation

*When merges, builds, CI, or runtime performance start feeling sluggish.*

```txt
Analyze all PRs from the past [XX] days. Identify the slowest ones and look for bottlenecks, rework patterns, or opportunities to speed things up.
```

### 15. Retrospective & Guardrails

*At the end of a sprint or milestone.*

```txt
Do a thorough retrospective on recent bugs, rework, rollbacks, and repeated fixes. Do not just count what happened—analyze whether they share common root causes. Distill preventable recurring issues into repo rules, automated checks, or Skills so we stop paying the same cost twice.
```

## Quick Notes & Checklist

> For the full 10 long-term principles plus debugging-log and user-walkthrough templates, see [AI Collaboration & Engineering Principles](PRINCIPLES.en.md).

- **Keep PRs small**: Single-issue small PRs (`< 200 lines` ideally) get approved with zero comments most often. Split rather than bundle, and avoid spinning up many parallel large changes.
- **Ask the right second-round question**: "Which existing behaviors on `main` did this change?" beats a vague "double-check everything."
- **Don't fix what can't be reproduced**: If the symptom isn't reproducible, stop immediately—don't let AI guess a fix and introduce regressions.
- **Filter AI nitpicks**: AI reviewers often flag edge cases real users will almost never hit. Triage manually before fixing.
- **Match verification to the task**: Contracts/unit tests for backend, screenshots for static UI, short videos or multi-frame captures for dynamic interactions; strong coding model to implement, strong vision model to inspect.
- **Capture the context trio**: Situation (what you were doing) + environment/asset context + screenshot or recording. A one-line note is unreadable to both humans and AI later.
- **Don't stack heavy buzzwords on small fixes**: For an isolated bug, stick to baseline and minimal diff—skip piling on "first principles + 2nd/3rd-order effects + steel-man critic."
- **Turn repeated reminders into rules**: Promote recurring corrections into `AGENTS.md` / `DEVELOPMENT.md` / Skills.

### 30-Second Pre-PR Checklist

- [ ] Is the change small enough to verify independently? (Split it if not.)
- [ ] Is the branch based on the latest `main`?
- [ ] Are all deviations from existing `main` behavior explicitly listed (intentional / accidental)?
- [ ] Are static code reading, unit tests, simulated inputs, and real-device/screenshot evidence clearly separated?
- [ ] Are untested items documented with reasons?
- [ ] Should any newly hit recurring pitfall be promoted into a rule or Skill?
