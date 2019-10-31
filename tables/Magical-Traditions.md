## Worksheet Name

MagicalTraditions

## Properties

### `id` *univ*

- **Type:** `string`
- **Description:** The string ID of the entry.

### `numId` *univ*

- **Type:** `number?`
- **Description:** The numeric tradition ID of the entry.

### `primary` *univ*

- **Type:** `string?`
- **Description:** The ID of the primary attribute. Leave empty if the tradition does not have one.

### `aeMod` *univ*

- **Type:** `number?`
- **Description:** Typically, the value of the primary attribute (if one exists) is added onto the base of 20 AE to get the actual AE. But sometimes, not the full value is added. The primary attribute value is multiplied by `aeMod`. It defaults to `1`, if this field is left empty.
