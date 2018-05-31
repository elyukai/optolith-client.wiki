## Worksheet Name

CHANTS

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `LITURGY_` prefix.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `check` *data*
- **Type:** `[number, number, number]<&>`
- **Description:** The chant's check attributes. The integers represent the numeric attribute IDs.

### `check` *data*
- **Type:** `[number, number, number]<&>`
- **Description:** The chant's check attributes. The integers represent the numeric attribute IDs.

### `checkMod` *data*
- **Type:** `("SPI" | "TOU")?`
- **Description:** If the check will be modified by Spirit or Toughness, insert `SPI` or `TOU` respectively.

### `ic` *data*
- **Type:** `number`
- **Description:** Improvement cost. See table below.

### `traditions` *data*
- **Type:** `Array<number, &>`
- **Description:** The tradition(s) the chant is available for. The integers represent the tradition IDs; see below.

### `aspects` *data*
- **Type:** `Array<number, &>`
- **Description:** The aspect(s) of the tradition(s) the chant is part of. The integers represent the aspect IDs; see below.

### `effect` *l10n*
- **Type:** `markdown`
- **Description:** The effect description.

### `castingTime` *l10n*
- **Type:** `markdown`
- **Description:** The liturgical/ceremony time.

### `castingTimeShort` *l10n*
- **Type:** `string`
- **Description:** The liturgical/ceremony time on character sheet.

### `kpCost` *l10n*
- **Type:** `string`
- **Description:** The KP cost.

### `kpCostShort` *l10n*
- **Type:** `string`
- **Description:** The KP cost on character sheet.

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
const de_DE = ["Liturgie", "Zeremonie"]
const en_US = ["Liturgical Chant", "Ceremony"]
```

### Traditions Array

```ts
const de_DE = ["Allgemein", "Praioskirche", "Rondrakirche", "Boronkirche", "Hesindekirche", "Phexkirche", "Perainekirche", "Efferdkirche", "Traviakirche", "Firunkirche", "Tsakirche", "Ingerimmkirche", "Rahjakirche", "Namenloser Kult", "Aveskirche", "Ifirnkirche", "Korkirche", "Nanduskirche", "Swafnirkirche"]
const en_US = ["General", "Church of Praios", "Church of Rondra", "Church of Boron", "Church of Hesinde", "Church of Phex", "Church of Peraine"]
```

### Aspects Array

```ts
const de_DE = ["Allgemein", "Antimagie", "Ordnung", "Schild", "Sturm", "Tod", "Traum", "Magie", "Wissen", "Handel", "Schatten", "Heilung", "Landwirtschaft", "Wind", "Wogen", "Freundschaft", "Heim", "Jagd", "Kälte", "Freiheit", "Wandel", "Feuer", "Handwerk", "Ekstase", "Harmonie", "Reise", "Schicksal", "Hilfsbereitschaft", "Natur", "Guter Kampf", "Gutes Gold", "Bildung", "Erkenntnis", "Kraft", "Tapferkeit"]
const en_US = ["General", "Anti-Magic", "Order", "Shield", "Storm", "Death", "Dream", "Magic", "Knowledge", "Commerce", "Shadow", "Healing", "Agriculture"]
```
