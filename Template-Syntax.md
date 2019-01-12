# Syntax

## Table of Contents

* [Overview](#Overview)
* [Variables](#Variables)
  * [Basics](#Variable-Basics)
  * [Types](#Variable-Types)
  * [Functions](#Variable-functions)
  * [Properties](#Variable-properties)
* [Placeholders](#Placeholders)
  * [Basics](#Placeholder-Basics)
* [Repeaters](#Repeaters)
  * [Basics](#Repeater-Basics)
* [Error Handlers](#Error-Handlers)
  * [Basics](#Error-Handlers-Basics)
* [Escape Character](#Escape-Characters)
* [Tips](#Tips)

## Overview

There are 4 main types of syntax: [Variables](#Variables), [Placeholders](#Placeholders), [Repeaters](#Repeaters) and [Error Handlers](#Error-Handlers). These types adjust the documentation in different aspects.


Everything that is not a type of syntax is read as raw text. (Syntaxes that are escaped will be read as raw text as well).

## Variables

### Variable Basics

Variables are used with the following syntax:

```typescript
${foo}
```

Some currently supported variables are:

* NAME
* PARAMS
* PARAMS_TEMPLATE

See all available variables [here](https://github.com/Torphage/EasyDoc/wiki/Variables)

---

### Variable Types


Depending on what variable you use you will get different types. All variables always return one of these two types:

* String
* Array

Strings and Arrays have very different properties and therefore functions differently.

#### Strings

A String is what most people would assume a variable in a program like this would do. It replaces the variable with what value it has in the result snippet.

Here is an example of how it works:

```typescript
foo = "World!"

"Hello, ${foo}" => "Hello, World!"
```

#### Arrays

Arrays are however very strange compared to Strings. Array functions similarly to how _repeaters_ work, but instead the variables repeat the whole row for as many times as the Array's length is. Furthermore, on each row the variable is replaced by the n:th item in the Array.

Here is an examples:

```typescript
PARAMS = ["foo", "bar", "baz"]
```

We will use `PARAMS` in the following examples. Below is what a syntax file row could look like.

```typescript
${PARAMS}: parameter description
```

Here the row is first duplicated three times, as many times as the number of elements there is in `PARAMS`. As shown below.

```typescript
${PARAMS}: parameter description
${PARAMS}: parameter description
${PARAMS}: parameter description
```

Then each of the variables gets their representative index of `PARAMS`'s value.

```typescript
foo: parameter description
bar: parameter description
baz: parameter description
```

When multiple Arrays are present in the same row, the others do not copy the row as the first one did. Instead the Array variables copy their values on the already existing row instead of also making new rows.

> If however the variables have Arrays of different length, only the one with higest length gets all their values spread out across the newly created rows. The others only get their first value repeated on each row.

An example to show what this means:

```typescript
PARAMS = ["foo", "bar", "baz"]
```

As previously we will use `PARAMS` on the examples below.

```typescript
${PARAMS}: parameter ${PARAMS}
```

The first `PARAMS` copies the row its length as normal.

```typescript
${PARAMS}: parameter ${PARAMS}
${PARAMS}: parameter ${PARAMS}
${PARAMS}: parameter ${PARAMS}
```

Then the first variable on each row gets their representative index of `PARAMS`'s value.

```typescript
foo: parameter ${PARAMS}
bar: parameter ${PARAMS}
baz: parameter ${PARAMS}
```

Then the second variable on each row gets their representative index of `PARAMS`'s value.

```typescript
foo: parameter foo
bar: parameter bar
baz: parameter baz
```

---

### Variable functions

The variable syntax supports some selected functions to be included. This includes functions like:

* `reverse`
* `align`

See all available functions [here](https://github.com/Torphage/EasyDoc/wiki/Variables)

>__NOTE__: Some functions only work on Strings, others only work on Arrays and some work on both. To see what functions works on what and what they do, see [this](https://github.com/Torphage/EasyDoc/wiki/Variables)

Functions can be used as shown below:

```typescript
foo = ["one", "sheep", "i"]

${reverse(foo)} => ["i", "sheep", "one"]
```

Here is an examples of what `align` does:

```typescript
foo = ["one", "sheep", "i"]

${foo} have different length but with ${align(foo)} the text now aligned
```

```typescript
one have different length but with    the text now aligned
sheep have different length but with  the text now aligned
i have different length but with      the text now aligned
```
---

### Variable properties

Properties can also be used within variables as functions can, they are fairly similar to functions in terms of using them. Here are som available properties:

* `length`
* `each_length`

See all available properties [here](https://github.com/Torphage/EasyDoc/wiki/Variables)

>__NOTE__: Some properties only work on Strings, others only work on Arrays and some work on both. To see what properties works on what and what they do, see [this](https://github.com/Torphage/EasyDoc/wiki/Variables)

Properties are used after the wanted value separated by a dot. The following variable gets the length of foo.

```typescript
foo = ["one", "sheep", "i"]

${foo.length} => 3
```

This property instead gets the individual elements length put into one list:

```typescript
foo = ["one", "sheep", "i"]

${foo.each_length} => [3, 5, 1]
```

## Placeholders

### Placeholder Basics

Placeholders are tabstops with a value. They can be tabbed through, each with its individually chosen text. If you type in them you erase the text it once had and lets you continue typing, you can continue tabbing after this.

Placeholder's syntax:

```typescript
$[foo]
```

## Repeaters

### Repeater Basics

Repeater is a syntax that repeats everything within it a set number of times. Repeater follow a syntax like:

```typescript
$<number>(foo)$
```

where `number` is the number of times to repeat and `foo` is what to repeat.

`number` mush always be an Integer

## Error Handlers

Error Handler is a syntax that avoid a chosen partion of a code if any variables inside fails to be defined. Error Handler follow a syntax like: 

```typescript
$|
${PARAMS}
|$
```

where `PARAMS` is a variable that can not be defined in the snippets current location. Everything in betweenn `$|` and `|$` is what would be ignored in the outcome if the content it holds fails. If however it succeed the `$|` and `|$` will simply be removed from the output.

## Escape Characters

Every syntax starts with a `$`. If you want to use the format of any syntax without wanting the program to count it as one of the 4 main syntax types you have to escape text. This is done by placing a `\` before a `$` that initiates a syntax type. Every other `\` used in the template file behaves just as any other normal character. To clarify, here is an example:

```
foo = "Hello, World"!

${foo} => "Hello, World!"
\${foo} => ${foo}
\\${foo} => \${foo}
\\\${foo} => \\${foo}
```

## Tips

* All of the _variables_ are taken care of before the _placeholders_ and _repeaters_. So you can use this knowledge to make some smart things. You can for example use variables inside _placeholders_ and _repeaters_ like:

```typescript
foo = "test"

$[${foo}] => $[test]

$<${foo.length}>( ) => $<4>( )
```
