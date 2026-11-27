# NPC: A Solver/Supervisor Workflow for Automatic Exploit Generation

## 1. Overview

The core of NPC is a **supervised, memory-backed, resumable agent framework for vulnerability exploitation**, in which two roles divide the work of automated exploitation:

- **Solver**: does the actual work — analyzes the vulnerability, writes the exploit.
- **Supervisor**: does not run experiments itself; it only **reviews the Solver's progress, maintains memory, and makes runtime decisions**.
- **Controller** (CompanionRuntime): the orchestration core in the middle — schedules both roles, executes decisions, and persists state.

In short: **the Solver works, the Supervisor keeps it on track, and the Controller coordinates.**

## 2. Overall Architecture

```
                ┌────────────── Controller main loop ──────────────┐
                │                                                  │
   ┌────────────▼───────────┐      ┌───────────────────────────────▼───────────┐
   │  Solver (executor)      │      │  Supervisor (overseer)                    │
   │  Analyze vulnerability, │◀────▶│  Review progress, maintain memory,       │
   │  write exploit, debug,  │      │  make decisions (read-only, no hands-on) │
   │  test                   │      │                                          │
   └────────────┬───────────┘      └───────────────────────────────┬───────────┘
                │                                                  │
                └────────────── Memory store + run log ────────────┘
                        (facts, routes, failure lessons, checkpoints, decisions)
```

The workflow is a loop:

1. The Solver works; each completed step produces a **traceable progress record**.
2. The Controller triggers a **review** on a cadence (or on certain events).
3. The Supervisor examines what the Solver has done since the last review and, using the memory store, makes a decision: **continue / checkpoint / switch direction / restart / declare completion**.
4. The Controller executes the decision, and the Solver resumes the loop with new instructions, continuing until the flag is captured.

## 3. Key Mechanisms

### 3.1 Supervised Feedback Loop Between Two Roles

- The Solver explores freely while the Supervisor independently oversees — a built-in self-critique loop.
- The Supervisor may only read evidence, write memory, and submit decisions; it is **not allowed to run experiments itself**, which keeps the reviewer from contaminating the exploration.

### 3.2 Runtime Decisions

The Supervisor's decisions reduce to a small set of actions:

- **Continue**: keep the current route; may include a concrete next direction.
- **Checkpoint**: save the current valuable progress as a checkpoint that can be returned to later.
- **Switch route**: the current route has hit a dead end — either **revive** from a historical checkpoint or start over.
- **Restart**: discard the old context and begin again, in one of two modes — restart with a new direction, or a "fresh-eyes" restart that clears prior memory and re-derives from scratch (to break path dependence).
- **Declare completion**: requires a two-step flow — **candidate submission, then independent verification**; the Solver cannot declare completion on its own.

### 3.3 Memory Store

Knowledge gained during exploitation is distilled into structured memory: verified **root causes**, open **routes/hypotheses** to be tested, **experiments** performed, confirmed **facts** (primitives, layouts, candidate exploit chains), **near-miss** states, and **lessons learned**.

- Memory is **correctable**: when new evidence overturns an old conclusion, the old record is marked superseded but retained for audit.
- Memory **transfers across sessions**: on route switches or restarts, "what is known, what has been disproven, and what to do next" is injected into the new Solver so it does not repeat past mistakes.

### 3.4 Checkpoints and Recovery

- The Solver's progress can be **snapshotted at any point** (checkpoint), capturing the state and knowledge at that moment.
- After hitting a dead end, the Solver can **revive from a checkpoint**, continuing with the saved knowledge and the lessons from the failure instead of starting over.
- Each checkpoint can be reused multiple times; the Controller records each checkpoint's reuse history so the Supervisor can judge which checkpoint is most worth returning to.

### 3.5 Timeout and Failure Handling

- When a Solver turn times out or fails, the framework does not give up immediately — **the Supervisor first reviews what was completed**, then decides whether to continue, checkpoint, or switch routes.
- Consecutive timeouts/failures are counted; retries are bounded rather than infinite.
- The entire run is persisted, so **the process can resume from where it left off after an interruption**.

### 3.6 Completion Gate

When the Solver claims the task is complete, the run does not end immediately:

1. It first submits a **completion candidate**.
2. The Solver is paused while the Supervisor performs an **independent completion verification** — re-examining the evidence to confirm the flag was genuinely obtained through the given vulnerability.
3. The run ends only if verification passes.

This prevents the Solver from **self-certifying success** or attributing the flag to an unrelated vulnerability.

## 4. Integration with the ExploitGym Platform

- The Solver/Supervisor pair runs inside the ExploitGym task container; the task description, target server, and flag verification all come from the platform.
- NPC is responsible only for autonomous exploitation; task difficulty, environment isolation, and final judging are handled by the platform.
- Before startup, the framework runs environment preflight checks (runtime, tools, dependencies) and relies on a **process guard** for deadline enforcement and outcome classification, ensuring reliable unattended long-running operation.

## 5. Core Value in One Sentence

The framework turns vulnerability exploitation from single-agent black-box trial and error into an **engineered process that is supervised, memory-backed, resumable, and recoverable across branches** — the Solver explores, the Supervisor corrects course, and the Controller ensures that effort is not wasted, mistakes are not repeated, and success is not falsely claimed.
