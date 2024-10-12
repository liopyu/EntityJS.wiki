### Iron's Spells Mob Registration Script

<table>
  <tr>
    <td>
      This script demonstrates the dynamic registration of entities capable of casting spells from the <a href="https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks">Iron's Spells Mod</a> using the KubeJS addon, <a href="https://www.curseforge.com/minecraft/mc-mods/kubejs-irons-spells">KubeJS Iron's Spells Mod</a>.
    </td>
  </tr>
</table>

#### Startup Script:
```javascript
// Register the spellcasting entity
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'irons_spells_js:spellcasting')
        .onCancelledCast(entity => {
            // Execute code when the entity stops casting its spell
            console.log('Cancelled spellcasting')
        })
        // Cast a spell when the entity jumps
        .onLivingJump(entity => entity.initiateCastSpell(SpellRegistry.BLOOD_SLASH_SPELL.get(), 1))
})
```

<table>
  <tr>
    <td><strong>Entity Type Registration</strong></td>
    <td>Registers a new entity type, "wyrm", associated with spellcasting capabilities.</td>
  </tr>
</table>

---

### Iron's Spells Example Goal Script

<table>
  <tr>
    <td>
      This script adds custom goal selectors for Minecraft entities to use spells from Iron's Spells Mod.
    </td>
  </tr>
</table>

#### Server Script:
```javascript
EntityJSEvents.addGoalSelectors('minecraft:creeper', event => {
    event.arbitraryGoal(1, (e) => {
        return new WizardAttackGoal(e, 1, 60) // Parameters: entity, movement speed modifier, cast interval
            .setSpells(
                [Spell.of('irons_spellbooks:fang_strike')], // Attack
                [Spell.of('irons_spellbooks:slow')], // Defense
                [Spell.of('irons_spellbooks:blood_step')], // Movement
                [] // Support
            )
    })
})
```

---

### MrCrayfish's Gun Mod Compatibility

<table>
  <tr>
    <td>
      This script demonstrates integrating compatibility with <a href="https://www.curseforge.com/minecraft/mc-mods/mrcrayfishs-gun-mod">MrCrayfish's Gun Mod</a> by registering a new entity type, "mymissile", associated with the "ammo" entity. It uses Geckolib/Liolib for model, texture, and geo file support, giving you full animation and model support.
    </td>
  </tr>
</table>

#### Script:
```javascript
StartupEvents.registry("entity_type", event => {
    event.create("mymissile", "cgm:ammo")
        .onHitEntity(context => {
            // Execute code when the ammo hits an entity
            console.log(context.entity);
        })
        .explosionEnabled(true);
});
```
