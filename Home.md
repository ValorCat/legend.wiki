This page acts as a one-stop syntax reference for Legend users. The standard library is still under construction, but a similar reference will be made as it draws closer to completion.

## Table of Contents
1. [Data Types](#data-types)
2. [Variables](#variables)
3. [Operations](#operations)
4. [Function Calls](#function-calls)
5. [Control Structures](#control-structures)

## Data Types
There are 7 basic types:

| Type   | Name | Examples |
| ------ | ---- | -------- |
| `bool` | Boolean  | `true` and `false` |
| `func` | Function | (see [Function Calls](#function-calls) below) |
| `int`  | Integer  | 5, -10, 0 |
| `null` | Null     | `null` |
| `real` | Real     | (not yet implemented) |
| `str`  | String   | 'hello there', 'x', '' |
| `type` | Type     | `bool`, `int`, etc. |

Two other built-in types that come in handy include:

| Type   | Examples |
| ------ | -------- |
| `list`  | `list(1, 2, 3)` |
| `range` | `range(0, 10)`, `0 to 10` |

Many useful types are planned for future updates.

### User-Defined Types
User-defined types are currently limited to basic containers, like C-style structs. Type checking and custom methods will eventually be implemented. For now, the following is possible:

```
person = type(name, age)
Person1 = person('Alice', 23)
Person2 = person('Bob', 36)
Person1.name.show()  # prints Alice
```

## Variables
Legend is dynamically typed. You can assign a variable with the `=` operator like so:

```
my_var = 'Hello, world!'
```

A variable name can be any combination of letters, digits, and underscores, except for a handful of special keywords<sup>1</sup>. There are no enforced capitalization rules, but the convention is:

* `snake_case` for simple values<sup>2</sup>, functions, and types.
* `PascalCase` for aggregate values and data structures.

<sup>1 </sup>**Keywords:** There are 10 universal keywords that cannot be used as variable names:

* `else`, `elsif`, `end`, `false`, `for`, `if`, `null`, `repeat,` `true`, and `while`

More keywords may be added in the future. Note that there exist other keywords, called context keywords, that are used in certain situations but do not restrict possible variable names.

<sup>2 </sup>**Simple values:** Built-in "simple values" include numeric types, booleans, strings, and ranges. When creating one's own types, the programmer may decide which convention to apply.

## Operations
Listed from highest to lowest precedence:

| Level | Operator | Description |
| ----- | -------- | ----------- |
| 1.    | `.`      | Retrieve an object's attribute |
| 2.    | `^`      | Exponentiation |
| 3.    | `*` `/`  | Multiplication and division |
| 4.    | `+` `-`  | Addition and subtraction |
| 5.    | `<` `<=` `>` `>=` | Relative comparisons |
| 6.    | `==` `!=` | Equality and inequality |
| 7.    | `:=`     | Inline assignment<sup>1</sup> |

<sup>1 </sup>**Inline assignment:** The inline assignment operator lets you perform assignment within another expression, just like how normal assignment works in many C-style languages. In Legend, a normal `=` inside an expression constitutes a parsing error to ensure that new users do not accidentally attempt to use `=` in place of `==`.

## Function Calls
You can invoke a function using the following syntax:

| Syntax | Name | Description |
| ------ | ---- | ----------- |
| `function(args...)` | Function call | Calls `function` and passes in arguments `args`. |

You can invoke a method of an object using the following three syntaxes:

| Syntax | Name | Description |
| ------ | ---- | ----------- |
| `target.method(...)` | Method call | Call `method` on `target`. |
| `target method` | Unary operator | Equivalent to `target.method()`. Only works with 0-parameter methods. |
| `target method arg` | Binary operator | Equivalent to `target.method(arg)`. Only works with 1-parameter methods. |

The last two formats for method calls allow you to create custom operators for user-defined data types. For example, if we create a `matrix` type and define a method `times(other: matrix)`, we can write the following snippet to multiply two matrices:

```
M1 = matrix(...)
M2 = matrix(...)
Result = M1 times M2
```

## Control Structures
There are currently 4 control structures. Blocks are denoted by an opening line break and a closing `end` statement. Note that variable scopes are not restricted by block; that is, variables defined within a control structure will continue to exist after the structure completes.

### If statement
```
if EXPRESSION
    BODY
elsif EXPRESSION
    BODY
else
    BODY
end
```

An `EXPRESSION` must resolve to a boolean value (`true` or `false`) or `null`, which is treated as false.

### While loop
```
while EXPRESSION
    BODY
end
```

### Repeat loop
```
repeat
    BODY
end
```

A repeat loop runs indefinitely. This is equivalent to `while true`.

### For loop
```
for VAR in ITERABLE
    BODY
end
```

The `ITERABLE` may be a range, list, string, or any other object with an `iterator()` method that returns an object of type `iterator`. The iterator's `hasNext()` method is called at the beginning of each iteration, and if returns true, it's `next()` method is called and assigned to `VAR`.

To make a simple counting loop, you can take advantage of `int`'s built-in `to` method to construct a `range` object:

```
for i in 0 to 10
    # do something
end
```