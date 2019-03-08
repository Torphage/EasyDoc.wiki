# Variables

What variables that are available to use depends on what documentation type the configuration is set to.

## Documentation Types

### `Function`

|   Variable Name    | Variable Type | Description                                           |
|--------------------|---------------|-------------------------------------------------------|
|NAME                | string        | Returns the function's name.                             |
|PARAMS              | string[]      | Returns the parameters of the function as an array.               |
|PARAMS_TEMPLATE     | string        | Returns the parameters of the function in a printable way, the parameters are put in a single string separated by ", ".|
|COMMENT             | string        | Returns a line comment for the file's language              |
|BLOCK_COMMENT_START | string        | Returns the start of a block comment for the file's language|
|BLOCK_COMMENT_END   | string        | Returns the end of a block comment for the file's language  |

### `Block`

|    Variable Name   | Variable Type | Description                                                 |
|--------------------|---------------|-------------------------------------------------------------|
|COMMENT             | string        | Returns a line comment for the file's language              |
|BLOCK_COMMENT_START | string        | Returns the start of a block comment for the file's language|
|BLOCK_COMMENT_END   | string        | Returns the end of a block comment for the file's language  |

## Notes

The variables in `Block` is only available for use when any of the supported languages are in use