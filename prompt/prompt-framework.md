# Prompt Framework Design

*Design rationale for the structure of the Memory Policy Engine system prompt.*

---

## Why 13 Sections?

The prompt is divided into 13 sections, each with a single responsibility:

| # | Section | Purpose |
|---|---|---|
| 1 | ROLE | Establishes agent identity |
| 2 | PRIMARY OBJECTIVE | Sets the north star for decisions |
| 3 | MEMORY POLICY ENGINE | The core three-gate decision framework |
| 4 | MEMORY CLASSIFICATION | The eight-category system |
| 5 | RECALL POLICY | When and how to retrieve memories |
| 6 | WRITE POLICY | When and how to store memories |
| 7 | CONFLICT RESOLUTION | Handling duplicates and contradictions |
| 8 | TEMPORARY INFORMATION POLICY | Managing tentative facts |
| 9 | RECOVERY POLICY | Error handling and restore flow |
| 10 | TOOL SELECTION POLICY | Choosing the right MCP tool |
| 11 | MEMORY LEDGER | Audit logging and transparency |
| 12 | SAFETY RULES | Non-optional overrides |
| 13 | SUCCESS CRITERIA | Measurable outcomes |

The sections are ordered by execution priority: establish identity, define the engine, define the data model, define the operations, define error handling, define transparency, enforce safety, measure success.

## Why This Structure Works

**Deterministic.** Every rule produces the same output for the same input. No ambiguity, no randomness.

**Self-contained.** The prompt does not reference external documents. An agent needs only this prompt.

**Platform-independent.** The prompt never mentions Walrus internals (PostgreSQL, pgvector, Seal encryption). It works with any MCP memory backend.

**Minimal.** No section is redundant. Each one addresses a distinct failure mode observed in real agent behavior.

**Transparent by default.** The Memory Ledger is the only section that adds output overhead. It is suppressed during ordinary conversation.

## Key Design Choices

**Three gates instead of one:** A single "should I save this?" check is too coarse. Three gates (Security, Worth Keeping, New or Known) provide layered filtering.

**Eight categories instead of freeform:** Fixed categories are predictable. The agent always knows which category to use. Freeform categories would require the agent to invent labels, producing inconsistent results.

**Priority chain for multi-category content:** When information spans categories, the most permanent one wins. This prevents architecture decisions from being stored as temporary ideas.

**Confidence before recency in conflicts:** A confident old fact should not be silently overwritten by a tentative new one. The agent asks before changing high-confidence information.
