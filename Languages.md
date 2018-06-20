## Worksheet Name

Languages

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The language sid.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `continent` *data*
- **Type:** `1 | 2 | 3`
- **Description:** The continent id. See table below.

### `isExtinct` *data*
- **Type:** `boolean`
- **Description:** Whether the language is considered virtually extinct in it's respective continent.

### `specializations` *l10n*
- **Type:** `Array<string, &>?`
- **Description:** A list of language-specific specializations.

### `specializationInput` *l10n*
- **Type:** `string?`
- **Description:** If specialization cannot be specified by a list, e.g. specializations for different tribes, insert the description for the input field here.

## Special ID Tables

### Continent IDs

id | name
:--- | :---
`1` | Aventuria
`2` | Uthuria
`3` | Gyldenland
