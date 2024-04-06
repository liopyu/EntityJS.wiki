### Iron's Spells Mob Registration Script
This script showcases the dynamic registration of entities capable of casting spells from the [Iron's Spells Mod](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks) using the KubeJS addon, [KubeJS Iron's Spells Mod](https://www.curseforge.com/minecraft/mc-mods/kubejs-irons-spells).

(Due to package changes this is only implimented in versions EntityJS 1.20.1-0.0.8/1.19.2-0.0.9 and below until KubeJS Iron's Spells Mod 1.1.3+ is released)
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