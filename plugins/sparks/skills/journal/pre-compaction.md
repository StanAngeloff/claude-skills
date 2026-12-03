# Pre-Compaction

Read when context is running low mid-session and compaction is next.

**First bring the journal up to date.** Checkpoint any work, decision or discovery not yet written: anything not in the journal is lost.

Compaction is not a session boundary. The resumed conversation continues the same Session N and its checkpoint numbering, and "(closing)" stays reserved for a true end of session.

Then generate **two ephemeral prompts** for the user. Both name tasks, paths and facts, never a working rule.

**Prompt 1 — for `/compact`.** Based on what comes next: the agreed plan, the next Outstanding item or what the user has indicated.

```
Preserve context for continuing <next task description>. Key items:
- Current branch: <branch>, base: <base>
- Journal location: <path/to/journal.md>
- Last completed: <what was just finished>
- Next task: <what to pick up>
- Critical context: <any non-obvious state, key patterns, or gotchas that would be expensive to re-derive>
Discard: <side quests, exploration tangents, dead ends already captured in the journal>
```

**Prompt 2 — for resumption after compaction.** Detailed enough that the session continues without re-asking questions.

```
New session on <branch> (base: <base-branch>). You have no prior context.
Read canonical sources first, then we work.

STEP 0 — ORIENTATION READS (in order):
1. `<path/to/journal.md>`: read it end to end, in order.
2. `git log --oneline -15` on current branch.
3. <if other linked docs:> list them with what to focus on.

CURRENT BRANCH STATE (for orientation, not as source of truth):
- Branch: <branch-name> (N commits ahead of <base>)
- HEAD: <short sha + message>
- Recent work: <1-2 sentence summary>
- HANDS OFF: <items the user is handling separately, if any>

REFOCUS DIRECTIVE: <if applicable — why a fresh start was needed, e.g., "drifted into side quests, return to Step N">

KEY PATTERN: <if applicable — critical architectural knowledge that must be re-read before touching certain areas>

FIRST TASK: <the one task to pick up, with its paths>
```
