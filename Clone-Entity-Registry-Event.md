

# **Custom Entity Registration** 🧪

> The `createCustom` method can register and copy any entity class that extends Minecraft's base `Entity` class. It gives you the normal entity-type builder, direct access to the matching modification builder, optional EntityJS/Geo-style visuals, custom renderer/model factories, and dynamic method overrides for copied-class behavior.

---

## Overview 🧬

These entities inherit the behavior of the provided class. You can keep EntityJS' model/texture/animation callbacks, reuse a vanilla renderer, provide your own renderer or model factory, or override selected Java methods on the copied class.

```js
let EntityAmphithere = Java.loadClass("com.github.alexthe666.iceandfire.entity.EntityAmphithere")
StartupEvents.registry('entity_type', event => {
    event.createCustom('wyrm', EntityAmphithere, modifyBuilder => {
        modifyBuilder.tick(entity => {
            console.log(entity.type)
        })
    })
})
```

Once registered, the entity functions normally using the copied class' logic. On the client side, EntityJS chooses the render path you configured on the builder.

---

## Class or Class Name

`createCustom` accepts either a loaded Java class or a fully qualified class-name string.

```javascript
let Creeper = Java.loadClass("net.minecraft.world.entity.monster.Creeper")

StartupEvents.registry("entity_type", event => {
    event.createCustom("class_creeper", Creeper, modifyBuilder => {})

    event.createCustom("string_creeper", "net.minecraft.world.entity.monster.Creeper", modifyBuilder => {})
})
```

The string form is useful when you do not want a top-level `Java.loadClass` for the copied entity class. Client-only renderer and model classes used in renderer/model setup still need a client environment check.

---
# ⚠️Important
## GeckoLib Dummy Entity 📦

When working with GeckoLib animation callbacks like `addAnimationController`, the passed-in entity is not your original one, but a **client-side dummy** used for modeling purposes.

To access your original server-side logic while inside these geckolib animation callbacks, use:

```js
  entity.originalEntity
```

To convert from the original entity back into the wrapped GeckoLib proxy (useful in mixed contexts like utilizing Geckolib's Animatable methods such as `triggerAnimation`), use:

```js
  originalEntity.getAnimatableEntity().triggerAnimation('exampleController', 'spawning')
```


---

## Example 🧪

```js
let Zombie = Java.loadClass("net.minecraft.world.entity.monster.Zombie")
StartupEvents.registry("entity_type", event => {
    event.createCustom("wyrm", Zombie, modifyBuilder => {})
        .sized(1, 1)
        .addAnimationController('exampleController', 1, controllerEvent => {
            controllerEvent.addTriggerableAnimation('spawn', 'spawning', 'default');
            if (controllerEvent.entity.originalEntity.hurtTime > 0) {
            } else {
                controllerEvent.thenLoop('idle');
            }
            return true;
        })
        .textureResource(entity => {
            if (entity.originalEntity.hurtTime > 0) {
                entity.triggerAnimation('exampleController', 'spawning')
            }
            return "kubejs:textures/entity/wyrm.png"
        })
        .scaleModelForRender(context => {
            const { entity, widthScale, heightScale, poseStack, model, isReRender, partialTick, packedLight, packedOverlay } = context
            poseStack.scale(0.5, 0.5, 0.5)
        })
})
```

---


## Recommended: Use `createCustom` with `modifyBuilder` 🧠

While `createCustom` still gives you access to base `EntityType` builder methods such as `sized`, `clientTrackingRange`, `mobCategory`, and GeckoLib visuals, you can now also **directly modify behavior** using the `modifyBuilder` callback parameter.

This allows you to attach logic such as `tick`, `onRemovedFromWorld`, `canFreeze`, and more — all in the same place you define your custom entity — without needing to register a separate `EntityJSEvents.modifyEntity` handler.

### Example

```javascript
event.createCustom('wyrm', Villager, modifyBuilder => {
    modifyBuilder.tick(entity => {
        console.log(entity.type)
    })

    modifyBuilder.onRemovedFromWorld(entity => {
        console.log(entity.id + " was removed")
    })

    modifyBuilder.canFreeze(entity => false)
})
```
---

## Dynamic Method Overrides

For copied-class methods that are not exposed as normal builder callbacks, use `builder.override(methodKey, callback)`.

```javascript
let Creeper = Java.loadClass("net.minecraft.world.entity.monster.Creeper")

StartupEvents.registry("entity_type", event => {
    let builder = event.createCustom("charged_creeper", Creeper, modifyBuilder => {
        modifyBuilder.canFreeze(entity => false)
    })

    builder.override("isPowered()", context => {
        return true
    })

    builder.override("getSwelling(float)", context => {
        let partialTick = context.get("arg0")
        return Math.min(1, context.superCall(partialTick) + 0.15)
    })
})
```

See <a href="https://github.com/liopyu/EntityJS/wiki/Dynamic-CreateCustom-Overrides" target="_blank" rel="noopener noreferrer">Dynamic <code>createCustom</code> Overrides</a> for method key rules, context fields, `superCall`, abstract classes, and performance notes.

---

## Custom Renderers and Models

`createCustom` builders can choose a renderer/model path directly:

<table>
  <tr><td><code>setRendererClass(RendererClass)</code></td><td>Use an <code>EntityRenderer</code> class.</td></tr>
  <tr><td><code>setRenderer(context =&gt; renderer)</code></td><td>Use a renderer factory.</td></tr>
  <tr><td><code>setRendererFromType(entityType)</code></td><td>Reuse another entity type's renderer.</td></tr>
  <tr><td><code>setModel(context =&gt; model)</code></td><td>Use a model factory, usually with <code>context.bakeLayer(...)</code>.</td></tr>
</table>

```javascript
StartupEvents.registry("entity_type", event => {
    let builder = event.createCustom("renderer_creeper", "net.minecraft.world.entity.monster.Creeper", modifyBuilder => {})

    if (Platform.isClientEnvironment()) {
        builder.setRendererFromType("minecraft:creeper")
    }
})
```

See <a href="https://github.com/liopyu/EntityJS/wiki/Custom-Entity-Renderers-and-Models" target="_blank" rel="noopener noreferrer">Custom Entity Renderers and Models</a> for renderer factories, model factories, context helpers, and client-only loading notes.

---

## Notes 🗒️
* Entity AI, and base logic are derived from the class you provide.
* This works on entity classes that extend Minecraft's base `Entity` class.
* Prefer normal builder callbacks when EntityJS exposes one. Use `.override()` for copied-class methods that do not have a builder callback.
* Hot callbacks and dynamic overrides use faster callback wrappers so Rhino does not have to adapt the same script callback every tick or render frame.

---
