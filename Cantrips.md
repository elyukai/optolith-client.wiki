## Worksheet Name

CANTRIPS

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `CANTRIP_` prefix.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `traditions` *data*
- **Type:** `Array<number, &>`
- **Description:** The tradition(s) the cantrip is available for. The numbers represent the numeric tradition IDs; see below.

### `properties` *data*
- **Type:** `Array<number, &>`
- **Description:** The cantrip's property ID; see below.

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

## Special ID Tables

### Traditions Array

```ts
const de_DE = ["Allgemein", "Gildenmagier", "Hexen", "Elfen", "Druiden", "Scharlatane", "Zauberbarden", "Zaubertänzer", "Intuitive Zauberer", "Meistertalentierte", "Qabalyamagier", "Kristallomanten", "Geoden", "Alchimisten", "Schelme"]
const en_US = ["General", "Guild Mages", "Witches", "Elves", "Druids"]
```

### Cantrip Properties Array

```ts
const de_DE = ["Antimagie", "Dämonisch", "Einfluss", "Elementar", "Heilung", "Hellsicht", "Illusion", "Sphären", "Objekt", "Telekinese", "Verwandlung"]
const en_US = ["Anti-Magic", "Demonic", "Influence", "Elemental", "Healing", "Clairvoyance", "Illusion", "Spheres", "Object", "Telekinesis", "Transformation"]
```
