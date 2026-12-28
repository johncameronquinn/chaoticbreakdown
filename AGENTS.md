# Agent instructions

A D&D campaign repository, written by its DM. Records are Markdown; naming, frontmatter and link rules are in [docs/conventions.md](docs/conventions.md).

## Map

- `World/` — people, places, factions, lore and items of the setting.
- `Table/` — system, house rules and table agreements.
- `Party/` — player characters and shared treasury.
- `Prep/` — next session and adventures; not yet played.
- `Sessions/` — what happened, one file per session played.
- `State/` — current party position, open threads and shop stock.
- `Player/` — spoiler-free material for players.
- `Sources/` — imported originals, unchanged.
- `Foundry/` — VTT exports, derived from the records above.
- `Templates/` — blank records to copy.
- `README.md` — XP totals and ledger.
- `CONTRIBUTING.md` — how outside contributors help.

## Rules

- When records disagree, the higher one wins: DM ruling, session log, canon record, prep, draft. Report the conflict with both paths; the DM settles it.
- Prep and `status: draft` records have not happened and are not true yet. Only the DM makes something canon.
- Unknown is not zero, complete or false. Write "unknown".
- Each fact has one home; link to it from everywhere else.
- The repository is public on purpose and spoilers are welcome in it. Keep them out of `Player/`, and keep credentials, personal details and text you may not redistribute out of every file.
- Change XP only when the DM asks.
- Work on a branch and open a PR; the DM merges.
