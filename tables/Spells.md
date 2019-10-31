## Worksheet Name

SPELLS

## Properties

### `id`

- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `SPELL_` prefix.

### `name` *l10n*

- **Type:** `string`
- **Description:** The full name.

### `check` *univ*

- **Type:** `[number, number, number]<&>`
- **Description:** The spell's check attributes. The integers represent the numeric attribute IDs.

### `checkMod` *univ*

- **Type:** `("SPI" | "TOU" | ["SPI", "TOU"]<,>)?`
- **Description:** If the check will be modified by Spirit or Toughness, insert `SPI` or `TOU` respectively. If the higher is the characteristic to choose, insert an array (`SPI,TOU`).

### `ic` *univ*

- **Type:** `number`
- **Description:** Improvement cost. See table below.

### `traditions` *univ*

- **Type:** `Array<number, &>`
- **Description:** The tradition(s) the spell is available for. The integers represent the tradition ids; see below.

### `subtraditions` *univ*

- **Type:** `Array<number, &>`
- **Description:** The subtradition(s) the spell from given tradition is available for, e.g. Hazaqi.

### `property` *univ*

- **Type:** `number`
- **Description:** The property id; see below.

### `effect` *l10n*

- **Type:** `markdown`
- **Description:** The effect description.

### `castingTime` *l10n*

- **Type:** `markdown`
- **Description:** The casting/ritual time.

### `castingTimeShort` *l10n*

- **Type:** `string`
- **Description:** The casting/ritual time on character sheet.

### `aeCost` *l10n*

- **Type:** `string`
- **Description:** The AE cost.

### `aeCostShort` *l10n*

- **Type:** `string`
- **Description:** The AE cost on character sheet.

### `range` *l10n*

- **Type:** `string`
- **Description:** The range.

### `rangeShort` *l10n*

- **Type:** `string`
- **Description:** The range on character sheet.

### `duration` *l10n*

- **Type:** `string`
- **Description:** The duration.

### `durationShort` *l10n*

- **Type:** `string`
- **Description:** The duration on character sheet.

### `target` *l10n*

- **Type:** `string`
- **Description:** The target category.

### `gr` *univ*

- **Type:** `number`
- **Description:** The group id.

### `prerequisites` *univ*

- **Type:** `Array<"RCP" | RequiresActivatableObject | RequiresIncreasableObject | RequiresPrimaryAttribute | SexRequirement | RaceRequirement | CultureRequirement, &>`
- **Description:** The list of prerequisites. See [Advantages, Disadvantages and Special Abilities](Advantages,-Disadvantages,-Special-Abilties.md) for details (the `prerequisites` column in that table is working exactly the same). **Do not** include the target liturgical chant, this will be handled automatically!

### `src` *l10n*

- **Type:** `Array<occurrence: [bookId: string, firstPage: number, lastPage?: number]<,>, &>`
- **Description:** The source books where you can find the entry. The list items contain the book IDs (from the [Books table](./Books)) and the page (`firstPage`). If an entry spans multiple pages, provide the last page as well.

### `errata` *l10n*

- **Type:** `Array<change: [date: Date, value: string]<?>, &>?`
- **Description:** A list of errata for the entry in the specific language.

## Special ID Tables

### Improvement Costs

id | name
:--- | :---
`1` | A
`2` | B
`3` | C
`4` | D

### Groups

id | en-US | de-DE
:-- | :-- | :--
`1` | Spells | Zaubersprüche
`2` | Rituals | Rituale
`3` | Curses | Flüche
`4` | Elven Magical Songs | Elfenlieder
`5` | &ndash; | Zaubermelodien
`6` | &ndash; | Zaubertänze
`7` | &ndash; | Herrschaftsrituale
`8` | &ndash; | Schelmenzauber
`9` | &ndash; | Animistenkräfte
`10` | &ndash; | Geodenrituale
`11` | &ndash; | Zibiljarituale

### Traditions

id | en-US | de-DE
:-- | :-- | :--
`1` | General | Allgemein
`2` | Guild Mages | Gildenmagier
`3` | Witches | Hexen
`4` | Elves | Elfen
`5` | Druids | Druiden
`6` | &ndash; | Scharlatane
`7` | &ndash; | Zauberbarden
`8` | &ndash; | Zaubertänzer
`9` | &ndash; | Intuitive Zauberer
`10` | &ndash; | Meistertalentierte
`11` | &ndash; | Qabalyamagier
`12` | &ndash; | Kristallomanten
`13` | &ndash; | Geoden
`14` | &ndash; | Alchimisten
`15` | &ndash; | Schelme
`16` | &ndash; | Animisten
`17` | &ndash; | Zibilijas
`18` | &ndash; | Brobim-Geoden

### Spell Properties

id | en-US | de-DE
:-- | :-- | :--
`1` | Anti-Magic | Antimagie
`2` | Demonic | Dämonisch
`3` | Influence | Einfluss
`4` | Elemental | Elementar
`5` | Healing | Heilung
`6` | Clairvoyance | Hellsicht
`7` | Illusion | Illusion
`8` | Spheres | Sphären
`9` | Objekt | Objekt
`10` | Telekinesis | Telekinese
`11` | Transformation | Verwandlung
