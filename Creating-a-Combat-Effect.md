Combat Effects are integral to designing comprehensive Abilities. 

The following Combat Effects are available for use:

- Add Phase Effect
- Dispel Combat Effect
- Flat Resource Effect
- Level Resource Effect
- Proportional Resource Effect
- Remove Phase Effect

## Defining a Combat Effects

Combat Effects have the following properties:

- `class_name` (String)
    - The type of Combat Effect you're creating. Note that you may not include spaces in this field. For example, Dispel Phase Effect would be "DispelPhaseEffect".
- `duration` (int)
    - The number of turns that the Combat Effect should trigger before being removed. If you want the Combat Effect to last forever, set this value to `-1`.
- `trigger_phase` (String)
    - The phase in which this Effect should trigger on its owner's turn.
- `trigger_message` (String)
    - The message to be printed whenever this effect triggers
- `cleanup_message` (String)
    - The message to be printed whenever this effect reaches its maximum number of triggers.
- `properties` (Array)
    - An array of strings. The contents of this array will vary from Combat Effect to Combat Effect. For more information, refer to the wiki entry of the specific Combat Effect you'd like to implement.