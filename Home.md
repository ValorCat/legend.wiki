This page acts as a one-stop syntax reference for Legend users. The standard library is still under construction, but a similar reference will be made as it draws closer to completion.

## Table of Contents
1. [Data Types](#data-types)
2. [Variables](#variables)
3. [Operations](#operations)
4. [Functions](#functions)
5. [Control Structures](#control-structures)

## Data Types
There are several built-in types:

| Type | Description | Examples |
| ---- | ----------- | -------- |
| `Boolean`  | True and false | `true` and `false` |
| `Function` | Functions | (see [Functions](#functions) below) |
| `Integer`  | Integer numbers | `5`, `-10`, `0` |
| `List`     | Lists of values | `List(1, 2, 3)` |
| `Range`    | Number ranges | `1 to 10`, `-10 to -30` |
| `Real`     | Real numbers | `2.3`, `-10.0`, `0.0` |
| `String`   | Text | `'hello there'`, `'x'`, `''` |
| `Type`     | Data types | `List`, `Integer?` |

You can also use the special value `null`, which does not belong to a type. You can use `null` to represent the absence of a value.

### User-Defined Types
User-defined types are currently limited to basic containers, like C-style structs. Type checking and custom methods will eventually be implemented. For now, the following is possible:

```
Person = Type(name, age)
person1 = Person('Alice', 23)
person2 = Person('Bob', 36)
person1.name.show()  ~ prints Alice
```

## Variables
Legend is dynamically typed. You can assign a variable with the `=` operator like so:

```
my_var = 'Hello, world!'
```

A variable name can be any combination of letters, digits, and underscores, except for a handful of special keywords<sup>1</sup>. There are no enforced capitalization rules, but the convention is:

* `PascalCase` for types (e.g. `Integer`, `String`)
* `snake_case` for everything else

<sup>1 </sup>**Keywords:** There are 16 universal keywords that cannot be used as variable names:

* `and`, `def`, `else`, `elsif`, `end`, `false`, `for`, `if`, `null`, `or`, `nor`, `not`, `repeat,` `return`, `true`, and `while`

More keywords may be added in the future. Note that there are other keywords, called context keywords, that can be used in certain situations but do not restrict possible variable names.

### Print Strings
Legend distinguishes between strings enclosed in single quotes (') and double quotes ("). A single-quoted string is a string literal that can be used in an expression. A double-quoted string is called a print string and forms its own statement. Anything inside the string will be printed when the line is reached. You can use this instead of a print function.

```
"Hello, world!"
```

## Operations
Listed from highest to lowest precedence:

| Level | Operator | Description | Example |
| ----- | -------- | ----------- | ------- |
| 1.    | `.`      | Get object attribute | `person.name` |
| 2.    | `#`      | Get length | `#list` |
| 3.    | `not`    | Negation | `not x` |
| 4.    | `^`      | Exponentiation | |
| 5.    | `*` `/` `%` | Multiplication, division, modulo | |
| 6.    | `+` `-`  | Addition and subtraction | |
| 7.    | `==` `!=` `<` `<=` `>` `>=` | Comparison | |
| 8.    | `and` `or` `nor` | Logical operation | |
| 9.    | `::`     | Concatenation | `show('Hello, ' :: name)` |
| 10.   | `:=`     | Inline assignment<sup>*</sup> | `if x := 0` |

**<sup>*</sup>Inline assignment:** The inline assignment operator lets you perform assignment within another expression, just like how normal assignment works in many C-style languages. In Legend, a normal `=` inside an expression constitutes a parsing error to ensure that new users do not accidentally attempt to use `=` in place of `==`.

### Indexing
You can use `[]` notation to access an index of an object. Indexing is defined for strings and lists, but you can add indexing support to your own types by implementing a `_index(value)` method.

```
names = List('Harry', 'Ron', 'Hermione')
names[0] show  ~ shows 'Harry'
```

## Functions
You can create a function with the `def` keyword, which is short for 'define'.

```
def add(a, b)
   return a + b
end
```

The `return` keyword passes a value back to the function's caller. You can also use `return` outside of a function to immediately end the program.

### Calling Functions
You can invoke a function using the following syntax:

| Syntax | Name | Description |
| ------ | ---- | ----------- |
| `function(args...)` | Function call | Calls `function` and passes in arguments `args`. |

You can invoke a method of an object using any of the following three forms:

| Syntax | Name | Description |
| ------ | ---- | ----------- |
| `target.method(...)` | Method call | Call `method` on `target`. |
| `target method` | Unary operator | Equivalent to `target.method()`. Only works with 0-parameter methods. |
| `target method arg` | Binary operator | Equivalent to `target.method(arg)`. Only works with 1-parameter methods. |

The last two formats for method calls allow you to create custom operators for user-defined data types. For example, if we create a `Matrix` type and define a method `times(other: Matrix)`, we can write the following snippet to multiply two matrices:

```
m1 = Matrix(...)
m2 = Matrix(...)
result = m1 times m2
```

### Parameter Bounding
When you define a function with parameters, you can choose to add bounds to some or all of the parameters. If someone later attempts to call the function with arguments that fall outside of the bounds you set, an error will be raised. There are currently 3 types of bounds:

| Bound | Example | Description |
| ----- | ------- | ----------- |
| Type     | `def add(x: Integer, y: Integer)` | Raises error if `x` or `y` is not an integer |
| Range    | `def rotate(degrees: 0 to 360)`   | Raises an error if `degrees` is not between 0 and 360 |
| Function | `def read(input: is_valid)`       | Raises an error if `is_valid(input)` returns `false` |

#### Type Bounds and Null
Because `null` is not considered to belong to any basic type, adding a type bound to a parameter will prohibit users from passing in `null` as an argument. If you want to permit `null`, you can use a **nullable type**. A nullable type is a type name followed by `?`, as shown below:

```
def alert_if_null(x: String?)
    if x == null
        show('Value is null')
    end
end
```

### Anonymous Functions
Proper anonymous functions, or lambda functions, are expected in a future release. However, one simple form of anonymous function is available now. A function of the form:

```
def anon_func(x)
    return x.some_attribute
end
```

can be written anonymously as `_.some_attribute`.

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

The `ITERABLE` may be a range, list, string, or any other object with an `iterator()` method that returns an object of type `Iterator`. The iterator's `has_next()` method is called at the beginning of each iteration, and if returns true, it's `next()` method is called and assigned to `VAR`.

To make a simple counting loop, you can take advantage of `Integer`'s built-in `to` method to construct a `Range` object:

```
for i in 0 to 10
    # do something
end
```