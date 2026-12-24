# 📌 AI Collaboration & Engineering Principles

[中文](PRINCIPLES.md) · [Coding Prompt Templates](README.en.md) · [Elicitation vs. Verification Loops](COMPLEX_TASKS.en.md)

> Personal notes, updated periodically through retrospectives. Distilled from the 2026-12-22 weekly retrospective — one-off action items stripped out, keeping only durable cross-project principles. For ready-to-copy templates, see [Coding Prompt Templates (Copy & Paste)](README.en.md).

## 1. AI Collaboration & Judgment

1. **Don't be a hands-off manager—specify the details**: A human's core leverage isn't typing code; it's clearly telling AI **what to do, what not to do, and which exact detail to fix**. Dropping "there's a bug, go fix it" produces the highest rework cost.
2. **No single magic prompt—match workflow to task type and model strengths**:
   - Backend / gateway logic: rely on code contracts and unit tests; no screenshots needed.
   - Static UI: compare screenshots.
   - Dynamic interactions / video output: inspect short screen recordings or multi-frame captures.
   - Model handoff: let a strong coding model implement, and a strong vision/video model inspect the result.
3. **Never "fix" an irreproducible issue**: When the symptom is vague or can't be reproduced reliably, AI will still confidently propose a fix. Stop it right there—tell it "if it can't be reproduced, don't touch it"—to avoid speculative regressions.
4. **Filter out AI nitpicks**: AI reviewers frequently surface theoretical edge cases that real users will almost never hit, so don't rely solely on AI for sign-off. Manually triage new findings (real user impact vs. theoretical nitpick) before deciding to fix them.
5. **Keep your own lessons-learned log instead of blindly copying viral tips**: Someone else's workflow may not fit your habits or models (and some carry hype or sponsorship bias). Whenever AI struggles with a task, logging "scenario + why it failed + what actually worked" beats bookmarking 100 tutorials.

## 2. Engineering Execution & Pace

6. **Small PRs beat big parallel rewrites**: Large changes overwhelm human reviewers and blow up AI context; running too many tracks in parallel often ends up slower with wasted work. Split aggressively (`< 200 lines` passes most cleanly) and limit concurrent workstreams.
7. **Study performance mechanisms in open-source code, not just demos**: A demo video only shows what's possible. Whether a design actually holds up depends on underlying data structures and performance trade-offs (e.g., indexed lookups instead of full scans).
8. **Respect module boundaries—don't reinvent wheels**: If a dedicated module already owns a capability, don't cram a stripped-down duplicate into a neighboring module (e.g., don't rebuild video editing inside a canvas). It creates double maintenance and conflicting UX.

## 3. Issue Logging & User Feedback

9. **Always capture the context trio when logging issues**: A one-line note is basically no note—you won't remember what happened later, and AI has no chance of fixing it right. Include at least: ① what you were doing (before/after context), ② environment/asset context, ③ a screenshot or screen recording.
10. **Validation & feedback: include multiple roles + step-by-step scripts**:
    - Non-technical users rarely articulate requirements precisely, and talking to only one person misses real workflow differences—reach multiple actual users directly when possible.
    - Don't just ask someone to "test X." Prepare a **step-by-step walkthrough script** beforehand (what to open → what to select → where to click → what to look for) to lower friction and respect their time.

## Field Notes / Pitfall Log Template (Copy & Append)

```txt
### YYYY-MM-DD | Scenario / Module
- Model / tool used:
- Failure cause (or pitfall):
- What worked this time:
- Promote to repo rule / Skill next time?:
```

## Minimal User Walkthrough Script Template (Copy & Paste)

```txt
1. Setup: Open [specific project / asset], create or navigate to [specific entry point].
2. Steps: Do [Action A] → then [Action B] → click [specific button / context menu].
3. Expected result: Pass if you see [specific behavior]; if you see [unexpected behavior], grab a quick screenshot/recording and note what you were doing at the time.
```
