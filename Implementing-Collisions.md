The DevBots collision system is currently a simple hit-hurt box system that detects collisions using in-built Unity colliders.

The purpose of the collision system is to handle interactions between different game objects(notably different bot parts) on different things in the scene

For example, we may want to implement things like pushing effects, slowdown effects, damage, and other kinds of effects that depend on two objects colliding and taking in data from one another. 

We use a hurtbox and hitbox to achieve this.

# Basic Questions

## What is a hurtbox?
A hurtbox is the collider/object that belongs to the object **to be hit**. This means all player game objects and destructible objects will have a hurtbox.

In our project, the hurtbox is **implemented as a gameobject.** It can be simply applied as a child to **the thing that needs to be hurt. **
For example, a player bot would simply need one HurtBox Object as a child and that will handle all collisions for it. 

The game object would require the following components 

1. A RigidBody2D
2. A Hurtbox script
3. A 2D Box collider

Note: Our Hitbox script has a RequireComponent header. If one simply drags and drops it onto a gameobject, it will be added with the necessary components automatically. One would only need to put entries into the variable fields.

## What is a hitbox?
In our project, the hitbox is **implemented as a gameobject.** It can be simply applied as a child to **the thing that needs to perform the hurting. **
For example, a projectile would need a hitbox object to deal damage to a player. So it would have a hitbox as its child.

The game object would require the following components 

1. A RigidBody2D
2. A Hurtbox script
3. A 2D Box collider

Note: Our Hitbox script has a RequireComponent header. If one simply drags and drops it onto a gameobject, it will be added with the necessary components automatically. One would only need to put entries into the variable fields.

## Note
These scripts can be inherited if necessary to provide extendable attributes. For now, these scripts have been written for **damage-dealing** purposes in mind and do not perform any more extended functionality. We intend to expand on them in later iterations.