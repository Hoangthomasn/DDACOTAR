# Merge Rules

These rules apply before any branch is pushed or merged into `main`.

## Authority Split

- Jade has final authority on canon ACOTAR content.
- Canon content includes book-grounded settings, characters, locations, lore, relationships, history, courts, factions, and other details supported by the books.
- Thomas has final authority on D&D adaptation content.
- D&D adaptation content includes custom NPCs, creatures, encounters, mechanics, campaign structure, non-canon side plots, and original material added to make the setting playable.

## Priority Rules

- If a change affects canon accuracy, Jade's review takes priority.
- If a change affects D&D design outside canon source material, Thomas's review takes priority.
- AI-assisted edits should preserve canon material unless Jade has approved a change to it.

## Before Pushing To Main

- Review branch changes for canon conflicts first.
- If there is no conflict, the branch can be merged normally.
- If there is a conflict about canon, lore, character details, locations, or other book-supported material, do not silently choose one version.
- Put the file or a copy of the disputed file into `NEEDS REVIEW/` so Jade and Thomas can compare versions and decide what stays.
- Keep enough context in `NEEDS REVIEW/` to show what is under dispute.

## AI Review Instruction

- Before preparing a push to `main`, AI review should check these rules.
- If a conflict is found and ownership is unclear, route the file to `NEEDS REVIEW/` instead of resolving it automatically.
- Do not overwrite canon-facing content based only on Thomas-authored D&D expansion.
