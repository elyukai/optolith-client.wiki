## Worksheet Name

TradeSecr

## Properties

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The sid.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `prerequisites` *data*
- **Type:** `Array<"RCP" | RequiresActivatableObject | RequiresIncreasableObject | RequiresPrimaryAttribute | SexRequirement | RaceRequirement | CultureRequirement, &>`
- **Description:** The list of prerequisites. See [Advantages, Disadvantages and Special Abilities](Advantages,-Disadvantages,-Special-Abilties.md) for details (the `prerequisites` column in that table is working exactly the same). **Do not** include the target liturgical chant, this will be handled automatically!

### `cost` *data*
- **Type:** `number`
- **Description:** The AP value you have to pay.

### `isSecret` *data*
- **Type:** `boolean`
- **Description:** `TRUE` if considered secret knowledge.
