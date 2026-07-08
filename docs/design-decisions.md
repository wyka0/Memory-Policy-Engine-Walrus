# Design Decisions

*Every architectural choice in the Memory Policy Engine, with rationale.*

---

## Decision 1: Three-Gate Engine

**Choice:** Evaluate every memory write through exactly three sequential gates (Security, Worth Keeping, New or Known, Classification).

**Alternatives considered:**
- Single gate (just ask user every time) -- too much friction.
- No gate (store everything) -- creates noise.
- Four or more gates -- too complex for an agent to follow reliably.

**Why this wins:** Three gates create a clear decision tree. They are easy to explain, easy to implement, and cover all necessary checks without redundancy.

---

## Decision 2: Eight Categories with Priority Chain

**Choice:** Eight fixed categories with a defined priority chain (Architecture > Projects > Identity > Preferences > Mistakes > Ideas > Research > Temporary).

**Alternatives considered:**
- Dynamic/user-defined categories -- flexible but unpredictable for recall.
- No categories -- flat memory with no organization.
- Two categories (permanent/temporary) -- insufficient granularity.

**Why this wins:** Eight categories cover the majority of real-world use cases. The priority chain resolves ambiguity when content spans categories, removing the need for agent judgment.

---

## Decision 3: Memory Ledger with Conditional Visibility

**Choice:** Show the ledger only when a memory operation occurs, suppress it during ordinary conversation.

**Alternatives considered:**
- Always show ledger -- informative but noisy.
- Never show ledger -- transparent but invisible.

**Why this wins:** The ledger appears exactly when the user needs to see it (a decision was made) and disappears when it would be distracting (normal conversation).

---

## Decision 4: Single Namespace with Internal Tags

**Choice:** Use one namespace with category tags embedded in memory text.

**Alternatives considered:**
- One namespace per category -- cleaner separation but complex recall (multiple queries).
- No namespace -- risks collisions in multi-project setups.

**Why this wins:** Single namespace is simple to configure and maintain. Category tags enable filtered recall without multi-namespace complexity.

---

## Decision 5: Confidence Scoring Based on Language

**Choice:** Map user language patterns to confidence levels: definitive (1.0), preference (0.8), tentative (0.5), speculative (0.2).

**Alternatives considered:**
- Fixed 1.0 for everything -- no way to distinguish certainty.
- No confidence scores -- all facts treated as equally reliable.

**Why this wins:** Simple, predictable, and grounded in observable language. The agent does not need to infer intent -- it maps phrases to scores.

---

## Decision 6: Conflict Resolution with Update, Ask, Merge

**Choice:** Three outcomes for conflicting memories: update (new supersedes), ask (user decides), merge (both preserved).

**Alternatives considered:**
- Always overwrite -- loses potentially valuable old information.
- Always keep both -- creates contradictions in recall.
- Always ask -- too much friction.

**Why this wins:** The outcome depends on the situation. High-confidence new information replaces old. Low-confidence new information triggers user input. Compatible information merges.

---

## Decision 7: Temporary Facts Auto-Expire After One Session

**Choice:** `[Temporary]` facts expire after one unconfirmed session.

**Alternatives considered:**
- Never expire -- temporary facts become permanent clutter.
- Expire after fixed time (24h, 7d) -- arbitrary and context-independent.
- Never use temporary category -- no mechanism for tentative information.

**Why this wins:** One session is the right unit of expiry because the user will either confirm, restate, or abandon the information in the next interaction.

---

## Decision 8: Restore Before Giving Up

**Choice:** On empty recall, call restore before reporting no memories.

**Alternatives considered:**
- Report empty immediately -- misses recovery opportunity.
- Ask user what happened -- confusing for non-technical users.

**Why this wins:** Walrus blobs are permanent. Empty recall usually means a lost index, not lost data. Restore should be automatic, not user-initiated.

---

## Decision 9: Proactive Recall at Session Start

**Choice:** The agent must recall at session start without being prompted.

**Alternatives considered:**
- Wait for user to ask -- agent appears amnesiac.
- Recall on every message -- unnecessary overhead.

**Why this wins:** One recall at session start is low cost and high value. The user immediately knows the agent remembers them.

---

## Decision 10: Minimal Tool Usage

**Choice:** Use the minimum tools needed. Never call a tool to demonstrate it.

**Alternatives considered:**
- Use all available tools regularly -- wastes resources, clutters transcript.
- Always use the simplest tool (remember) -- misses opportunities for better tool selection.

**Why this wins:** Intelligent restraint is more impressive than tool coverage. The agent should choose the right tool for the situation, not maximize tool calls.
