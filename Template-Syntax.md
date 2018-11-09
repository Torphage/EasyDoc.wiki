# Syntax

There are 3 main types of syntax:

* [Variables](#Variables)
  * [Basics](#Variable-Basics)
  * [Basics](#Values)
* [Placeholders](#Placeholders)
  * [Basics](#Placeholder-Basics)
* [Repeaters](#Repeaters)
  * [Basics](#Repeater-Basics)


Everything that is not a type of syntax is straight up raw text.

## Variables

### Variable Basics

Variables are used with the following syntax:

```python
${foo}
```

Some currently supported variables are:

* NAME
* PARAMS
* PARAMS_TEMPLATE

See all available variables [here](https://github.com/Torphage/EasyDoc/wiki/Variables)

---

### Values

Depending on what variable you use you will get different types. All variables always return one of these two types:

* String
* Array

Strings and arrays have very different properties and therefore functions differently.

A String is what most people would assume a variable in a program like this would do. It replaces the variable with what value it has in the result snippet.

Arrays are however very strange compared to Strings. Array functions similarly to how _repeaters_ work, but instead the variables repeat the whole row for as many times as the array's length is. Furthermore, on each row the variable is replaced by the n:th item in the array.

Here is an examples:

```python
PARAMS = ["foo", "bar", "baz"]
```

We will use `PARAMS` in the following examples. Below is what a syntax file row could look like.

```python
${PARAMS}: parameter description
```

Here the row is first duplicated three times, as many times as the number of elements there is in `PARAMS`. As shown below.

```python
${PARAMS}: parameter description
${PARAMS}: parameter description
${PARAMS}: parameter description
```

Then each of the variables gets their representative index of `PARAMS`'s value.

```python
foo: parameter description
bar: parameter description
baz: parameter description
```

When multiple arrays are present in the same row, the others do not copy the row as the first one did. Instead the array variables copy their values on the already existing row instead of also making new rows.

> If however the variables have arrays of different length, only the one with higest length gets all their values spread out across the newly created rows. The others only get their first value repeated on each row.

An example to show what this means:

```python
PARAMS = ["foo", "bar", "baz"]
```

As previously we will use `PARAMS` on the examples below.

```python
${PARAMS}: parameter ${PARAMS}
```

The first `PARAMS` copies the row its length as normal.

```python
${PARAMS}: parameter ${PARAMS}
${PARAMS}: parameter ${PARAMS}
${PARAMS}: parameter ${PARAMS}
```

Then the first variable on each row gets their representative index of `PARAMS`'s value.

```python
foo: parameter ${PARAMS}
bar: parameter ${PARAMS}
baz: parameter ${PARAMS}
```

Then the second variable on each row gets their representative index of `PARAMS`'s value.

```python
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

>__NOTE__: Some functions only work on strings, others only work on arrays and some work on both. To see what functions works on what and what they do, see [this](https://github.com/Torphage/EasyDoc/wiki/Variables)

Functions can be used as shown below:

```python
foo = ["one", "sheep", "i"]

${reverse(foo)} => ["i", "sheep", "one"]
```

Here is an examples of what `align` does:

```python
foo = ["one", "sheep", "i"]

${foo} have different length but ${align(foo)} the text now aligned
```

```python
one have different length but    the text now aligned
sheep have different length but  the text now aligned
i have different length but      the text now aligned
```
---

### Variable properties

Properties can also be used within variables as functions can, they are fairly similar to functions in terms of using them. Here are som available properties:

* `length`
* `each_length`

See all available properties [here](https://github.com/Torphage/EasyDoc/wiki/Variables)

>__NOTE__: Some properties only work on strings, others only work on arrays and some work on both. To see what properties works on what and what they do, see [this](https://github.com/Torphage/EasyDoc/wiki/Variables)

Properties are used after the wanted value separated by a dot. The following variable gets the length of foo.

```python
foo = ["one", "sheep", "i"]

${foo.length} => 3
```

This property instead gets the individual elements length put into one list:

```python
foo = ["one", "sheep", "i"]

${foo.each_length} => [3, 5, 1]
```

---

## Placeholders

### Placeholder Basics

Placeholders are tabstops with a value. They can be tabbed through, each with its individually chosen text. If you type in them you erase the text it once had and lets you continue typing, you can continue tabbing after this.

Placeholder's syntax:

```python
$[foo]
```

---

## Repeaters

### Repeater Basics

Repeater is a syntax that repeats everything within it a set number of times. Repeater follow a syntax like:

```python
$<number>(foo)$
```

where `number` is the number of times to repeat and `foo` is what to repeat.

---

## Tips

* All of the _variables_ are taken care of before the _placeholders_ and _repeaters_. So you can use this knowledge to make some smart things. You can for example use variables inside _placeholders_ and _repeaters_ like:

```python
foo = "test"

$[${foo}] => $[test]

$<${foo.length}>( ) => $<4>( )
```
