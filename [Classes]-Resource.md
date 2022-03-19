*See [Classes](Classes) for all classes*

## Description
The `Resource` class is used to load an image, text or a binary file.

## Imports
*None*

## Exports
- [Resource]([Classes]-Resource) as `default`

## Constructor
```ts
constructor(path: String, type: String)
```
where:
- `path` is a string representing the file path, relative to the `index.html` file *(example: `./path/to/file.bin` is the same as `root/path/to/file.bin`, whereas `index.html` is the same as `root/index.html`)*
- `type` is a string enumerator, that can be `text`, `image` or `binary`.

## Properties
Name | Default | Description
-- | -- | --
`path` | Empty string | The resource path, with extension
`type` | `"text"` | The file type, can be `text`, `image` or `binary`
`data` | null | The result data, [corresponding to `type`](#type-and-data)

### Type and data
Data can be one of these three items:

For `type` | Data | Description
-- | -- | --
`text` | String | The text data in a string
`image` | BitmapImage | An image created with the data
`binary` | String | The binary data in a string

## Methods
*No methods*

## History
*See [Releases](../releases)*