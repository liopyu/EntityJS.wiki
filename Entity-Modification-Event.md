In this guide, we'll cover how to modify and override methods of Minecraft entities using EntityJS. It is important to understand the limitations and scopes of these modifications, especially when dealing with entities that have overridden methods in their subclasses.

## Understanding Method Overrides

Entities in Minecraft have various methods that control their behavior, sound, and interactions. While most of these methods can be overridden using the `EntityJSEvents.modifyEntity` event, there are specific cases where overriding might not be possible due to subclass implementations. For example, while you can generally modify the `.setHurtSound()` method for most entities, this is not possible for entities like zombies that have their own overridden `getHurtSound()` method.

The example below contains *most* of the methods available.

## Example:
```javascript
//Startup Event
EntityJSEvents.modifyEntity(event => {
    event.modify("minecraft:zombie", modifyBuilder => {
        // Since zombies extend the PathfinderMob class, a ModifyPathfinderMobBuilder will be provided
        modifyBuilder.onRemovedFromWorld(entity => {
            // Code to execute when the zombie is removed from the world
        });
    });
});
```

Here's how you can use the `EntityJSEvents.modifyEntity` event to modify entity behaviors, keeping in mind the limitations mentioned above. Note that for entities like zombies, overriding methods that are not already overridden in their subclasses is the approach to take.

<details>
<summary>Full Code Example 1.19-1.20</summary>

```javascript
EntityJSEvents.modifyEntity(event => {
	event.modify("minecraft:zombie", modifyBuilder => {
		modifyBuilder
			/**
			 * Entity Overrides for entities that are non-living
			 */
			.controlledByFirstPassenger(true)
			.myRidingOffset(entity => 5)
			.canCollideWith(context => true)
			.isFreezing(entity => true)
			.setBlockJumpFactor(entity => 10)
			.isPushable(false)
			.positionRider(context => {
				const { entity, passenger, moveFunction } = context
			})
			.canAddPassenger(context => true)
			.setSwimSound("minecraft:entity.generic.swim")
			.setSwimSplashSound("minecraft:entity.generic.splash")
			.blockSpeedFactor(entity => 1)
			.isFlapping(entity => false)
			.onAddedToWorld(entity => {})
			.repositionEntityAfterLoad(true)
			.onSprint(entity => {})
			.onStopRiding(entity => {})
			.rideTick(entity => {})
			.canFreeze(entity => true)
			.isCurrentlyGlowing(entity => true)
			.setMaxFallDistance(entity => 3)
			.onClientRemoval(entity => {})
			.lavaHurt(entity => {})
			.onFlap(entity => {})
			.dampensVibrations(entity => {})
			.showVehicleHealth(entity => true)
			.thunderHit(context => {})
			.isInvulnerableTo(context => false)
			.canChangeDimensions(entity => false)
			.mayInteract(context => false)
			.canTrample(context => false)
			.onRemovedFromWorld(entity => {})
			.onFall(context => {})
			.lerpTo(context => {})
			.shouldRenderAtSqrDistance(context => true)
			.isAttackable(true)
			.playerTouch(context => {})
			.move(context => {})
			.tick(entity => {})
			.onInteract(context => {
				if (context.player.isShiftKeyDown()) return;
				context.player.startRiding(context.entity);
			})

			/**
			 * LivingEntity Overrides available for living entities
			 */
			.setWaterSlowDown(0.6)
			.setSoundVolume(0.5)
			.shouldDropLoot(entity => false)
			.aiStep(entity => {})
			.isAffectedByFluids(entity => false)
			.isImmobile(entity => false)
			.isAlwaysExperienceDropper(true)
			.calculateFallDamage(context => 1)
			.setDeathSound("minecraft:entity.generic.death")
			.doAutoAttackOnTouch(context => {})
			.setStandingEyeHeight(context => 1)
			.onDecreaseAirSupply(entity => {})
			.onBlockedByShield(context => {})
			.nextStep(entity => 1)
			.onIncreaseAirSupply(entity => {})
			.setHurtSound(context => {
				const { entity, damageSource } = context;
				switch (damageSource.getType()) {
					case "fire":
						return "minecraft:entity.generic.explode";
					case "fall":
						return "minecraft:entity.generic.hurt";
					case "drown":
						return "minecraft:entity.generic.hurt";
					case "explosion":
						return "minecraft:entity.generic.explode";
					default:
						return "minecraft:entity.generic.explode";
				}
			})
			.canAttackType(context => false)
			.scale(entity => 1)
			.shouldDropExperience(entity => false)
			.experienceReward(killedEntity => 10)
			.onEquipItem(context => {})
			.visibilityPercent(context => 1)
			.canAttack(context => false)
			.canBeAffected(context => false)
			.invertedHealAndHarm(entity => true)
			.onEffectAdded(context => {})
			.onLivingHeal(context => {})
			.onEffectRemoved(context => {})
			.onHurt(context => {})
			.onDeath(context => {})
			.dropCustomDeathLoot(context => {})
			.fallSounds("minecraft:entity.generic.small_fall", "minecraft:entity.generic.large_fall")
			.eatingSound("minecraft:entity.zombie.ambient")
			.onClimbable(entity => false)
			.canBreatheUnderwater(true)
			.onLivingFall(context => {})
			.jumpBoostPower(entity => 1)
			.canStandOnFluid(context => true)
			.isSensitiveToWater(entity => true)
			.onItemPickup(context => {})
			.hasLineOfSight(context => false)
			.onEnterCombat(entity => {})
			.onLeaveCombat(entity => {})
			.isAffectedByPotions(entity => false)
			.isAttackableFunction(entity => true)
			.canTakeItem(context => true)
			.isSleeping(entity => false)
			.onStartSleeping(context => {})
			.onStopSleeping(entity => {})
			.eat(context => {})
			.shouldRiderFaceForward(context => true)
			.canDisableShield(entity => true)
			.isPickable(entity => {
				return true;
			})
			.lerpTo(context => {
				const { x, y, z, yaw, pitch, posRotationIncrements, teleport, entity } = context;
				entity.setPositionAndRotation(x, y, z, yaw, pitch);
			})
			.isAlliedTo(context => {
				const { entity, target } = context;
				return target.type == 'minecraft:blaze';
			})
			.onHurtTarget(context => {
				const { entity, targetEntity } = context;
				//Execute code when the target is hurt
			})
			.tickDeath(entity => {})
			.travel(context => {
				const { entity, vec3 } = context;
				// Use the vec3 and entity to determine the travel logic of the entity
			})
			.mobType('undead')
			.positionRider(context => {
				const { entity, passenger, moveFunction } = context;
			})
			/**
			* Mob Overrides for entities extending from Mob class
			*/
			.mobInteract(context => {
				if (context.player.isShiftKeyDown()) return;
				context.player.startRiding(context.entity);
			})
			.createNavigation(context => {
				const { entity, level } = context;
				return EntityJSUtils.createWallClimberNavigation(entity, level);
			})
			.canBeLeashed(context => true)
			.removeWhenFarAway(context => {})
			.ambientSoundInterval(100)
			.onTargetChanged(context => {})
			.ate(entity => {})
			.setAmbientSound("minecraft:entity.zombie.ambient")
			.canHoldItem(context => true)
			.shouldDespawnInPeaceful(true)
			.canPickUpLoot(entity => true)
			.isPersistenceRequired(true)
			.meleeAttackRangeSqr(entity => 2)
			.tickLeash(context => {})
			 /**
			 * PathfinderMob Overrides for mobs extending the PathfinderMob class
			 */
			.shouldStayCloseToLeashHolder(entity => true)
			.followLeashSpeed(1.5)
			.walkTargetValue(context => 10);
	})
});
```
</details>

