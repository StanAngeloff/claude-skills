# Audit

Read when the user asks whether the work is done, what is still open or deferred, or whether anything was dropped. On request only: never run or offer it unprompted.

Verdicts come from the entries, not from Current State. Deferrals are born inside session entries and only summarized in Outstanding, and vacuuming takes old entries out of view.

1. **Read everything:** `journal.md` end to end, every `archive/` file, every companion document, and `git log` since the journal's start date, which catches closures no entry recorded. Large archives can go to parallel subagent readers: at most one reader per archive file, the count stated before launch, each reader barred from starting further agents. Verdicts stay in the main session.
2. **Extract every open loop from the entries:** Deferred subsections, decisions awaiting a call, "waiting on" items and their owners, promised follow-ups, delegations to people or tickets, struck items whose correction implies replacement work.
3. **Verdict each with provenance:**
   - CLOSED: cite the closing entry, commit, PR or ticket.
   - OPEN-ON-LEDGER: present under Outstanding.
   - OPEN-MISSING: open but absent from Outstanding.
   - DELEGATED-NO-LANDING: handed off with no evidence the receiving side has it.
4. **Report the open items, then repair.** Lead with every open item: one line, plus exactly where to act. Quote the originating entry for anything OPEN-MISSING or DELEGATED-NO-LANDING. Items Outstanding lists that are actually closed share one closing sentence. Never give a blanket all-clear. Then fold the confirmed verdicts into Current State as standing maintenance. Anything unprovable stays flagged for the user's call.
