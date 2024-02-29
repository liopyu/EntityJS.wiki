### Adding a Simple Animation Controller

To incorporate animations into entities, you'll need an animation controller. Here's how you can add a basic controller to manage animations for an entity type named "wyrm":

```javascript
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'entityjs:animal')
        .addAnimationController('exampleController', 1, event => {
            // Define conditions for animation playback
            if (event.entity.hurtTime > 0) {
                event.thenPlayAndHold('spawn'); // Play "spawn" animation and hold
            } else {
                event.thenLoop('idle'); // Loop "idle" animation
            }
            return true; // Indicate successful animation setup
        });
});
```

Explanation:
- The `addAnimationController` method adds a new animation controller named "exampleController" to the "wyrm" entity type.
- The controller's `translationTicksLength` is set to 1, indicating a short transition between animations.
- Inside the controller's setup function, conditions are defined to determine which animation to play based on the entity's state.
- If the entity is currently in a hurt state (`hurtTime > 0`), the "spawn" animation is played and held on the last frame.
- Otherwise, the "idle" animation is looped indefinitely.

This simple example demonstrates how to set up a basic animation controller to manage animations for an entity. You can expand upon this foundation to create more complex animation behaviors and sequences as needed.

---

### Setting Up Triggerable Animations

Triggerable animations provide a way to dynamically play animations based on specific events or conditions. Here's how you can set up triggerable animations for the "wyrm" entity type:

```javascript
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'entityjs:animal')
        .addAnimationController('exampleController1', 5, event => {
            // Add triggerable animation named "spawning" with loop type "default"
            event.addTriggerableAnimation('spawn', 'spawning', 'default');
            
            // Play "idle" animation if the entity is moving
            if (event.isMoving()) {
                event.thenPlay("idle");
            }
            return true; // Indicate successful animation setup
        })
        .onLivingJump(entity => {
            // Trigger the "spawning" animation when the entity jumps
            entity.triggerAnimation('exampleController1', 'spawning');
        });
});
```

Explanation:
- Within the `addAnimationController` method, a new animation controller named "exampleController1" is added to the "wyrm" entity type.
- The `translationTicksLength` is set to 5, defining the transition duration between animations.
- A triggerable animation named "spawning" is added using the `addTriggerableAnimation` method, specifying the animation's identifier, name, and loop type ("default").
- If the entity is moving the "idle" animation is played.
- Additionally, when the entity jumps (`onLivingJump` event), the "spawning" animation is triggered.

This example demonstrates how to set up and utilize triggerable animations to create dynamic and responsive animation behavior for entities.

### Simplified Triggerable Animation Setup

For simpler instantiation of triggerable animations without the need for live editing or predicate conditions, you can use the `addTriggerableAnimationController` method. Here's how you can set it up for the "wyrm" entity type:

```javascript
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'entityjs:animal')
        .addTriggerableAnimationController('exampleController', 5, 'spawn', 'spawning', 'play_once')
        .onLivingJump(entity => {
            entity.triggerAnimation('exampleController', 'spawning');
        });
});
```
This also works in normal built-in KubeJS events such as the `EntityEvents.hurt` server script.
(Callable from both the server as well as the client)
```javascript
EntityEvents.hurt('kubejs:wyrm',event => {
event.entity.triggerAnimation('exampleController', 'spawning');
})
```

Explanation:
- The `addTriggerableAnimationController` method is used to add an animation controller specifically for a triggerable animation.
- In this example:
  - The animation controller named "exampleController" is added to the "wyrm" entity type.
  - It has a `translationTicksLength` of 5, defining the transition duration between animations.
  - A triggerable animation named "spawn" is added with the identifier "spawning" and a loop type of "play_once".
- When the entity jumps (`onLivingJump` event), the "spawning" animation is triggered using the `triggerAnimation` method.

This approach simplifies the setup process, allowing you to quickly incorporate triggerable animations into your entity's behavior.