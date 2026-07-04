### EntityJS

> **EntityJS** is a powerful addon for KubeJS that provides you with a comprehensive way to build, animate and configure custom entities in Minecraft.

---

## Key Features

### 🔧 Dynamic Entity Registry

<table>
  <tr>
    <td>Dynamic Entity Registration</td>
    <td>Easily register custom entities, copy vanilla or modded entity classes, and define their attributes using JavaScript.</td>
  </tr>
  <tr>
    <td>Behavior Definition</td>
    <td>Customize entity behavior with normal builder callbacks, modify events, or copied-class method overrides.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/liopyu/EntityJS/wiki/Clone-Entity-Registry-Event" target="_blank" rel="noopener noreferrer">Custom Entity Registration</a></td>
    <td>Use <code>event.createCustom()</code> for copied-class entities with direct modify-builder access.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/liopyu/EntityJS/wiki/Dynamic-CreateCustom-Overrides" target="_blank" rel="noopener noreferrer">Dynamic Overrides</a></td>
    <td>Use <code>builder.override(methodKey, callback)</code> for copied-class methods that are not normal EntityJS builder callbacks.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/liopyu/EntityJS/wiki/Custom-Entity-Renderers-and-Models" target="_blank" rel="noopener noreferrer">Custom Renderers and Models</a></td>
    <td>Register renderer classes, renderer factories, model factories, or renderer reuse for <code>createCustom</code> entities.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/liopyu/EntityJS/wiki/Callback-Controls-and-Performance" target="_blank" rel="noopener noreferrer">Callback Controls and Performance</a></td>
    <td>Use <code>superCall</code>, callback-info controls, and the faster callback path for hot script hooks.</td>
  </tr>
</table>

---

### 🎥 Geckolib Models & Animations

<table>
  <tr>
    <td>Modelling</td>
    <td>Optional Geckolib support for your custom entities.</td>
  </tr>
</table>

---

### 🛠️ Entity Modification

<table>
  <tr>
    <td>Direct Modification</td>
    <td>Modify entities directly using the <code>EntityJSEvents.modifyEntity</code> event.</td>
  </tr>
  <tr>
    <td>Callback Controls</td>
    <td>Supported callbacks can use helpers like <code>superCall</code>, <code>cancel</code>, and <code>setReturnValue</code>.</td>
  </tr>
</table>

---

### 🌱 Spawn Control

<table>
  <tr>
    <td>Spawn Conditions</td>
    <td>Specify precise conditions, rates, and locations for entity spawning.</td>
  </tr>
  <tr>
    <td>Custom Spawn Logic</td>
    <td>Control how entities spawn to suit specific gameplay scenarios.</td>
  </tr>
</table>

---

### 📊 Attribute Modification

<table>
  <tr>
    <td>Entity Attribute Event</td>
    <td>Fine-tune key attributes to balance entities in the game.</td>
  </tr>
</table>

---

### 🧠 Full AI Support

<table>
  <tr>
    <td>Comprehensive AI Behaviors</td>
    <td>Access a wide range of AI behaviors and functions for entities.</td>
  </tr>
  <tr>
    <td>AI Modification</td>
    <td>Modify/Add/Control existing entity AI.</td>
  </tr>
</table>

---

## Getting Started 🚀

```bash
# Install EntityJS alongside KubeJS
# Begin creating your custom entities and animations
# Refer to the documentation for detailed instructions
```

---

## Community 🌍

> Join the official KubeJS [Discord](https://discord.gg/lat) community to connect with other users, share your creations, and get help with any questions or issues while using EntityJS.

