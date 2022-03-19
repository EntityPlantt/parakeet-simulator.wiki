*For all objects, see [Objects](Objects)*

## Description
The object `ActionResult` contains return values for methods.

## Imports
*None*

## Exports
- [ActionResult]([Objects]-ActionResult) as `default`

## Properties
```ts
ActionResult = {
	OK: 0,      // Everything is ok, meant to be default
	DENY: 1,    // Denies action
	ALLOW: 2,   // Allows action
	FAIL: 3,    // Fails action, usually because of ActionResult.DENY
	SUCCESS: 4  // Succeeds action
};
```