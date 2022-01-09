## Implement Interface

For melee weapons choose one of the following
* Inherit both `IHitbox` interface AND `IHitResponder` interfaces in your botpart script OR
* Create a separate hitbox script and hitbox game object to be the child of your BotPart and create a variable to reference that specific hitbox see example below

```C#
public class CoolestBotPart : Monobehavior, IHitBox, IHitResponder
{
...
}
```

For Ranged weapons inherit `IHitBox` on the projectile script and `IHitResponder` on the projectile firing object 

```C# 
public class CoolestRangedWeapon : Monobehavior, IHitResponder
...
public class CoolestNewProjectileType : Monobehavior, IHitBox
```

### Interface definitions

```C#
/// <summary>
/// HitResponders are interfaces on all objects that have effects onto other objects
/// when they collide with them. (Usually weapons)
/// </summary>
public interface IHitResponder
{
    // Data for hit responders is up for manipulation 
    int Damage { get; }
    // Method declaration for ALL things that hit - check to see if the attached game object 
    // hits something
    public bool CheckHit(HitData hitData);
    // Respond to hit method
    public void Response(HitData hitData);
}

public interface IHitBox
{
    /// <summary>
    /// This is an interface attached to ALL game obejcts that need to determine if an obbject collided with this object
    /// this CheckHit() can be unique for each object.
    /// Create a script with BotPartName_HitBox and attach this script.
    /// </summary>
    public IHitResponder hitResponder { get; set; }
    public void CheckHit();
}
```
## Implement Code

Example for a melee weapon:
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class SwordPart : BotPart, IHitResponder
{
    private Vector2 attackPos = default(Vector2);
    [SerializeField] private float attackDistance = default(float);
    [SerializeField] private int damage = default(int);
    [SerializeField] private float knockback = default(float);
    [SerializeField] private Vector2 thrustForce = default(Vector2);
    [SerializeField] private bool isRunning;
    [SerializeField] private LayerMask enemyLayer;
    [SerializeField] private Sword_Hitbox hitbox;

    private Animator swordAnimator;//Animator used for sword rotation
    private Rigidbody2D rb;
    private BotSensor sensor;

    // HitResponder data
    public int Damage { get => damage; }

    public override void SetState(State state) {
        isRunning = state.isActive;
    }

    private void Start()
    {
        
        swordAnimator = GetComponent<Animator>();
        rb = GetComponentInParent<Rigidbody2D>();
        sensor = GetComponentInParent<BotSensor>();
        //enemyLayer = sensor.GetEnemyLayer();
        timer = GetCoolDown();
    }
    public void AttackStep()
    {

        if (isRunning)
        {
            if(!IsPartCoolingDown())        
            {
                ResetCooldownTimer();

                // Set trigger to play animation of sword rotating 
                swordAnimator.SetTrigger("swordAttack");
                // add thrust to lunge bot forward 
                Vector2 appliedForce = new Vector2(thrustForce.x * sensor.GetNearestSensedBotDirection(), thrustForce.y);
                rb.AddRelativeForce(appliedForce, ForceMode2D.Impulse);

                // Calling check hit to validate collision
                hitbox.CheckHit();                               
            }
        }
    }

    public override void BotPartUpdate()
    {
        AttackStep();
    }

    /* HitResponder Methods */
    public bool CheckHit(HitData hitData)
    {
        // No addition checks required for sword 
        return true;
    }

    public void Response(HitData hitData)
    {
        // No response to successful hit 
    }
}

```
