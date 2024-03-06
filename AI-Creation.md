
**AI Customization Events Overview:**

The AI customization events in EntityJS offer tools for shaping entity behaviors in Minecraft.

Key Events:

1. **addGoalSelectors:** Define criteria for entity behavior prioritization.

2. **addGoals:** Add specific behaviors for entities to perform.

3. **buildBrain:** Construct entity decision-making logic.

4. **buildBrainProvider:** Define entity perception and interaction capabilities.

These events enable creators to create dynamic and immersive entity behaviors in Minecraft.

---



# Add Goal Selectors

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
        'follow_behind_target', // Name of the custom goal
        1, // Priority of the goal
        /** @param {Internal.PathfinderMob} mob **/mob => { // Predicate for canUse()
            // Determines if the entity can use this goal
            return true
        },
        /** @param {Internal.PathfinderMob} mob **/mob => { // Predicate for canContinueToUse()
            // Determines if the entity can continue using this goal
            return true
        },
        true, // Whether the custom goal is interruptible
        /** @param {Internal.PathfinderMob} mob **/mob => { // Start function
            if (mob.target != null) {
                let target = mob.target.block;
                let angle = Math.atan2(mob.z - target.z, mob.x - target.x);
                let distance = 2.0;
                let x = target.x + Math.cos(angle + Math.PI) * distance;
                let z = target.z + Math.sin(angle + Math.PI) * distance;
                mob.getNavigation().moveTo(x, target.y, z, 1.0);
            }
        },
        /** @param {Internal.PathfinderMob} mob **/mob => { // Stop function
            // Stop moving
            mob.getNavigation().stop();
        },
        true, // Whether the custom goal requires an update every tick
        /** @param {Internal.PathfinderMob} mob **/mob => { // Tick function
            if (mob.target != null) {

                let target = mob.target.block;
                // Calculate the position behind the target
                let angle = Math.atan2(mob.z - target.z, mob.x - target.x);
                let distance = 2.0;
                let x = target.x + Math.cos(angle + Math.PI) * distance;
                let z = target.z + Math.sin(angle + Math.PI) * distance;
                // Update the navigation to move towards the position behind the target
                mob.getNavigation().moveTo(x, target.y, z, 1.0);
            }
        }
    );
})
```


# Add Goals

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
})

```




# Build Brain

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


# Build Brain Provider

```javascript

// buildBrainProvider Server Script
EntityJSEvents.buildBrainProvider('kubejs:wyrm', event => {
    //Adds the provided MemoryModuleType to the entity type's memories
    event.addMemory("angry_at")
    //Adds the provided SensorType to the entity type's sensors
    event.addSensor('nearest_adult')
})

```


