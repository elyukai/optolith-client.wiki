## Worksheet Name

BLESSINGS

## Properties

name | occ | description
:--- | :--- | :---
`id` | all | An increasing integer. The respective string ID will have the `BLESSING_` prefix.
`name` | all | The full name.
`trad` | data | The tradition(s) the chant is available for. An array of integers, separated by `&`. The integers represent the tradition IDs; see below.
`aspc` | data | The aspect(s) of the tradition(s) the chant is part of. An array of integers, separated by `&`. The integers represent the aspect IDs; see below.
`req` | data | The list of requirements. See [Advantages, Disadvantages and Special Abilities](activatables.md) for details (the `req` column in that table is working exactly the same).
`effect` | l10n | The effect description. A Markdown string.
`range` | l10n | The range. A string.
`duration` | l10n | The duration. A string.
`target` | l10n | The target category. A string.
`src` | data | The source books where you can find the entry. In the data table this field contains the book IDs (from the [Books table](./books.md)), in a l10n table this field contains the page numbers of the books specified in the data table. In both tables the entries are separated by `&` and follow chronological release order.

## Special ID Tables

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
