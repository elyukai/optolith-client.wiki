## Worksheet Name

CHANTS

## Properties

### `id`

- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `LITURGY_` prefix.

### `name` *l10n*

- **Type:** `string`
- **Description:** The full name.

### `nameShort` *l10n*

- **Type:** `string?`
- **Description:** A shorter variant of the full name. Used on character sheet if the full name does not fit into the table cell.

### `check` *univ*

- **Type:** `[number, number, number]<&>`
- **Description:** The chant's check attributes. The integers represent the numeric attribute IDs.

### `checkMod` *univ*

- **Type:** `("SPI" | "TOU")?`
- **Description:** If the check will be modified by Spirit or Toughness, insert `SPI` or `TOU` respectively.

### `ic` *univ*

- **Type:** `number`
- **Description:** Improvement cost. See table below.

### `traditions` *univ*

- **Type:** `Array<number, &>`
- **Description:** The tradition(s) the chant is available for. The integers represent the tradition IDs; see below.

### `aspects` *univ*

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

### `gr` *univ*

- **Type:** `number`
- **Description:** The group id.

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
`1` | Liturgical Chant | Liturgie
`2` | Ceremony | Zeremonie

### Traditions Array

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
`21` | &ndash; | Levthankult

### Aspects

id | tradition | en-US | de-DE
:-- | :-- | :-- | :--
`1` | `1` | General | Allgemein
`2` | `2` | Anti-Magic | Antimagie
`3` | `2` | Order | Ordnung
`4` | `3` | Shield | Schild
`5` | `3` | Storm | Sturm
`6` | `4` | Death | Tod
`7` | `4` | Dream | Traum
`8` | `5` | Magic | Magie
`9` | `5` | Knowledge | Wissen
`10` | `6` | Commerce | Handel
`11` | `6` | Shadow | Schatten
`12` | `7` | Healing | Heilung
`13` | `7` | Agriculture | Landwirtschaft
`14` | `8` | &ndash; | Wind
`15` | `8` | &ndash; | Wogen
`16` | `9` | &ndash; | Freundschaft
`17` | `9` | &ndash; | Heim
`18` | `10` | &ndash; | Jagd
`19` | `10` | &ndash; | Kälte
`20` | `11` | &ndash; | Freiheit
`21` | `11` | &ndash; | Wandel
`22` | `12` | &ndash; | Feuer
`23` | `12` | &ndash; | Handwerk
`24` | `13` | &ndash; | Ekstase
`25` | `13` | &ndash; | Harmonie
`26` | `15` | &ndash; | Reise
`27` | `15` | &ndash; | Schicksal
`28` | `16` | &ndash; | Hilfsbereitschaft
`29` | `16` | &ndash; | Natur
`30` | `17` | &ndash; | Guter Kampf
`31` | `17` | &ndash; | Gutes Gold
`32` | `18` | &ndash; | Bildung
`33` | `18` | &ndash; | Erkenntnis
`34` | `19` | &ndash; | Kraft
`35` | `19` | &ndash; | Tapferkeit
`36` | `20` | &ndash; | Reißender Strudel
`37` | `20` | &ndash; | Unendliche Tiefe
`38` | `21` | &ndash; | Begierde
`39` | `21` | &ndash; | Rausch
`40` | `14` | &ndash; | Namenloser
