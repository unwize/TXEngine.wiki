# TXEngine's Systems

TXEngine can be viewed as a collection of *Systems*, each with their own *Elements*. *Systems* provide the core logic for how TXEngine stores data, while each System's *Elements* allow it to use said data.

The current list of *Systems* is:

- [Ability](https://github.com/SlappedWithSilence/TXEngine/wiki/System-Overview---Ability#the-ability-system)
   - Abilities are a core component of Combat. They allow the caster to deal damage and apply Effects to the targets.
- [Combat](https://github.com/SlappedWithSilence/TXEngine/wiki/System-Overview---Combat)
    - The Combat System supports turn-based, multi-entity combat. For more information about Combat and how it works, please visit the Combat System page.
- [Conversation](https://github.com/SlappedWithSilence/TXEngine/wiki/System-Overview---Conversation)
    - The Conversation System supports conditionally-branching conversations. Any stage in a Conversation may trigger any number of Events.
- [Crafting](https://github.com/SlappedWithSilence/TXEngine/wiki/System-Overview---Crafting)
    - TXEngine supports a full-fledged Crating System. A *Recipe* accepts one or more *ingredients* and produces one or more *products*.
- [Event](https://github.com/SlappedWithSilence/TXEngine/wiki/System-Overview---Event)
    - The Event system allows game designers to trigger any number of useful in-game occurrences such as giving the player an item, restoring health, or setting a Flag.
- [Flag](https://github.com/SlappedWithSilence/TXEngine/wiki/System-Overview---Flag)
    - The Flag system is pretty bare-bones; it allows a designer to set an arbitrary collection of flags and read them. Many other Systems make use of the Flag System.
- [Integration](https://github.com/SlappedWithSilence/TXEngine/wiki/System-Overview---Integration)
    - The Integration System is not one that the player interacts with much. It is mainly a tool to allow designers to easily and consistently set requirements for a wide variety of in-game scenarios. This includes barring the player from using certain equipment until a certain skill level is met, preventing the player from entering a Room without first setting a Flag, and much more.
- Inventory
    - The Inventory System is exactly what it sounds like: a System for tracking and managing the player's inventory. It has a rich and robust set of management and manipulation functions.
- Item
    - The Item System provides a set of tools to allow other Systems to handle Items in-game. This System defines what Items are, how they can be used, and how their data is stored.
- Rooms
    - The Room System is arguable the most important component of TXEngine. TXEngine games are split into a discrete set of Rooms. Each room contains one or more Action, and at least one "Move Action".
- Skill
    - TXEngine's Skills are very simple. A given TXEngine game may support any number of skills, each of which offers "level-up-events". These are essentially a collection of Events that trigger when the Skill reaches a certain level. A Skill may contain any number of level-up-events, but only one level-up-event for a given level.

*Note that this list is subject to change.*

Each of these Systems offer a discrete set of features. A System can only be a System if it offers functionality not found in any other System. This requirement exists to ensure that there is as little feature duplication as possible.

Since each System has its own unique set of requirements in order to sustain its feature set, there is no rule that dictates what kinds of Elements a System must contain.



