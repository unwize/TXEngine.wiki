Creating Combat Entities is not very hard--unlike Abilities, they don't contain any sub-objects. That said, if you haven't read up on creating Items and Abilities, you will want to do so before reading this page.

# The Properties of a Combat Entity

- id (int)
    - The ID of the Combat Entity. This must be unique.
- name (String)
- opening_dialog (String)
    - This string gets printed at the start of combat
- inventory (Array)
    - An array of strings. Each String should be formatted as an id-quantity pair. For example, for an item with 13 and quantity 5, the string would be "13,5".
- equipment_ids (Array)
    - An array of ints. Each int should correspond to the ID of a piece of Equipment. Be aware that you may only include a maximum of one Equipment of each slot type.
- combat_xp_yield (int)
    - The amount of XP dropped by the Entity when killed. This number must be positive.
- resources (Array)
    - An array of Strings. These strings should be formatted as a String-int pair. These values correspond to Resource Name-Resource Max. For example, if the resource was Health and had a maximum value of 100, the String would be "Health,100".
- abilities (Array)
- speed (int)
    - Must be positive.
- level (int)
    - Must be greater than zero.