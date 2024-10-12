# Adding a Simple Animation Controller

<table>
  <tr>
    <td>
      To incorporate animations into entities, you'll need an animation controller. This section explains how to add a basic controller to manage animations for the "wyrm" entity.
    </td>
  </tr>
</table>

```javascript
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'entityjs:animal')
        .addAnimationController('exampleController', 1, event => {
            if (event.entity.hurtTime > 0) {
                event.thenPlayAndHold('spawn');
            } else {
                event.thenLoop('idle');
            }
            return true;
        });
});
```

<table>
  <tr>
    <td>
      - The `addAnimationController` method adds a new controller named "exampleController" to the "wyrm" entity.<br>
      - The controller transitions between animations with a `translationTicksLength` of 1.<br>
      - The "spawn" animation is played when the entity is hurt, otherwise, the "idle" animation loops indefinitely.
    </td>
  </tr>
</table>

---

# Setting Up Triggerable Animations

<table>
  <tr>
    <td>
      Triggerable animations play based on specific events or conditions. Here’s how you can set up triggerable animations for the "wyrm" entity.
    </td>
  </tr>
</table>

```javascript
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'entityjs:animal')
        .addAnimationController('exampleController1', 5, event => {
            event.addTriggerableAnimation('spawn', 'spawning', 'default');
            if (event.isMoving()) {
                event.thenPlay("idle");
            }
            return true;
        })
        .onLivingJump(entity => {
            entity.triggerAnimation('exampleController1', 'spawning');
        });
});
```

<table>
  <tr>
    <td>
      - A triggerable animation named "spawn" is added with a loop type of "default".<br>
      - The "idle" animation plays when the entity moves.<br>
      - The "spawning" animation is triggered when the entity jumps.
    </td>
  </tr>
</table>

---

# Dedicated Triggerable Animation Setup

<table>
  <tr>
    <td>
      A dedicated method to add triggerable animations using `addTriggerableAnimationController`. This setup manages animations without additional logic.
    </td>
  </tr>
</table>

```javascript
StartupEvents.registry('entity_type', event => {
    event.create('wyrm', 'entityjs:animal')
        .addTriggerableAnimationController('exampleController', 5, 'spawn', 'spawning', 'play_once');
});
```

<table>
  <tr>
    <td>
      - This adds an animation controller named "exampleController" with a transition duration of 5.<br>
      - A triggerable animation named "spawn" is added with a loop type of "play_once".
    </td>
  </tr>
</table>

---

# Entity triggerAnimation Method

<table>
  <tr>
    <td>
      The `triggerAnimation` method can be called directly from the entity object in built-in KubeJS events such as `EntityEvents.hurt`.
    </td>
  </tr>
</table>

```javascript
EntityEvents.hurt('kubejs:wyrm', event => {
    event.entity.triggerAnimation('exampleController', 'spawning');
});
```

<table>
  <tr>
    <td>
      - When the entity is hurt, the "spawning" animation is triggered using the `triggerAnimation` method.
    </td>
  </tr>
</table>

---

# File Structure for Geckolib Entities

<table>
  <tr>
    <td>
      Ensure the following file structure for Geckolib entity animations, geo models, and textures:
    </td>
  </tr>
</table>

<table>
  <tr>
    <td><strong>Animations</strong></td>
    <td><code>assets&gt;modname&gt;animations&gt;entity&gt;mobname.animation.json</code></td>
  </tr>
  <tr>
    <td><strong>Geo Model</strong></td>
    <td><code>assets&gt;modname&gt;geo&gt;entity&gt;mobname.geo.json</code></td>
  </tr>
  <tr>
    <td><strong>Texture</strong></td>
    <td><code>assets&gt;modname&gt;textures&gt;entity&gt;mobname.png</code></td>
  </tr>
</table>
