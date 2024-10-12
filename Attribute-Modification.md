# **Attribute Modification Overview**

<table>
  <tr>
    <td>
      The Entity Attribute Modification Event in EntityJS provides a mechanism for customizing entity attributes, allowing creators to fine-tune various characteristics such as health, speed, and damage for entities in their Minecraft worlds. By modifying existing attributes or adding new ones, creators gain greater control over gameplay mechanics and entity behaviors.
    </td>
  </tr>
</table>

## Key Features

<table>
  <tr>
    <td><strong>Attribute Modification</strong></td>
    <td>Modify existing entity attributes to adjust properties such as health, damage, movement speed, and more. This enables creators to tailor entity characteristics to suit specific gameplay scenarios or balance requirements.</td>
  </tr>
  <tr>
    <td><strong>Compatibility with Existing Entities</strong></td>
    <td>The event supports modification of attributes for existing mobs and custom entities created using EntityJS builders. This allows for seamless integration with both vanilla Minecraft mobs and custom entities, ensuring flexibility in attribute customization.</td>
  </tr>
  <tr>
    <td><strong>Debugging and Attribute Inspection</strong></td>
    <td>Easily inspect existing attributes for entities to understand their default values and descriptions. Creators can utilize this feature to explore available attributes and make informed decisions when modifying entity properties.</td>
  </tr>
</table>

---

## Attribute Script Example:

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
    //You are able to see existing attributes an entity may already have like so
    event.getAttributes('allay').forEach(attribute => {
        console.log(`Allay Attribute: ${attribute.descriptionId}: ${attribute.defaultValue}`)
    })
    // Returns a list of all entity types that can have their attributes modified by this event
    console.log(event.getAllTypes())
})
