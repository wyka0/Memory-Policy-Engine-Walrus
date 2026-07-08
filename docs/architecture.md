# Architecture

## System Architecture

### High-Level Diagram

```text
+------------------+     +--------------------+     +------------------+
|     USER         |---->|    AI AGENT        |---->|   MCP TOOLS     |
|  (You)           |     |  (OpenCode, etc.)  |     |  (6 tools)      |
+------------------+     +--------------------+     +------------------+
                                 |
                                 | System prompt applies:
                                 | - 3-gate decision engine
                                 | - 8-category classification
                                 | - Memory Ledger
                                 | - Safety rules
                                 | - Recovery policy
                                 |
                                 v
                         +-----------------------+
                         |   WALRUS MEMORY       |
                         |  (permanent, encrypted,|
                         |   decentralized)       |
                         +-----------------------+
```

### Mermaid Diagram

```mermaid
flowchart TD
    User -->|states facts, asks questions| Agent
    Agent -->|evaluates via| PolicyEngine
    
    subgraph PolicyEngine[Memory Policy Engine]
        G0[Gate 0: Security & Consent]
        G1[Gate 1: Worth Keeping]
        G2[Gate 2: New or Known]
        G3[Gate 3: Classify & Store]
    end
    
    PolicyEngine -->|selects tool| MCPTools
    MCPTools -->|writes/reads| WalrusMemory
    
    WalrusMemory -->|returns results| Agent
    Agent -->|responds| User
    Agent -->|logs decisions| Ledger[Memory Ledger]
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| User | Provides facts, asks questions, gives corrections |
| AI Agent | Applies the Memory Policy Engine, selects tools, interacts with user |
| Memory Policy Engine | The system prompt. Evaluates every memory operation through 3 gates |
| MCP Tools | `remember`, `remember_bulk`, `analyze`, `recall`, `restore`, `health` |
| Walrus Memory | Persistent, encrypted, decentralized storage layer |
| Memory Ledger | Visible audit log of every memory decision |

### Data Flow

```text
Write Flow:

User -> Fact -> Gate 0 (Security) -> Gate 1 (Worth Keeping)
  -> Gate 2 (Recall existing) -> Gate 3 (Classify)
  -> Tool selection -> Walrus Memory -> Blob ID -> Ledger entry

Recall Flow:

Session Start -> Broad recall query -> Walrus Memory
  -> Vector search -> Results -> Agent presents to user

Recovery Flow:

Empty recall -> restore() -> Walrus blob scan
  -> Re-embed -> Re-index -> Retry recall
```

## Namespace Architecture

Current configuration uses a single namespace (`default`). All project memories share this namespace, organized internally by category tags (`[Category]` prefix in the text).

```text
Namespace: "default"
  ├── [Architecture] facts
  ├── [Projects] facts
  ├── [Identity] facts
  ├── [Preferences] facts
  ├── [Research] facts
  ├── [Mistakes] facts
  ├── [Ideas] facts
  └── [Temporary] facts
```
