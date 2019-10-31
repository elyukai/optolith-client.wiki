## Worksheet Name

RACES

## Properties

### `id`

- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `R_` prefix.

### `name` *l10n*

- **Type:** `string`
- **Description:** The name of the race.

### `cost` *univ*

- **Type:** `number`
- **Description:** The AP value you have to pay.

### `lp` *univ*

- **Type:** `number`
- **Description:** The LP base stat.

### `spi` *univ*

- **Type:** `number`
- **Description:** The SPI base stat.

### `tou` *univ*

- **Type:** `number`
- **Description:** The TOU base stat.

### `mov` *univ*

- **Type:** `number`
- **Description:** The MOV base stat.

### `attributeAdjustments` *univ*

- **Type:** `Array<[attributeId: number, value: number]<?>, &>?`
- **Description:** An array of attribute maximum modifiers. The `value` will be added to the current maximum of the `id`-specified attribute (negative `value`s will lower the maximum).

### `attributeAdjustments` *l10n*

- **Type:** `string`
- **Description:** The respective attribute adjustments text from the source book.

### `attributeAdjustmentsSelectionValue` *univ*

- **Type:** `number`
- **Description:** Used if the user has to choose between different modifiers. This property will be added to the current maximum (negative values will lower the maximum).

### `attributeAdjustmentsSelectionList` *univ*

- **Type:** `Array<attributeId: number, &>`
- **Description:** Used if the user has to choose between different modifiers. This property contains possible numeric attribute IDs .

### `commonCultures` *univ*

- **Type:** `Array<cultureId: number, &>?`
- **Description:** The list of common cultures. If common cultures are defined by the race variants, leave this field empty.

### `automaticAdvantages` *univ*

- **Type:** `Array<advantageId: number, &>?`
- **Description:** A list of automatically applied advantages. This does only work for advantages with no further configuration such as level or special selection. If this is needed, please contact me.

### `automaticAdvantages` *l10n*

- **Type:** `string?`
- **Description:** The respective automatic advantages text from the source book.

### `stronglyRecommendedAdvantages` *univ*

- **Type:** `Array<advantageId: number, &>?`
- **Description:** A list of strongly recommended advantages.

### `stronglyRecommendedAdvantages` *l10n*

- **Type:** `string?`
- **Description:** The respective strongly recommended advantages text from the source book.

### `stronglyRecommendedDisadvantages` *univ*

- **Type:** `Array<disadvantageId: number, &>?`
- **Description:** A list of strongly recommended disadvantages.

### `stronglyRecommendedDisadvantages` *l10n*

- **Type:** `string?`
- **Description:** The respective strongly recommended disadvantages text from the source book.

### `commonAdvantages` *univ*

- **Type:** `Array<advantageId: number, &>?`
- **Description:** A list of common advantages. If common advantages are defined by the race variants, leave this field empty.

### `commonAdvantages` *l10n*

- **Type:** `string?`
- **Description:** The respective common advantages text from the source book. If common advantages are defined by the race variants, leave this field empty.

### `commonDisadvantages` *univ*

- **Type:** `Array<disadvantageId: number, &>?`
- **Description:** A list of common disadvantages. If common disadvantages are defined by the race variants, leave this field empty.

### `commonDisadvantages` *l10n*

- **Type:** `string?`
- **Description:** The respective common disadvantages text from the source book. If common disadvantages are defined by the race variants, leave this field empty.

### `uncommonAdvantages` *univ*

- **Type:** `Array<advantageId: number, &>?`
- **Description:** A list of uncommon advantages. If uncommon advantages are defined by the race variants, leave this field empty.

### `uncommonAdvantages` *l10n*

- **Type:** `string?`
- **Description:** The respective uncommon advantages text from the source book. If uncommon advantages are defined by the race variants, leave this field empty.

### `uncommonDisadvantages` *univ*

- **Type:** `Array<disadvantageId: number, &>?`
- **Description:** A list of uncommon disadvantages. If uncommon disadvantages are defined by the race variants, leave this field empty.

### `uncommonDisadvantages` *l10n*

- **Type:** `string?`
- **Description:** The respective uncommon disadvantages text from the source book. If uncommon disadvantages are defined by the race variants, leave this field empty.

### `hairColors` *univ*

- **Type:** `Array<hairColorId: number, &, 20>?`
- **Description:** An array containing 20 (numeric) hair color SIDs. The array also represents the 20-sided die for a random hair color. You can find all the available hair colors in the l10n JSON files. They are represented as an array; to get the ID you have to get the (1-based) index of the hair color in the array. If hair colors are defined by the race variants, leave this field empty.

### `eyeColors` *univ*

- **Type:** `Array<eyeColorId: number, &, 20>?`
- **Description:** An array containing 20 (numeric) eye color SIDs. The array also represents the 20-sided die for a random eye color. You can find all the available eye colors in the l10n JSON files. They are represented as an array; to get the ID you have to get the (1-based) index of the eye color in the array. If eye colors are defined by the race variants, leave this field empty.

### `sizeBase` *univ*

- **Type:** `number?`
- **Description:** The base value used for random size. If size is defined by the race variants, leave this field empty.

### `sizeRandom` *univ*

- **Type:** `Array<dice: [amount: number, sides: number]<D>, &>?`
- **Description:** The dice used for random size. Examples: `2D6` or `1D6&1D20`. If size is defined by the race variants, leave this field empty.

### `weightBase` *univ*

- **Type:** `number`
- **Description:** The base value used for random weight. The size subtrahent; in case of `Size - 110 + 2D6` it is `110`.

### `weightRandom` *univ*

- **Type:** `Array<die: [amount: number, sides: number]<D>, &>`
- **Description:** The dice used for random weight. Examples: `2D6` or `1D6&1D20`. If the `amount` is negative, the sum of the result is going to be subtracted from the end result.

### `variants` *univ*

- **Type:** `Array<variantId: number, &>?`
- **Description:** A list of available race variants.

### `src` *l10n*

- **Type:** `Array<occurrence: [bookId: string, firstPage: number, lastPage?: number]<,>, &>`
- **Description:** The source books where you can find the entry. The list items contain the book IDs (from the [Books table](./Books)) and the page (`firstPage`). If an entry spans multiple pages, provide the last page as well.

### `errata` *l10n*

- **Type:** `Array<change: [date: Date, value: string]<?>, &>?`
- **Description:** A list of errata for the entry in the specific language.
