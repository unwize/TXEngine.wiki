# Types of Items

- `items`
    - base item type, often used on materials
- `consumables`
    - consumables can be used in combat and perform some action on use
- `equipment`
    - equipment is assigned to slots and provide passive bonuses

## Properties of Items

### Required Properties

- `type` (String)
    - The type of the item as listed above.
    - Available types of items are: `items`, `consumables`, `equipment`
- `id` (int)
    - Each item must have a unique id to be properly referenced.
- `name` (String)
    - The name of the item.
- `description` (String)
    - The description of the item.

### Optional Properties

- `value` (int) (`0`)
    - The monetary value of the item.
- `maxStacks` (int) (`1`)
    - The max number of this item that can be held in one slot.

## Unique Properties of Consumables

**Important Note: Consumables contains all properties of items in addition to their unique properties.**

### Required Properties

- `effects` (Array)
    - The effects array many only contain (Non-Combat) Effect elements. For more information on how to write an Effect with JSON, see here.

## Unique Properties of Equipment

**Important Note: Equipment contains all properties of items in addition to their unique properties.**

### Required Properties

- `equipment_type` (String)
    - Equipment type determines which slot the item occupies on a character
    - Available equipment types are:`"WEAPON"`, `"HEAD"`, `"CHEST"`, `"HANDS"`, `"LEGS"`, `"FEET"`, `"RING"`, `"NECKLACE"`

### Optional Properties

- `damage` (int) (`0`)
    - Flat damage increase on all abilities inflicted by item's user while equipped
- `defense` (int) (`0`)
    - Flat damage decrease on all abilities inflicted on item's user while equipped
- `tag_resistances` (Array) (`[]`)
    - Ratio damage multiplier on specified ability types inflicted on item's user while equipped.
    - All Strings in the tag_resistances array must be formatted specifically like so `"<ability_type>,<ratio>"` without the <>. For example, `"Health,50"`.
- `abilities` (Array) (`[]`)
    - The abilities array many only contain Ability elements. For more information on how to write an Ability with JSON, see here.
- `requirements` (Array) (`[]`)
    - The requirements array many only contain Requirement elements. For more information on how to write a Requirement  with JSON, see here.
- `combat_effects` (Array) (`[]`)
    - The combat_effects array many only contain Combat Effect elements. For more information on how to write a Combat Effect with JSON, see here.

### Notes
- These fields may appear in any order within the actual JSON object.
- The value adjacent to each listed field is its default value and is applied whenever that field is omitted.

# Examples

