# Welcome!

Welcome to the SASM lang wiki!

# Building and installation

You can find prebuilt binaries on the [Releases](https://github.com/br0kenpixel/sasm/releases) page.

To build the interpreter, you'll need:
1. The [Rust](https://www.rust-lang.org/learn/get-started) toolchain.

The build should not take longer than 10-15 seconds. As of now, the interpreter crate has 2 dependencies (~14 in total incl. subdeps).

## Building
Use [Cargo](https://doc.rust-lang.org/cargo/) to build the interpreter:
```sh
$ cargo build --release
```

__Note:__ Use `--release` to enable optimizations. If you're just playing around with the code, you can omit it.

# Usage & Instructions

## Scripting
To run a script, you can specify a path to it as a command-line argument:
```sh
$ sasm-interpreter my-script.sasm
```

Script files use the `.sasm` extension. This is __not__ required, however.

## Data types
SASM currently only supports these data types:
- `Number`
    - A 64-bit signed integer.
- `String`
    - Dynamically sized & allocated string of UTF-8 characters.

## Variables
Variables are partially statically typed. When a variable is created using the `VAR` instruction, it's value is `null` and type is undefined. Once a value is moved into a newly-created variable, it's type is also set to the type of the value which was moved into it.

Once a variable's type is set, it _cannot_ be changed later. For example, when a `Number` is moved into a variable, it's type becomes `Number`, and you cannot move any other type of data into it.

## Instructions

### VAR
Creates a variable. By default, it's value is not set (is `null`). You can set it's value __(and type)__ by assigning a value to it.

```
VAR x
MOV x,1
```

### MOV _(move)_
Moves a value to a variable. The first argument is the destination variable and the second argument is the value to be moved. The source value can be a variable or a literal. If the source value is a variable, it's value is copied to the destination variable.

```
VAR x
VAR y

MOV x,1
MOV y,9
```

To copy the value of `x` to `y`:
```
VAR x
VAR y

MOV x,9
MOV y,x
```

### INC _(increment)_
Increments a variable by 1. If the variable is not a number (or `null`), an error is thrown.

```
VAR x

MOV x,1
INC x
```

### DEC _(decrement)_
Decrements a variable by 1. If the variable is not a number (or `null`), an error is thrown.

```
VAR x

MOV x,1
DEC x
```

### DMP _(dump)_
Prints the value of a variable to the console. It also accepts variables with no value (`null`).

```
VAR x
MOV x,1
DMP x
```

### ADD
Adds a value to a variable. The first argument is the destination variable and the second argument is the value to be added. The source value can be a variable or a literal. If the source value is a variable, its value is added to the destination variable.

```
VAR x
VAR y

MOV x,1
MOV y,9
ADD x,y

DMP x
```

### SUB _(subtract)_
Subtracts a value from a variable. The first argument is the destination variable and the second argument is the value to be subtracted. The source value can be a variable or a literal. If the source value is a variable, its value is subtracted from the destination variable.

```
VAR x
VAR y

MOV x,1
MOV y,9
SUB x,y

DMP x
```

### MUL _(multiply)_
Multiplies a variable by a value. The first argument is the destination variable and the second argument is the value to be multiplied. The source value can be a variable or a literal.

```
VAR x
VAR y

MOV x,1
MOV y,9

MUL x,y
DMP x
```

### DIV _(divide)_
Divides a variable by a value. The first argument is the destination variable and the second argument is the value to be divided. The source value can be a variable or a literal.

```
VAR x
VAR y

MOV x,9
MOV y,3

DIV x,y
DMP x
```

### POW _(power)_
Raises a variable to a power. The first argument is the destination variable and the second argument is the value to be raised to. The source value can be a variable or a literal.

```
VAR x
VAR y

MOV x,2
MOV y,3

POW x,y
DMP x
```

### CMP _(compare)_
Compares 2 values. The first argument must be a variable and the second argument can be a variable or a literal. 

```
VAR x
VAR y

MOV x,1
MOV y,9
CMP x,y
```

### JNE _(jump-not-equal)_
Jumps to the specified line offset if the last comparison was not equal. The offset must be relative to the current line. If the offset is negative, it jumps backward. If the offset is positive, it jumps forward.

```
VAR x
VAR y

MOV x,1
MOV y,9
CMP x,y

JNE 3
DMP "They are equal"
DIE
DMP "They are not equal"
```

### JEQ _(jump-if-equal)_
Jumps to the specified line offset if the last comparison was equal. The offset must be relative to the current line. If the offset is negative, it jumps backward. If the offset is positive, it jumps forward.

```
VAR x
VAR y

MOV x,1
MOV y,9
CMP x,y

JEQ 3
DMP "They are not equal"
DIE
DMP "They are equal"
```

### JMP _(jump)_
Jumps to the specified line offset. The offset must be relative to the current line. If the offset is negative, it jumps backward. If the offset is positive, it jumps forward.

```
DMP 1
DMP 2
JMP 2
DMP 3
DMP 4
```
This will print `1`, `2`, `4`.

### RNV _(read numeric value)_
Reads a number from the standard input. Requires an identifier as an argument, which defines where the value should be stored. The specified variable does not need to exist, it'll be created if necessary.

```
RNV num
DMP num
```

### RSV _(read string value)_
Reads a line from the standard input. Requires an identifier as an argument, which defines where the value should be stored. The specified variable does not need to exist, it'll be created if necessary.

```
RSV text
DMP text
```

### RNG _(random number generate)_
Writes a random number to a variable. Requires an identifier as an argument, and optionally takes two additional arguments for specifying an _inclusive_ range. If a range is _not_ specified, [`i64::MIN`](https://doc.rust-lang.org/std/primitive.i64.html#associatedconstant.MIN) and [`i64::MAX`](https://doc.rust-lang.org/std/primitive.i64.html#associatedconstant.MAX) are used.

Note that the default range is extremely wide, making the random numbers very small or large, like `8051156923534474153`. You should almost always specify a custom range.

```
VAR x
RNG x
DMP x
```

```
VAR x
RNG x,1,50
DMP x
```

### PSH (Push)
Pushes a string into a string. In other words, it joins two strings. Requires an identifier as an argument, and a string expression.

```
VAR x
MOV x,"Hello, world"
PSH x,"! :)"
DMP x
```

### POP
Pops the last character from a string. Requires an identifier as an argument, and optionally another identifier in which the popped character will be stored.

```
VAR x
MOV x,"Welcome!"

POP x
DMP x
```

```
VAR x
VAR popped
MOV x,"Welcome!"

POP x,popped
DMP x
DMP popped
```

### DIE
Exits the program with a status code. If no status code is provided, it defaults to 0.

```
DIE 1
```

Or to exit with a status code of 0:
```
DIE
```