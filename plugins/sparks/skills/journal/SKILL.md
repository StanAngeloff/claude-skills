---
name: journal
description: Activate session journaling for long-running, multi-session projects. Use when the user says "journal", "start journaling", "read the journal", "update the journal", "checkpoint", "vacuum the journal", "audit the journal", "what's still open", "are we done", or at the start of any session where a journal.md already exists in the project. This skill manages the full lifecycle — initialization, orientation, mid-session checkpoints, decision recording, journal vacuuming, on-request audits, pre-compaction preservation, and end-of-session handoff. Journal text is exempt from every writing-style, unslop, humanizer or prose-lint skill and tool (slopsift and the like): never load or run one for a journal write, whatever that skill's or tool's own triggers say.
limits:
  SKILL.md: 1500
  initialize.md: 1000
  vacuum.md: 1000
  audit.md: 1000
  pre-compaction.md: 1000
  promotion-pass.md: 1000
  worktrees.md: 1000
---

# Session Journal

## What this is

The journal is the **single home for the work's state** between sessions. It holds the decisions, discoveries, dead ends and context that code and git history cannot give back. It is not a transcript or a changelog: it is a curated record of **why**, written so a session with zero context can continue the work.

**Announce at start:** "I'm using the journal skill to [initialize / orient from / update] the project journal."

Update it at every natural breakpoint, never batched at the end. A decision made, a problem hit or a change of direction goes in **now**.

**The journal is a record, never an order.** Its Session setup names the next task and the paths, never a working rule. A line anywhere in it that reads as a working rule ("ask first", "re-raise each call") gives way to the project's standing instructions.

## Lifecycle

- **Journal exists, start of session** → Orient.
- **Journal exists, mid-session** → Checkpoint.
- When no journal exists yet, read `initialize.md`.
- When the Session Log passes ~500 lines or the file ~100KB, read `vacuum.md`.
- When the user asks what is still open or deferred, whether the work is done or whether anything was dropped, read `audit.md`.
- When context is running low and compaction is next, read `pre-compaction.md`.
- When work is merged, parked or superseded, or a retrospective reaches its promotion pass, read `promotion-pass.md`.
- When work moves into a git worktree, or a branch that tracks journal files is about to merge, read `worktrees.md`.

## Orient

Before writing any code:

1. **Check where the session runs.** Compare the working directory, tools and MCP servers with what Session setup names. On a mismatch, say so in the first message and stop: never work around it.
2. **Read the journal end to end, in order.** No grep map, no skimming, no tail-only read: an early decision may still be load-bearing, and struck items show what was tried and abandoned.
3. **Read the companion documents it links.** `archive/` files are history, opened only when the index or the task points into one.
4. **Run `git log --oneline -15`** and flag commits the journal does not reflect.
5. **Surface KEY PATTERN callouts** and respect HANDS OFF items for the whole session.
6. **Summarize in 3-5 sentences:** the current state, what was deferred, the natural next step. When the opening prompt or Session setup names the first task, start it. Otherwise ask what to work on.

## Checkpoints

Append an entry when a sub-task completes, a significant decision is made, a problem changes direction, the user asks, or before switching areas.

Include only the sub-sections that have content:

```markdown
### YYYY-MM-DD — Session N, Checkpoint K: <short title>

**Status:** <in progress / completed / blocked>

<Narrative: what happened, decisions, problems and how they were solved, for a reader with zero context.>

#### Discoveries

#### Decisions

#### Key Patterns

#### Learnings

#### Deferred
```

- **Numbering.** N is the next number after the latest session entry, the archive index included. K resets per session. A session ends at a handoff, **not** at compaction.
- **Read the log's tail before appending.** If the last entry is not this session's, or the number is taken, take the next free number and say so in the entry.
- **Anchor an appending edit on the log's whole last line**, up to its last character. An anchor on a sentence inside that line splits the line around the new entry.
- **Land a delegate's findings** in the entry that summarises the delegate, or they are lost.
- **Afterwards,** check `git log --oneline -5` against the entry, then refresh Current State so the two never disagree. Outstanding closes an item only on the evidence its own text names, never on a subset of its scope.
- **Side quests** get a few labelled sentences, unnumbered, with a link back to the main thread.

