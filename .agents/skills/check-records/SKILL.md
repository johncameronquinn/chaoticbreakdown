---
name: check-records
description: Independent, read-only check of campaign records before they merge. Finds spoilers and outward links in Player/, statements with no source, contradictions between records, prep recorded as history, wrong status, broken links and material that must stay out. Use before opening a pull request that changes records, when reviewing one, or when asked to check continuity or check Player/ for spoilers.
context: fork
agent: general-purpose
background: false
disallowed-tools: Edit, Write, NotebookEdit
---

# Check records

Check campaign records that you did not write. Report what you find and change nothing: no edits, no commits, no comments posted.

This check is worth most from an agent that has not seen the author's reasoning. If you wrote any part of what you are checking, or saw it being written, say so on the first line of the report.

## Scope

Check what you were given: paths, a branch, a pull request, or source notes to compare against. Given nothing, check every file that differs from the default branch, plus uncommitted changes, plus all of `Player/`.

Read `AGENTS.md` and `docs/conventions.md` first. They define the order of authority, where each record lives and what `status` means. Then read each file in scope whole, and every record it cites.

## Checks

1. **Spoilers in `Player/`.** A file there links or refers to a path outside `Player/`. A file there states something no session log shows the characters learning, or something that appears only under "Secrets" or in `Prep/`.
2. **No source.** A statement in `Sessions/`, `State/`, `Party/` or a `status: canon` record has no source, or cites a session that does not say it. Background from Pathfinder 1e lore counts as sourced when it names its book. With the DM's notes in scope, a session log states something the notes do not, or states it more firmly than they do.
3. **Contradictions.** Two records disagree. Name both paths and which ranks higher. Do not choose a winner.
4. **Prep as history.** A session log or a state file records something found only in `Prep/`.
5. **Guessed values.** A number, date, name or payer that its source leaves open has been filled in instead of written as unknown.
6. **Status.** A new record is not `status: draft`. A status changed to `canon` with no DM instruction named in the change.
7. **Links and paths.** A relative link does not resolve. A file sits somewhere `docs/conventions.md` does not put it, or is named against its rules.
8. **Keep out.** Credentials, a real person's details, or long passages of published rules or adventure text.
9. **Wrong system.** Pathfinder mechanics given as 5e rules, or lore from a D&D setting or Pathfinder 2e given as this world's.
10. **XP.** Where `README.md` is in scope: a total does not equal the sum of its ledger lines, or XP changed with no DM request named in the change.

## Report

Three lists, in this order, and nothing else:

- **Findings**, most serious first: `path:line`, what is wrong, and the evidence with its own `path:line`. Mark a finding you are unsure of as unsure, and still list it.
- **Could not check**, with the reason: a source you were not given, or a file you could not read.
- **Checked and clean**: the check numbers that found nothing.
