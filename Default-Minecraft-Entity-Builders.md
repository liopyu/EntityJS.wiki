These builders for various Minecraft mobs come with the flexibility to enable or disable the built-in goals and behaviors associated with each mob. Goals and behaviors define the actions and AI logic that the mobs perform in the game world.


```js
// Entity Registration Example (models/textures not included however Blockbench CEM Entity Plugin
// can provide these.)
StartupEvents.registry('entity_type', event => {
    event.create('custom_zombie', 'minecraft:zombie') // Basic Zombie Entity
    event.create('custom_allay', 'minecraft:allay') // Basic AllayEntity
    event.create('custom_axolotl', 'minecraft:axolotl') // Basic Axolotl Entity
    event.create('custom_bat', 'minecraft:bat') // Basic Bat Entity
    event.create('custom_bee', 'minecraft:bee') // Basic Bee Entity
    event.create('custom_blaze', 'minecraft:blaze') // Basic Blaze Entity
    event.create('custom_boat', 'minecraft:boat') // Basic Boat Entity
    event.create('custom_cat', 'minecraft:cat') // Basic Cat Entity
    event.create('custom_camel', 'minecraft:camel') // Basic Camel Entity (1.20.1+)
    event.create('custom_chicken', 'minecraft:chicken') // Basic Chicken Entity
    event.create('custom_cow', 'minecraft:cow') // Basic Cow Entity
    event.create('custom_creeper', 'minecraft:creeper') // Basic Creeper Entity
    event.create('custom_dolphin', 'minecraft:dolphin') // Basic Dolphin Entity
    event.create('custom_donkey', 'minecraft:donkey') // Basic Donkey Entity
    event.create('custom_enderman', 'minecraft:enderman') // Basic Enderman Entity
    event.create('custom_evoker', 'minecraft:evoker') // Basic Evoker Entity
    event.create('custom_ghast', 'minecraft:ghast') // Basic Ghast Entity
    event.create('custom_goat', 'minecraft:goat') // Basic Goat Entity
    event.create('custom_guardian', 'minecraft:guardian') // Basic Guardian Entity
    event.create('custom_horse', 'minecraft:horse') // Basic Horse Entity
    event.create('custom_illusioner', 'minecraft:illusioner') // Basic Illusioner Entity
    event.create('custom_iron_golem', 'minecraft:iron_golem') // Basic Iron Golem Entity
    event.create('custom_panda', 'minecraft:panda') // Basic Panda Entity
    event.create('custom_parrot', 'minecraft:parrot') // Basic Parrot Entity
    event.create('custom_eye_of_ender', 'minecraft:eye_of_ender') // Basic Eye of Ender Entity
    event.create('custom_wither', 'minecraft:wither') // Basic Wither Entity
    event.create('custom_piglin', 'minecraft:piglin') // Basic Piglin Entity
    event.create("custom_slime", "minecraft:slime") // Basic Slime Entity
})
```

## Enabling/Disabling Default Entity Goals

This section describes how all entities registered using the provided builder have the option to enable or disable default entity goals. By default, these goals are enabled, but modders can choose to disable them using the `.defaultGoals(false)` option. This feature allows for fine-tuning entity behavior to better suit specific mod requirements.

```js
StartupEvents.registry('entity_type', event => {
    event.create('custom_zombie', 'minecraft:zombie')
        .defaultBehaviourGoals(false)
        .defaultGoals(false)
})
```

## Ender Eye Builder

This section showcases a builder for creating a custom Ender Eye projectile entity. The Ender Eye is an item typically used to locate strongholds in Minecraft. With this builder, modders can customize various aspects of the Ender Eye entity, such as its behavior when thrown and the sound it plays.

```js
StartupEvents.registry('entity_type', event => {
    event.create('projectile', "minecraft:eye_of_ender")
        .item(item => {
            item.signalTo(context => {
                const { level, player, hand } = context
                return // Some BlockPos for the eye to navigate to when thrown
            })
            item.playSoundOverride(null, "ambient.basalt_deltas.additions", "ambient", 1, 1)
        })
        .getItem(entity => {
            // Defaults to the item created in the builder, if .noItem() is used to disable the item's automatic 
            // creation it will default to minecraft's eye of ender.
            // Use information about the entity provided by the context.
            return Item.of('minecraft:eye_of_ender')// Some ItemStack
        })
})
```