**Entity Attribute Modification Event Overview:**

The Entity Attribute Modification Event in EntityJS provides a mechanism for customizing entity attributes, allowing creators to fine-tune various characteristics such as health, speed, and damage for entities in their Minecraft worlds. By modifying existing attributes or adding new ones, creators gain greater control over gameplay mechanics and entity behaviors.

Key Features:
- **Attribute Modification:** Modify existing entity attributes to adjust properties such as health, damage, movement speed, and more. This enables creators to tailor entity characteristics to suit specific gameplay scenarios or balance requirements.
- **Custom Attribute Addition:** Add custom attributes to entities for enhanced control over their behavior and capabilities. Creators can introduce unique properties or mechanics by defining custom attributes not present in default entity configurations.
- **Compatibility with Existing Entities:** The event supports modification of attributes for existing mobs and custom entities created using EntityJS builders. This allows for seamless integration with both vanilla Minecraft mobs and custom entities, ensuring flexibility in attribute customization.
- **Debugging and Attribute Inspection:** Easily inspect existing attributes for entities to understand their default values and descriptions. Creators can utilize this feature to explore available attributes and make informed decisions when modifying entity properties.

```javascript
//attributes Startup Script
EntityJSEvents.attributes(event => {
    /**
     * While the entity builders come with pre-added default attributes you may
     * add your own attributes here as well for more control over your entity's attributes.
     * This also works to modify existing mob's attributes such as in this example we are modifying
     * an allay's max health.
     */
    event.modify('minecraft:allay', attribute => {
        //Overwrite an allay's max health attribute setting it to 30.
        attribute.add("minecraft:generic.max_health", 30)
    })
    //You are also able to see all existing attributes an entity may have already like so!
    event.getAttributes('allay').forEach(attribute => {
        console.log(`${attribute.descriptionId}: ${attribute.defaultValue}`)
    })
    // Returns a list of all entity types that can have their attributes modified by this event
    console.log(event.getAllTypes())
})
```

---
