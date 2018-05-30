## Worksheet Name

EQUIPMENT

## Properties

The properties might have further restrictions based on weapon type mentioned in property header.

### `id`
- **Type:** `number`
- **Description:** An increasing integer. The respective string ID will have the `ITEMTPL_` prefix.

### `name` *l10n*
- **Type:** `string`
- **Description:** The full name.

### `price` *data*
- **Type:** `number?`
- **Description:** The price in silverthalers.

### `weight` *data*
- **Type:** `number?`
- **Description:** The weight in kg.

### `gr` *data*
- **Type:** `number`
- **Description:** The group ID.

### `combatTechniques` *data* Weapons Only
- **Type:** `number`
- **Description:** The numeric combat technique ID.

### `damageDiceNumber` *data* Weapons Only
- **Type:** `number`
- **Description:** Number of dice for damage. Example: `2`D6+4

### `damageDiceSides` *data* Weapons Only
- **Type:** `number`
- **Description:** Number of dice's sides. Example: 2D`6`+4

### `damageFlat` *data* Weapons Only
- **Type:** `number?`
- **Description:** Flat damage, if any. Defaults to `0`. Example: 2D6+`4`, 2D6`-4`

### `damageThresholdAttribute` *data* Melee Weapons Only
- **Type:** `string`
- **Description:** The primary attribute's string id. Use `ATTR_6_8` in case of the primary attributes are AGI and STR.

### `damageThreshold` *data* Melee Weapons Only
- **Type:** `number | [agi: number, str: number]<&>`
- **Description:** The primary attribute damage threshold value. If you need a format like `AGI 15/STR 14`, use the given fixed list type. `[15, 14]` will result in `AGI 15/STR 14`. You need to set `damageThresholdAttribute` to `ATTR_6_8` for this to take effect.

### `at` *data* Melee Weapons Only
- **Type:** `number`
- **Description:** The AT modifier.

### `pa` *data* Melee Weapons Only
- **Type:** `number`
- **Description:** The PA modifier.

### `reach` *data* Melee Weapons Only
- **Type:** `1 | 2 | 3`
- **Description:** The reach of the weapon. `1` for short, `2` for medium and `3` for long.

### `length` *data* Weapons Only
- **Type:** `number`
- **Description:** The length of the weapon.

### `structurePoints` *data* Shields/Non-Weapon-and-Armor Only
- **Type:** `number?`
- **Description:** The structure points of the item.

### `range` *data* Ranged Weapons Only
- **Type:** `[close: number, medium: number, far: number]<&>`
- **Description:** The range brackets for the weapon. Distance in m.

### `reloadTime` *data* Ranged Weapons Only
- **Type:** `number`
- **Description:** The reload time.

### `ammunition` *data* Ranged Weapons Only
- **Type:** `number?`
- **Description:** The needed ammunition. The numeric item ID (from this table).




`pro` | data | **Armor Only:** The PRO value. An integer.
`enc` | data | **Armor Only:** The ENC value. An integer.
`addp` | data | **Optional: Armor Only:** Insert `TRUE` if the armor has additional penalties (MOV -1, INI -1). Otherwise leave empty.
`armty` | data | **Armor Only:** The armor type ID. See table below.
`pryw` | data | **Optional: Melee Weapons Only:** Insert `TRUE` if the weapon is a parrying weapon. Otherwise leave empty.
`two` | data | **Optional: Melee Weapons Only:** Insert `TRUE` if the weapon is a two-handed weapon. Otherwise leave empty.
`imp` | data | **Optional: Non-Weapon-and-Armor Only**: If the item can be used as an improvised weapon, insert the group ID for the weapon, e.g. `1` if it is a improvised melee weapon (`1` and `2` are valid values). You also have to fill out the needed fields for the respective weapon type!

## Special ID Tables

### Groups Array

```ts
const de_DE = ["Nahkampfwaffen", "Fernkampfwaffen", "Munition", "Rüstungen", "Waffenzubehör", "Kleidung", "Reisebedarf und Werkzeuge", "Beleuchtung", "Verbandzeug und Heilmittel", "Behältnisse", "Seile und Ketten", "Diebeswerkzeug", "Handwerkszeug", "Orientierungshilfen", "Schmuck", "Edelsteine und Feingestein", "Schreibwaren", "Bücher", "Magische Artefakte", "Alchimica", "Gifte", "Heilkräuter", "Musikinstrumente", "Genussmittel und Luxus", "Tiere", "Tierbedarf", "Fortbewegungsmittel"]
const en_US = ["Melee Weapons", "Ranged Weapons", "Ammunition", "Armor", "Weapon Accessories", "Clothes", "Travel Gear and Tools", "Illumination", "Bandages and Remedies", "Containers", "Ropes and Chains", "Thieves' Tools", "Tools of the Trade", "Orienteering Aids", "Jewelry", "Gems and Precious Stones", "Stationary", "Books", "Magical Artifacts", "Alchemicae", "Poisons", "Healing Herbs", "Musical Instruments", "Luxury Goods", "Animals", "Animal Care", "Vehicles"]
```

### Armor Types

id | name
:--- | :---
`1` | Normal clothing
`2` | Heavy clothing
`3` | Cloth armor
`4` | Leather armor
`5` | Wood armor
`6` | Chain armor
`7` | Scale armor
`8` | Plate armor
`9` | Jousting armor
