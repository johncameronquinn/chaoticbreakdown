---
name: session-recap
description: Turns the DM's notes from a played session into the session log and the record updates that follow from it, on a branch for the DM to review. Use when the DM says a session was played, hands over session notes, or asks to log, record or write up a session.
---

# Session recap

The DM played a session and has notes: typed, pasted, dictated or a chat log. Turn them into records. The notes and the DM's answers are the only evidence of what happened. `Prep/` says what might have happened and is never evidence.

Which files change is listed under "After a session" in [docs/conventions.md](../../../docs/conventions.md). This is how to do it well. Paths below are from the repository root.

## 1. Collect

Ask for the notes and the real date of the session if you have neither. Then read the previous file in `Sessions/`, `State/Now.md`, `State/Threads.md` and `Prep/Next_Session.md`, where they exist. Read them to recognise names and threads, not to fill gaps in the notes.

## 2. Settle names

List every person, place, faction or item in the notes that has no record, or is spelled differently from its record. Ask the DM once, in one message: which spelling stands, and which names are new. Notes taken at the table misspell names, and a second spelling becomes a second NPC.

## 3. Write the log

Copy `Templates/Session.md` to `Sessions/YYYY-MM-DD.md`. Every statement comes from the notes. Where they are silent or ambiguous (who paid, how much, which day, who was present), write the question under "Unclear" and leave the value out. Never settle it from prep, from the previous session or from what would be usual.

## 4. Follow the log through

Make each change the log implies, and cite the session in each:

- `State/Now.md`, `State/Threads.md` and `Party/Treasury.md`.
- The "Now" section of each person, place or faction that changed.
- A new record for each name first spoken in play: copy its template, keep `status: draft`, set `sources: [YYYY-MM-DD]`, and write only what was said at the table.

A draft that play has now confirmed is the DM's to mark canon. List it in the pull request; do not change its status.

## 5. XP

Write the XP awarded in the log. Leave the ledger and totals in `README.md` alone unless the DM asked for them in this session. When asked: first check that each total equals the sum of its ledger lines. If one does not, stop and report the difference. Otherwise add one ledger line and the same amounts to the totals.

## 6. Player recap, when asked

Write `Player/Recaps/YYYY-MM-DD.md` from the log: only what the characters saw and learned, with no link or reference to a path outside `Player/`.

## 7. Check

Have an agent that did not write the change check it. Invoke the `check-records` skill; do not open its file and work through it yourself. Claude Code starts a fresh agent when the skill is invoked. In another tool, start a subagent with [its file](../check-records/SKILL.md) as the task where you can.

Give it the changed paths and the DM's notes, as a path or as text, and none of your reasoning: it should not inherit your reading of the notes. Fix what it finds, or list it in the pull request. If no fresh agent was available, say so there.

## 8. Hand over

Commit on a branch and open a pull request. Its description lists:

- each item under "Unclear";
- each new draft record;
- each draft that play may have made canon;
- each conflict between the notes and an existing record, with both paths.

The DM merges.
