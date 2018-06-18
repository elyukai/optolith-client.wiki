## Worksheet Name

SKILLS

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `TAL_` prefix.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `applications` *l10n*
- **Type:** `Array<[id: number, name: string], &&>`
- **Description:** The skill's applications.

### `applicationsInput` *l10n*
- **Type:** `string?`
- **Description:** If there are options available that can not be put into a selection list (like different cults), provide the placeholder text for the input element here. Otherwise leave empty.

### `check` *data*
- **Type:** `[number, number, number]<&>`
- **Description:** The skill's check attributes. The integers represent the numeric attribute IDs.

### `ic` *data*
- **Type:** `number`
- **Description:** Improvement cost. See table below.

### `enc` *data*
- **Type:** `"true" | "false" | "maybe"`
- **Description:** If the skill check is modified by encumbrance tier or not or just under certain circumstances.

### `tools` *l10n*
- **Type:** `markdown`
- **Description:** Necessary equipment to employ the skill.

### `quality` *l10n*
- **Type:** `markdown`
- **Description:** Examples of effects QL provides.

### `failed` *l10n*
- **Type:** `markdown`
- **Description:** Examples of effects for failure.

### `critical` *l10n*
- **Type:** `markdown`
- **Description:** Examples of effects for critical success.

### `botch` *l10n*
- **Type:** `markdown`
- **Description:** Examples of effects for botch.

### `gr` *data*
- **Type:** `number`
- **Description:** The group id.

### `src` *l10n*
- **Type:** `Array<occurrence: [bookId: string, firstPage: number, lastPage?: number]<,>, &>`
- **Description:** The source books where you can find the entry. The list items contain the book IDs (from the [Books table](./Books)) and the page (`firstPage`). If an entry spans multiple pages, provide the last page as well.

## Special ID Tables

### Improvement Costs

id | name
:--- | :---
`1` | A
`2` | B
`3` | C
`4` | D

### Groups Array

```ts
const de_DE = ["Körper", "Gesellschaft", "Natur", "Wissen", "Handwerk"]
const en_US = ["Physical", "Social", "Nature", "Knowledge", "Craft"]
```
