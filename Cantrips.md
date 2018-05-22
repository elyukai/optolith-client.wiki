## Worksheet Name

CANTRIPS

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `CANTRIP_` prefix.

name | occ | description
:--- | :--- | :---
`id` | all | An increasing integer. The respective string ID will have the `CANTRIP_` prefix.
`name` | l10n | The full name.
`trad` | data | The tradition(s) the cantrip is available for. An array of integers, separated by `&`. The integers represent the tradition IDs; see below.
`merk` | data | The cantrip property ID; see below.
`req` | data | The list of requirements. See [Advantages, Disadvantages and Special Abilities](activatables.md) for details (the `req` column in that table is working exactly the same).
`effect` | l10n | The effect description. A Markdown string.
`range` | l10n | The range. A string.
`duration` | l10n | The duration. A string.
`target` | l10n | The target category. A string.
`src` | all | The source books where you can find the entry. In the data table this field contains the book IDs (from the [Books table](./books.md)), in a l10n table this field contains the page numbers of the books specified in the data table. In both tables the entries are separated by `&` and follow chronological release order.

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
