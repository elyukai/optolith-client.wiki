## Worksheet Name

AdvantagesSelections/DisadvantagesSelections/SpecialAbilitiesSelections

## Properties

### `mainId`
- **Type:** `number`
- **Description:** The numeric id of the entry this select option belongs to. The respective string ID will have the `ADV_` prefix for advantage select options, `DISADV_` for disadvantage select options and `SA_` for special ability select options.

### `id`
- **Type:** `number`
- **Description:** An increasing integer.

### `name` *l10n*
- **Type:** `string`
- **Description:** The name of the select option.

### `cost` *univ*
- **Type:** `number?`
- **Description:** Specific AP cost for the select option.

### `description` *l10n*
- **Type:** `markdown`
- **Description:** The description of the select option. Useful for *Bad Habits*, *Trade Secrets* and other entries where a description is available.

### `src` *l10n*
- **Type:** `Array<occurrence: [bookId: string, firstPage: number, lastPage?: number]<,>, &>`
- **Description:** The source books where you can find the entry. The list items contain the book IDs (from the [Books table](./Books)) and the page (`firstPage`). If an entry spans multiple pages, provide the last page as well.

## Note

If category ids are used in the `select` column respective main sheet (ADVANTAGES/DISADVANTAGES/SPECIAL_ABILITIES) in the universal table, do not include any select options here.
