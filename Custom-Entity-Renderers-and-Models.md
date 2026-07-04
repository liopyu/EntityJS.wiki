> `createCustom` entities can now choose how their client renderer is created without relying only on EntityJS' GeckoLib-style model/resource callbacks.

---

## Renderer Options

<table>
  <tr>
    <td><strong><code>setRendererClass(RendererClass)</code></strong></td>
    <td>Instantiates an <code>EntityRenderer</code> class with Minecraft's renderer context.</td>
  </tr>
  <tr>
    <td><strong><code>setRenderer(context =&gt; renderer)</code></strong></td>
    <td>Uses a script factory when the renderer needs custom constructor logic.</td>
  </tr>
  <tr>
    <td><strong><code>setRendererFromType(entityType)</code></strong></td>
    <td>Reuses the renderer already registered for another entity type.</td>
  </tr>
</table>

Only one renderer path is active at a time. Calling `setRendererClass`, `setRenderer`, `setRendererFromType`, or `setModel` clears the other custom renderer/model choice.

After running `/probejs dump`, `setRendererClass("")` can suggest renderer class names that are available in your client runtime. The suggestions are filtered to classes EntityJS can load and instantiate, but plain strings are still accepted for custom or later-loaded renderers.

---

## Model Options

<table>
  <tr>
    <td><strong><code>setModel(context =&gt; model)</code></strong></td>
    <td>Uses a script factory. This is the path to use when the model needs a baked layer or constructor arguments.</td>
  </tr>
</table>

Most vanilla model classes need constructor arguments, so model setup goes through `setModel(context => model)` instead of a model-class shortcut.

---

## Client-Side Class Loading

Client renderer and model classes do not exist on a dedicated server. Load them only in a client environment check.

```javascript
StartupEvents.registry('entity_type', event => {
    let Creeper = Java.loadClass('net.minecraft.world.entity.monster.Creeper')
    let builder = event.createCustom('stormglass_creeper', Creeper, modify => {
        modify.canFreeze(entity => false)
    })

    builder
        .mobCategory('monster')
        .sized(0.6, 1.7)
        .clientTrackingRange(8)
        .updateInterval(2)

    if (Platform.isClientEnvironment()) {
        let CreeperRenderer = Java.loadClass('net.minecraft.client.renderer.entity.CreeperRenderer')
        builder.setRendererClass(CreeperRenderer)
    }
})
```

---

## Renderer Factory

Use `setRenderer` when the renderer needs a custom constructor or additional setup.

```javascript
StartupEvents.registry('entity_type', event => {
    let Creeper = Java.loadClass('net.minecraft.world.entity.monster.Creeper')
    let builder = event.createCustom('factory_creeper', Creeper, modify => {})

    if (Platform.isClientEnvironment()) {
        let CreeperRenderer = Java.loadClass('net.minecraft.client.renderer.entity.CreeperRenderer')

        builder.setRenderer(context => {
            return new CreeperRenderer(context.rendererContext)
        })
    }
})
```

The renderer factory context includes:

<table>
  <tr><td><code>context.rendererContext</code></td><td>The vanilla <code>EntityRendererProvider.Context</code>.</td></tr>
  <tr><td><code>context.builder</code></td><td>The custom entity builder.</td></tr>
  <tr><td><code>context.id</code></td><td>The entity type id.</td></tr>
  <tr><td><code>context.bakeLayer(layer)</code></td><td>Bakes a model layer into a <code>ModelPart</code>.</td></tr>
  <tr><td><code>context.getModelSet()</code></td><td>Returns Minecraft's entity model set.</td></tr>
  <tr><td><code>context.getItemRenderer()</code></td><td>Returns Minecraft's item renderer.</td></tr>
  <tr><td><code>context.getBlockRenderDispatcher()</code></td><td>Returns the block render dispatcher.</td></tr>
  <tr><td><code>context.getItemInHandRenderer()</code></td><td>Returns the item-in-hand renderer.</td></tr>
  <tr><td><code>context.getResourceManager()</code></td><td>Returns the resource manager.</td></tr>
  <tr><td><code>context.getModelManager()</code></td><td>Returns the model manager.</td></tr>
  <tr><td><code>context.getEntityRenderDispatcher()</code></td><td>Returns the entity render dispatcher.</td></tr>
  <tr><td><code>context.getFont()</code></td><td>Returns the font renderer.</td></tr>
</table>

---

## Model Factory

Use `setModel` when the model needs a baked layer.

```javascript
StartupEvents.registry('entity_type', event => {
    let Creeper = Java.loadClass('net.minecraft.world.entity.monster.Creeper')
    let builder = event.createCustom('model_creeper', Creeper, modify => {})

    if (Platform.isClientEnvironment()) {
        let CreeperModel = Java.loadClass('net.minecraft.client.model.CreeperModel')
        let ModelLayers = Java.loadClass('net.minecraft.client.model.geom.ModelLayers')

        builder.setModel(context => {
            return new CreeperModel(context.bakeLayer(ModelLayers.CREEPER))
        })
    }
})
```

`setModel` receives the same helper methods as `setRenderer`.


