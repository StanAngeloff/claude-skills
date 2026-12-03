# Initialize

Read when no `journal.md` exists yet in the project root, or at `docs/journals/<feature>/journal.md` for feature work.

Answer these from what the session already holds (the ticket, the branch, the conversation). Ask the user only what remains:

- What is the project or feature about? One paragraph of business context.
- Which branch and base?
- Which issues, PRs or discussions relate?

Then write the journal with these sections in order.

Session setup names the journal's path, the companion documents and the next task, and nothing else. Never write a working rule into it: how to work lives in the project's standing instructions.

```markdown
# <Project or Feature Name> — Project Journal

**Started:** <YYYY-MM-DD>
**Status:** In progress
**Trigger:** <why this work exists — business context in one sentence>
**Branch:** `<branch-name>`
**Base:** `<base-branch>`
**Related:** <links to issues, PRs, discussions if any>

### Session setup

To resume in a new session:

1. Activate the `/journal` skill and orient from this journal: `<path/to/journal.md>`
2. Companion documents: <paths, or "none yet">
3. Next task: <the one task the next session starts with>

---

## Why this journal exists

<One paragraph: what problem we're solving, why it matters, and why a journal is necessary.>

---

## How We Work Together

The project's standing instructions win over every item here.

1. **Plan together.** Roadmaps, phase plans and directional decisions are discussed with the user first: present the options and trade-offs, then the user decides. Task lists and sequencing inside an agreed plan are not.
2. **Keep a piece moving around a question.** A question stops only the part that depends on its answer. Take the recommended option wherever a later change is cheap, and bring every open question to the next review stop in one list.
3. **Show work one piece at a time.** A piece is one change the user can review in a single read. After each piece, stop: show what changed and name the next piece. Only the user's explicit word to build it all turns a request into one run shown at its end. A step that is irreversible or visible outside the session waits for the user's go either way.
4. **The journal records who settled each call and on what basis.** The user can reopen any of them.
5. **Journal upkeep is pre-authorized.** Refreshing Current State and vacuuming the log happen at natural breakpoints and are announced in one line afterwards.
6. **No writing pipeline touches this file.** No writing-style skill, unslop pass or prose linter ever runs on this journal or its archives.

---

## Ubiquitous Language

| Term | Definition |
| ---- | ---------- |
| ...  | ...        |

---

## Founding Principles

<Non-negotiable rules for this project, numbered, with rationale. Struck and corrected in place. The session log gets an entry explaining why a principle was struck.>

---

## Working Notes

<Practical tips for sessions: local DB access, sandbox workarounds, test commands, environment quirks.>

---

## Current State

<Rewritten in place at every checkpoint — never appended, budget ~150 lines. Closed items are deleted here — their history lives in the Session Log.>

**Standing:** <2-5 present-tense sentences: what is built, what is in review, what is blocked>

**Outstanding:** <numbered list of open items, each with an owner>

**Key patterns:** <only the facts a session must re-read before touching the areas they concern>

**Read further:** <companions and archives, each with a one-line "open when ..." trigger — omit until any exist>

---

## Session Log

<Append-only. New entries go at the bottom. Never edit previous entries — record corrections as new entries.>
```

Where the harness keeps an auto-memory, add the effort's one pointer line to the memory index: its name plus "READ <path-to-journal>".
