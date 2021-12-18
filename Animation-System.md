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

Note: It is recommended to apply bot part art as a child of the main bot part with a sprite renderer component and not on the bot part itself. This allows for greater flexibility of scaling, changing rendering settings, and other freedoms without infringing on any logic performed by the parent using the bot part ability. Note that when this is done, one must refer to the child's sprite renderer and not the parent's when creating animation clips.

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

## Art Sizes
When importing to the editor, ensure the sprite sheet is not larger than 4096 pixels and is a png file. 

One may test the quality of the art on the screen by slicing up the sprite sheet(using rows and columns _not automatic_) and dragging and dropping any one sprite onto the unity scene with standard scene camera settings. The quality may be adjusted using the max size attribute in the asset import settings. Ensure that the max size used in order to obtain ideal quality is no larger than 4096. In cases that this number must be larger, the art asset is too big to use and must be smaller(this is usually something that should be changed within the given png itself and cannot be changed programmatically).

Do not change the pixels per unit. Instead, change the scaling of the sprite. 