<details>
<summary>Full Code Example 1.21</summary>

```javascript

EntityJSEvents.modifyEntity(event => {
	event.modify("minecraft:zombie", modifyBuilder => {
		modifyBuilder
			/**
			 * Entity Overrides for entities that are non-living
			 */
			.controlledByFirstPassenger(true)
			.canCollideWith(context => true)
			.isFreezing(entity => true)
			.setBlockJumpFactor(entity => 10)
			.isPushable(false)
			.positionRider(context => {
				const { entity, passenger, moveFunction } = context
			})
			.canAddPassenger(context => true)
			.setSwimSound("minecraft:entity.generic.swim")
			.setSwimSplashSound("minecraft:entity.generic.splash")
			.blockSpeedFactor(entity => 1)
			.isFlapping(entity => false)
			.onAddedToWorld(entity => { })
			.repositionEntityAfterLoad(true)
			.onSprint(entity => { })
			.onStopRiding(entity => { })
			.rideTick(entity => { })
			.canFreeze(entity => true)
			.isCurrentlyGlowing(entity => true)
			.setMaxFallDistance(entity => 3)
			.onClientRemoval(entity => { })
			.lavaHurt(entity => { })
			.onFlap(entity => { })
			.dampensVibrations(entity => { })
			.showVehicleHealth(entity => true)
			.thunderHit(context => { })
			.isInvulnerableTo(context => false)
			.canChangeDimensions(ctx => false)
			.mayInteract(context => false)
			.canTrample(context => false)
			.onRemovedFromWorld(entity => { })
			.onFall(context => { })
			.lerpTo(context => { })
			.shouldRenderAtSqrDistance(context => true)
			.isAttackable(true)
			.playerTouch(context => { })
			.move(context => { })
			.tick(entity => { })
			.onInteract(context => {
				if (context.player.isShiftKeyDown()) return;
				context.player.startRiding(context.entity);
			})
			/**
			 * LivingEntity Overrides available for living entities
			 */
			.setWaterSlowDown(0.6)
			.setSoundVolume(0.5)
			.shouldDropLoot(entity => false)
			.aiStep(entity => { })
			.isAffectedByFluids(entity => false)
			.isImmobile(entity => false)
			.isAlwaysExperienceDropper(true)
			.calculateFallDamage(context => 1)
			.setDeathSound("minecraft:entity.generic.death")
			.doAutoAttackOnTouch(context => { })
			.onDecreaseAirSupply(entity => { })
			.onBlockedByShield(context => { })
			.nextStep(entity => 1)
			.onIncreaseAirSupply(entity => { })
			.setHurtSound(context => {
				const { entity, damageSource } = context;
				switch (damageSource.getType()) {
					case "fire":
						return "minecraft:entity.generic.explode";
					case "fall":
						return "minecraft:entity.generic.hurt";
					case "drown":
						return "minecraft:entity.generic.hurt";
					case "explosion":
						return "minecraft:entity.generic.explode";
					default:
						return "minecraft:entity.generic.explode";
				}
			})
			.canAttackType(context => false)
			.scale(entity => 1)
			.shouldDropExperience(entity => false)
			.experienceReward(killedEntity => 10)
			.onEquipItem(context => { })
			.visibilityPercent(context => 1)
			.canAttack(context => false)
			.canBeAffected(context => false)
			.invertedHealAndHarm(entity => true)
			.onEffectAdded(context => { })
			.onLivingHeal(context => { })
			.onEffectRemoved(context => { })
			.onHurt(context => { })
			.onDeath(context => { })
			.dropCustomDeathLoot(context => { })
			.fallSounds("minecraft:entity.generic.small_fall", "minecraft:entity.generic.large_fall")
			.eatingSound("minecraft:entity.zombie.ambient")
			.onClimbable(entity => false)
			.canBreatheUnderwater(true)
			.onLivingFall(context => { })
			.jumpBoostPower(entity => 1)
			.canStandOnFluid(context => true)
			.isSensitiveToWater(entity => true)
			.onItemPickup(context => { })
			.hasLineOfSight(context => false)
			.onEnterCombat(entity => { })
			.onLeaveCombat(entity => { })
			.isAffectedByPotions(entity => false)
			.isAttackableFunction(entity => true)
			.canTakeItem(context => true)
			.isSleeping(entity => false)
			.onStartSleeping(context => { })
			.onStopSleeping(entity => { })
			.eat(context => { })
			.shouldRiderFaceForward(context => true)
			.canDisableShield(entity => true)
			.isPickable(entity => {
				return true;
			})
			.lerpTo(context => {
				const { x, y, z, yaw, pitch, posRotationIncrements, teleport, entity } = context;
				entity.setPositionAndRotation(x, y, z, yaw, pitch);
			})
			.isAlliedTo(context => {
				const { entity, target } = context;
				return target.type == 'minecraft:blaze';
			})
			.onHurtTarget(context => {
				const { entity, targetEntity } = context;
				//Execute code when the target is hurt
			})
			.tickDeath(entity => { })
			.travel(context => {
				const { entity, vec3 } = context;
				// Use the vec3 and entity to determine the travel logic of the entity
			})
			.positionRider(context => {
				const { entity, passenger, moveFunction } = context;
			})
			/**
			 * Mob Overrides for entities extending from Mob class
			 */
			.mobInteract(context => {
				if (context.player.isShiftKeyDown()) return;
				context.player.startRiding(context.entity);
			})
			.createNavigation(context => {
				const { entity, level } = context;
				return EntityJSUtils.createWallClimberNavigation(entity, level);
			})
			.canBeLeashed(context => true)
			.removeWhenFarAway(context => { })
			.ambientSoundInterval(100)
			.onTargetChanged(context => { })
			.ate(entity => { })
			.setAmbientSound("minecraft:entity.zombie.ambient")
			.canHoldItem(context => true)
			.shouldDespawnInPeaceful(true)
			.canPickUpLoot(entity => true)
			.isPersistenceRequired(true)
			.meleeAttackRangeSqr(entity => 2)
			/**
			 * PathfinderMob Overrides for mobs extending the PathfinderMob class
			 */
			.shouldStayCloseToLeashHolder(entity => true)
			.followLeashSpeed(1.5)
			.walkTargetValue(context => 10);
	})
});
```

