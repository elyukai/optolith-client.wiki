## Worksheet Name

SPELLS

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `SPELL_` prefix.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `check` *data*
- **Type:** `[number, number, number]<&>`
- **Description:** The spell's check attributes. The integers represent the numeric attribute IDs.

### `checkMod` *data*
- **Type:** `("SPI" | "TOU" | ["SPI", "TOU"]<,>)?`
- **Description:** If the check will be modified by Spirit or Toughness, insert `SPI` or `TOU` respectively. If the higher is the characteristic to choose, insert an array (`SPI,TOU`).

### `ic` *data*
- **Type:** `number`
- **Description:** Improvement cost. See table below.

### `traditions` *data*
- **Type:** `Array<number, &>`
- **Description:** The tradition(s) the spell is available for. The integers represent the tradition ids; see below.

### `subtraditions` *data*
- **Type:** `Array<number, &>`
- **Description:** The subtradition(s) the spell from given tradition is available for, e.g. Hazaqi.

### `property` *data*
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

### `gr` *data*
- **Type:** `number`
- **Description:** The group id.

### `prerequisites` *data*
- **Type:** `Array<"RCP" | RequiresActivatableObject | RequiresIncreasableObject | RequiresPrimaryAttribute | SexRequirement | RaceRequirement | CultureRequirement, &>`
- **Description:** The list of prerequisites. See [Advantages, Disadvantages and Special Abilities](Advantages,-Disadvantages,-Special-Abilties.md) for details (the `prerequisites` column in that table is working exactly the same). **Do not** include the target liturgical chant, this will be handled automatically!

### `src` *l10n*
- **Type:** `Array<occurrence: [bookId: string, firstPage: number, lastPage?: number]<,>, &>`
- **Description:** The source books where you can find the entry. The list items contain the book IDs (from the [Books table](./Books)) and the page (`firstPage`). If an entry spans multiple pages, provide the last page as well.

## Special ID Tables

### Improvement Costs

id | name
:--- | :---
`1` | A
`2` | B
`3` | C
`4` | D

### Groups Array

```ts
const de_DE = ["Spruch", "Ritual", "Fluch", "Lied"]
const en_US = ["Spell", "Ritual", "Curse", "Song"]
```

### Traditions Array

```ts
const de_DE = ["Allgemein", "Gildenmagier", "Hexen", "Elfen", "Druiden", "Scharlatane", "Zauberbarden", "Zaubertänzer", "Intuitive Zauberer", "Meistertalentierte", "Qabalyamagier", "Kristallomanten", "Geoden", "Alchimisten", "Schelme"]
const en_US = ["General", "Guild Mages", "Witches", "Elves", "Druids"]
```

### Spell Properties Array

```ts
const de_DE = ["Antimagie", "Dämonisch", "Einfluss", "Elementar", "Heilung", "Hellsicht", "Illusion", "Sphären", "Objekt", "Telekinese", "Verwandlung"]
const en_US = ["Anti-Magic", "Demonic", "Influence", "Elemental", "Healing", "Clairvoyance", "Illusion", "Spheres", "Objekt", "Telekinesis", "Transformation"]
```
