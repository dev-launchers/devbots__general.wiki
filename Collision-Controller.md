# Collision Hitbox and Hurtbox system

## What is the system?
- The system uses two collision boxes (hit and hurt) with a centralized Collision Controller 
Responders represent the game objects that are doing the hitting and getting hit.

The hurt/hit boxes - these two boxes are where the "hit" occurs.

### Below is an overview of the Collision system in visual form
[Walkthrough of Collision System Implementation with Examples](https://www.canva.com/design/DAEzGRW8XnE/S9YOs2VhJ8m2hJ8cj0AE3A/view?utm_content=DAEzGRW8XnE&utm_campaign=designshare&utm_medium=link&utm_source=sharebutton)
 

### Scripts / Interfaces
- CollisionController
  - **Hit Data is made here.** 
- Base_Hurtbox
- Base_HurtResponder
- Base_Hitbox
- Base_Hitresponder

### Hit Data
- HitData
This is the information that is held by a "hit" for example, damage, who it hit, who it's coming from, any other attributes that bot parts might need. 

## Hit Boxes
- Base_Hitbox 
This is an example hitbox script. Hitboxes interface should be inherited to the bot part (or object like a bullet) that will be "hitting" or producing damage or effects to other game objects.

- Base_Hitresponder
_The hitresponder will ask the hit detector to search for hurtboxes. If one is found a hitdata will be generated. the HitData is first validated and then Response() for each responder is called_
This is an example hitresponder script.

The hitresponders interface should be inherited from a game object that is "doing the hitting".

## Example interface inheritance 

```C#
class botpart_example : Monobehaviour, IHitbox {...}
```

## Hurt Boxes
- Hurtbox 
This should be applied to anything that needs to take damage or effects (bot core, versus bot bottom part, vs bot top parts, etc.)

-Hurt responder
This should be applied to each object a hurtbox interface is attached to. 

## CollisionController
_This is where the hitdata is validated and response requests are sent_

This validation is very robust and at each validation there is an opportunity for the game objects to alter the hit data in some way.

Currently Validate() does the following

```C#
 public bool Validate()
    {
        if(hurtBox != null)    // If the item does have a hurtbox 
            if (hurtBox.Checkhit(this))   // Alter "this" hitdata by the hurtbox 
                if (hurtBox.hurtResponder == null || hurtBox.hurtResponder.CheckHit(this)) // Give the hurt object a chance to change hitdata
                    if (hitDetector.hitResponder == null || hitDetector.hitResponder.CheckHit(this)) // Give the hitresponder a chance to change hitdata
                        return true;             
   
        return false;
    }
```

