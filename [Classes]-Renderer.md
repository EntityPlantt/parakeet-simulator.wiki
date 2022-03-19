*See [Classes](Classes) for all classes*

## Description
The `Renderer` class is used to render the [world](World) on a canvas.

## Imports
- [Canvas2d.js](https://entityplantt.github.io/Canvas2d.js/)

## Exports
- [Renderer]([Classes]-Renderer) as `default`

## Constructor
```ts
constructor(world: World, scene: Scene)
```
where:
- `world` is a [world](World), the world to be drawn
- `scene` is a [Canvas2d.Scene](https://entityplantt.github.io/Canvas2d.js/docs/#Canvas2d.Scene), the scene to be drawn on

## Properties
Name | Default | Description
-- | -- | --
`x` | 0 | The world's X position to be the canvas' center
`y` | 0 | The world's Y position to be the canvas' center
`followingEntity` | null | The [entity]([Classes]-Entity) to be following. Overrides `x` and `y`
`canvas2d` | null | The [Canvas2d.Scene](https://entityplantt.github.io/Canvas2d.js/docs/#Canvas2d.Scene) object to be drawn on
`world` | null | The [world]([Classes]-World) to be drawn

## Methods
> ```
> render(): undefined
> ```
> Render the world on the canvas

## History
*See [Releases](../releases)*