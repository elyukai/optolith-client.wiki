## Worksheet Name

Scripts

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The script sid.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `languages` *data*
- **Type:** `Array<languageSid: number, &>`
- **Description:** A list of languages working with the script.

### `cost` *data*
- **Type:** `number`
- **Description:** The AP value you have to pay.

### `continent` *data*
- **Type:** `1 | 2 | 3`
- **Description:** The continent id. See table below.

### `isExtinct` *data*
- **Type:** `boolean`
- **Description:** Whether the script is considered virtually extinct in it's respective continent.

## Special ID Tables

### Continent IDs

id | name
:--- | :---
`1` | Aventuria
`2` | Uthuria
`3` | Gyldenland
