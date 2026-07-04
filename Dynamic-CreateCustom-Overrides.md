> `createCustom` builders can now override individual non-final entity methods with `.override(methodKey, callback)`.

---

## What This Is For

Use `.override()` when you are copying a vanilla or modded entity class and need to change a method that is not exposed by the normal EntityJS builder callbacks.

```javascript
let Creeper = Java.loadClass('net.minecraft.world.entity.monster.Creeper')

StartupEvents.registry('entity_type', event => {
    let builder = event.createCustom('charged_copy', Creeper, modify => {
        modify.canFreeze(entity => false)
    })

    builder.override('isPowered()', context => {
        return true
    })
})
```

For normal EntityJS hooks such as `tick`, `onHurt`, `canFreeze`, `isSunBurnTick`, or `finishConversion`, prefer the regular builder callback when one exists. `.override()` is a reliable backup for class methods that are not already part of the entity builder.

---

## Method Keys

The method key is the Java method name plus its parameter types, without a return type.

<table>
  <tr><td><code>isPowered()</code></td><td>No-argument method.</td></tr>
  <tr><td><code>getSwelling(float)</code></td><td>One primitive float argument.</td></tr>
  <tr><td><code>isFood(net.minecraft.world.item.ItemStack)</code></td><td>Uses the fully qualified class name for object parameters.</td></tr>
  <tr><td><code>getBreedOffspring(net.minecraft.server.level.ServerLevel,net.minecraft.world.entity.AgeableMob)</code></td><td>Multiple arguments are comma-separated with no spaces required.</td></tr>
</table>

EntityJS validates the key at startup. Final classes, final methods, static methods, hidden stability-sensitive methods, and methods outside the copied class tree cannot be registered.

After running `/probejs dump`, ProbeJS can suggest valid method keys for many copied entity classes.

---

## Override Context

The callback receives an `EntityJSDynamicOverrideContext`.

<table>
  <tr><td><code>context.entity</code></td><td>The entity instance.</td></tr>
  <tr><td><code>context.method</code></td><td>The resolved method key.</td></tr>
  <tr><td><code>context.args</code></td><td>An object containing all arguments.</td></tr>
  <tr><td><code>context.arg0</code>, <code>context.arg1</code></td><td>Fallback argument names, always available.</td></tr>
  <tr><td><code>context.get('arg0')</code></td><td>Reads an argument by name.</td></tr>
  <tr><td><code>context.superCall(...args)</code></td><td>Calls the original method implementation.</td></tr>
</table>

When EntityJS can find useful parameter names, those names are also exposed directly on `context` and through `context.get(name)`. `arg0`, `arg1`, and so on are always present.

---

## Calling Vanilla Logic

`context.superCall()` calls the original implementation once and caches the result for that override invocation. If you pass arguments, those replace the original arguments for the super call.

```javascript
let Creeper = Java.loadClass('net.minecraft.world.entity.monster.Creeper')

StartupEvents.registry('entity_type', event => {
    let builder = event.createCustom('soft_swell_creeper', Creeper, modify => {})

    builder.override('getSwelling(float)', context => {
        let partialTick = context.get('arg0') || 0
        let vanilla = context.superCall(partialTick) || 0
        // For 1.21+ change entity.age to entity.tickCount for this example
        let pulse = (Math.sin((context.entity.age + partialTick) * 0.35) + 1) * 0.08

        return Math.min(1, vanilla * 0.55 + pulse)
    })
})
```

`EntityJSUtils.superCall()` is also available inside EntityJS override/callback frames, but the dynamic override context form is clearer when using `.override()`.

---

## Abstract Entity Classes

`createCustom` can be pointed at abstract entity classes. If an abstract method is not supplied, EntityJS generates a default stub and logs a warning. For real behavior, override every abstract method the entity needs.

```javascript
let Animal = Java.loadClass('net.minecraft.world.entity.animal.Animal')

StartupEvents.registry('entity_type', event => {
    let builder = event.createCustom('simple_animal_copy', Animal, modify => {})

    builder.override('isFood(net.minecraft.world.item.ItemStack)', context => {
        return context.arg0.id == 'minecraft:wheat'
    })

    builder.override('getBreedOffspring(net.minecraft.server.level.ServerLevel,net.minecraft.world.entity.AgeableMob)', context => {
        return null
    })
})
```

Abstract methods do not have a vanilla super implementation, so `context.superCall()` is not useful for those methods.

---

## String Class Names

`createCustom` accepts either a Java class or a fully qualified class-name string.

```javascript
StartupEvents.registry('entity_type', event => {
    event.createCustom('string_creeper', 'net.minecraft.world.entity.monster.Creeper', modify => {})
        .mobCategory('monster')
        .sized(0.6, 1.7)
})
```

The string form is useful when you want to avoid keeping a top-level `Java.loadClass` variable for the copied entity class. Client-only renderer and model classes used in renderer/model setup still need client environment checks.

---

## How It Runs

When a `createCustom` builder has dynamic overrides, EntityJS generates a runtime subclass for the copied entity class and routes only the selected methods through the override runtime. The method catalog is validated once, super bridge lookups are cached, and callback wrappers avoid the slow Rhino proxy path for common hot callbacks.

This matters for methods that can run every tick or every render frame: the entity still behaves like the copied Java class, and only the methods you override pay the script callback cost.
