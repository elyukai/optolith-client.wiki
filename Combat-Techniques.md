## Worksheet Name

COMBAT_TECHNIQUES

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `CT_` prefix.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `ic` *data*
- **Type:** `number`
- **Description:** Improvement cost. See table below.

### `primary` *data*
- **Type:** `Array<number, &>`
- **Description:** The primary attribute(s). The numbers represent the numeric attribute IDs.

### `bf` *data*
- **Type:** `number`
- **Description:** The &raquo;Bruchfaktor&laquo; (translation missing) of the respective combat technique.

### `gr` *data*
- **Type:** `number`
- **Description:** The group ID.

### `special` *l10n*
- **Type:** `markdown?`
- **Description:** Special rules for the respective combat technique &ndash; if there are any.

### `src` *l10n*
- **Type:** `Array<occurrence: [bookId: string, firstPage: number, lastPage?: number]<,>, &>`
- **Description:** The source books where you can find the entry. The list items contain the book IDs (from the [Books table](./Books)) and the page (`firstPage`). If an entry spans multiple pages, provide the last page as well.

## Special ID Tables

### Improvement Costs

id | name
:--- | :---
`2` | B
`3` | C
`4` | D

### Groups Array

```ts
const de_DE = ["Nahkampf", "Fernkampf"]
const en_US = ["Melee", "Ranged"]
```
