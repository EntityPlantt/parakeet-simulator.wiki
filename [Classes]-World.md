*Not to be confused with [World](World)*  
*See [Classes](Classes) for all classes*

## Description
The `World` class is used to make a world that contains [blocks](Block) and [entities](Entity).

## Imports
- [ActionResult]([Objects]-ActionResult)
- [Block]([Classes]-Block)
- [Blocks]([Objects]-Blocks)
- [Entity]([Classes]-Entity)
- [Entities]([Objects]-Entities)
- [TerrainGenerator]([Classes]-TerrainGenerator)

## Exports
- [World]([Classes]-World) as `default`

## Constructor
```ts
constructor(seed: Number | String, generatorSettings: Object)
```
where:
- `seed` is a number or a string, see [[Classes] TerrainGenerator / Properties]([Classes]-TerrainGenerator#properties)
- `generatorSettings` is an object, see [[Classes] TerrainGenerator / The `settings` property]([Classes]-TerrainGenerator#the-settings-property)

## Properties
Name | Default | Description
-- | -- | --
`seed` | 0 | see [[Classes] TerrainGenerator / Properties]([Classes]-TerrainGenerator#properties)
`generatorSettings` | Empty object | see [[Classes] TerrainGenerator / The `settings` property]([Classes]-TerrainGenerator#the-settings-property)
`background` | null | The background parallax [resource]([Classes]-Resource)
`terrainGen` | null | The [terrain generator]([Classes]-TerrainGenerator) for the world
`blocks` | Empty array | All the [Block]([Classes]-Block) objects in the world
`entities` | Empty array | All the [Entity]([Classes]-Entity) objects in the world
`bounds` | `{left: 0, right: 0}` | The world's generated bounds

## Methods
> ```ts
> addBlock(block: Block): ActionResult
> ```
> Adds a block to the world, and checks if it's in another one. Always returns `ActionResult.SUCCESS`

> ```ts
> removeBlock(x: Number, y: Number): ActionResult
> ```
> Removes a block from the world. Returns:  
> - `ActionResult.SUCCESS` if succeeded
> - `ActionResult.FAIL` if the block isn't found

> ```ts
> getBlock(x: Number, y: Number): Block
> ```
> Returns the last block on the position (`x`, `y`) rounded
> **Note**: returns new `Blocks.AIR` block when block not found

> ```ts
> addEntity(entity: Entity): ActionResult
> ```
> Adds an entity to the world, and checks if it's in another one. Always returns `ActionResult.SUCCESS`

> ```ts
> removeEntity(uuid: String): ActionResult
> ```
> Removes an entity from the world, where:
> - `uuid` is the [entity's UUID]([Classes]-Entity#properties)
> Returns:  
> - `ActionResult.SUCCESS` if succeeded
> - `ActionResult.FAIL` if the entity isn't found

> ```ts
> getEntity(uuid: String): Entity
> ```
> Returns the entity, where:
> - `uuid` is the [entity's UUID]([Classes]-Entity#properties)
> **Note**: returns new `Blocks.AIR` block when block not found

> ```ts
> tick(): undefined
> ```
> Makes the world tick

> ```ts
> generateTerrain(right: Boolean)
> ```
> Generates terrain and adds it to the world:
> - if `right` is true, to the right
> - if `right` is false, to the left
> This method modifies the `bounds` property