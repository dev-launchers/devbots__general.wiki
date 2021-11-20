# Animation system implementation
Animations are at: https://github.com/dev-launchers/devbots__general/tree/Bot-Parts/art/Animation%20Sprite%20Sheet

The animation system utilizes Animator override controllers. Please familiarise yourself with it before approaching any animation.

## Bot part animations
Steps:
1. Apply an animator component on the bot part.
2. Ensure the bot part has been created and has animations for it. 
3. Create an animation override controller for the bot part under the bot part's animation folder in anim. Allot the BaseBotAnimator controller component in the Controller slot.
4. Create the required animation clips under the bot part's animation folder in anim
5. Allot the clips to each state

The animation controller has the following states:
1. Active
2. Cooldown
3. Idle
4. TransitionToActive
5. TransitionToCooldown
(Look at the state graph for more information on the states)

You can allot whatever animations you like in each of these states and even repeat animations across states if required.


## Filing convention
Remember to collect all animators and animations under each bot part folder for easy editing and access. The base animation and controller and base states are located under Anim/BotAnimations/Base


## State control
The animation states are controlled by the _BotAbilityHolder_ script. A change occurs when the _Has Animation_ bool has been checked to true. 

1. The active time of the bot ability will no longer be based on the scriptable object, it will be based on the animation clip time of active ability state. 

NOTE: For future animation implementations, this may change further. 


