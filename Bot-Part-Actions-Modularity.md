Separating the bot part actions into their own modular functions

Every bot part base has its own ability holder script and other components(such as animator, sprite and so on).

The AbilityHolder script is added and required abilities can be slotted into the ability slot.

Why do this?

1. Allows for addition of more than 1 ability if we like. As long as the base bot part has all the necessary components for the ability, the ability can be added.

2. Greater consistency- this system forces developers to adhere to the original system in place when coding. All abilities follow an action->cooldown->ready state machine. Coding consistently with this system allows for easier changes when we want to enhance bot part functionality in gameplay with greater variety(having actions during cooldown along with the additions of more states)
