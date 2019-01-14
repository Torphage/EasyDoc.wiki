# Simple syntax meaning

## Variables

### String variables

```typescript
${NAME}:
    "${NAME}"                                    => "calculator"

${reverse(NAME)}:
    "${reverse(NAME)}"                           => "rotaluclac"

${NAME.length}:
    "${NAME.length}"                             => "10"
```

### Array variables

```typescript
${PARAMS}:
    "Hello, ${PARAMS}! Hi"                       => "Hello, num1! Hi"
                                                    "Hello, operator! Hi"
                                                    "Hello, number2! Hi"

${reverse(PARAMS)}:
    "Hello, ${reverse(PARAMS)} - Text"           => "Hello, number2 - Text"
                                                    "Hello, operator - Text"
                                                    "Hello, num1 - Text"

${PARAMS.length}:
    "${PARAMS.length}"                           => "3"
```

### Specific variable/variable functions

This function works only on array variables and inserts n number of
spaces required to help align the array vars with text before or after.

The formula used is `*longest string in array* - *current string's length*`,
that is how many spaces is inserted into each row.

```typescript
${align(PARAMS)}:
    "Hello, ${align(PARAMS)} - Text"             => "Hello,      - Text"
                                                    "Hello, - Text"
                                                    "Hello,  - Text"

    "Hello, ${PARAMS}${align(PARAMS)} - Text"    => "Hello, num1     - Text"
                                                    "Hello, operator - Text"
                                                    "Hello, number2  - Text"
${PARAMS_TEMPLATE}:
    "${PARAMS_TEMPLATE}"                         => "num1, operator, number2"

    "${NAME}(${PARAMS_TEMPLATE}) - Text"         => "calculator(num1, operator, number2) - Text"
```

## Placeholders

WIP

```typescript
$[Placeholder]:
    "$[test], $[]"
```

## Repeaters

The more tricky part about repeaters is that they include new lines (`\n`) which means depeneding on what row it starts with and ends with the result may differ.

```typescript
$<number>(Value)$:
    "$<4>(Text)$"                                => "TextTextTextText"

    "Hello, $<3>(World)$!"                       => "Hello, WorldWorldWorld!"

    "Foo$<3>("                                   => "Foo"
    "New Line"                                      "New Line"
    ")$Bar"                                         ""
                                                    "New Line"
                                                    ""
                                                    "New Line"
                                                    "Bar"

    "Foo"                                        => "Foo"
    "$<3>(New Line"                                 "New Line"
    ")$Bar"                                         "New Line"
                                                    "New Line"
                                                    "Bar"

    "Foo$<3>("                                   => "Foo"
    "New Line)$"                                    "New Line"
    "Bar"                                           "New Line"
                                                    "New Line"
                                                    "Bar"
```

## Error Handlers

Error handler are used when you want to use a custom made template file but depending on what information a function has the documentation should differ. In other words if any variables inside the error handlers are missing and fail to compute that whole section will be ignored.

In the following examples `${ARGS}` is a variable recognized by the program but is undefined.

```typescript
$|Value|$:
    "Foo,$| ${PARAMS} |$!"                       => "Foo, num1 !"
                                                    "Foo, operator !"
                                                    "Foo, number2 !"

    "Foo, ${ARGS}!"                              => FAIL

    "Foo, $|${ARGS}|$!"                          => "Foo, !"
```

## Escape Characters

Every syntax starts with a `$`. If you want to use the format of any syntax without wanting the program to count it as one of the 4 main syntax types you have to escape text. This is done by placing a `\` before a `$` that initiates a syntax type. Every other `\` used in the template file behaves just as any other normal character. To clarify, here is an example:

```typescript
foo = "Hello, World"!

${foo}                                           => "Hello, World!"
\${foo}                                          => ${foo}
\\${foo}                                         => \${foo}
\\\${foo}                                        => \\${foo}
```