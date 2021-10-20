# Properties Of Abilities

### Required Properties

- `name`(String)
    - Name of the Ability
- `target_mode` (String)
    - What type of entities the Ability can target
    - Available target_mode values are: `SINGLE`,`SINGLE_HOSTILE`,`SINGLE_FRIENDLY`,`ALL`,`ALL_FRIENDLY`,`ALL_HOSTILE`,`SELF`
- `description` (String)
    - The description of the Ability
- `use_text` (String)
    - The text that is printed in Combat when the Ability is used
    - use_text strings have some special formatting available. For example, if you would like to include the name of the entity that is casting the Ability in the use text, simply put `{CASTER}`  there. Similarly, if you would like to place the target's name in the use text, you can put `{TARGET}` into your `use_text` field.

#Creating-a-Combat-Effect)
- [Event](https://github.com/SlappedWithSilence/TXEngine/wiki/Creating-an-Event)
- [Requirement](https://github.com/SlappedWithSilence/TXEngine/wiki/Creating-a-Requirement)
### Optional Properties

- `damage` (int) (`0`)
    - The amount of damage an ability deals.
- `effects` (Array[_Combat Effect_])  (`[]`)
    - The effects array may only contain Combat Effect elements. For more information on how to write a Combat Effect with JSON, see [here](https://github.com/SlappedWithSilence/TXEngine/wiki/Creating Common JSON Structures#Creating-a-Combat-Effect).
- `requirements` (Array[_Requirement_])  (`[]`)
    - The requirements array may only contain Requirement elements. For more information on how to write a Requirement with JSON, see here.
- `resource_cost` (Array[_String_])  (`[]`)
    - All Strings in the resource_cost array must be formatted specifically like so `"<resource_name>,<quantity>"` without the <>. For example, `"Health,50"`.

### Notes
- These fields may appear in any order within the actual JSON object.
- The value adjacent to each listed field is its default value and is applied whenever that field is omitted.

# Examples

Here are some examples for how to write an Ability using JSON. These examples demonstrate the basics of how to design a simple Ability.

Inversion can be used to target any entity in combat. It deals 90 damage and consume 90 Health and 10 Stamina when used. It has no Combat Effects and no Requirements.


    {
      "target_mode" : "SINGLE",
      "name" : "Inversion",
      "description" : "Converts the user's life force into raw energy, damaging the target.",
      "use_text" : "{CASTER} drains away its life forcing, hurling it at {TARGET}",
      "damage" : 90,
      "effects" : [],
      "requirements" : [],
      "resource_cost" : ["Health,90", "Stamina,10"]
    }

***

Smack can target any hostile entity. It deals 100 damage and consumes 1 Stamina when used. Smack has no Combat Effects and no Requirements.

    {
      "target_mode" : "SINGLE_HOSTILE",
      "name" : "Smack",
      "description" : "The target 'finna catch these hands'",
      "use_text" : "{CASTER} smacks {TARGET} so hard it alters {TARGET}'s DNA.",
      "damage" : 100,
      "effects" : [],
      "requirements" : [],
      "resource_cost" : ["Stamina,1"]
    }


***

Blast automatically targets all hostiles simultaneously. It deals 100 damage to all targets. Blast has no Combat Effects and no Requirements. Using Blast consumes 50 Mana from the caster.

    {
      "target_mode" : "ALL_HOSTILE",
      "name" : "Blast",
      "description" : "EXPLOOOOOOSION!",
      "use_text" : "{CASTER} annihilates all enemies with explosion magic, devastating the enemies.",
      "damage" : 100,
      "effects" : [],
      "requirements" : [],
      "resource_cost" : ["Mana,50"]
    }


***

Now that you've gotten the hang of creating simple Abilities, lets take the next step and add some Combat Effects.


Optical Pat-Down can target any entity in Combat and deals 30 damage to that entity. Optical Pat-Down has no Requirements, but one Combat Effect. This Combat Effect lasts for one turn and restores 10% of the Effect's owner's Stamina.

    {
      "target_mode" : "SINGLE",
      "name" : "Optical Pat-Down",
      "description" : "Assesses the HOSTILE with rough-shod accuracy.",
      "use_text" : "{CASTER} visually assesses {TARGET}... with questionable accuracy.",
      "damage" : 30,
      "effects" : [
        {
          "class_name" : "ProportionalResourceEffect",
          "duration"  : 1,
          "trigger_phase" : "PRE_ACTION",
          "trigger_message" : "{OWNER} gains the energy to act after being audibly misjudged. (Stamina +10)",
          "cleanup_message" : "",
          "properties": ["Stamina", "0.10"]
        }
      ],
      "requirements" : [],
      "resource_cost" : ["Stamina,10"]
    },


***

Rock Shot deals 7 damage to its target while consuming 2 Stamina from its caster. It has no Combat Effects, but one Requirement. Rock Shot may only be used if its caster has at least one item with ID of 1 in its inventory. In the test environment, the Item with ID on 1 is "Rock".

    {
      "target_mode" : "SINGLE_HOSTILE",
      "name" : "Rock Shot",
      "description" : "The throws a stone at the target with pin-point precision.",
      "use_text" : "{CASTER} forcefully throws a rock at {TARGET}.",
      "damage" : 7,
      "effects" : [],
      "requirements" : [
        {
          "class_name" : "ItemRequirement",
          "properties" : ["1"]
        }
      ],
      "resource_cost" : ["Stamina,2"]
    }