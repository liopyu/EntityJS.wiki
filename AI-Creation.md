# AI Customization Events Overview

<table>
  <tr>
    <td>
      The AI customization events in EntityJS allow you to add or remove goals from any existing Mob entity as well as modify any living entity's brain logic.
    </td>
  </tr>
</table>

### Key Events

<table>
  <tr>
    <td><strong>addGoalSelectors</strong></td>
    <td>Define criteria for entity behavior prioritization.</td>
  </tr>
  <tr>
    <td><strong>addGoals</strong></td>
    <td>Add specific behaviors for entities to perform.</td>
  </tr>
  <tr>
    <td><strong>buildBrain</strong></td>
    <td>Construct entity decision-making logic.</td>
  </tr>
  <tr>
    <td><strong>buildBrainProvider</strong></td>
    <td>Define entity perception and interaction capabilities.</td>
  </tr>
</table>

---

## Add Goal Selectors

<table>
  <tr>
    <td>
      This script allows you to add or remove goals from the "wyrm" entity and define custom goals.
    </td>
  </tr>
</table>

#### Server Script:
```javascript
//addGoalSelectors Server Script
EntityJSEvents.addGoalSelectors('kubejs:wyrm', e => {
    let Player = Java.loadClass('net.minecraft.world.entity.player.Player')
    //You have the ability to add pre built goals like so to your entity. (some of many)
    e.panic(1, 0.5)
    e.floatSwim(1)
    e.meleeAttack(4, 1, true)
    e.leapAtTarget(3, 0.4)
    e.waterAvoidingRandomStroll(5, 0.4, 0.8)
    e.lookAtEntity(6, Player, 8, 0.8, false)
    e.randomLookAround(7)
    //You may also make customized goals with the customGoal builder like so
    e.customGoal(
        'follow_target', // Name of the custom goal
        1,// Priority of the custom goal
        /** @param {Internal.PathfinderMob} mob **/mob => {
            // If the entity can use this goal
            return true
        },
        /** @param {Internal.PathfinderMob} mob **/mob => {
            // If the entity can continue using this goal
            return true
        },
        true, // Is goal interruptible
        /** @param {Internal.PathfinderMob} mob **/mob => { // Start function
            // Code ran at the start of the goal 
        },
        /** @param {Internal.PathfinderMob} mob **/mob => { // Stop function
            mob.getNavigation().stop();
        },
        true, // Requires an update every tick?
        /** @param {Internal.PathfinderMob} mob **/mob => { // Tick function
            let mobAABB = mob.boundingBox.inflate(5)
            mob.level.getEntitiesWithin(mobAABB).forEach(entity => {
                if (entity == null) return
                if (entity.player && entity.distanceToEntity(mob) < 20) {
                    mob.getNavigation().moveTo(entity.block.x, entity.y, entity.z, 1.0);
                }
            })
        }
    )
    let $PanicGoal = Java.loadClass("net.minecraft.world.entity.ai.goal.PanicGoal")
    // e.removeAllGoals() //Removes all goalSelector Goals
    e.removeGoal($PanicGoal)
    e.removeGoals(context => {
        const { goal, entity } = context
        console.log(e.entity.server.tickCount)
        return goal.getClass() == $PanicGoal
    })
})
```

---

## Add Goals

<table>
  <tr>
    <td>
      This script adds new goals and target behaviors to the "wyrm" entity.
    </td>
  </tr>
</table>

#### Server Script:
```javascript
//addGoals Server Script
EntityJSEvents.addGoals("kubejs:wyrm", event => {
    let Cow = Java.loadClass('net.minecraft.world.entity.animal.Cow')
    event.hurtByTarget(1, [Cow], true, [Cow])
    event.nearestAttackableTarget(2, Cow, 5, false, false, entity => {
        return entity.age < 500
    })
    const $BreedGoal = Java.loadClass('net.minecraft.world.entity.ai.goal.BreedGoal')
    /**
     * @param arbitraryTargetGoal Enables the addition of arbitrary goals to an entity
     * It is the responsibility of the user to ensure the goal is compatible with the entity
     * the $BreedGoal for example will only work with AgeableMob instanced entities.
     */
    event.arbitraryTargetGoal(2, entity => new $BreedGoal(entity, 1))
    let $PanicGoal = Java.loadClass("net.minecraft.world.entity.ai.goal.PanicGoal")
    // event.removeAllGoals() //Removes all targetSelector goals
    event.removeGoal($PanicGoal)
    event.removeGoals(context => {
        const { goal, entity } = context
        return goal.getClass() == $PanicGoal
    })
})
```

---

## Build Brain

<table>
  <tr>
    <td>
      This script constructs the decision-making logic for the "wyrm" entity, defining its behaviors.
    </td>
  </tr>
</table>

#### Server Script:
```javascript
//buildBrain Server Script
EntityJSEvents.buildBrain('kubejs:wyrm', event => {
    //Built in behaviors are able to be added like below
    //(im no expert on building entity brains but if you were to configure one it would take a list like so)
    const activitybehaviors = [
        event.behaviors.animalMakeLove('kubejs:wyrm', 0.2),
        event.behaviors.followTemptation(entity => {
            return 1;
        }),
        event.behaviors.animalPanic(2)
    ]

    const idlebehaviors = [
        event.behaviors.animalPanic(2)
    ]
    const corebehaviors = [
        event.behaviors.meleeAttack(5)
    ]

    //Add activity behaviors via a list
    event.addActivity('minecraft:panic', 1, activitybehaviors)

    //Add idle behaviors via a list
    event.idleActivity(1, idlebehaviors)

    //Add core behaviors via a list
    event.coreActivity(1, corebehaviors)
})
```

---

## Build Brain Provider

<table>
  <tr>
    <td>
      This script defines the perception and memory logic for the "wyrm" entity by adding memory and sensor modules.
    </td>
  </tr>
</table>

#### Server Script:
```javascript
// buildBrainProvider Server Script
EntityJSEvents.buildBrainProvider('kubejs:wyrm', event => {
    //Adds the provided MemoryModuleType to the entity type's memories
    event.addMemory("angry_at")
    //Adds the provided SensorType to the entity type's sensors
    event.addSensor('nearest_adult')
})
```
