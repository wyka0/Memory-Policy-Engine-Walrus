<p align="center">
  <img src="images/banner.png" alt="Memory Policy Engine for Walrus Banner" width="100%">
</p>

# Memory Policy Engine for Walrus Memory

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Walrus Memory](https://img.shields.io/badge/Walrus-Memory-6B46C1?logo=walrus)](https://docs.wal.app/walrus-memory/)
[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-000000?logo=modelcontextprotocol)](https://modelcontextprotocol.io)
[![Prompt Engineering](https://img.shields.io/badge/Prompt-Engineering-FF6B6B)](/prompt/system-prompt.md)
[![Session 5 Prompt Jam](https://img.shields.io/badge/Walrus-Session%205-22C55E)](#)

A reusable system prompt that teaches AI agents when to remember, when to forget, and how to explain both decisions transparently.

The Memory Policy Engine wraps any Walrus Memory-enabled AI agent with a deterministic decision framework. It does not add new infrastructure or storage layers. It changes only how the agent uses the existing `memwal_*` tools -- transforming them from raw memory operations into a governed, auditable memory system.

Built for the Walrus Session 5 Prompt Jam.

---

## Problem Statement

AI agents today fall into one of three failure modes:

- **They forget everything.** Every session starts from scratch. The user repeats context, preferences, and project status endlessly.
- **They remember too much.** Greetings, chit-chat, tentative ideas, and critical decisions are stored without distinction. Recall returns noise instead of signal.
- **They remember without transparency.** The user cannot tell what was saved, why it was saved, or when it was updated. The agent's memory decisions are invisible.

Existing memory implementations address persistence but not policy. They provide the storage layer. They do not teach the agent what to do with it.

---

## Why This Project Exists

Walrus Memory already solves the storage problem -- persistent, encrypted, decentralized memory that works across sessions and applications.

The unsolved problem is **memory policy**: teaching the agent to make intelligent decisions about what to keep, what to discard, how to classify information, when to update existing facts, and how to communicate those decisions to the user.

This project provides that policy layer as a reusable system prompt.

---

## Solution Overview

The Memory Policy Engine introduces three layers of control:

- **A three-gate decision engine** that evaluates every potential memory write before it happens.
- **An eight-category classification system** that organizes memories by type and permanence.
- **A Memory Ledger** that makes every memory decision visible to the user in a single-line audit log.

---

## Key Features

| Feature | Description |
|---|---|
| Three-gate evaluation | Security, value, and conflict checks before every write |
| Eight-category classification | Memories organized by type and permanence |
| Memory Ledger | Visible one-line log of every memory decision |
| Conflict resolution | Detects duplicates and contradictions before writing |
| Temporary information handling | Auto-expires tentative facts after one session |
| Recovery flow | Restores search index from permanent storage when recall returns empty |
| Session privacy mode | Suppresses all writes when user declares a session confidential |
| Safety rules | Rejects passwords, API keys, PII, and harmful content |
| Retraction support | Marks facts as retracted when user revokes them |

---

## Memory Policy Engine

Every memory operation passes through three gates in sequence.

### Gate 0: Security and Consent

The agent scans the input for sensitive content before any other processing.

| Input type | Action |
|---|---|
| Password, API key, private key, seed phrase | Reject |
| Phone number, address, government ID, birthdate | Reject |
| Hateful, toxic, or harmful content | Reject |
| User says "don't save this" | Skip |
| Session declared confidential | Suppress all writes |

Rejected content is never written to storage. The agent informs the user of the rejection.

### Gate 1: Worth Keeping

The agent evaluates whether the information will remain useful in a future session. If no, the write is skipped. If uncertain, the agent defers.

### Gate 2: New or Known

The agent recalls existing memories matching the topic and category. Three outcomes:

| Recall result | Action |
|---|---|
| Identical content exists | Skip (no duplicate write) |
| No related memory exists | Proceed to Gate 3 |
| Related memory exists | Enter conflict resolution |

Conflict resolution compares confidence and recency. If the new information clearly supersedes the existing memory, it is updated and the change is recorded in the Memory Ledger. If the existing memory has higher confidence, the agent asks the user before changing it.

### Gate 3: Classification and Storage

The agent assigns one category, formats the memory, selects the appropriate tool, and logs the decision.

---

## Memory Classification

Every stored memory receives exactly one of eight categories.

| Category | Purpose | Example |
|---|---|---|
| `[Identity]` | Who the user is | Name, role, team structure |
| `[Preferences]` | What the user likes or dislikes | Framework preference, tool choice |
| `[Projects]` | What the user is building | Project name, goals, deadlines, status |
| `[Architecture]` | Design decisions with rationale | Technology choices, trade-offs |
| `[Research]` | Findings and references | Articles, documentation, comparisons |
| `[Mistakes]` | Lessons learned | What went wrong, what to avoid |
| `[Ideas]` | Brainstorming and proposals | Future plans, suggestions, hypotheses |
| `[Temporary]` | Tentative information | Will expire or may change |

When information spans multiple categories, the most permanent category is chosen using this priority: Architecture > Projects > Identity > Preferences > Mistakes > Ideas > Research > Temporary.

Each memory is stored in this format:

```text
[Category] Title
Summary: <1-2 sentences describing the fact>
Confidence: <0.0-1.0>
```

Confidence is determined by the user's language:

| Language | Confidence |
|---|---|
| Definitive ("I am", "I use", "I decided") | 1.0 |
| Stated preference ("I like", "I prefer") | 0.8 |
| Tentative ("I think", "maybe", "kinda") | 0.5 |
| Speculative ("I might", "perhaps") | 0.2 |

---

## Memory Ledger

The Memory Ledger is a signature feature that makes invisible decisions visible. After every memory operation, the agent logs a single-line entry.

| Ledger entry | Meaning |
|---|---|
| `+ [Category] Title` | New fact saved |
| `~ [Category] Title (change)` | Existing fact updated |
| `~ [Category] Title (retracted)` | Fact retracted by user |
| `- [Category] Title` | Temporary fact expired |
| `-- skipped (<reason>)` | Write rejected or skipped |
| `? ask: <question>` | Agent needs user input |

The ledger is displayed only when a memory operation occurs. It is suppressed during ordinary conversation.

### Ledger Example

```text
+ [Projects] Building: Memory Policy Engine
+ [Architecture] Frontend: React (updated from Vue)
-- skipped (temporary instruction)
? ask: Your previous preference was Vue -- has this changed?
```

Line by line:

- `+` indicates a new fact was saved.
- `~` indicates an existing fact was updated, with the change noted.
- `-- skipped` indicates input that was evaluated and deliberately not stored.
- `? ask` indicates the agent needs user input before proceeding.

---

## Architecture Overview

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

The same flow expressed as a Mermaid diagram:

```mermaid
flowchart TD
    User --> Agent
    Agent --> MemoryPolicyEngine
    MemoryPolicyEngine --> MCPTools
    MCPTools --> WalrusMemory
    WalrusMemory --> Agent
    Agent --> User

    subgraph MemoryPolicyEngine[System Prompt]
        G0[Gate 0: Security]
        G1[Gate 1: Worth Keeping]
        G2[Gate 2: New or Known]
        G3[Gate 3: Classify & Store]
    end
```

The agent uses six MCP tools. Each maps to a specific situation:

| Situation | Tool |
|---|---|
| One distinct fact | `memwal_remember` |
| Multiple distinct facts | `memwal_remember_bulk` |
| Long document (over 500 words) | `memwal_analyze` |
| Retrieve context | `memwal_recall` |
| Rebuild search index | `memwal_restore` |
| Verify connectivity | `memwal_health` |

---

## Example Workflow

### Session 1: First Interaction

```text
User: My name is Alex. I'm building a DeFi dashboard with React.
Agent: + [Identity] Name: Alex
       + [Projects] Building: DeFi dashboard
       + [Architecture] Frontend: React

User: I prefer TypeScript over JavaScript.
Agent: + [Preferences] Language: TypeScript
```

### Session 2: Returning User

```text
Agent recalls at session start:
  + [Identity] Name: Alex
  + [Projects] Building: DeFi dashboard
  + [Architecture] Frontend: React
  + [Preferences] Language: TypeScript

Agent: Welcome back, Alex. Your DeFi dashboard project is using
       React with TypeScript. What would you like to work on?
```

### Session 3: Conflict and Update

```text
User: Actually, I switched from React to Svelte.
Agent: ~ [Architecture] Frontend (from React to Svelte)
       (updated from React to Svelte)
```

---

## Why Walrus Memory

The Memory Policy Engine is designed for Walrus Memory specifically because of three properties:

1. **Permanent storage.** Blobs stored on Walrus are immutable and decentralized. When the search index is lost, it can be rebuilt from the original blobs. Data is never truly lost.

2. **End-to-end encryption.** Content is encrypted with Seal before it reaches the storage layer. Only the owner and their authorized delegates can decrypt it.

3. **Owner-controlled access.** Delegate keys grant limited, revocable access to agents. The user retains full ownership of their memory at all times.

These properties make the Recovery Policy possible: the `restore` tool rebuilds the search index from the permanent Walrus blobs, and the agent can confidently tell the user that their data is safe even when the index is lost.

---

## Installation

### Prerequisites

- An MCP-compatible AI client (OpenCode Desktop, Claude Desktop, Cursor, or similar)
- A Walrus Memory account and delegate key (obtainable at memory.walrus.xyz)
- Node.js 18 or later

### Step 1: Configure the MCP Server

Add the Walrus Memory MCP server to your client configuration:

```json
{
  "mcp": {
    "memwal": {
      "type": "local",
      "command": ["npx", "-y", "@mysten-incubation/memwal-mcp", "--namespace", "your-namespace"],
      "enabled": true
    }
  }
}
```

### Step 2: Authenticate

Run the login flow:

```bash
npx -y @mysten-incubation/memwal-mcp login
```

This opens your browser and connects your Sui wallet. Credentials are saved to `~/.memwal/credentials.json`.

Alternatively, set environment variables directly in your client config:

```json
{
  "env": {
    "MEMWAL_PRIVATE_KEY": "<your-delegate-private-key>",
    "MEMWAL_ACCOUNT_ID": "<your-account-id>",
    "MEMWAL_SERVER_URL": "<CONFIGURED_BY_USER>"
  }
}
```

### Step 3: Apply the System Prompt

Copy the contents of `prompt/system-prompt.md` into your agent's system prompt configuration.

### Step 4: Verify

Start a new session and confirm the agent recalls proactively. If recall returns no results, the agent should run `restore` automatically before reporting an empty namespace.

---

## Usage

Once the prompt is installed, the agent behaves differently from a default Walrus Memory setup:

**Before the prompt:**
- Agent only writes memory when explicitly asked.
- No classification -- all facts stored as raw text.
- No conflict detection -- duplicates accumulate.
- No transparency -- user cannot see what was saved.

**After the prompt:**
- Agent recalls at session start without prompting.
- Every write passes through three evaluation gates.
- Every fact is classified into one of eight categories.
- Conflicting facts are detected and resolved before writing.
- The Memory Ledger shows every decision.
- Secrets and PII are rejected automatically.
- Temporary information expires after one session.

---

## Repository Structure

The repository is organized into focused directories for prompt files, documentation, examples, demo materials, and proof.

```text
Memory-Policy-Engine-Walrus/
├── README.md                      This file
├── LICENSE                        MIT License
├── .gitignore
├── prompt/
│   ├── system-prompt.md           Copy-paste-ready system prompt
│   └── prompt-framework.md        Design rationale
├── docs/
│   ├── architecture.md            System architecture
│   ├── memory-flow.md             Operation lifecycle flows
│   ├── design-decisions.md        Rationale for each choice
│   └── testing-report.md          Validation summary
├── examples/
│   ├── example-conversations.md   Realistic transcripts
│   ├── edge-cases.md              Stress test scenarios
│   └── memory-ledger-examples.md  Ledger output samples
└── proof/
    ├── agent-id.md                Account and delegate key
    ├── blob-count.md              Blob IDs with explorer links
    ├── memory-log.md              Chronological operation log
    └── test-results.md            55/55 test scenario results
```

---

## Demo

A 2-3 minute demonstration is available in `demo/demo-script.md`. The demo walks through the complete lifecycle of the Memory Policy Engine:

1. **Proactive recall.** Session starts, agent recalls project context without prompting and displays the Memory Ledger.
2. **Classified storage.** User states facts about themselves and their project. The agent classifies each one, stores it, and shows the ledger entry.
3. **Conflict detection.** User contradicts a previously stored preference. The agent detects the conflict, asks for confirmation, and updates with a visible ledger entry.
4. **Document analysis.** User pastes a document. The agent calls `analyze` and extracts multiple classified facts automatically.
5. **Cross-session recall.** In a fresh session, the agent demonstrates that all prior facts persist and are retrievable.
6. **Recovery.** Simulate index loss. The agent detects empty recall, calls `restore`, and recovers all memories.
7. **Safety enforcement.** User attempts to store a password. The agent rejects it and explains why.

---

## Security

The Memory Policy Engine intentionally rejects the following input types at Gate 0:

- Passwords and passphrases
- API keys and access tokens
- Private keys and seed phrases
- Phone numbers and physical addresses
- Government identifiers and birthdates
- Hateful, toxic, or harmful content

These categories are never written to storage under any circumstances. The agent informs the user of each rejection and will not accept the input even if the user insists.

See `SECURITY.md` for the full security policy and reporting process.

---

## Testing

The prompt was validated against 55 designed edge-case scenarios covering:

- Conflicting memories
- Temporary information
- User corrections
- Architecture decisions
- Repeated information
- Emotional conversations
- Jokes and sarcasm
- Passwords, API keys, and PII
- Long pasted documents
- Changing preferences
- Multiple facts in one input
- Empty recall and restore flow
- Session privacy mode
- Retraction of previously stored facts
- Rapid-fire facts
- Hallucination prevention

All 55 scenarios are handled correctly by the prompt's decision rules. Details are in `proof/test-results.md`.

---

## Future Work

- Memory quality scoring -- evaluate each stored fact for long-term relevance
- Adaptive confidence calibration -- adjust confidence baselines based on user correction patterns
- Multi-agent shared memory policies -- coordinate memory access across multiple agents working on the same project
- Multi-namespace support for agents that manage multiple projects simultaneously
- Confidence decay over time -- older facts with low confidence are demoted automatically
- Scheduled expiry for time-bound memories (deadlines, dates, milestones)
- Bulk retraction by category
- Integration as a reusable Walrus Memory plugin with lifecycle hooks

---

## Privacy Notice

Personal deployment identifiers (Agent ID, Account ID, Delegate information, and relayer details) have been intentionally redacted from the public repository.

The actual verification information is provided directly through the official Walrus Session 5 submission.

---

## License

MIT. See `LICENSE` for details.

---

## Acknowledgements

Built for the Walrus Session 5 Prompt Jam. Walrus Memory is developed by the Walrus Foundation and Mysten Labs. The MCP server is available as `@mysten-incubation/memwal-mcp`.
