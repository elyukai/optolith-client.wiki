## Worksheet Name

BLESSINGS

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `BLESSING_` prefix.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `traditions` *data*
- **Type:** `Array<number, ,>`
- **Description:** The tradition(s) the blessing is available for. The numbers represent the numeric tradition IDs; see below.

<!-- ### `aspects` *data*
- **Type:** `Array<number, &>`
- **Description:** The aspect(s) of the tradition(s) the chant is part of. The numbers represent the aspect IDs; see below. -->

### `effect` *l10n*
- **Type:** `markdown`
- **Description:** The effect description.

### `range` *l10n*
- **Type:** `string`
- **Description:** The range.

### `duration` *l10n*
- **Type:** `string`
- **Description:** The duration.

### `target` *l10n*
- **Type:** `string`
- **Description:** The target category.

### `src` *l10n*
- **Type:** `Array<occurrence: [bookId: string, firstPage: number, lastPage?: number]<,>, &>`
- **Description:** The source books where you can find the entry. The list items contain the book IDs (from the [Books table](./Books)) and the page (`firstPage`). If an entry spans multiple pages, provide the last page as well.

<!-- ### `prerequisites` *data*
- **Type:** `Array<"RCP" | RequiresActivatableObject | RequiresIncreasableObject | RequiresPrimaryAttribute | SexRequirement | RaceRequirement | CultureRequirement, &>`
- **Description:** The list of prerequisites. See [Advantages, Disadvantages and Special Abilities](Advantages,-Disadvantages,-Special-Abilties.md) for details (the `prerequisites` column in that table is working exactly the same). -->

## Special ID Tables

### Traditions Array

```ts
const de_DE = ["Allgemein", "Praioskirche", "Rondrakirche", "Boronkirche", "Hesindekirche", "Phexkirche", "Perainekirche", "Efferdkirche", "Traviakirche", "Firunkirche", "Tsakirche", "Ingerimmkirche", "Rahjakirche", "Namenloser Kult", "Aveskirche", "Ifirnkirche", "Korkirche", "Nanduskirche", "Swafnirkirche"]
const en_US = ["General", "Church of Praios", "Church of Rondra", "Church of Boron", "Church of Hesinde", "Church of Phex", "Church of Peraine"]
```

<!-- ### Aspects Array

```ts
const de_DE = ["Allgemein", "Antimagie", "Ordnung", "Schild", "Sturm", "Tod", "Traum", "Magie", "Wissen", "Handel", "Schatten", "Heilung", "Landwirtschaft", "Wind", "Wogen", "Freundschaft", "Heim", "Jagd", "Kälte", "Freiheit", "Wandel", "Feuer", "Handwerk", "Ekstase", "Harmonie", "Reise", "Schicksal", "Hilfsbereitschaft", "Natur", "Guter Kampf", "Gutes Gold", "Bildung", "Erkenntnis", "Kraft", "Tapferkeit"]
const en_US = ["General", "Anti-Magic", "Order", "Shield", "Storm", "Death", "Dream", "Magic", "Knowledge", "Commerce", "Shadow", "Healing", "Agriculture"]
``` -->
