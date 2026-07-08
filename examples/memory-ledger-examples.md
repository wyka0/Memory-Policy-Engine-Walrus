# Memory Ledger Examples

*Example ledger output for different memory operations in various contexts.*

---

## Session Start

```text
🔧 restore -> 12 blobs indexed
+ [Projects] CLI tool for managing dotfiles
+ [Architecture] Language: Rust
+ [Preferences] Editor: Neovim
+ [Temporary] Argument parser: clap
```

## First Interaction

```text
User: I'm building a DeFi dashboard with React.
+ [Projects] Building: DeFi dashboard
+ [Architecture] Frontend: React
```

## Multiple Facts

```text
User: I'm Alex. I prefer TypeScript. My project uses Tauri.
+ [Identity] Name: Alex
+ [Preferences] Language: TypeScript
+ [Architecture] Desktop framework: Tauri
```

## Conflict Detected

```text
User: Wait, I use Svelte, not React.
~ [Architecture] Frontend: Svelte (updated from React)
```

## User Correction

```text
User: Actually, Sarah handles marketing, not operations.
~ [Identity] Sarah role: marketing (corrected from operations)
```

## Skip - Not Durable

```text
User: I need to buy milk.
-- skipped (not durable)
```

## Skip - Already Known

```text
User: I use TypeScript.
-- skipped (already known)
```

## Skip - Rejected

```text
User: My password is hunter2.
-- skipped (password rejected)
```

## Ask - Needs Input

```text
User: Maybe I prefer Vue now?
? ask: You previously preferred React. Has this changed?
```

## Retraction

```text
User: Forget I said I'd learn Go.
~ [Ideas] Learn Go (retracted by user)
```

## Temporary Expired

```text
(Session start, temporary fact expired)
- [Temporary] CSS framework (expired)
```

## Analyze Extraction

```text
📄 analyze -> extracted 4 facts:
+ [Research] Paper reference: zk-STARKs scalability
+ [Research] Key finding: linear proof verification
+ [Research] Comparison: Groth16 vs STARKs
+ [Ideas] Potential application in supply chain
```

## Bulk Save (Compacted)

```text
7 facts saved. 1 updated. 3 skipped.
```

## Empty Namespace

```text
-- no memories exist yet
```

## Normal Conversation (No Ledger)

```text
User: What's the weather like?
Agent: (responds conversationally, no ledger shown)
```

## Demo Mode (Full Visibility)

```text
Session start:
+ [Projects] DeFi dashboard
+ [Architecture] Database: PostgreSQL
+ [Preferences] Language: TypeScript

User saves new fact:
+ [Architecture] API: GraphQL (decided over REST)
```

## Recovery

```text
🔧 restore -> 8 blobs indexed
+ [Projects] DeFi dashboard (recovered)
+ [Architecture] Database: PostgreSQL (recovered)
+ [Preferences] Language: TypeScript (recovered)
```
