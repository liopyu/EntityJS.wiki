### Iron's Spells Mob Registration Script
This script showcases the dynamic registration of entities capable of casting spells from the [Iron's Spells Mod](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks) using the KubeJS addon, [KubeJS Iron's Spells Mod](https://www.curseforge.com/minecraft/mc-mods/kubejs-irons-spells).

```javascript
//Register the spellcasting entity
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'irons_spells_js:spellcasting')
        .onCancelledCast(entity => {
            //Execute code when the entity stops casting it's spell
            console.log('Cancelled spellcasting')
        })
        //Cast a spell for example when the entity jumps
        .onLivingJump(entity => entity.initiateCastSpell(SpellRegistry.BLOOD_SLASH_SPELL.get(), 1))
})
```
  
- **Entity Type Registration**: Registers a new entity type, "wyrm", associated with spellcasting capabilities.

## MrCrayfish's Gun Mod Compatibility

This script demonstrates how to integrate compatibility with MrCrayfish's Gun Mod by registering a new entity type, "mymissile", associated with the "missile" entity from the mod. This uses geckolib/liolib model/texture/geo files as any other geo entity would giving you full geckolib animation/model support.

### Script:
```javascript
StartupEvents.registry("entity_type", event => {
    event.create("mymissile", "cgm:missile")
        .onHitEntity(context => {
            // Execute code when the missile hits an entity
            console.log(context.entity);
        })
        .setWeapon("minecraft:diamond")
        .explosionEnabled(true);
});
```