##  Importing the package
To apply tweaks you first need to have the package imported: <br />
```import mods.angrymobs.AITweaks;```

##  More information
In order for Attack related tweaks to do anything the mob will have to have an HurtByTarget AI goal.

- `priority` represents the priority of the AI goal. <br />
- `attackDamage` represents amount of damage the attack does. (1.0F = half a heart) <br />

## Adding Melee Attack Tweak
To add a melee attack AI you call the `addMeleeAttackTweak` method which uses the following parameters:<br />
```MCEntityType entity, int priority, double speed, float attackDamage, boolean useLongMemory```<br /> 
- `useLongMemory` represents if the mob will lose interest when it can't find you / see you. (Most vanilla mobs have it set to false) <br />
- `speed` represents the speed at which the mob move to you when attacking. <br /> 

Usually the attack goals have a priority of 1.<br />
An example would be the following: <br />
`AITweaks.addMeleeAttackTweak(<entitytype:minecraft:chicken>, 1, 1.0F, 1.0D, false);` <br />
Which will add the melee AI goal to chickens <br />

## Adding Projectile Attack Tweak
To add a projectile attack AI you call the `addProjectileAttackTweak` method which uses the following parameters:<br />
```MCEntityType entity, MCEntityType projectileEntity, String soundLocation, int priority, float attackDamage, float velocity```<br /> 
- `soundLocation` represents the location of the sound that gets played when a projectile is shot. (Example: `minecraft:entity.arrow.shoot`) <br />
- `velocity` represents the velocity of the projectile shot. <br /> 

Usually the attack goals have a priority of 1.<br />
An example would be the following: <br />
`AITweaks.addProjectileAttackTweak(<entitytype:minecraft:chicken>, <entitytype:minecraft:egg>, "minecraft:entity.egg.throw", 1, 1.0F, 1.0F);` <br />
Which will add the projectile AI goal to chickens that makes them shoot eggs at you when angry<br />


## Adding Hurt By Target Tweak
To add Hurt By Target AI you call the `addHurtByTargetTweak` method which uses the following parameters:<br />
```MCEntityType entity, int priority, boolean callReinforcements```<br /> 
- `callReinforcements` represents the ability for the mob to call in reinforcements if it gets attacked. <br />

Usually the Hurt By Target goals have a priority of 1.<br />
An example would be the following: <br />
`AITweaks.addHurtByTargetTweak(<entitytype:minecraft:chicken>, 1, true);` <br />
Which will add the Hurt By Target AI goal so that they attack back when attacked.<br />

## Adding Leap At Target Tweak
To add Leap At Target AI you call the `addLeapTweak` method which uses the following parameters:<br />
```MCEntityType entity, int priority, float leapMotion```<br /> 
- `leapMotion` represents how high the mob will jump. <br />

Usually the leaping goals have a priority of 4.<br />
An example would be the following: <br />
`AITweaks.addLeapTweak(<entitytype:minecraft:chicken>, 4, 0.3F);` <br />
Which will add the Leap At Target AI goal so that the chicken will jump at it's target.<br />

## Adding Attack Nearest Target Tweak
To add Attack Nearest Target AI you call the `addAttackNearestTweak` method which uses the following parameters:<br />
```MCEntityType entity, MCEntityType targetEntity, int priority, boolean checkSight```<br /> 
- `targetEntity` represents the entity the mob will actively target. (This needs to be a living entity. So you can't target projectiles / items) <br />
- `checkSight` represents if the mob will only attack nearby targets. (This is usually set to true)<br />

Usually the Attack Nearest Target goals have a priority of 2.<br />
An example would be the following: <br />
`AITweaks.addAttackNearestTweak(<entitytype:minecraft:chicken>, <entitytype:minecraft:player>, 2, true);` <br />
Which will add the Attack Nearest Target AI goal so that the chicken actively attack set target.<br />

## Example
You can find an example script [here](https://gist.github.com/Mrbysco/371f6f7e49a3698c500887a7aeb6d670)