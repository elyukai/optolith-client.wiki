## Worksheet Name

BLESSINGS

## Properties

### `id`

- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `BLESSING_` prefix.

### `name` *l10n*

- **Type:** `string`
- **Description:** The full name.

### `traditions` *univ*

- **Type:** `Array<number, ,>`
- **Description:** The tradition(s) the blessing is available for. The numbers represent the numeric tradition IDs; see below.

<!-- ### `aspects` *univ*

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

### `errata` *l10n*

- **Type:** `Array<change: [date: Date, value: string]<?>, &>?`
- **Description:** A list of errata for the entry in the specific language.

<!-- ### `prerequisites` *univ*
- **Type:** `Array<"RCP" | RequiresActivatableObject | RequiresIncreasableObject | RequiresPrimaryAttribute | SexRequirement | RaceRequirement | CultureRequirement, &>`
- **Description:** The list of prerequisites. See [Advantages, Disadvantages and Special Abilities](Advantages,-Disadvantages,-Special-Abilties.md) for details (the `prerequisites` column in that table is working exactly the same). -->

## Special ID Tables

### Traditions

id | en-US | de-DE
:-- | :-- | :--
`1` | General | Allgemein
`2` | Church of Praios | Praioskirche
`3` | Church of Rondra | Rondrakirche
`4` | Church of Boron | Boronkirche
`5` | Church of Hesinde | Hesindekirche
`6` | Church of Phex | Phexkirche
`7` | Church of Peraine | Perainekirche
`8` | &ndash; | Efferdkirche
`9` | &ndash; | Traviakirche
`10` | &ndash; | Firunkirche
`11` | &ndash; | Tsakirche
`12` | &ndash; | Ingerimmkirche
`13` | &ndash; | Rahjakirche
`14` | &ndash; | Namenloser Kult
`15` | &ndash; | Aveskirche
`16` | &ndash; | Ifirnkirche
`17` | &ndash; | Korkirche
`18` | &ndash; | Nanduskirche
`19` | &ndash; | Swafnirkirche
`20` | &ndash; | Numinorukult

<!-- ### Aspects Array

```ts
const de_DE = ["Allgemein", "Antimagie", "Ordnung", "Schild", "Sturm", "Tod", "Traum", "Magie", "Wissen", "Handel", "Schatten", "Heilung", "Landwirtschaft", "Wind", "Wogen", "Freundschaft", "Heim", "Jagd", "Kälte", "Freiheit", "Wandel", "Feuer", "Handwerk", "Ekstase", "Harmonie", "Reise", "Schicksal", "Hilfsbereitschaft", "Natur", "Guter Kampf", "Gutes Gold", "Bildung", "Erkenntnis", "Kraft", "Tapferkeit"]
const en_US = ["General", "Anti-Magic", "Order", "Shield", "Storm", "Death", "Dream", "Magic", "Knowledge", "Commerce", "Shadow", "Healing", "Agriculture"]
``` -->
