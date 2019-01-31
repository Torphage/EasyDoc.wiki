# Variables

What variables that are available to use depends on what documentation type the configuration is set to.

## Documentation Types

### `Function`

| Variable Name | Variable Type | Description                                           |
|---------------|---------------|-------------------------------------------------------|
|NAME           | string        | Returns the function's name.                             |
|PARAMS         | string[]      | Returns the parameters of the function as an array.               |
|PARAMS_TEMPLATE| string        | Returns the parameters of the function in a printable way, the parameters are put in a single string separated by ", ".|

## Notes

There is currently no supported variables when using the documentation type `Block`