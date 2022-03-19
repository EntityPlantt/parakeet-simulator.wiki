*For all objects, see [Objects](Objects)*

## Description
The player controller: keybinds, tick, etc.

## Imports
*None*

## Exports
- [Player]([Objects]-Player) as `default`

## Properties

### `KeyBindings`
This property contains all the key bindings used in the game.  
Every property has this structure:
```yaml
<Key>: # The key
	down: "function(args)"
	# The "down" function, see about "args" below
	up: "function(args)"
	# The "up" function, see about "args" below
```
*See [`args` argument](#args-argument-keybindings)*

#### `args` argument ([KeyBindings](#keybindings))
This argument has this structure:
```yaml
event: Event # The generated event
world: World # The world
scene: Canvas2d.Scene # The Canvas2d.Scene object
player: Entity # The player entity object
renderer: Renderer # The world renderer
gameData: Object # A reference object meant to be used as the game data, at the beginning empty
```

### `load`
The load function, called when loaded, initialising function.  
One argument: [args](#args-argument-load-and-tick)

### `tick`
Executes every tick, a function for the texture, movement, etc.  
One argument: [args](#args-argument-load-and-tick)

#### `args` argument ([load](#load) and [tick](#tick))
This argument has this structure:
```yaml
world: World # The world
scene: Canvas2d.Scene # The Canvas2d.Scene object
player: Entity # The player entity object
renderer: Renderer # The world renderer
gameData: Object # A reference object meant to be used as the game data, at the beginning empty
```