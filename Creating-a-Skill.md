# Properties of Skills

### Required Properties

- `name` (String)
- `description` (String)

### Optional Properties

- `level` (int) (`-1`)
- `xp` (int) (`0`)
- `level_up_xp` (int) (`100`)
- `level_ratio` (int) (`1.5`)
- `level_up_events` (Array) (`[]`)

## Properties of Level Up Events

### Required Properties

- `level` (int)

### Optional Properties

- `events` (Array) (`[]`)

### Notes
- These fields may appear in any order within the actual JSON object.
- The value adjacent to each listed field is its default value and is applied whenever that field is omitted.

# Examples

