Entity registration in KubeJS allows you to define and customize entities within your Minecraft world dynamically. With EntityJS, you can create, modify, and manage entities using simple JavaScript scripts, providing flexibility and control over your gameplay experience.

## Overview

Entity registration is a key feature of EntityJS, enabling you to define custom entities or modify existing ones to suit your needs. Whether you want to introduce new creatures, NPCs, or monsters, EntityJS provides a versatile framework for entity management.

## Builder Types:

```js
// Entity Registration Example
StartupEvents.registry('entity_type', event => {
    /**
     * - LivingEntity Builder for creating living entities.
     * - PathfinderMob Builder for creating mobs with pathfinding abilities.
     * - AgeableMob Builder for creating ageable mobs like animals.
     * - Arrow Builder for creating custom arrows.
     * - Projectile builder for creating custom projectiles.
     */
    event.create('liolib:bat', 'entityjs:living') // LivingEntity Builder
    event.create('sasuke', 'entityjs:mob') // PathfinderMob Builder
    event.create('wyrm', 'entityjs:animal') // AgeableMob Builder
    event.create('arrow', "entityjs:arrow") // Arrow Builder
    event.create('projectile', "entityjs:projectile") // Projectile builder
})
```

## Builders Overview

- **LivingEntity Builder:** Used for creating living entities with basic attributes and behaviors.
- **PathfinderMob Builder:** Enables the creation of mobs with pathfinding abilities for navigation.
- **AgeableMob Builder:** Specifically tailored for creating ageable mobs like animals, capable of growing and breeding.
- **Arrow Builder:** Allows the customization of arrows, including projectile behavior and visual effects.
- **Projectile Builder:** Provides the flexibility to define custom projectiles with specific characteristics and behaviors.
- **More To Come...**

## Features

- **Dynamic Entity Creation:** Define custom entities on the fly using JavaScript scripts.
- **Builder Options:** Access various builder options to specify entity types and behaviors.
- **Flexible Configuration:** Customize entity attributes, AI, and appearance to match your gameplay vision.
- **Integration with LioLib:** Utilize Geckolib 4 fork for advanced animations and visual effects.
