*Not to be confused with [Block](Block)*  
*See [Classes](Classes) for all classes*

## Description
The `Block` class is used to determine a single tile in the [world](World)

## Imports
- [BlockType]([Classes]-BlockType)
- [Blocks]([Objects]-Blocks)
- [ActionResult]([Objects]-ActionResult)

## Export
- [Block]([Classes]-Block) as `default`

## Constructor
```ts
constructor(type: BlockType, x: Number, y: Number)
```
where:
- `type` is a [BlockType]([Classes]-BlockType), the type of the new block
- `x` *(optional)* is a number that determines the new block's X position
- `y` *(optional)* is a number that determines the new block's Y position

## Properties
Name | Default | Description
-- | -- | --
`type` | `Blocks.AIR` | The block type
`x` | 0 | The block X position
`y` | 0 | The block Y position
`world` | null | The block's [world](World)

## Methods
> ```ts
> tick(): undefined
> ```
> Makes the block tick

> ```ts
> break(): ActionResult
> ```
> Breaks the block

## History
*See [Releases](../releases)*