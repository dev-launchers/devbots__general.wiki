Separating the bot part actions into their own modular functions

Every bot part base has its own ability holder script and other components(such as animator, sprite, and so on).

The AbilityHolder script is added and required abilities can be slotted into the ability slot.

***

## How does it work?
Every Bot Part follows a state machine that goes between Ready, Active, and Cooldown states. Each of these states also has a configurable time for each ability. 
When a bot enters the Ready state, it will activate its ability. It will then enter the Active state. When the active time has passed, it will enter the Cooldown state and enter the Ready state once again after cooldown time has passed.

***

## How do I make a new ability?
To create a new ability for a bot part. A developer is required to create a new script under the _Specific Actions_ folder. This new script must inherit from the base class _BotAbility_. _BotAbility_ is a script that inherits from scriptable objects and holds the following information for every ability to inherit from:

### 1. Cooldown time
The amount of time a bot part will cooldown after an ability is performed

### 2. Active time
The amount of time a bot part is said to perform an ability.(Useful for abilities that happen over multiple fra

### 3. public virtual void Activate(Gameobject parent)
An overridable function that can be used to declare the ability for all bot parts. A developer for a new ability is required to write the new functionality in this function.

***

## Using external variables and data 
> How do you use variables the _BotAbility_ script may not have direct access to?


***
## Menu item header
Remember that an ability script is only complete once it has a CreateAssetMenu header created inside of it. Refer to Unity _CreateAssetMenu_ documentation if further reading is required.

### Subfiling conventions
It is recommended to put abilities under subsections when putting them as menu items. 
Currently, the subfiles are 

* Ability objects
* * Movement Abilities
* * Attack Abilities



***

## Creating the scriptable object

Note: It is recommended to know what scriptable objects are and their functionality.

Once a developer has completed the scripting of an ability, they can create the scriptable object in the following folder path: Scripts/Bot Functionality/Ability Objects.

This file's objects may be then slotted into the required bot part and tested in the Bot Ability Test Scene.


***
## Testing
To test a bot part, simply drag the entire game object under the Top, Back, Bottom or Side of the Bot. Set the _isRunning_ variable to true before hitting play. Ensure all required components and variables have been set beforehand.

The variables can easily be changed during runtime from the editor by simply toggling values on the scriptable object.

A tester can create multiple ability instances if necessary to create different effects which simply use different variables.(This can also be used to take less time on creating abilities with similar logic)