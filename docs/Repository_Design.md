# Repository design

## Ownership boundaries

| Domain | Authoritative home |
| --- | --- |
| Durable setting facts and rules | Canon/ |
| Unplayed encounters, read-aloud and adventure mechanics | Adventures/ |
| Latest mutable values, objectives and inventories | Campaign_State/ |
| What actually happened in play | Session_Logs/ |
| Original imported reference documents | Sources/ |
| Unapproved concepts | Development/ |
| Player-safe publication copies | Player_Handouts/ |
| VTT-specific serialized data | Foundry/ |

Indexes are navigation. Player copies and Foundry exports are derivative: revise them when their authoritative records change. Player handouts must not link into DM-only paths.

## File conventions

- Stable, descriptive Pascal_Snake_Case.md entity filenames; avoid spaces and case-only renames. Preserve existing top-level directory names. Use ordinary relative Markdown links.
- One file per coherent subject initially; split when size or workflow warrants it. Do not create records just to fill the hierarchy.
- Populated records identify status (approved, prepared, draft, superseded, or recorded), audience (DM or player), and source references. Use a short Markdown header or consistent YAML front matter. Record dates when relevant; distinguish real session dates from in-world dates.
- Prefer one stable path per record. Update affected links if a path changes. Obsidian can open the repository as a vault without application-specific Markdown.

## Change workflow

1. Read the index and applicable records; identify evidence and conflicts.
2. Distinguish canon changes, prepared material, events and mutable state.
3. Append a dated session log when recording play; update the relevant state and approved references in the same PR.
4. Identify uncertain purchases, payments, dates or source conflicts rather than filling gaps.
5. Review for broken links, duplication, unintended canon changes, spoiler leakage and scope.

History is append-oriented: correct errors transparently rather than silently rewriting events. Current state is updated in place. A pre-session inventory is not necessarily current stock after purchases.

## Public access, contribution and storage

Public visibility is an intentional design choice: open access makes it easier for people and agents to inspect, critique and contribute to the campaign. Spoilers are an accepted tradeoff. DM-only labels and player-safe handouts help readers choose what to read; they are not access control. Public participation does not confer authority to change canon; see [contribution guidelines](../CONTRIBUTING.md).

Git provides history and review, not a substitute for backup. Keep a local clone or separate backup. Large assets and material not authorized for redistribution belong in separately controlled storage, with pointers where appropriate. Do not commit credentials, private personal information, or third-party material without appropriate redistribution rights. Review original imports and VTT exports for those issues before publication. A public repository does not by itself grant an open-source or open-content license; licensing remains a separate decision.

## Deferred decisions

No lore migration, live state, XP restructuring, Foundry automation, validation CI, binary assets or publication pipeline is included. Add tooling after actual content establishes a need.
