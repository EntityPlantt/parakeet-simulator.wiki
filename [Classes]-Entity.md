*Not to be confused with [Entity](Entity)*  
*See [Classes](Classes) for all classes*

## Description
The `Entity` class is used to determine a single living or static entity in the [world](World)

## Imports
- [EntityType]([Classes]-EntityType)
- [Entities]([Objects]-Entities)
- [ActionResult]([Objects]-ActionResult)

## Export
- [Entity]([Classes]-Entity) as `default`

## Constructor
```ts
constructor(type: EntityType, x: Number, y: Number)
```
where:
- `type` is an [EntityType]([Classes]-EntityType), the type of the new entity
- `x` *(optional)* is a number that determines the new entity's X position
- `y` *(optional)* is a number that determines the new entity's Y position

## Properties
Name | Default | Description
-- | -- | --
`type` | `Blocks.AIR` | The entity type
`health` | Infinity | The entity health
`motion` | `{x: 0, y: 0}` | The entity motion, consists of properties `x` and `y`
`data` | `{}` | The entity data storage
`x` | 0 | The entity X position
`y` | 0 | The entity Y position
`world` | null | The entity's [world](World)

## Methods
> ```ts
> tick(): undefined
> ```
> Makes the entity tick and doing the motion part

> ```ts
> kill(): ActionResult
> ```
> Kills the entity

> ```ts
> damage(health: Number): ActionResult
> ```
> Damages the entity by `health` health

> ```ts
> onGround(): Boolean
> ```
> Returns `true` if the entity is on ground, otherwise `false`

> ```ts
> belowGround(): Boolean
> ```
> Returns `true` if the entity is below ground, otherwise `false`

> ```ts
> groundOnRight(): Boolean
> ```
> Returns `true` if the entity has ground on its right, otherwise `false`

> ```ts
> groundOnLeft(): Boolean
> ```
> Returns `true` if the entity has ground on its left, otherwise `false`

## History
*See [Releases](../releases)*