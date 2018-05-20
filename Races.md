A list of races.

## Worksheet Name

RACES

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `R_` prefix.

### `name` *l10n*
- **Type:** `string`
- **Description:** The name of the race.

### `ap` *data*
- **Type:** `number`
- **Description:** The AP value you have to pay.

### `apForAutomaticAdvantages` *data*
- **Type:** `number`
- **Description:** The AP value representing the sum of the AP costs for the listed automatic advantages.

### `lp` *data*
- **Type:** `number`
- **Description:** The LP base stat.

### `spi` *data*
- **Type:** `number`
- **Description:** The SPI base stat.

### `tou` *data*
- **Type:** `number`
- **Description:** The TOU base stat.

### `mov` *data*
- **Type:** `number`
- **Description:** The MOV base stat.

### `attributeAdjustments` *data*
- **Type:** `Array<[value: number, attributeId: number]<?>, &>?`
- **Description:** An array of attribute maximum modifiers. The `value` will be added to the current maximum of the `id`-specified attribute (negative `value`s will lower the maximum).

### `attributeAdjustments` *l10n*
- **Type:** `string`
- **Description:** The respective attribute adjustments text from the source book.

### `attributeAdjustmentsSelectionValue` *data*
- **Type:** `number`
- **Description:** Used if the user has to choose between different modifiers. This property will be added to the current maximum (negative values will lower the maximum).

### `attributeAdjustmentsSelectionList` *data*
- **Type:** `Array<attributeId: number, &>`
- **Description:** Used if the user has to choose between different modifiers. This property contains possible numeric attribute IDs .

### `commonCultures` *data*
- **Type:** `Array<cultureId: number, &>`
- **Description:** The list of common cultures.

### `automaticAdvantages` *data*
- **Type:** `Array<advantageId: number, &>?`
- **Description:** A list of automatically applied advantages.

### `automaticAdvantages` *l10n*
- **Type:** `string?`
- **Description:** The respective automatic advantages text from the source book.

### `stronglyRecommendedAdvantages` *data*
- **Type:** `Array<advantageId: number, &>?`
- **Description:** A list of automatically applied advantages.

### `stronglyRecommendedAdvantages` *l10n*
- **Type:** `string?`
- **Description:** The respective strongly recommended advantages text from the source book.

`imp_adv` | data | `number` | **Optional:** A list of important advantages. An array of numeric advantage IDs, separated by `&`.
`imp_dadv` | data | `number` | **Optional:** A list of important disadvantages. An array of numeric disadvantage IDs, separated by `&`.
`typ_adv` | data | `number` | **Optional:** A list of common advantages. An array of numeric advantage IDs, separated by `&`.
`typ_dadv` | data | `number` | **Optional:** A list of common disadvantages. An array of numeric disadvantage IDs, separated by `&`.
`untyp_adv` | data | `number` | **Optional:** A list of uncommon advantages. An array of numeric advantage IDs, separated by `&`.
`untyp_dadv` | data | `number` | **Optional:** A list of uncommon disadvantages. An array of numeric disadvantage IDs, separated by `&`.
`hair` | data | `number` | The list of hair colors. An array containing 20 (numeric) hair color SIDs. The array also represents the 20-sided die for a random hair color, so there MUST be 20 entries available. You can find all the available hair colors in the l10n JSON files. They are represented as an array; to get the ID you have to get the index of the hair color in the array (imagine the first element had an index of 1, the second one an index of 2 and so on).
`eyes` | data | `number` | The list of eye colors. An array containing 20 (numeric) eye color SIDs. The array also represents the 20-sided die for a random eye color, so there MUST be 20 entries available. You can find all the available eye colors in the l10n JSON files. They are represented as an array; to get the ID you have to get the index of the hair color in the array (imagine the first element had an index of 1, the second one an index of 2 and so on).
`size` | data | `number` | Used for random size. An array. The first entry contains the base value, all following entries are for dice according to scheme `{{AMOUNT}}W{{SIDES}}`, e.g. `2W6`. The entries are separated by `&`.
`weight` | data | `number` | Used for random weight. An array. The first entry contains the base value (the size subtrahent; in the case of `Size - 110 + 2W6` it is `110`), all following entries are for dice according to scheme `{{AMOUNT}}W{{SIDES}}`, e.g. `2W6`. The entries are separated by `&`.
`attributeAdjustments` | l10n | `number` | The text for available attribute adjustments. A string.
`automaticAdvantages` | l10n | `number` | **Optional:** The text for automatic advantages. A string.
`stronglyRecommendedAdvantages` | l10n | `number` | **Optional:** The text for strongly recommended advantages. A string.
`stronglyRecommendedDisadvantages` | l10n | `number` | **Optional:** The text for strongly recommended disadvantages. A string.
`commonAdvantages` | l10n | `number` | **Optional:** The text for common advantages. A string.
`commonDisadvantages` | l10n | `number` | **Optional:** The text for common disadvantages. A string.
`uncommonAdvantages` | l10n | `number` | **Optional:** The text for uncommon advantages. A string.
`uncommonDisadvantages` | l10n | `number` | **Optional:** The text for uncommon disadvantages. A string.
`src` | all | `number` | The source books where you can find the entry. In the data table this field contains the book IDs (from the [Books table](./Books.md)), in a l10n table this field contains the page numbers of the books specified in the data table. In both tables the entries are separated by `&` and follow chronological release order.
