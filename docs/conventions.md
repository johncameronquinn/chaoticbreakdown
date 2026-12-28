# Conventions

Folders answer "what is this?". Status is a field in the file, so a draft NPC becomes canon by a one-word edit and its links keep working.

## Where things go

| You have | It goes in |
| --- | --- |
| An NPC, god or monster of note | `World/People/<Name>.md` |
| A nation, region, settlement, dungeon or site | `World/Places/<Name>.md`, with `parent:` naming the place that contains it |
| An organization | `World/Factions/<Name>.md` |
| Cosmology, history, the calendar | `World/Lore/<Subject>.md` |
| A unique item | `World/Items/<Name>.md` |
| Rules system and setting | `Table/System.md` |
| House rules, safety tools, rulings | `Table/` |
| A player character's story, goals and bonds | `Party/<Name>.md` |
| Shared gold and loot | `Party/Treasury.md` |
| The plan for the next session | `Prep/Next_Session.md`, overwritten each time |
| An adventure or dungeon to run | `Prep/<Adventure>/` |
| What happened at the table | `Sessions/YYYY-MM-DD.md` |
| Where the party is, and the in-world date | `State/Now.md`, the only place either is kept |
| Quests, mysteries, debts, ticking clocks | `State/Threads.md` |
| Shop stock and prices | `State/Shops/<Place>.md` |
| A handout, recap or location guide for players | `Player/Handouts/`, `Player/Recaps/`, `Player/Guides/` |
| An original document or old notes | `Sources/`, unchanged |
| A VTT export | `Foundry/`, noting source record, Foundry and system versions, and whether the import was tested |
| XP | The root [README](../README.md) |

Create a subfolder with its first record. An idea not yet approved goes where it would live if it were, marked `status: draft`.

## After a session

1. Write `Sessions/YYYY-MM-DD.md`: events, choices, loot, XP, and what is unclear.
2. Update `State/`, `Party/Treasury.md`, and the "Now" section of each person, place or faction that changed. Cite the session.
3. Where play established something from a draft, the DM marks it `status: canon`.
4. Leave unused prep in `Prep/`.

Session logs are history: correct one with a dated note, not a silent rewrite. Everything else is edited in place; Git keeps the old version.

## Files

- Names are `Pascal_Snake_Case.md`, stable, with no spaces. Sessions use the real date, plus `_2` for a second session that day.
- Links are relative Markdown links, which work on GitHub and in Obsidian. The committed `.obsidian/app.json` sets this.
- One file per subject. Split a file when it becomes hard to use, not before.
- World records start with frontmatter:

```yaml
---
status: draft        # draft | canon | superseded
sources: []          # session dates, Sources/ files, "DM", or a book and page
---
```

Folder decides the rest: a file in `Prep/` is prep and a file in `Sessions/` is history, so neither needs a status.

## Players

The repository is public so that people and agents can read, critique and contribute. Spoilers are an accepted cost, and readers choose what to open. That choice needs one clear line: `Player/` is spoiler-free, and every other folder may spoil.

Nothing in `Player/` links or refers to a path outside it. Copy the revealed text in; do not link to the DM record.

## Keep out

Credentials, players' personal details, anything you may not redistribute (such as text or scans from licensed books), whole Foundry worlds, and large binaries. Cite them or point to them instead. Check imports and VTT exports for these before committing: Git history keeps what a later commit deletes.

Git is not a backup. Public is not a license either; reuse terms are still undecided.