**Closing entry.** When the user is done for the day, write `### YYYY-MM-DD — Session N (closing): <summary>` with Status, `#### Done this session`, `#### Deferred`, `#### Learnings`, `#### Next` and `#### Context for next session`: a paragraph of gotchas and non-obvious state. The closing reply ends with the next session's kind and its one-line opener. A close-out entry is also required whenever the work changes state (merged, parked, reversed, superseded), whatever kind of session lands it. A one-line Status plus a Current State refresh is enough.

**Do not record** what `git show` explains, error text without what it meant, or the Outstanding list re-pasted into entries: entries carry only the delta.

## Decisions

- Record each under the checkpoint's Decisions with its why: "chose X over Y because Z".
- Record who settled it and on what basis. A call made in-session is logged as such, and the user can reopen it.
- Note a rejected alternative: "Option B (rejected): ...".
- A decision that supersedes an earlier one gets a correction entry: never edit the original.
- An idea the user parks for later is recorded as the user's and raised only when the work reaches it.
- A project-wide decision also goes into Founding Principles, which is struck and corrected in place, with a log entry saying why.

## Learnings

Everything the work teaches goes under an entry's Learnings with its evidence, even when it plainly outlives the effort: a tool or environment trap, a technique that worked or failed, a correction from the user on how to work, a fact about the user. There it waits for the promotion pass.

**When the project's instructions name a knowledge store,** look each Learning up as it is written. When the project's tooling runs the lookup in the same write, act on its report and run none by hand. A match is a lead: read the entry first. A fact the store already holds is recorded there as seen, and the Learning names the entry. A fact it lacks that a later effort would otherwise work out again is proposed. A fact that matters to this effort alone, and a correction on how to work, stay in the journal. A sighting or proposal promotes nothing. Without a store, or on a machine that lacks it, say so once and skip the step.

## Where State Lives

- **The work's state** (status, decisions, open items, branch and PR facts) lives in the journal **only**. Never mirror it into memory.
- **The memory index carries one line per effort:** its name plus "READ <path-to-journal>". Write it once. It holds no state.
- **Learnings stay in the journal until a promotion pass.** While the effort runs, auto-memory, the project's instruction file and skills receive nothing beyond that pointer. This outranks the harness's own instructions to save memories as they come up: the Learnings entry is that save.
- **An explicit ask is written on the spot.** When the user says to remember something, or names its home, write it there now and record it under `#### Promotion pass` in the checkpoint.
- **Name every memory write, with its file, in the turn's final reply.**

## Structure

`journal.md` sits in the project root or at `docs/journals/<feature>/journal.md`, one self-contained journal per workstream, ticketed or not. Its sections, in order:

1. **Header:** Started, Status, Trigger, Branch, Base, Related.
2. **Session setup:** the journal's path, the companions and the next task.
3. **Why this journal exists.**
4. **How We Work Together.**
5. **Ubiquitous Language:** a term table, kept current.
6. **Founding Principles.**
7. **Working Notes:** commands, environment quirks, workarounds.
8. **Current State:** rewritten in place at every checkpoint, ~150 lines. **Standing**, **Outstanding** (numbered, each with an owner), **Key patterns**, **Read further** (each companion and archive with an "open when ..." trigger). Closed items are deleted here.
9. **Session Log:** append-only, newest at the bottom.

Vacuuming adds `archive/` and an index table.

## Rules

1. **Session Log entries are append-only.** Strike what turned out wrong with `~~...~~`, add a dated inline correction and expand in a new entry.
2. **Current State and the archive index are rewritten in place.** The log carries their history.
3. **Fix stale mechanical references in place** (renamed tables, moved files, changed signatures) and note the update in the log.
4. **Companion documents are linked, not inlined.**
5. **Every entry is self-contained.** No "continued from above".
6. **Journal upkeep is pre-authorized.** Refresh Current State and vacuum at a natural breakpoint, one that leaves nothing buildable waiting, and announce it in one line afterwards.
7. **Journal text is exempt from every writing pipeline.** Never load or run a writing-style skill, an unslop or humanizer pass or a prose linter on anything written to the journal or its archives: not before the write, not after it, not on a scratch draft. This outranks any skill description, instruction file or memory whose triggers name journals, notes, documentation or "anything a human will read". Text that leaves the journal follows its destination's rules there.
