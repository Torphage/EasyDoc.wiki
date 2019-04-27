# Variables

What variables that are available to use depends on what documentation type the configuration is set to.

* [Function](#Function)
  * [All](#All)
  * [Cpp](#Cpp)
  * [Haskell](#Haskell)
  * [Javascript](#Javascript)
  * [Python](#Python)
  * [Ruby](#Ruby)
  * [Typescript](#Typescript)
* [Block](#Block)
* [Notes](#Notes)

## `Function`

While some variables can be used on all of the supported languages, there are some variables exclusive to specific languages.

### All

|   Variable Name    | Variable Type | Description                                           |
|--------------------|---------------|-------------------------------------------------------|
|NAME                | string        | The name of what is documented. If it's a function it's the name of the function, if it's class it's the name of the class.|
|PARAMS              | string[]      | The parameters of a function as a list. If it's a Sinatra block instead of a function, it returns the optional route paths.               |
|PARAMS_TYPES|string[]|The type of each parameter as a list. It lines up with the `PARAMS` if every parameter is documented.|
|PARAMS_TEMPLATE     | string        | The parameters returned as a string. If `PARAMS` returned [foo, bar, baz] this would instead return "foo, bar, baz".|
|ABSTRACT|string|The abstract property of a definition. Returns the set of characters that is used to represent the abstract property in that specific language.|
|EXPORT|string|The export property of a definition. Returns the set of characters that is used to represent the export property in that specific language.|
|ACCESS|string|The attribute's visibility, could for example be private or protected if it's supported by the language.|
|CONST|string|The constructor, is normally either a function, class or a module.|
|RELATION|string|The type of relation it has with a class, module or even interfaces for the languages that supports it. It returns if it extends of another object or if it implements.|
|RELATIONNAME|string|The name of what it has a relation with. It only exists if `RELATION` is defined.|
|PARENT|string|The `NAME` of the parent node.|
|PARENT_CONST|string|The `CONST` of the parent node.|
|RETURN_TYPE|string|The type of the return value.|
|BLOCK_COMMENT_START|string|The start of a block comment in a specific language.|
|BLOCK_COMMENT_END|string|The end of a block comment in a specific language.|
|COMMENT|string|The characters which makes up a line comment in a specific language.|
|BLOCK|string|In a Sinatra application, return the block of an object. Could for be any of GET, POST, PUT, PATCH, DELETE, OPTIONS, LINK, UNLINK|
|ROUTE|string|In a Sinatra application, return the route of a block.|

### Cpp

|   Variable Name    | Variable Type | Description                                           |
|--------------------|---------------|-------------------------------------------------------|
|NAME                | string        | The name of what is documented. If it's a function it's the name of the function, if it's class it's the name of the class.|
|PARAMS              | string[]      | The parameters of a function as a list. If it's a Sinatra block instead of a function, it returns the optional route paths.               |
|PARAMS_TYPES|string[]|The type of each parameter as a list. It lines up with the `PARAMS` if every parameter is documented.|
|PARAMS_TEMPLATE     | string        | The parameters returned as a string. If `PARAMS` returned [foo, bar, baz] this would instead return "foo, bar, baz".|
|RETURN_TYPE|string|The type of the return value.|
|BLOCK_COMMENT_START|string|The start of a block comment in a specific language.|
|BLOCK_COMMENT_END|string|The end of a block comment in a specific language.|
|COMMENT|string|The characters which makes up a line comment in a specific language.|

### Haskell

|   Variable Name    | Variable Type | Description                                           |
|--------------------|---------------|-------------------------------------------------------|
|NAME                | string        | The name of what is documented. If it's a function it's the name of the function, if it's class it's the name of the class.|
|PARAMS              | string[]      | The parameters of a function as a list. If it's a Sinatra block instead of a function, it returns the optional route paths.               |
|PARAMS_TEMPLATE     | string        | The parameters returned as a string. If `PARAMS` returned [foo, bar, baz] this would instead return "foo, bar, baz".|
|RETURN_TYPE|string|The type of the return value.|
|BLOCK_COMMENT_START|string|The start of a block comment in a specific language.|
|BLOCK_COMMENT_END|string|The end of a block comment in a specific language.|
|COMMENT|string|The characters which makes up a line comment in a specific language.|

### Javascript

|   Variable Name    | Variable Type | Description                                           |
|--------------------|---------------|-------------------------------------------------------|
|NAME                | string        | The name of what is documented. If it's a function it's the name of the function, if it's class it's the name of the class.|
|PARAMS              | string[]      | The parameters of a function as a list. If it's a Sinatra block instead of a function, it returns the optional route paths.               |
|PARAMS_TEMPLATE     | string        | The parameters returned as a string. If `PARAMS` returned [foo, bar, baz] this would instead return "foo, bar, baz".|
|RETURN_TYPE|string|The type of the return value.|
|BLOCK_COMMENT_START|string|The start of a block comment in a specific language.|
|BLOCK_COMMENT_END|string|The end of a block comment in a specific language.|
|COMMENT|string|The characters which makes up a line comment in a specific language.|

### Python

|   Variable Name    | Variable Type | Description                                           |
|--------------------|---------------|-------------------------------------------------------|
|NAME                | string        | The name of what is documented. If it's a function it's the name of the function, if it's class it's the name of the class.|
|PARAMS              | string[]      | The parameters of a function as a list. If it's a Sinatra block instead of a function, it returns the optional route paths.               |
|PARAMS_TEMPLATE     | string        | The parameters returned as a string. If `PARAMS` returned [foo, bar, baz] this would instead return "foo, bar, baz".|
|RETURN_TYPE|string|The type of the return value.|
|BLOCK_COMMENT_START|string|The start of a block comment in a specific language.|
|BLOCK_COMMENT_END|string|The end of a block comment in a specific language.|
|COMMENT|string|The characters which makes up a line comment in a specific language.|

### Ruby

|   Variable Name    | Variable Type | Description                                           |
|--------------------|---------------|-------------------------------------------------------|
|NAME                | string        | The name of what is documented. If it's a function it's the name of the function, if it's class it's the name of the class.|
|PARAMS              | string[]      | The parameters of a function as a list. If it's a Sinatra block instead of a function, it returns the optional route paths.               |
|PARAMS_TEMPLATE     | string        | The parameters returned as a string. If `PARAMS` returned [foo, bar, baz] this would instead return "foo, bar, baz".|
|ABSTRACT|string|The abstract property of a definition. Returns the set of characters that is used to represent the abstract property in that specific language.|
|CONST|string|The constructor, is normally either a function, class or a module.|
|RELATION|string|The type of relation it has with a class, module or even interfaces for the languages that supports it. It returns if it extends of another object or if it implements.|
|RELATIONNAME|string|The name of what it has a relation with. It only exists if `RELATION` is defined.|
|PARENT|string|The `NAME` of the parent node.|
|PARENT_CONST|string|The `CONST` of the parent node.|
|BLOCK_COMMENT_START|string|The start of a block comment in a specific language.|
|BLOCK_COMMENT_END|string|The end of a block comment in a specific language.|
|COMMENT|string|The characters which makes up a line comment in a specific language.|
|BLOCK|string|In a Sinatra application, return the block of an object. Could for be any of GET, POST, PUT, PATCH, DELETE, OPTIONS, LINK, UNLINK|
|ROUTE|string|In a Sinatra application, return the route of a block.|

### Typescript

|   Variable Name    | Variable Type | Description                                           |
|--------------------|---------------|-------------------------------------------------------|
|NAME                | string        | The name of what is documented. If it's a function it's the name of the function, if it's class it's the name of the class.|
|PARAMS              | string[]      | The parameters of a function as a list. If it's a Sinatra block instead of a function, it returns the optional route paths.               |
|PARAMS_TYPES|string[]|The type of each parameter as a list. It lines up with the `PARAMS` if every parameter is documented.|
|PARAMS_TEMPLATE     | string        | The parameters returned as a string. If `PARAMS` returned [foo, bar, baz] this would instead return "foo, bar, baz".|
|ABSTRACT|string|The abstract property of a definition. Returns the set of characters that is used to represent the abstract property in that specific language.|
|EXPORT|string|The export property of a definition. Returns the set of characters that is used to represent the export property in that specific language.|
|ACCESS|string|The attribute's visibility, could for example be private or protected if it's supported by the language.|
|CONST|string|The constructor, is normally either a function, class or a module.|
|RELATION|string|The type of relation it has with a class, module or even interfaces for the languages that supports it. It returns if it extends of another object or if it implements.|
|RELATIONNAME|string|The name of what it has a relation with. It only exists if `RELATION` is defined.|
|PARENT|string|The `NAME` of the parent node.|
|PARENT_CONST|string|The `CONST` of the parent node.|
|RETURN_TYPE|string|The type of the return value.|
|BLOCK_COMMENT_START|string|The start of a block comment in a specific language.|
|BLOCK_COMMENT_END|string|The end of a block comment in a specific language.|
|COMMENT|string|The characters which makes up a line comment in a specific language.|

## `Block`

|    Variable Name   | Variable Type | Description                                                 |
|--------------------|---------------|-------------------------------------------------------------|
|COMMENT             | string        | The characters which makes up a line comment in a specific |
|BLOCK_COMMENT_START | string        | The start of a block comment in a specific language.|
|BLOCK_COMMENT_END   | string        | The end of a block comment in a specific language.  |

## Notes

The variables in `Block` is only available for use when any of the supported languages are in use