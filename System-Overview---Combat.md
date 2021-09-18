# The Combat System

TXEngine's Combat System is turn-based. Combat is highly configurable and supports a wide variety of 

## Defining Combat

Combat is built upon several layers. Lets start with Combat Entities.

## Participants

All participants in Combat are known as *Combat Entities*. A Combat Entity has the following properties:
- A name
- A descriptions
- One or more Combat Resource
- An Inventory
- Zero or more pieces Equipment
- Zero or more Abilities
- Speed
- Level
- XP Yield
- A record of which Combat Effects have been applied to it

Combat must contain:

- The player
- One or more hostile Combat Entity

Combat may also optionally contain one or more friendly Combat Entity.

## The Turn Cycle

Combat is an infinite loop that only terminates when at least one End Condition is met. The default End Condition is:
- Win: All hostile entities are dead
- Loss: The player is dead

Combat is sub-divided into *turn cycles*. Each turn cycle is further sub-divided into *turns*. The ordering of a turn cycle's turns is determined by the relative speeds of all Combat Entities participating in Combat. The Combat Entity with the highest speed goes first, while the Combat Entity with the lowest speed goes last.

## Turn Composition

Each turn is divided up into a discrete set of Phases. While these phases may be altered, the default ordering of the phases is:

- Turn Start Phase, Pre-Action Phase, Action Phase, Post-Action Phase, End-of-Turn Phase

Phases are *very important* to the way Combat Functions, as they control the timing for the execution of Combat Effects. More on that later.

## The Action Phase

The Action Phase is the most important Phase in Combat. Unlike any other Phase, the Action Phase is the one where each Combat Entity must choose what it wants to do during its turn. A Combat Entity may choose to use an Item, or use an Ability. If a Combat Entity cannot do either, its turn will simply be skipped. TXEngine supplies a built-in NPC AI.

## Combat Effects

TXEngine's Combat System makes extensive use of Combat Effects. These effects are used to simulate a variety of in-game scenarios such as being burned, poisoned, or healed. Combat Effects are highly configurable and very flexible. There are vent Combat Effects that can add or remove Combat Phases from a Combat Entity's turn!

A Combat Effect has the following properties:
- A trigger message
- A cleanup message
- A duration of either -1 or a number greater than 0
- Zero or more configuration values (determined explicitly by each specific type of Combat Event)
- A discrete executable function
- A trigger phase

