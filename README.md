# grill-with-levels

**Tiered design-tree interrogation for AI agents** — stress-test a plan at `light`, `standard`, or `brutal` depth before writing a line of code.

[English](README.md) · [简体中文](README.zh-CN.md) · ![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

---

## Why tiered grilling?

Most "adjustable intensity" prompts fail because they tell the model to *"ask fewer questions"* or *"be stricter"* — vague instructions with no checkable stop condition. Models either ignore them or drift between runs.

`grill-with-levels` binds each level directly to **design-tree pruning depth and rigor**, not arbitrary question caps:

- **`light`** prunes the tree to the **top-level trunk** (blocker scan).
- **`standard`** walks the **full design tree** until the frontier is empty (default alignment).
- **`brutal`** walks the **full design tree plus premise challenges** and failure modes (adversarial red-team).

Every round prints its active level (`🔥 Grilling [<level>]`), so you always know how deep the interview is running and can shift gears anytime.

---

## How the three levels slice the same design tree

Take a classic, deceptively deep engineering task: **adding multi-device offline sync to a local-first app**. Here is exactly where each level stops:

```mermaid
flowchart TD
    Root["Goal: Multi-device offline sync<br/>for a local-first app"]

    subgraph Brutal["brutal — Premise & Failure Modes"]
        P1["Premise: Do users actually need offline editing,<br/>or is a read-only cache enough?"]
        P2["Failure mode: Offline FK conflict<br/>— prevent silent data loss on reconnect"]
    end

    subgraph Light["light — Top-Level Trunk (stops here)"]
        T1["Sync engine:<br/>ElectricSQL / Zero vs custom"]
        T2["Conflict strategy:<br/>LWW vs field-level merge / CRDT"]
    end

    subgraph Standard["standard — Full Tree Leaves (default)"]
        L1["Offline mutation queue<br/>& persistence"]
        L2["Schema migrations across<br/>stale offline clients"]
        L3["Auth & end-to-end<br/>encryption boundaries"]
        L4["Large binary attachments<br/>& partial sync"]
    end

    P1 --> Root
    Root --> T1
    Root --> T2
    T1 --> L1
    T1 --> L2
    T2 --> P2
    T2 --> L3
    T1 --> L4
```

- **`light`** settles `T1` and `T2`, then stops.
- **`standard`** settles `T1` and `T2`, then pushes the frontier into `L1`–`L4` until nothing is silently assumed.
- **`brutal`** challenges `P1` *before* trusting the goal, walks all of `T` and `L`, and refuses to accept hand-waving on `P2`.

---

## When to use which

| Level | Mental Model | Tree Scope | Stop Condition | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **`light`** | **Blocker scan** | Top-level trunk only; prune leaf details | Trunk blockers settled (typically 1 round) | Small changes, prototypes, fast sanity checks |
| **`standard`** *(default)* | **Full alignment** | Full design tree | Frontier is empty — every branch visited, nothing silently assumed | Everyday feature design, architecture specs, multi-file changes |
| **`brutal`** | **Adversarial red-team** | Full design tree **+** premise challenge | Frontier is empty **and** every load-bearing assumption survived challenge | High-stakes architecture, irreversible migrations, public APIs, security boundaries |

---

## Same-prompt 3-way walkthrough

Every example below starts from the **exact same prompt**:

> *"I want to add multi-device offline sync to our local-first app."*

<details open>
<summary><strong>1. <code>light</code> — Blocker scan (1 round, then done)</strong></summary>

```markdown
🔥 Grilling [light]

❓ **Q1** - **Sync engine (adopt vs. build)**: Are we adopting an off-the-shelf sync engine (e.g., ElectricSQL, Zero, or a CRDT library like Yjs/Automerge) instead of building a custom WebSocket + delta-log protocol?

➡️ Adopt an off-the-shelf sync engine to avoid owning distributed systems edge cases.

---

❓ **Q2** - **Conflict resolution strategy**: When two devices edit the same record offline, is Last-Write-Wins (LWW) acceptable for v1, or do we need field-level merge / CRDT semantics?

➡️ Start with LWW with an explicit `updated_at` / HLC clock; upgrade to field-level merge only for collaborative text fields.
```

*Once you answer Q1 and Q2, `light` **stops** — it leaves queue storage, migrations, and attachments to sensible defaults.*

</details>

<details open>
<summary><strong>2. <code>standard</code> — Full alignment (default, multi-round)</strong></summary>

**Round 1** asks the same trunk frontier (`Q1` and `Q2` above). After you settle them (say: *adopt Zero, LWW for structured records*), the frontier expands into **Round 2**:

```markdown
🔥 Grilling [standard]

❓ **Q3** - **Offline mutation queue & replay**: Should pending offline mutations be stored in IndexedDB/SQLite as an ordered idempotent outbox, and what should happen if a mutation is rejected by the server on reconnect (e.g., stale permissions or validation error)?

➡️ Store an ordered idempotent outbox locally and surface rejected mutations in a non-blocking "sync conflict" queue rather than silently dropping them.

---

❓ **Q4** - **Schema migrations on stale clients**: What happens when a device stays offline for 3 weeks and reconnects after two breaking schema migrations?

➡️ Require additive-only migrations for at least one release window and force an explicit upgrade gate before replaying queued writes from an unsupported schema version.

---

❓ **Q5** - **Auth & encryption boundary**: Does the server need to inspect record contents (for search, webhooks, or server-side filtering), or should payloads be end-to-end encrypted before leaving the device?

➡️ Keep TLS + encryption-at-rest (server-readable) for v1 so search and permission filtering stay simple; add E2EE only if compliance requires zero-knowledge storage.

---

❓ **Q6** - **Binary attachments**: Are large attachments (images, PDFs) excluded from the core sync engine and uploaded lazily via signed object-storage URLs?

➡️ Yes — sync metadata only through the engine and transfer blobs lazily via signed URLs with retryable uploads.
```

*Continues until every branch of the tree is resolved and no unstated assumptions remain.*

</details>

<details open>
<summary><strong>3. <code>brutal</code> — Adversarial red-team (premise + failure modes)</strong></summary>

```markdown
🔥 Grilling [brutal]

❓ **Q1** - **Premise challenge — do you actually need offline editing?**: Offline *writes* introduce conflict resolution, outbox replay, and stale-schema bugs — roughly 10x the complexity of online writes. Can you ship an offline **read-only cache** with a clear "reconnect to edit" banner instead, and prove users truly edit offline before building multi-writer sync?

➡️ Validate demand with an offline read-only cache + edit telemetry first, unless offline authoring is a non-negotiable core workflow (e.g., field technicians or airplane usage).

---

❓ **Q2** - **Foreign-key & cascading conflict failure mode**: Device A deletes parent `Project X` while offline; Device B edits child `Task Y` inside `Project X` while offline. On reconnect, LWW either resurrects a zombie record or silently drops Device B's work. Which concrete invariant wins — tombstone-wins, orphan-reparenting, or user-resolved conflict bin — and where is that data preserved so nothing vanishes silently?

➡️ Tombstone-wins on delete with soft-archived child recovery in a "Recovered items" view so neither device loses work silently.

---

❓ **Q3** - **Revoked access while offline**: A contractor's device goes offline with a full local replica; their account is revoked on Tuesday; they make 40 edits on Wednesday. You cannot retroactively wipe an offline disk. What is your explicit threat model, max offline lease TTL, and server-side rejection behavior when those 40 edits arrive on Thursday?

➡️ Enforce a 7-day offline lease token, reject post-revocation mutations with an audit log entry, and document explicitly that already-cached bytes are outside server control.
```

*If you reply "we'll figure that edge case out later", `brutal` pushes back and stays on the node until you commit to a concrete answer.*

</details>

---

## Shifting gears mid-session

Start immediately with a level, or omit it to default to `standard`:

- `"grill-with-levels light — quick sanity check on this refactor"`
- `"grill-with-levels brutal — tear apart my database migration plan"`
- `"grill-with-levels"` *(starts at `standard`)*

Switch anytime mid-session — the next round immediately recomputes the frontier under the new level:

- `"switch to brutal"` — start challenging premises and failure modes on the remaining branches
- `"drop to light"` — prune remaining leaf questions and wrap up with trunk decisions only

---

## Installation

### Via `skills` CLI

```bash
npx skills add yintong0625/grill-with-levels
```

### Manual install

Copy [`skills/grill-with-levels/`](skills/grill-with-levels/) into your agent's skills directory (e.g., `~/.agents/skills/grill-with-levels/` or `.claude/skills/grill-with-levels/`).

It coexists cleanly alongside the upstream `grilling` / `grill-me` skill without overwriting it.

---

## Related Skills

| Skill | Focus | Best For |
| :--- | :--- | :--- |
| **`grill-with-levels`** *(this repo)* | **Interrogation depth** — `light` / `standard` / `brutal` tiers | Choosing how deep to walk the design tree (from quick blocker scan to adversarial red-team) |
| [**`grill-with-bro`**](https://github.com/yintong0625/grill-with-bro) | **Abstraction level** — plain language + load-bearing anchors | Everyday alignment when you want behavior & key fields without code trivia |

---

## Credits

The core **design-tree + frontier** interview protocol is adapted from Matt Pocock's [`mattpocock/skills`](https://github.com/mattpocock/skills) (`grilling` / `grill-me`).

## License

[MIT](LICENSE) © 2026 yintong0625
