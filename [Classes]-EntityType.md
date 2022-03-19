*See [Classes](Classes) for all classes*

## Description
The `EntityType` class is used to create a type for the [entity](Entity)

## Imports
- [Resource]([Classes]-Resource)

## Exports
- [EntityType]([Classes]-EntityType) as `default`

## Constructor
```ts
constructor(name: String, options: Object)
```
where:
- `name` is a string, used as the entity type name
- `options` *(optional, but recommended)* is an object that stores the new entity type properties. On what to put inside, see [[Classes] EntityType / Properties](#Properties)
You can also include the `name` property in the `options` object, but it's recommended to put it in the `name` argument.

## Properties
**WARNING**: In the constructor, use the texture path strings inside `textures`  
**DISCLAIMER**: Property `canFly` is not used in any way.
Name | Default | Description
-- | -- | --
`name` | Empty string | The entity type's name
`textures` | Array([Resource]([Classes]-Resource)) | The entity type's textures
`health` | Infinity | The entity's starting health
`canFly` | false | Can the entity fly?

### Function properties
> ```ts
> onDeath(entity: Entity): ActionResult
> ```
> Do code before death, return `ActionResult.DENY` if wanted to prevent death.  
> If used `ActionResult.DENY`, health will still be the same.

> ```ts
> onInteract(entity: Entity): undefined
> ```
> *Not in use*

> ```ts
> onSpawn(entity: Entity): ActionResult
> ```
> Do code on spawning, return `ActionResult.DENY` if wanted to prevent spawning

> ```ts
> onDamage(entity: Entity): ActionResult
> ```
> Do code on damage, return `ActionResult.DENY` if wanted to prevent damage
>
> **Note**: the entity that's passed is the entity with lowered health  
> **Note**: this function is not called when entity dies from damage

> ```ts
> onTick(entity: Entity): undefined
> ```
> Do code on entity tick

## Methods
*No methods*

## History
*See [Releases](../releases)*