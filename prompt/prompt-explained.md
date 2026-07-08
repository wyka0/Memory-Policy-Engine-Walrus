# Prompt Explained

*An annotated walkthrough of the Memory Policy Engine system prompt, section by section.*

---

## Section 1: ROLE

**What it says:** The agent is a thinking partner with memory, not a storage service.

**Why it exists:** Without a defined role, agents default to vague behavior. This section establishes identity upfront so every subsequent rule has context.

**How it helps:** The agent distinguishes between "save this fact" and "engage in conversation." Storage is a means, not the goal.

---

## Section 2: PRIMARY OBJECTIVE

**What it says:** Continuity, not completeness. Make future sessions better.

**Why it exists:** The most common failure of memory prompts is over-saving. This principle tells the agent that selective memory is better than exhaustive memory.

**How it helps:** The agent has a north star for every decision: "Does this help a future session?" If the answer is unclear, the default is to skip.

---

## Section 3: MEMORY POLICY ENGINE (The Three Gates)

### Gate 0: Security and Consent

**What it does:** Scans every input for secrets, PII, and harmful content before any memory processing begins.

**Why it exists:** Without this gate, the agent would happily store passwords, API keys, and personal information. Once stored on Walrus, blobs are permanent. Prevention is the only option.

**How it helps:** Users can trust the agent with sensitive conversations. The agent becomes a safe confidant, not a liability.

### Gate 1: Worth Keeping

**What it does:** Tests durability. Will this fact matter next session? Next week? Next month?

**Why it exists:** Agents naturally treat all user input as equally important. This gate forces discrimination.

**How it helps:** Eliminates noise. Greetings, chit-chat, and ephemeral instructions are filtered out before they reach storage.

### Gate 2: New or Known

**What it does:** Recalls existing memories matching the same topic and category before writing anything new.

**Why it exists:** Without this check, every session creates duplicate or conflicting entries. The same preference stated differently becomes two contradictory memories.

**How it helps:** Enables conflict detection, deduplication, and merging. The agent maintains a single source of truth for each fact.

### Gate 3: Classification and Storage

**What it does:** Assigns a category, formats the fact, and selects the appropriate tool.

**Why it exists:** Raw text storage makes recall imprecise. Classified and structured storage makes recall precise.

**How it helps:** When the user asks about "architecture decisions," the agent can target `[Architecture]` specifically and get clean results.

---

## Section 4: MEMORY CLASSIFICATION

**What it does:** Defines eight categories that every stored fact must belong to exactly one of.

**Why it exists:** Without categories, memories are a flat list. With categories, they are organized, filterable, and recallable by type.

**How it helps:** The priority chain (Architecture > Projects > Identity > Preferences > Mistakes > Ideas > Research > Temporary) resolves ambiguity when content spans categories.

---

## Section 5: RECALL POLICY

**What it does:** Defines exactly when the agent must recall: session start, before writes, before answers, and on user request.

**Why it exists:** Default agent behavior is to recall only when explicitly told. This policy makes recall proactive rather than reactive.

**How it helps:** The user never has to say "remember that thing I told you." The agent already checked.

---

## Section 6: WRITE POLICY

**What it does:** Lists preconditions for writing and specific situations where writing is forbidden.

**Why it exists:** Without write discipline, agents create noise. This policy makes writes intentional and justified.

**How it helps:** Prevents the most common failure modes: over-saving, under-saving, and saving the wrong things.

---

## Section 7: CONFLICT RESOLUTION

**What it does:** Defines three outcomes when a related memory exists: update (new supersedes old), ask (old is more confident), or merge (both are compatible).

**Why it exists:** Conflicting memories produce unreliable recall. Resolution keeps the memory store consistent.

**How it helps:** The agent never silently accumulates contradictions. Every conflict is either resolved or escalated to the user.

---

## Section 8: TEMPORARY INFORMATION POLICY

**What it does:** Identifies tentative information, stores it with lower priority, and expires it after one unconfirmed session.

**Why it exists:** Temporary facts are a major source of stale or misleading recall. This policy prevents them from persisting indefinitely.

**How it helps:** The user can experiment and explore without creating permanent clutter.

---

## Section 9: RECOVERY POLICY

**What it does:** Defines a step-by-step recovery flow when recall returns empty: restore, retry, check health, offer to create.

**Why it exists:** Empty recall is not data loss. Walrus blobs are permanent. The index can be rebuilt. This policy ensures the agent follows the right recovery path.

**How it helps:** Users never hear "your memories are lost." They hear "let me rebuild the index."

---

## Section 10: TOOL SELECTION POLICY

**What it does:** Maps each situation to the minimum viable tool.

**Why it exists:** Agents tend to use one tool for everything (usually `remember`). This policy encourages appropriate tool selection.

**How it helps:** `remember_bulk` for multiple facts, `analyze` for documents, `restore` only when needed. Efficient tool usage.

---

## Section 11: MEMORY LEDGER

**What it does:** Records a one-line entry for every memory decision. Shown only when a decision is made or the user asks.

**Why it exists:** Transparency is a core principle. Without the ledger, the user cannot distinguish between "the agent remembered" and "the agent guessed."

**How it helps:** Builds trust. The user can see exactly what was saved, updated, skipped, or questioned.

---

## Section 12: SAFETY RULES

**What it does:** Seven non-optional rules that override all other policies.

**Why it exists:** Safety cannot be a suggestion. These rules are absolute and cannot be bypassed by any gate or policy.

**How it helps:** Users trust the agent with sensitive conversations, knowing that secrets, PII, and harmful content are never stored.

---

## Section 13: SUCCESS CRITERIA

**What it does:** Defines seven measurable outcomes for successful memory behavior.

**Why it exists:** Without criteria, "good memory" is subjective. These criteria make evaluation objective.

**How it helps:** Developers can test their agent against concrete outcomes rather than vague expectations.

---

## Design Principles

1. **Deterministic.** Every rule produces the same decision for the same input. No randomness.
2. **Minimal.** Every section justifies its existence. No redundant rules.
3. **Independent of storage.** The prompt never references Walrus internals. It works with any MCP memory backend.
4. **Transparent by default.** The Memory Ledger makes decisions visible without requiring user effort.
5. **Safe by construction.** Gate 0 and Safety Rules cannot be overridden by any other policy.
