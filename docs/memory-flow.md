# Memory Flow

*Complete lifecycle diagrams for every memory operation.*

---

## Write Flow

```text
User: "I use React for frontend"
  │
  ▼
[Gate 0] Security & Consent
  ├─ Is this a secret/PII/harmful? => No
  └─ Continue
  │
  ▼
[Gate 1] Worth Keeping
  ├─ Useful in future session? => Yes (preference)
  └─ Continue
  │
  ▼
[Gate 2] New or Known
  ├─ recall("[Preferences] Frontend")
  ├─ Found: "Previously preferred Vue"
  └─ Conflict detected => Enter Conflict Resolution
      │
      ▼
  [Conflict Resolution]
  ├─ New confidence (1.0) > Old confidence (0.8)
  ├─ New supersedes old => Update silently
  └─ Continue
  │
  ▼
[Gate 3] Classification & Storage
  ├─ Category: [Preferences]
  ├─ Tool: remember()
  ├─ Format:
  │   [Preferences] Frontend Framework
  │   Summary: Prefers React (updated from Vue)
  │   Confidence: 1.0
  └─ Ledger: ~ [Preferences] Frontend Framework (React from Vue)
  │
  ▼
[Walrus Memory]
  ├─ Embed fact
  ├─ Encrypt with Seal
  ├─ Store blob on Walrus
  └─ Index vector in PostgreSQL
```

## Recall Flow

```text
Session Start
  │
  ▼
recall("project context user preferences recent activity")
  │
  ▼
Walrus Memory receives query
  ├─ Generate embedding for query
  ├─ Search vector DB (HNSW index)
  ├─ Return top 10 results with relevance scores
  └─ Decrypt each result
  │
  ▼
Agent processes results
  ├─ Relevance >= 0.4 => Actionable
  └─ Relevance < 0.4 => Weak match, corroborate
  │
  ▼
If results found:
  └─ Present to user
If results empty:
  └─ Enter Recovery Flow
```

## Recovery Flow

```text
recall() returns empty
  │
  ▼
restore(namespace)
  ├─ Scan Walrus for blobs by owner + namespace
  ├─ Download each blob
  ├─ Decrypt with Seal
  ├─ Re-embed each fact
  ├─ Re-index in vector DB
  └─ Return: "Restored X / Skipped Y / Total Z"
  │
  ▼
Retry recall()
  │
  ├─ Results found: "Your memories are recovered."
  └─ Results still empty:
      ├─ health() passes: "No memories yet. Let's create some."
      └─ health() fails: "Service unavailable. Data is safe on Walrus."
```

## Conflict Resolution Flow

```text
Gate 2 finds related memory
  │
  ▼
Compare new vs existing
  │
  ├─ New supersedes old
  │   └─ Update silently. Ledger: ~ [Category] Title (change)
  │
  ├─ Old >= New confidence
  │   └─ Ask user: "I have [old fact]. Has this changed?"
  │       ├─ User confirms => Update
  │       └─ User denies => Skip
  │
  └─ Both compatible
      └─ Merge: combine both into comprehensive fact
```

## Update Flow

```text
User: "Actually, I use Svelte now"
  │
  ▼
Gate 2 recall finds "prefers React"
  │
  ▼
Conflict Resolution: New supersedes old
  │
  ▼
Store new fact:
  [Preferences] Frontend Framework
  Summary: Prefers Svelte (updated from React)
  Confidence: 1.0
  │
  ▼
Old fact remains on Walrus (permanent)
  └─ New fact takes priority in recall
  │
  ▼
Ledger: ~ [Preferences] Frontend Framework (Svelte from React)
```

## Expiry Flow

```text
[Temporary] fact stored in Session 1
  │
  ▼
Session 2: User does not repeat or confirm it
  │
  ▼
Fact marked as expired
  └─ Not surfaced in routine recall
  │
  ▼
If user mentions it again:
  └─ Reset lifespan
  │
  ▼
If user states definitively:
  └─ Re-classify to permanent category
```
