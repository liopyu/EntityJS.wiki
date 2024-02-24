# Spawn Control with EntityJS

EntityJS provides powerful tools for controlling entity spawning in your Minecraft world. With the `spawnPlacement` feature, you can define precise conditions and rules for where and when entities spawn, allowing you to tailor your gameplay experience to your liking.

## Key Concepts

- **Spawn Conditions**: Define conditions that must be met for entities to spawn, such as biome type, light level, time of day, and proximity to specific blocks.

- **Spawn Rates**: Set the frequency at which entities spawn within specified conditions. Adjust spawn rates to control the density of entities in different areas of your world.

- **Spawn Locations**: Specify where entities can spawn by defining spawn zones or regions. You can restrict spawning to specific biomes, dimensions, or custom-defined areas.

## Example Script

The following example demonstrates how to use the `spawnPlacement` **Startup Script** to customize entity spawning:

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

## Next Steps

Ready to customize entity spawning in your Minecraft world? Dive into the [Spawn Control API documentation](#) for detailed information on available methods and parameters.

If you're new to JavaScript or need help getting started, explore the [Spawn Control Examples](#) for practical demonstrations and sample code snippets.

Experiment with different spawn conditions and rules to create unique gameplay experiences tailored to your preferences.