</details>

## Builder Type Dependency

The type of builder provided during the modification of an entity depends on the subtype of the entity being modified. This is determined at runtime by the `modifyEntity` method, which checks the entity's type and provides the appropriate builder for modification.

### Available Builders

- `ModifyPathfinderMobBuilder`: Used for entities that extend `PathfinderMob`.
- `ModifyMobBuilder`: Used for entities that extend `Mob`.
- `ModifyLivingEntityBuilder`: Used for entities that extend `LivingEntity`.
- `ModifyEntityBuilder`: Used for entities that extend `Entity`.

Each builder has methods tailored to the specific features and behaviors of the entity type it supports, ensuring that modifications are appropriate and effective for the type of entity being modified.

## Methods by Builder Type

### `ModifyEntityBuilder` Methods
- `onInteract`
- `controlledByFirstPassenger`
- `myRidingOffset`
- `isPickable`
- `canCollideWith`
- `isFreezing`
- `setBlockJumpFactor`
- `isPushable`
- `positionRider`
- `canAddPassenger`
- `setSwimSound`
- `setSwimSplashSound`
- `blockSpeedFactor`
- `isFlapping`
- `onAddedToWorld`
- `repositionEntityAfterLoad`
- `onSprint`
- `onStopRiding`
- `rideTick`
- `canFreeze`
- `isCurrentlyGlowing`
- `setMaxFallDistance`
- `onClientRemoval`
- `lavaHurt`
- `onFlap`
- `dampensVibrations`
- `showVehicleHealth`
- `thunderHit`
- `isInvulnerableTo`
- `canChangeDimensions`
- `mayInteract`
- `canTrample`
- `onRemovedFromWorld`
- `onFall`
- `lerpTo`
- `shouldRenderAtSqrDistance`
- `isAttackable`
- `playerTouch`
- `move`
- `tick`

