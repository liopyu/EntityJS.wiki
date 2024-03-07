### Iron's Spells Mobs Registration Script
This script showcases the dynamic registration of entities capable of casting spells from the [Iron's Spells Mod](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks) using the KubeJS addon, [KubeJS Iron's Spells Mod](https://www.curseforge.com/minecraft/mc-mods/kubejs-irons-spells) addon.

```javascript
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'irons_spells_js:spellcasting')
        .onCancelledCast(entity => {
            //Execute code when the entity stops casting it's spell
            console.log('Cancelled spellcasting')
        })
})
```

#### Description:
  
- **Entity Type Registration**: Registers a new entity type, "wyrm", associated with spellcasting capabilities.