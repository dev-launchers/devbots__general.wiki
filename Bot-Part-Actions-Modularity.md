Separating the bot part actions into their own modular functions

Every bot part base has its own ability holder script and other components(such as animator, sprite, and so on).

The AbilityHolder script is added and required abilities can be slotted into the ability slot.

***

How does it work?
Every Bot Part follows a state machine that goes between Ready, Active, and Cooldown states. Each of these states also has a configurable time for each ability. 
When a bot enters the Ready state, it will activate its ability. It will then enter the Active state. When the active time has passed, it will enter the Cooldown state and enter the Ready state once again after cooldown time has passed.

***

How do I make a new ability?
To create a new ability for a bot part. A developer is required to create a new script under the _Specific Actions_ folder. This new script must inherit from the base class _Ability_. _Ability _is a script that inherits from scriptable objects and holds the following information for every ability to inherit from

> 1. Cooldown time
> > The amount of time a bot part will cooldown after an ability is performed

> 2. Active time
> > The amount of time a bot part is said to perform an ability.(Useful for abilities that happen over multiple frames)

> 3. public virtual void Activate(Gameobject parent)
> > An overridable function that can be used to declare the ability for all bot parts. 

