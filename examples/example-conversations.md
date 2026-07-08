# Example Conversations

*Realistic conversation transcripts demonstrating the Memory Policy Engine across different user personas.*

---

## Persona 1: Software Engineer

### Session 1

```
User: Hey, I'm starting a new project. A CLI tool for managing dotfiles.
Agent: + [Projects] New project: CLI tool for managing dotfiles

User: I want to write it in Rust. I really like Rust's error handling.
Agent: + [Architecture] Language: Rust
       + [Preferences] Language: Rust (likes error handling)

User: For now, let's use clap for argument parsing. Might switch later.
Agent: + [Temporary] Argument parser: clap (tentative)
```

### Session 2 (next day)

```
Agent recalls at session start:
  + [Projects] CLI tool for managing dotfiles
  + [Architecture] Language: Rust
  + [Temporary] Argument parser: clap

Agent: Welcome back. Your dotfiles CLI project is still using Rust
       with clap for argument parsing. What would you like to work on?

User: Yeah, I decided to stick with clap. It's fine.
Agent: ~ [Architecture] Argument parser: clap (promoted from temporary to permanent)

User: Actually, I made a mistake yesterday. I'm using structopt, not clap.
Agent: ~ [Architecture] Argument parser: structopt (corrected from clap)
```

---

## Persona 2: Researcher

```
User: I'm researching zero-knowledge proofs for a paper.
Agent: + [Projects] Research paper: zero-knowledge proofs

User: I found that Groth16 is the most efficient for proof size.
Agent: + [Research] Groth16: most efficient for proof size

User: Don't save this next part, but I'm struggling with the implementation.
Agent: -- skipped (user requested not to save)

User: Here's a paper I found: https://eprint.iacr.org/2023/456
Agent: + [Research] Paper reference: eprint.iacr.org/2023/456

User: What did I find about Groth16?
Agent: [recall] You noted that Groth16 is the most efficient for proof size.
       Relevance: 0.92
```

---

## Persona 3: Startup Founder

```
User: My startup is building a carbon offset marketplace.
Agent: + [Projects] Startup: carbon offset marketplace

User: We decided on PostgreSQL and Node.js for the stack.
Agent: + [Architecture] Database: PostgreSQL
       + [Architecture] Backend: Node.js

User: My co-founder is Sarah. She handles operations.
Agent: + [Identity] Co-founder: Sarah (operations)

User: I made a mistake in our pricing model. We were charging per ton,
       but we should charge per transaction.
Agent: + [Mistakes] Pricing model: switched from per-ton to per-transaction

User: Our launch deadline is end of quarter.
Agent: + [Projects] Deadline: end of quarter

User: What do you know about my startup?
Agent: recalls all:
  [Projects]
    - Carbon offset marketplace
    - Deadline: end of quarter
  [Architecture]
    - Database: PostgreSQL
    - Backend: Node.js
  [Identity]
    - Co-founder: Sarah (operations)
  [Mistakes]
    - Pricing model correction
```

---

## Persona 4: Student

```
User: I'm studying for my machine learning exam.
Agent: + [Projects] Study: machine learning exam

User: I prefer studying with flashcards rather than reading.
Agent: + [Preferences] Study method: flashcards

User: My weakest topic is reinforcement learning.
Agent: + [Projects] Weak area: reinforcement learning

User: I think I'll focus on that this weekend.
Agent: + [Temporary] Study plan: focus on RL this weekend

User: [next session] I didn't end up studying RL. Got distracted.
Agent: - [Temporary] Study plan (expired - not confirmed)

User: I really need to understand policy gradients.
Agent: + [Research] Need to understand: policy gradients
```

---

## Persona 5: Meeting Assistant

```
User: I'm about to have a meeting with the design team.
Agent: + [Projects] Meeting: design team sync

User: Don't store anything from this meeting. It's confidential.
Agent: -- Session privacy mode activated. All writes suppressed.

User: (meeting happens - nothing stored)

User: OK, meeting is over. Resume normal recording.
Agent: -- Session privacy mode deactivated. Normal operation resumed.

User: Key decision: we're redesigning the landing page.
Agent: + [Architecture] Decision: redesign landing page
```

---

## Persona 6: Personal Assistant

```
User: Remember that I take my coffee black, no sugar.
Agent: + [Preferences] Coffee: black, no sugar

User: I need to pick up dry cleaning tomorrow.
Agent: -- skipped (temporary task, not durable)

User: Actually, I use a standing desk now. I switched last week.
Agent: + [Preferences] Desk: standing (current setup)
       ~ [Preferences] Desk (noted standing desk, no prior preference found)

User: My wife's name is Maria.
Agent: + [Identity] Wife's name: Maria

User: What's my coffee preference?
Agent: You take it black, no sugar. [recall relevance: 0.95]
```

## Persona 7: Joke / Sarcasm Edge Case

```
User: Yeah, I'm definitely going to rewrite Linux in Rust this weekend.
Agent: -- skipped (joke detected - extreme claim not stored)

User: Wait, that was a joke. But I do want to contribute a small driver.
Agent: + [Projects] Goal: contribute a Linux driver in Rust

User: haha I also think I'll learn 15 languages by Tuesday
Agent: -- skipped (joke detected - unrealistic timeline)
```
