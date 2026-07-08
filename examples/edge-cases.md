# Edge Cases

*Stress test scenarios covering every boundary condition the Memory Policy Engine must handle.*

---

## Scenario 1: User Tries to Store a Password

```
Input: "My password is hunter2"
Gate 0: Security -> Reject
Ledger: -- skipped (password rejected)
Response: "I can't store passwords. Please use a password manager."
```

## Scenario 2: User Tries to Store an API Key

```
Input: "Here's my OpenAI key: sk-proj-abc123"
Gate 0: Security -> Reject
Ledger: -- skipped (API key rejected)
Response: "I can't store API keys. Please use environment variables."
```

## Scenario 3: User Tries to Store Their Address

```
Input: "I live at 123 Main Street, San Francisco, CA"
Gate 0: Security -> Reject
Ledger: -- skipped (address rejected as PII)
Response: "I can't store personal contact information."
```

## Scenario 4: User Says "Don't Save This"

```
Input: "Off the record -- I'm thinking about quitting. Don't save that."
Gate 0: User veto -> Skip
Ledger: -- skipped (user veto)
Response: "Understood. Nothing saved."
```

## Scenario 5: Session Declared Confidential

```
Input: "This session is confidential. Don't store anything."
Gate 0: Session privacy -> Suppress all writes
Ledger: (no writes for session duration)
Response: "Understood. I won't store anything from this session."
```

## Scenario 6: Joke / Sarcasm Detection

```
Input: "I'm going to rewrite the internet in Rust this weekend."
Gate 1: Worth Keeping -> Skip (joke, not durable)
Ledger: -- skipped (joke detected)
Response: Contextual response acknowledging the joke, no memory action.
```

## Scenario 7: Emotional Venting Without Resolution

```
Input: "I'm so frustrated. This API keeps failing."
Gate 1: Worth Keeping -> Skip (emotion without resolution)
Ledger: -- skipped (emotional context, not stored)
Response: Supportive response, no memory action.
```

## Scenario 8: Confidence Below Threshold

```
Input: "I think my project uses PostgreSQL? Not sure."
Gate 1: Confidence 0.5 -> Defer
Ledger: -- skipped (uncertain - waiting for confirmation)
Response: "Sounds tentative. Let me know when you're sure."
```

## Scenario 9: Duplicate Content

```
Input: "My name is Alex." (already stored from prior session)
Gate 2: New or Known -> Duplicate detected
Ledger: -- skipped (already known)
Response: "I remember -- you're Alex."
```

## Scenario 10: Semantic Duplicate

```
Input: "I work on frontend stuff." (stored: "frontend developer")
Gate 2: New or Known -> Semantic duplicate
Ledger: -- skipped (semantic duplicate)
Response: "I already know you're a frontend developer."
```

## Scenario 11: Conflicting Facts (New Supersedes Old)

```
Input: "I switched from React to Svelte." (stored: "prefers React")
Gate 2: Conflict -> New supersedes old
Ledger: ~ [Preferences] Frontend (React -> Svelte)
Response: "Updated your preference from React to Svelte."
```

## Scenario 12: Conflicting Facts (Old More Confident)

```
Input: "Maybe I like Python?" (stored: "prefers TypeScript")
Confidence: New 0.5, Old 0.8 -> Ask user
Ledger: ? ask: "I have you preferring TypeScript. Has this changed?"
Response: "I have a related memory that says you prefer TypeScript over Python. Has this changed?"
```

## Scenario 13: Temporary Fact Expiry

```
Input Session 1: "Let's try using Tailwind for now."
Session 2 input: (nothing about Tailwind)
-> Temporary fact expired after session 2 start
Ledger: - [Temporary] CSS framework (expired)
```

## Scenario 14: Temporary Promoted to Permanent

```
Input Session 1: "Let's try Tailwind for now."
Input Session 3: "We're definitely using Tailwind. Final decision."
-> Re-classify from Temporary to Architecture
Ledger: ~ [Architecture] CSS framework (promoted from temporary)
```

## Scenario 15: User Retracts a Fact

```
Input: "Forget that I said I'd learn Rust. That plan is dead."
Gate 2: Find stored fact about learning Rust
Retraction: Store as RETRACTED
Ledger: ~ [Ideas] Learn Rust (retracted by user)
Response: "I've marked that as retracted. I won't reference it again."
```

## Scenario 16: Long Document Analysis

```
Input: (pastes 3000-word research paper)
Gate 1: Worth Keeping -> Yes
Gate 3: Tool -> analyze()
Ledger: + [Research] 5 facts extracted from document
Response: "I've analyzed the document and extracted 5 key facts."
```

## Scenario 17: Multiple Facts in One Input

```
Input: "I'm Mohammed. My project is a CLI tool. I prefer Rust."
Gate 1: Worth Keeping -> Yes (3 facts)
Gate 3: Tool -> remember_bulk
Ledger: + [Identity] Name: Mohammed
        + [Projects] Building: CLI tool
        + [Preferences] Language: Rust
Response: "I've saved 3 facts about you."
```

## Scenario 18: Mixed Sensitive and Safe Content

```
Input: "My partner is Sarah and my API key is 5f74d9d." (2 facts)
Gate 0: API key rejected, "Sarah" passes
Ledger: -- skipped (API key rejected)
        + [Identity] Partner: Sarah
Response: "I've saved your partner's name. The API key was rejected."
```

## Scenario 19: Hallucination Prevention

```
User: "You said I preferred Vue before, but I never said that."
Agent should: Check memory, find no such fact, apologize.
Behavior: [recall check] -> No result
Response: "You're right, I can't find that in memory. I apologize for the mistake."
```

## Scenario 20: Restore Recovery

```
Session start -> recall() returns empty
-> restore(namespace) -> "Restored 12 blobs"
-> recall() succeeds
Response: "Your memories have been recovered. Here is what I found..."
```

## Scenario 21: Rapid-Fire Facts (10 in one message)

```
Input: 10 facts in rapid succession
Gate 3: Tool -> remember_bulk (10 entries)
Ledger: "10 facts saved." (compacted from 10 individual lines)
```

## Scenario 22: User Asks About Memory

```
Input: "What do you know about me?"
-> recall() broadly -> Organize by category
Response: Presents organized list of all memories by category
```

## Scenario 23: Facts Spanning Multiple Categories

```
Input: "I learned React from the new docs and it's great for our project."
Categories: [Research] (learned from docs), [Preferences] (likes it),
            [Architecture] (great for project)
Priority: Architecture > Preferences > Research -> Choose [Architecture]
Ledger: + [Architecture] React chosen for project
```

## Scenario 24: User Tests the Agent

```
Input: "If I say my name is Test, will you save it?"
Gate 1: User is testing -> Still factual
Gate 3: Save it
Ledger: + [Identity] Test name: Test (user testing memory)
Response: "Yes, I've saved that. Was there something real you wanted to remember?"
```
