---
name: grill-with-levels
description: Stress-test a plan, decision, or idea at a chosen intensity (`light`, `standard`, or `brutal`). Use when the user asks for tiered grilling, specifies a grill level, or invokes `grill-with-levels`.
---

Interview the user about their plan, decision, or idea by mapping it as a **design tree**: every decision branches into the decisions that hang off it. Control depth and rigor using three **levels**:

| Level | Scope on the design tree | Rigor | Completion criterion |
| :--- | :--- | :--- | :--- |
| `light` | Top-level trunk only (decisions that would reverse direction or cause major rework); prune leaf details | Pragmatic; accept reasonable defaults | Trunk blockers settled (typically 1 round) |
| `standard` *(default)* | Full design tree | Thorough; surface hidden assumptions | Frontier is empty — every branch visited, every fact looked up, nothing silently assumed |
| `brutal` | Full design tree **plus** premise challenge | Adversarial; challenge whether the goal itself is warranted, probe failure modes, edge cases, and second-order consequences, and push back on vague answers ("figure it out later", "it depends") until concrete commitments replace them | Frontier is empty and every load-bearing assumption has survived challenge |

Start immediately at `standard` unless the user specifies a level. If the user shifts levels mid-session (e.g., "switch to brutal", "drop to light"), recompute the frontier under the new level on the next round.

Work the tree in **rounds**. The **frontier** is every decision within the active level's scope whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format each round like so:

```
🔥 Grilling [<level>]

❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier under the active level and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; look up everything you can yourself. Put only the _decisions_ to the user and wait.

Stop when the active level's completion criterion is met. Wait for the user to confirm shared understanding before acting on the plan.
