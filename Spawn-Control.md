
**[FORGE ONLY AT THE MOMENT]**

EntityJS provides powerful tools for controlling entity spawning in your Minecraft world. With the `spawnPlacement` feature, you can define precise conditions and rules for where and when entities spawn, allowing you to tailor your gameplay experience to your liking. On the other hand the `biomeSpawns` event allows for easy additions/removals of biome spawns with no need for defining predicates. 

## Key Concepts

- **Spawn Conditions**: Define conditions that must be met for entities to spawn, such as biome type, light level, time of day, and proximity to specific blocks.

- **Spawn Rates**: Set the frequency at which entities spawn within specified conditions. Adjust spawn rates to control the density of entities in different areas of your world.

- **Spawn Locations**: Specify where entities can spawn by defining spawn zones or regions. You can restrict spawning to specific biomes, dimensions, or custom-defined areas.
## Example of `biomeSpawns`

To add or remove entity spawns in specific biomes, use the following **Server Script**.

This event is meant for simple additions and removals of biome spawns with no predicate conditions.

```js
//biomeSpawns Server Script
EntityJSEvents.biomeSpawns(event => {
    //Adds a spawn to the given entity type in the given biomes
    event.addSpawn('kubejs:sasuke', ['#minecraft:is_overworld'], 20, 3, 5)
    event.addSpawn('kubejs:wyrm', ['#minecraft:is_overworld'], 20, 3, 5)
    event.addSpawn('minecraft:wither_skeleton', ['#minecraft:is_overworld'], 20, 3, 5)

    //Removes the given entity type spawns from the given biomes
    event.removeSpawn('minecraft:zombie', ['#minecraft:is_overworld'])
})
```

***Even though this is a Server Script it still requires a full world restart for changes to take effect!***

---

## Example of `spawnPlacement`

The following example demonstrates how to use the `spawnPlacement` **Startup Script** to customize entity spawning.

This is more useful for editing existing spawns with more precision with the use of the predicates:

```javascript
//spawnPlacement Startup Script
EntityJSEvents.spawnPlacement(event => {
    /**
     * @param and Gives an "and" predicate with the existing spawn predicates of the given entity type.
     */
    event.and('minecraft:drowned', (entitypredicate, levelaccessor, spawntype, blockpos, randomsource) => {
        // Only add drown spawns above y level 44
        if (blockpos.y > 44) return true;
        return false;
    });

    /**
     * @param or Gives an "or" predicate to the existing spawning predicate of the given entity type
     */
    event.or('minecraft:enderman', (entitypredicate, levelaccessor, spawntype, blockpos, randomsource) => {
        // Adds an additional predicate determining if the entity is in the end dimension.
        if (levelaccessor.level.dimension != 'minecraft:the_end') return true;
        return false;
    });

    /**
     * @param replace Replaces the given entity type's spawn rules
     * Replace blaze spawns to appear in the overworld.
     */
    event.replace('minecraft:blaze', 'no_restrictions', 'world_surface', (entitypredicate, levelaccessor, spawntype, blockpos, randomsource) => {
        if (levelaccessor.level.dimension == 'minecraft:overworld') {
            return true;
        }
        return false;
    });
});
```
This script showcases various functionalities of the spawnPlacement feature, including adding spawn conditions, applying logical predicates, and replacing existing spawn rules for specific entity types.
