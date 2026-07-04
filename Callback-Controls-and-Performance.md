> New EntityJS callback helpers make it easier to call vanilla behavior, cancel supported callbacks, set return values, and keep hot callbacks from going through the slower Rhino proxy path every tick or render frame.

---

## `EntityJSUtils.superCall()`

`EntityJSUtils.superCall()` calls the vanilla fallback for the currently executing EntityJS override frame.

```javascript
EntityJSEvents.modifyEntity(event => {
    event.modify('minecraft:skeleton', builder => {
        builder.isSunBurnTick(entity => {
            let vanilla = EntityJSUtils.superCall()
            return false
        })
    })
})
```

For dynamic `createCustom().override(...)` callbacks, prefer `context.superCall(...)` because it can receive replacement arguments and is easier to read beside `context.args`.

---

## `EntityJSUtils.getCallbackInfo()`

Some mixin-backed builder callbacks expose callback controls. You can use them directly through `EntityJSUtils.getCallbackInfo()` or, for contexts that support it, through the context convenience methods.

<table>
  <tr><td><code>cancel()</code></td><td>Cancels the current callback when the underlying mixin callback is cancellable.</td></tr>
  <tr><td><code>setReturnValue(value)</code></td><td>Sets the return value for a returnable callback.</td></tr>
  <tr><td><code>isCancelled()</code></td><td>Returns whether the current callback has been cancelled.</td></tr>
  <tr><td><code>hasReturnValue()</code></td><td>Returns whether a return value has been set.</td></tr>
  <tr><td><code>returnValue()</code></td><td>Returns the value set by <code>setReturnValue</code>.</td></tr>
</table>

If a callback is not cancellable or has no return value, EntityJS logs the problem once instead of crashing the script.

```javascript
EntityJSEvents.modifyEntity(event => {
    event.modify('minecraft:warden', builder => {
        builder.ignoreExplosion(entity => {
            EntityJSUtils.getCallbackInfo().setReturnValue(true)
            return true
        })
    })
})
```

---

## Context Convenience Methods

Contexts that implement callback controls can call the same helpers directly.

```javascript
EntityJSEvents.modifyEntity(event => {
    event.modify('minecraft:zombie', builder => {
        builder.canCollideWith(context => {
            if (context.entity.isInvisible()) {
                context.setReturnValue(false)
                return false
            }

            return context.superCall()
        })
    })
})
```

---

## Busy Callback Performance

EntityJS now wraps script callbacks into faster direct invokers for common callback shapes:

<table>
  <tr><td><code>Function</code></td><td>Callbacks that return a value, such as <code>scale</code>, <code>renderType</code>, or dynamic override callbacks.</td></tr>
  <tr><td><code>Consumer</code></td><td>Callbacks that run logic and return nothing, such as <code>tick</code> or render hooks.</td></tr>
  <tr><td><code>BooleanCallback</code> / <code>Predicate</code></td><td>Boolean decisions such as <code>isSunBurnTick</code>, <code>canFreeze</code>, <code>isConverting</code>, and goal predicates.</td></tr>
  <tr><td>EntityJS functional interfaces</td><td>Animation predicates/listeners and similar single-method interfaces.</td></tr>
</table>

The important script-facing result is simple: you can still write normal KubeJS callbacks, but EntityJS avoids making Rhino re-discover and adapt those callbacks every single tick or render frame.

