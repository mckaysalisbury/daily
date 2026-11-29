# CMF and Set Conventions

Use these conventions when populating entries in minifigs.json.

## Entry Shape
Typical key order used by this repository:
1. id
2. name
3. keywords
4. actor/style/rpg/notes (only when applicable)
5. item or part or gear
6. set
7. dates

## Dates
- New entries should use:

```json
"dates": []
```

- Do not auto-fill dates.

## Names
- Prefer set or sub-set description names, especially for CMF series.
- If a public alias exists, include alias terms in keywords.
- For CMF entries, the sub-set title can describe a package containing more than one character; use the minifigure inventory's base name to determine which
  character the item ID represents.

## Actors
- For media-based characters, use the credited original-language performer; for animated characters, this is usually the original voice actor.
- Add `actor` only when the credit is verified. For non-speaking characters, omit it unless a vocal performer is explicitly credited.
- If a sub-set title includes a companion or accessory but the minifigure item represents one character, record that character's performer, not the companion's.

## Keywords
- Include category terms that match nearby entries (for example "collectible minifigures", "series 29").
- Include obvious object/role tags (for example "witch", "goalkeeper", "robot").
- Add close synonyms when they improve searchability.
- Keep keywords concise and high-signal; avoid overfitting with every possible printed detail.
- Prefer consistency with other entries over maximizing keyword count.

## Source Strategy
For standard sets, use the BrickLink set inventory filtered to minifigures. For CMF sets:
1. Read the character/sub-set rows from the complete random set inventory (`<set-number>-1`).
2. Open each row's sub-set inventory filtered to minifigures; the sub-set code is not the minifigure ID.
3. Optionally verify the resulting minifigure ID and catalog base name on its BrickLink item page.
4. Never infer IDs from a sequence or from the sub-set code. If BrickLink withholds the needed page, do not bypass the challenge; ask for the missing inventory
   data or permission to use another source.

## Safety
- Preserve unrelated records.
- Avoid bulk formatting changes.
- Validate syntax after edits.