### `ModifyLivingEntityBuilder` Methods
- `setWaterSlowDown`
- `setSoundVolume`
- `shouldDropLoot`
- `aiStep`
- `isPushable`
- `isAffectedByFluids`
- `isImmobile`
- `isAlwaysExperienceDropper`
- `calculateFallDamage`
- `setDeathSound`
- `doAutoAttackOnTouch`
- `setStandingEyeHeight`
- `onDecreaseAirSupply`
- `onBlockedByShield`
- `repositionEntityAfterLoad`
- `nextStep`
- `onIncreaseAirSupply`
- `setHurtSound`
- `canAttackType`
- `scale`
- `shouldDropExperience`
- `experienceReward`
- `onEquipItem`
- `visibilityPercent`
- `canAttack`
- `canBeAffected`
- `invertedHealAndHarm`
- `onEffectAdded`
- `onLivingHeal`
- `onEffectRemoved`
- `onHurt`
- `onDeath`
- `dropCustomDeathLoot`
- `fallSounds`
- `eatingSound`
- `onClimbable`
- `canBreatheUnderwater`
- `onLivingFall`
- `jumpBoostPower`
- `canStandOnFluid`
- `isSensitiveToWater`
- `onItemPickup`
- `hasLineOfSight`
- `onEnterCombat`
- `onLeaveCombat`
- `isAffectedByPotions`
- `isAttackableFunction`
- `canTakeItem`
- `isSleeping`
- `onStartSleeping`
- `onStopSleeping`
- `eat`
- `shouldRiderFaceForward`

### `ModifyMobBuilder` Methods
- `canDisableShield`
- `mobInteract`
- `lerpTo`
- `isAlliedTo`
- `onHurtTarget`
- `tickDeath`
- `travel`
- `mobType`
- `positionRider`
- `createNavigation`
- `canBeLeashed`
- `removeWhenFarAway`
- `ambientSoundInterval`
- `onTargetChanged`
- `ate`
- `setAmbientSound`
- `canHoldItem`
- `shouldDespawnInPeaceful`
- `canPickUpLoot`
- `isPersistenceRequired`
- `meleeAttackRangeSqr`
- `tickLeash`

### `ModifyPathfinderMobBuilder` Methods
- `shouldStayCloseToLeashHolder`
- `followLeashSpeed`
- `walkTargetValue`

More builders soon to come..

# Methods Exclusive to Forge
- `shouldStayCloseToLeashHolder`
- `shouldRiderFaceForward`
- `canTrample`