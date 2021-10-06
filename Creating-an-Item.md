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
    - `items``consumables``equipment`
- `id` (int)
    - Each item must have a unique id to be properly referenced
- `name` (String)
    - The name of the item
- `description` (String)
    - The description of the item

### Optional Properties

- `value` (int) (`0`)
- `maxStacks` (int) (`1`)

## Unique Properties of Consumables

**Important Note: Consumables contains all properties of items in addition to their unique properties.**

### Required Properties

- `effects` (Array)

## Unique Properties of Equipment

**Important Note: Consumables contains all properties of items in addition to their unique properties.**

### Required Properties

- `equipment_type` (String)

### Optional Properties

- `damage` (int) (`0`)
- `defense` (int) (`0`)
- `tag_resistances` (Array) (`[]`)
- `abilities` (Array) (`[]`)
- `requirements` (Array) (`[]`)
- `combat_effects` (Array) (`[]`)

### Notes
- These fields may appear in any order within the actual JSON object.
- The value adjacent to each listed field is its default value and is applied whenever that field is omitted.

# Examples

