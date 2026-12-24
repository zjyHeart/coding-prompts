# 🧠 Can AI Jump Straight to the Hardest Engineering Tasks? Elicitation vs. Verification Loops

[中文](COMPLEX_TASKS.md) · [Coding Prompt Templates](README.en.md) · [AI Collaboration & Engineering Principles](PRINCIPLES.en.md)

> Personal notes synthesized on 2026-12-24 on eliciting top-tier engineering capabilities from LLMs vs. building reliable verification loops, grounded in 2025–2026 practitioner consensus. Core takeaway: **aim high on design upfront (shift the sampling distribution), but stay incremental on execution (tight verification loops).**

## 1. Breaking Down the Core Thesis

### 1. What Holds True: AI Doesn't Need to "Level Up"—It Needs Distribution Alignment
- **Training data is a mixed pool**: Pre-training corpora contain massive volumes of beginner tutorials, toy code, and average Q&A alongside top-tier open-source systems, RFCs, papers, and production-grade code.
- **Vague prompts sample the "average"**: Generic or junior-style prompts pull from the median of the distribution (tutorial patterns, oversimplifications, junior habits).
- **High-bar constraints elicit expert output directly**: Providing clear architectural boundaries, precise terminology, core invariants, and explicit constraints shifts the model directly into its expert-level latent knowledge—no need to warm it up on toy problems first.

### 2. The Crucial Distinction: "Not Learning from Simple Tasks" ≠ "Not Building Incrementally"
It helps to separate **starting capability** from **engineering construction**:
- **Compounding errors**: Even top human engineers rarely one-shot a complex system. Generating a massive system in one go means a single subtle wrong assumption at the base (interface, concurrency boundary, runtime quirk) ripples into dozens of broken upper layers, making debugging costlier than a rewrite.
- **Hidden requirements only surface at runtime**: The hardest engineering problems are rarely just about knowing algorithms—they are about real-world trade-offs, dirty inputs, third-party quirks, and edge cases. Without compile/test/runtime feedback loops, AI produces code that looks senior on the surface but carries silent defects.

### 3. Three Approaches Compared

| Dimension | Junior "Step-by-Step" | One-Shot Big Bang (Anti-Pattern) | Senior "Step-by-Step" |
| --- | --- | --- | --- |
| **Starting point** | Build toy features while learning basics | Single prompt trying to emit the entire system | High-bar design upfront (architecture, boundaries, invariants) |
| **Execution** | Trial-and-error to grasp fundamentals | Giant single context dumping all code at once | Split into compilable, testable vertical slices |
| **Verification** | "Looks like it runs" | Minimal intermediate checks; bugs pile up at the end | Automated tests, CI, or metric feedback at every step |
| **Fit for AI** | Unnecessary (wastes model ceiling) | Prone to unrecoverable bug-fix loops | **Current best practice for AI coding** |

## 2. Practitioner Consensus on X & Engineering Blogs (2025–2026)

### 1. Eliciting High-Bar Capability Without Hand-Holding
- **Andrej Karpathy** (Co-founder of OpenAI, former Director of AI at Tesla)
  - Emphasized that the "average" pre-training document is filled with internet noise and slop, and post-training defaults toward simulating an average labeler. Precise standards, terminology, and context are what pull models into high-quality regions of their training distribution.
  - In early 2026 on X, framed the shift from **Vibe Coding** to **Agentic Engineering**—where humans move from typing code to orchestrating, architecting, and overseeing agents.
- **Boris Cherny** (Creator of Claude Code at Anthropic, former Principal Engineer at Meta)
  - In early 2026, strongly recommended Plan Mode for every complex task; by mid-2026, publicly reversed that advice, noting newer frontier models (e.g., Opus 4.6/4.7+) plan implicitly and no longer need forced explicit planning steps, while the team cut ~80% of redundant prompt scaffolding.
  - Reinforces the trend: **as models improve, hand-holding AI like a junior developer turns into unnecessary friction.**

### 2. Why Decomposition & Verification Loops Still Win
- **Boris Cherny** (same)
  - Highlighted the single habit that survived every workflow reversal and delivers a **2–3x quality gain**: **giving the agent a way to verify its own work** (unit tests, CI, end-to-end checks), alongside spinning up a separate session to review plans as a Staff Engineer.
- **Mitchell Hashimoto** (Co-founder of HashiCorp, creator of Ghostty)
  - In *My AI Adoption Journey*, captured the practical limit cleanly: *"Don't try to 'draw the owl' in one mega session."*
  - Coined **Harness Engineering**: break work into clean, verifiable sessions; turn recurring agent mistakes into `AGENTS.md` rules or automated check scripts; and step in immediately when an agent enters the "slop zone."
- **Kent Beck** (Creator of XP & TDD) & **Simon Willison** (Co-creator of Django)
  - Kent Beck's **Augmented Coding** keeps small increments and TDD (red-green-refactor), separating behavioral changes from structural cleanups.
  - Simon Willison's *Vibe Engineering* concludes that getting senior-level results from AI depends on classic senior engineering discipline: clear specs, automated tests, code review, and bounded changes.

## 3. Practical Checklist

1. **Set the bar high upfront**: State system goals, core invariants, edge cases, and architectural trade-offs directly using precise terminology—skip toy warm-ups.
2. **Review with a fresh adversarial session**: Before implementing complex designs, run a separate session acting as a Staff Engineer / skeptic to expose blind spots.
3. **Require a verification loop first**: Define how the agent will verify its own changes (unit tests, type checks, benchmarks, or run scripts) before letting it write complex code.
4. **Codify mistakes into the harness**: Don't just correct recurring agent mistakes in chat—encode them into project rules (`AGENTS.md` / `CLAUDE.md`) or automated checks so gains compound.
