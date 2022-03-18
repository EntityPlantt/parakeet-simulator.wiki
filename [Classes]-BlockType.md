*See [Classes](Classes) for all classes*

## Description
The `BlockType` class is used to create a type for the [block](Block)

## Imports
- [Resource]([Classes]-Resource)

## Exports
- [BlockType]([Classes]-BlockType) as `default`

## Constructor
```ts
constructor(name: String, options: Object)
```
where:
- `name` is a string, used as the block type name
- `options` *(optional, but recommended)* is an object that stores the new block type properties. On what to put inside, see [[Classes] BlockType / Properties](#Properties)
You can also include the `name` property in the `options` object, but it's recommended to put it in the `name` argument.

## Properties
**WARNING**: In the constructor, use the texture path string for `texture`
Name | Default | Description
-- | -- | --
`name` | Empty string | The block type's name
`texture` | [Resource]([Classes]-Resource) | The block type's texture
`canPassThrough` | false | Set to `true` if you want entities to pass through blocks of this type
`breakTime` | Infinity | Breaking time for the block

### Function properties
```ts
onBreak(block: Block): ActionResult
```
Do code before breaking, return `ActionResult.DENY` if wanted to prevent breaking
```ts
onInteract(block: Block): undefined
```
*Not in use*
```ts
onSpawn(block: Block): ActionResult
```
Do code on spawning, return `ActionResult.DENY` if wanted to prevent spawning
```ts
onTick(block: Block): undefined
```
Do code on block tick

## Methods
*No methods*

## History
See [History](History)