**IMPORTANT: THIS IS THE CURRENT COLLISIONS SYSTEM WE ARE USING**

The DevBots collision system is currently a simple hit-hurt box system that detects collisions using in-built Unity colliders.

The purpose of the collision system is to handle interactions between different game objects(notably different bot parts) on different things in the scene

For example, we may want to implement things like pushing effects, slowdown effects, damage, and other kinds of effects that depend on two objects colliding and taking in data from one another. 

We use a hurtbox and hitbox to achieve this.

# Basic Introduction

## What is a hurtbox?
A hurtbox is the collider/object that belongs to the object **to be hit**. This means all player game objects will have a hurtbox.

In our project, the hurtbox is **implemented as a gameobject.** It can be simply applied as a child to **the thing that needs to be hurt.** 
For example, a player bot would simply need one HurtBox Object as a child and that will handle all collisions for it. 

The game object would require the following components 

1. A RigidBody2D
2. A Hurtbox script
3. A 2D Box collider

Note: Our Hurtbox script has a RequireComponent header. If one simply drags and drops it onto a gameobject, it will be added with the necessary components automatically. One would only need to put entries into the variable fields.

## What is a hitbox?
In our project, the hitbox is **implemented as a gameobject.** It can be simply applied as a child to **the thing that needs to perform the hurting.** 
For example, a projectile would need a hitbox object to deal damage to a player. So it would have a hitbox as its child.

The game object would require the following components 

1. A RigidBody2D
2. A Hurtbox script
3. A 2D Box collider

Note: Our Hitbox script has a RequireComponent header. If one simply drags and drops it onto a gameobject, it will be added with the necessary components automatically. One would only need to put entries into the variable fields.

## What is an effect?
An Effect is a ScriptableObject written for the easy creation of collision based effects for devbots. Hitboxes can hold a list of effects and pass them all into a hurtbox when they collide. Accordingly, all effects will then be passed into the player and their code will be executed. 

Here is the base class 

```C#
public class HitEffect : ScriptableObject
{
    public virtual void PerformEffect(GameObject hurtBot)
    {
        Debug.Log("effect produced");
    }
}
```

One has the option to write their own effects by creating a new script, inheriting from this class and overriding the PerformEffect function with their own code based on what kind of effect they would like to create. Note that one is not limited to only accessing the variables of a GameObject class but can also use GetComponent<>() to obtain other components which belong on all bot cores. 

This allows for easy implementation of various effects for different kinds of bot parts and their collisions.

Here is an example of basic damage being implemented within an effect
```C#
public class HitEffectDamage : HitEffect
{
    [SerializeField] private int damage;
    public override void PerformEffect(GameObject hurtBot)
    {
        base.PerformEffect(hurtBot);
        hurtBot.GetComponent<BotController>().TakeDamage(damage);
    }
}
```
# Bringing it all together

Once one has understood the functions and methods of implementation, one will have to know what they want to make in order to use the right scripts for collisions. A simple rule of thumb is that **damage dealers** have a hitbox as a child and **damage takers** have a hurtbox as a child.

The boxes can also be implemented on parent gameobjects, it is only preferred to have them separately as children for debugging and easier editing purposes. 


## Implementing with animations

To create animation based collisions for hitboxes, turn on the collider component allocated to the box on the frames in which it will perform an attack and turn it off during frames it is not going to attack anything. 

Hurtboxes work on the same premise.


## Note
These scripts can be inherited if necessary to provide extendable attributes. For now, these scripts have been written for **player-bot-effect** purposes in mind and do not perform any more extended functionality(say, something like destructible objects). We intend to expand on them in later iterations.