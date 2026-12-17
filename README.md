<div align="center">
	<img width="256px" src="assets/giovi_cropped_colored.svg">
</div>

# Giovi

Giovi is a typed scripting language, which is easy to read, quick to write with
no syntax clutter.<br>
It aims to be multipurpose: it can be used as a terminal shell, scripting,
embedded configuration

# Comments

```
# Single line comment

#{
	This is a multiline
	comment block
	that can span over
	multiple lines.
}#

if true #{ inline comment blocks... }# do #{ ...can appear anywhere }# {

}
```

By convention the open comment delimiters `#` and `#{` are immediately followed
by a space; the first character is "reserved" to indicate a special comment
(e.g. documentation)

## Documentation

Documentation comments are used to describe the goal, use or meaning of a
variable, function, type and more.

They're just normal comments starting with a `?`, but may be treated
differently by other tools (e.g. language servers, syntax highlighters)

```ruby
#? The ratio of the circumference of a circle to its diameter.
const PI <- 3.14
```

Any contiguous sequence (non newline separated) of documentation comments is
considered as a single documentation section

````ruby
#? Computes the sum of two values
#?
#? - parameters:
#? 	- x: the first operand
#? 	- y: the second operand
#? - returns: the sum of the first and second operand x + y
#?
#? Example usage
#?
#? ```giovi
#? sum(1, 2) -> _out
#? ```
#?
#? Also see [Math](giovi://giovi$util$Math)
sum(x Int, y Int) => Int {
	=> x + y
}
````

In an editor, it would be rendered as follows:


> Computes the sum of two values
> 
> - parameters:
> 	- x: the first operand
> 	- y: the second operand
> - returns: the sum of the first and second operand x + y
> 
> Example usage
>
> ```ruby
> sum(1, 2) -> _out
> ```
>
> Also see [Math](giovi://giovi$util$Math)

Comment blocks can also be marked as documentation

````
#{?
Computes the sum of two values

- parameters:
	- x: the first operand
	- y: the second operand
- returns: the sum of the first and second operand x + y

Example usage

```giovi
sum(1, 2) -> _out
```

Also see [Math](giovi://giovi$util$Math)
}#
sum(x Int, y Int) => Int {
	=> x + y
}
````

By convention, they're written in `markdown` 

````
#{?
This is *italic*, **bold**, __underline__, `code`

```giovi
"hello world" -> _out
```

> quote

- item
- item
	- item
- item
}#
````

# Operators

## Arithmetic operators

| Operation      | Symbol | Example   |
| -------------- | ------ | --------- |
| Addition       | `+`    | `10 + 5`  |
| Subtraction    | `-`    | `10 - 5`  |
| Multiplication | `*`    | `10 * 5`  |
| Division       | `/`    | `10 / 5`  |
| Modulo         | `%`    | `10 % 5`  |
| Exponential    | `^`    | `2 ^ 64`  |

## Relational

| Operation        | Symbol | Example   |
| ---------------- | ------ | --------- |
| Greater than     | `>`    | `10 > 2`  |
| Less than        | `<`    | `2 < 10`  |
| Greater or equal | `>=`   | `10 >= 2` |
| Less or equal    | `<=`   | `2 <= 10` |
| Equal            | `=`    | `10 = 10` |
| Not equal        | `!=`   | `10 != 2` |

## Logical operators

| Operation | Symbol | Example             |
| --------- | ------ | ------------------- |
| And       | `&`    | `10 > 2 & 10 > 5`   |
|           | `and`  | `10 > 2 and 10 > 5` |
| Or        | `\|`   | `10 > 2 \| 5 > 2`   |
|           | `or`   | `10 > 2 or 5 > 2`   |
| Not       | `!`    | `!{2 > 10}`         |
|           | `not`  | `not {2 > 10}`      |

## Bitwise operators

| Operation            | Symbol   | Example              |
| -------------------- | -------- | -------------------- |
| Not                  | `!!`     | `!!0b001`            |
| And                  | `&&`     | `0b001 && 0b001`     |
| Or                   | `\|\|`   | `0b001 \|\| 0b010`   |
| Xor                  | `\|\|\|` | `0b001 \|\|\| 0b010` |
| Left shift           | `{<}`    | `1 {<} 5`            |
| Signed right shift   | `{>}`    | `1 {>} 5`            |
| Unsigned right shift | `{>>}`   | `32 {>>} 5`          |

## Redirection (assignment)

| Operation             | Symbol | Example                    |
| --------------------- | ------ | ------------------------   |
| Content redirection   | `->`   | `"Hello world" -> message` |
| Add and redirect      | `->+`  | `10 ->+ count`             |
| Subtract and redirect | `->-`  | `10 ->- count`             |
| Multiply and redirect | `->*`  | `10 ->* count`             |
| Divide and redirect   | `->/`  | `10 ->/ count`             |

### Inverse redirection

| Operation           | Symbol | Example                    |
| ------------------- | ------ | ------------------------   |
| Content redirection | `<-`   | `message <- "Hello world"` |
| Increment by value  | `+<-`  | `count +<- 10`             |
| Decrement by value  | `-<-`  | `count -<- 10`             |
| Multiply by value   | `*<-`  | `count *<- 10`             |
| Divide by value     | `/<-`  | `count /<- 10`             |

Note that the `->+`,`+<-` and alike are only a shorthand for the relative
operator; so doing `1 ->+ x` or `x +<- 1` is the same of doing `x + 1 -> x` or
`x <- x + 1`.

Keep it in mind when using non-commutative operators.

## Containment operator

| Operation     | Symbol | Example                      |
| ------------- | ------ | --------------------------   |
| Contains      | `=~`   | `"Hello world" =~ "lo worl"` |
| Contained     | `~=`   | `"lo worl" ~= "Hello world"` |
|               | `in`   | `"lo worl" in "Hello world"` |

The containment operator is used to check if a value is contained in another.

To avoid confusion about the direction of the containment operator, remember
about its "hamburger notation":<br>
the hamburger `=` contains the lettuce `~` `hamburger =~ lettuce`<br>
the lettuce `~` is contained in the hamburger `=` `lettuce ~= hamburger`

The containment operators (`in`, `=~`, `~=`) can be negated with the `not`
operator

```ruby
if "someValue" not in someList do "Not contained" -> _out
```

## Dot operator

The dot operator `.` is used to access "members" and properties of a value.
For example: accessing structs and records fields, module members and more

```ruby
someStruct.someField -> _out
someModule.SOME_CONSTANT -> _out
someVariable.default -> _out
SomeStruct.someField -> _out
```

The dot operator is not like in many other languages: the right hand side
operand can be a literal, a range, an identifier or an expression; expressions
however needs to be wrapped in braces.

It is used to access lists elements by index, map values by keys and more.

```ruby
names [Text] <- ["Simone", "Mario", "Luigi", "Francesco"]
names.0 -> _out # "Simone"
names.{2 + 1} -> _out # "Luigi"

wallets [Text=>Real] <- [
	"Simone" => 6.9
	"Mario" => 4.20
	"Luigi" => 69.420
	"Francesco" => 420.69
]
wallets."Simone" -> _out # 6.9
wallets.{names.3} -> _out # 69.420
```

NOTE: beware of the difference between the `foo.bar` notation and `foo.{bar}`
notation. With the former, you're referencing to a member named `bar`; with the
latter, the expression within the braces is evaluated first and then used to
access.

```ruby
Color <r Int, g Int, b Int>
someColor Color <- <255 100 50>
someColor.r -> _out # 255

r Int <- 1
someColor.{r} -> _out # 100
# r is first evaluated to 1 and then used
```

### Special properties

Depending on the type, you can also access "special" properties (e.g. lists
length, substrings, slices). See:
- [Text access](#text-access)
- [List access](#list-access)
- [Map access](#map-access)
- [Struct access](#struct-access)

## Type check operator

It's possible to check the type of a value

```
<value> is <Type>
```

```ruby
if someVariable is Int do {
	"someVariable is an integer with value ${someVariable}" -> _out
}
if someVariable {
	is Int do "It's integer" -> _out
	is Real do "It's real" -> _out
	is [Int] do "It's a list of integer" -> _out
}
```

The operator can be negated with the `not` keyword

```ruby
if someVariable is not Int do {
	"It's not an integer" -> _out
}
```

which is the same but should be preferred over this

```ruby
if not {someVariable is Int} do {
	"It's not an integer" -> _out
}
```

### Pattern matching

The `is` operator is actually more powerful as it can also do
[pattern](#patterns) matching

```ruby
i Int
if i is _ do somethingWith(i)
if i is r Real do somethingWith(r)

color Color <- <255, 42, 69>
if color {
	is <r, _, b> do somethingWith(r, b)
	is <red:r, green:_, blue:b> do somethingWith(r, b)
	is <_, g, _> when g > 69 do somethingWith(g)
	= <255, _, 69> do something()
}
```

It can be seen as a safer alternative than deconstructing directly via
redirections

```ruby
if notAColor is <r, g, b> do {
	# Ok
}
notAColor -> <r, g, b> # ERROR: fail!
```

> *Are we ok with overloading the `is` operator to do both type (exact) check
> and pattern matching?*
> 
> ```ruby
> if i {
> 	is Int do "i is a Int" -> _out
> 	is [Int] do "i is a list of Int"()
> 
> 	# enforce `type.` syntax?
> 	is type.Int do something()
> 	is type.[Int] do something()
> }
> ```
> 
> *Or should we let @candidate(see:type_rel_op) to handle type checking?*
> 
> ```ruby
> # strawman syntax
> if i.type = Int do something()
> if i.type = [Int] do something()
> ```

#### Pattern scope

When evaluating a pattern matching expression, the pattern variables are
declared in the same scope of the expression.

When it is instead done within an if statement, they will be bound to the
*true* branch scope.

```ruby
if x is i Int do {
	i -> _out # Ok
} else {
	i -> _out # ERROR: i not declared
}
```

> @candidate This means that if the `is` operator is negated, the opposite would be true
> 
> ```ruby
> if x is not i Int do {
> 	i -> _out # ERROR: i not declared
> } else {
> 	i -> _out # Ok
> }
> 
> if x is not i Int do {
> 	i -> _out # ERROR: i not declared
> }
> i -> _out # Ok
> # TODO: should it?
> ```

The same behavior applies to if-chain, except when the operator is negated

```ruby
if x {
	is i Int do i -> _out # Ok
	is i Real do i -> _out # Ok
}
```

```ruby
if x {
	is not i Int do i -> _out # ERROR: i not declared
	is not i Real do i -> _out # ERROR: i not declared
} else {
	i -> _out # ERROR: i not declared
}
```

NOTE: a pattern variable is not guaranteed to be declared; for instance, when a
boolean expression is short-circuited

```ruby
if true or 69 is i Int do {
	i -> _out # ERROR: i not declared
}
```

# Redirection

Giovi "moves" data (content) to destinations; this is done through
redirection.<br>
It can be done left to right...

```
<content>   ->   <destination>
```

```ruby
69 -> index
22 -> age
1.70 -> height
"Simone" -> name
true -> isAuthor
```

...or right to left

```
<destination>   <-   <content>
```

```ruby
index <- 69
age <- 22
height <- 1.79
name <- "Simone"
isAuthor <- true
```

There is no difference between the two directions, except for readability.
Sometimes it's just better to use one instead of the other

```ruby
"hello world" -> _out     # Printing
counter +<- 1             # Increasing counter by one
acceleration ->+ velocity # Increasing velocity by "acceleration"
```

## Standard destinations

| Destination     | Symbol |
| --------------- | ------ |
| Standard output | `_out` |
| Standard error  | `_err` |

### Standard output

Print to standard output

```ruby
"Hello world" -> _out

"I'm going to print the lorem ipsum" -> _out

"{
Qui odit molestias commodi omnis magni sunt. Et et et dolorem mollitia eum
repellendus fuga qui. Numquam sint numquam sed delectus. Necessitatibus
pariatur voluptatem ad ut eos in eos quo. Cupiditate et ut fuga. Aut enim aut
amet non.

Pariatur nam nobis placeat. Consequuntur laborum consequatur accusantium totam
occaecati possimus illo repellat. In fuga earum ea modi ut perspiciatis iusto.
Iste voluptate qui at. Eos eaque cumque quisquam non nemo tenetur quo fugit.
}" -> _out
```

The redirect operator (`->`) will automatically append a new line; if you don't
want that, you can use the "append redirector" operator (`->+`)

```ruby
"Hello " ->+ _out
"world" -> _out
# Hello world\n
```

### Standard error

Print to standard error

```ruby
"Some error happened" -> _err

"I'm going to print some details:" -> _err

"{
This program has crashed
because you tried to perform a
division by zero.
}" -> _err
```

## Standard content

| Destination     | Symbol |
| --------------- | ------ |
| Standard input  | `_in`  |

Reading from standard content is a blocking operation that will read from stdin.<br>
Can be used to read input from the user

```ruby
"Insert your username: " ->+ _out
_in -> username Text
"Hello $username" -> _out
```

# Variables

A variable is identified by a unique name, and it is of a specific type

## Variable naming rules

The general rules for naming variables are:
  - Names must be unique
  - Names can contain letters, digits and underscores
  - Names cannot contain whitespace
  - Names are case-sensitive ("myVar" and "myvar" are different variables)
  - Type (primitive and struct) names cannot be used
  - Reserved keywords (e.g. `if`, `else`, `do`) cannot be used

By convention, variable identifiers are written in camelCase

## Declaration

To declare a variable, you have to specify a name and a type

```
<name> <Type>
```

and you can optionally override its default value.<br>
See [Default value](#default-value)

```
<name> <Type> default <default value>
```

### Type inference

Variables can also be declared using the `var` keyword; in this case, the type
can be omitted as it can be inferred from the right hand side

```ruby
var someInteger <- 69
var someText <- "hello"
var someListOfReal <- [6.9, 4.2]
```

#### @candidate Alternative syntax

```ruby
x Int := 69
x := 69
```

## @candidate(requires:label_separator) Type prefix

`::` for function, `//` for modules, maybe `~` for types?

```ruby
someVar ~SomeType
```

it could be useful for naive generics

```ruby
someType Type
someGenericValue ~someType
```

Other possibilities:

```ruby
foo \Foo
foo\ Foo
foo \ Foo
foo\Foo

foo \\Foo
foo\\ Foo
foo \\ Foo
foo\\Foo

foo :Foo
foo: Foo
foo : Foo
foo:Foo

foo $Foo
foo$ Foo
foo $ Foo
foo$Foo

foo //Foo
foo//Foo
foo// Foo

foo ?Foo
foo?Foo
foo? Foo

foo ~Foo
foo~Foo
foo~ Foo
```

## Scopes and variables lifetime

<!-- TODO: clarify passing as by reference of by value (e.g. a list to a function) -->

Once you declare a variable, its **lifetime** (the time in which you can read
or write from/to the variable) is bound to the **scope** in which it has been
defined.<br>
You can access variables (and any other definition) in the current or any
parent scope

```ruby
# global scope
"hello world" -> aVariable Text
aVariable -> _out
if true do {
	# "true" scope
	aVariable -> _out
	69 -> anotherVariable Int
	anotherVariable -> _out
} else {
	# "false" scope
	aVariable -> _out
	anotherVariable -> _out
	# ERROR: anotherVariable not defined
}
```

You usually enter a new scope when you encounter a "code block" (curly braces)
and you exit when it ends

```ruby
# global scope

if true do {
	# new scope
} else {
	# new scope
}

if someVariable {
	= 69 do {
		# new scope
	}

	= 420 do {
		# new scope
	}
}

repeat {
	# new scope
}

for i in 0..10 do {
	# new scope
}

someFunction() {
	# new scope
}
```

<!-- TODO: mention variable shadowing -->

# Constants

Constants are read-only; its value is defined at declaration and cannot change.

## Syntax

```
const <CONSTANT_NAME> <Type> <- <value>
```

Constants identifiers must start with a letter and can contain digits and
underscores.

By convention constant identifiers are written in SCREAMING_CASE.

```ruby
const LIGHT_SPEED Natural <- 299792458n
const EARTH_GRAVITY Real <- 9.81
const FUN_LANGUAGE Text <- "Giovi"
const RED Color <- <255 0 0>
const NAME_LIST [Text] <- ["Simone" "Alessio" "Giada" "Francesca"]
```

The type can be omitted as it will be inferred from the assigned value

```ruby
const PI <- 3.1415926535
```

> @candidate mention shallow vs deep immutability
> 
> ```ruby
> const LIST <- [1 2 3]
> LIST <- [69 420] # shallow immutability
> LIST.0 <- 69 # deep immutability
> 
> const FOO <- <bar:"hello", baz:69>
> FOO <- <"world" 420> # shallow immutability
> FOO.bar <- "world" # deep immutability
> ```

# Control structure

## if

```
# Curly braces around condition are optional
if <condition> do {
	<true body>
}

if <condition> do {
	<true body>
} else {
	<false body>
}
```

```ruby
x Int <- 1
y Int <- 69

if x > y do {
	# x is greater than y
} else {
	# y is greater or equal to x
}

if x > y & x > 10 do {
	# x is greater than y AND greater than 10
}
```

Curly braces are used to optionally wrap conditions. The followings will evaluate the same conditions...

```ruby
if x < 0 & x > 10 do {}
if {x < 0 & x > 10} do {}
if {x < 0} & {x > 10} do {}
if {{x < 0} & {x > 10}} do {}
```

... but these will be different

```ruby
if true & true | false do {}
if true & {true | false} do {}
```

### if-chain

Very often you'll have to make multiple if statements

```ruby
name Text
if name = "Simone" do {
	"hey it's Simone!" -> _out
} else if name = "Mario" do {
	"heyo Mario" -> _out
	"where is Luigi?" -> _out
} else if name = "Luigi" do {
	"heyo green Mario!" -> _out
} else {
	"greetings $name" -> _out
}
```

The if statement allows you to do this in a more concise way with a single
statement

```
if {
	<condition> do {}
	<condition2> do {}
	<conditionN> do {}
} else {
	<else body>
}
```

```ruby
if {

	name = "Simone" do "hey it's Simone!" -> _out

	name = "Mario" do {
		"heyo Mario" -> _out
		"where is Luigi?" -> _out
	}

	name = "Luigi" do -> "heyo green Mario!" -> _out

} else {
	"greetings $name" -> _out
}
```

Exhaustiveness is not enforced, so be mindful of the branch order; since they're
evaluated in the same order as they're declared, some branch may become
unreachable if it's dominated by a previous one

```ruby
someNumber Int <- 69
if {
	someNumber < 50 do {}

	# WARN: unreachable branch
	someNumber = 69 do {}
}
```


#### if-chain with subject

It's very likely that all conditions are done on the same value.

The if statement can be further simplified by omitting the subject from the
left hand side of the conditions

```
if <subject> {
	<condition> do {}
	<condition2> do {}
	<conditionN> do {}
} else {
	<else body>
}
```

Example:

```ruby
name Text
if name {

	= "Simone" do "hey it's Simone!" -> _out

	= "Mario" do {
		"heyo Mario" -> _out
		"where is Luigi?" -> _out
	}

	= "Luigi" do -> "heyo green Mario!" -> _out

} else {
	"greetings $name" -> _out
}
```

You can also use common boolean operators to check for multiple conditions.<br>
(Line breaks and whitespaces don't matter)

```ruby
number Int
if number {

	# if equal to 69 or 420
	= 69
	| = 420
	do "Nice!" -> _out

	# if greater than 100 and less than 999
	> 100
	& < 999
	do "big boi" -> _out

}
```

Textual boolean operators are allowed

```ruby
number Int
if number {

	= 69 or = 420 do "Nice!" -> _out

	> 100 and < 999 do "big boi" -> _out

}
```

You can also "guard" a branch with a boolean expression.

```ruby
list [Int] <- [ 1 2 3 4 ]

if list {

	# if contains 69 but only when elements count is less than 100
	=~ 69 when list._count < 100 do {}

	# if contains 69 but only when someFunction() returns 420
	=~ 69 when someFunction() = 420 do {}

	# if contains 69
	=~ 69 do {}

}
```

Let's see some more complex examples of the if statement

```ruby
list [Int] <- [ 1 2 3 4 ]

if list {

	# if equal to numbers' default (empty list)
	= default do {}

	# if equal to [1 2 3]
	= [1 2 3] do {}

	# if equal to [1 2 3 4]
	# or equal to [4 5 6 7]
	= [1 2 3 4]
	| = [4 5 6 7]
	do {}

	# if equal to [1 2 3 4]
	# or if contains 69
	# or if contains 420
	# but only when someOtherVariable = 69
	= [1 2 3 4]
	| =~ 69
	| =~ 420
	when someOtherVariable = 69
	do {}

	# if equal to [1 2 3 4]
	# or if contains 69
	# or if contains 420
	= [1 2 3 4]
	| =~ 69
	| =~ 420
	do {}

	# if equal to [1 2 3 4] or if contains both 69 and 420
	= [1 2 3 4] or { =~ 69 and =~ 420 } do {}

	# if contains 69 and contains either 6 or 9
	=~ 69 and { =~ 6 or =~ 9} do {}

}
```

# Loops

A loop is block of code that will be repeated (looped)

## Loop control

### break

The break keyword will break the loop

### skip

The skip keyword will skip the current iteration, and continue with the next

## repeat keyword

```
repeat {
	<body> # the body will be repeated for an undefined amount of time
}

repeat if <condition> {
	<body>  # the body will be repeated if the condition is true
}
```

A do-while loop can be achieved like so

```
repeat {
	<body>  # body will be executed once and repeated if the condition is false
	if <condition> do break
}
```

## for loop

In its simplest form, the for loop is used to iterate over lists, maps or
ranges

```ruby
for i in 0..10 do somethingWith(i)
for number in [1 2 3 4] do somethingWith(number)
for key in ["Simone"=>69 "Luca"=>420 "Paolo"=>10] do somethingWith(key)
```

The for statement is like an usual for-each loop, but on steroids; the iterator
is actually a ["pattern"](#patterns).

For each iteration, the for loop can deconstruct complex data types, like maps,
product types (or any combination of them) based on the pattern.

```ruby
for _ in 0..9 do something() # do something 10 times

for [i] in [0 1 2 3] do somethingWith(i)

for [key => value] in ["Simone"=>69 "Luca"=>420 "Paolo"=>10] do {
	somethingWith(key, value)
}

for <r, g, b> in [<0 255 0> <55 0 255> <255 255 255>] do {
	"The color is made of $r $g $b" -> _out
}
```

The for loop supports nested patterns

```ruby
identityMatrix [[Real]] <- [
	[1 0 0]
	[0 1 0]
	[0 0 1]
]
for [[i]] in identityMatrix do somethingWith(i)
```

**NOTE**: Nesting iterator patterns effectively means nesting iterations.

For example `for [[[i]]] in some3DMatrix do` would be equivalent of writing
three nested for loops


Read more about [patterns](#patterns)

## @candidate Iteration counters

It is often needed to keep the count of iterations, which you could achieve by
manually incrementing a variable.

Giovi however offers an automatic counter, which will start at 0 and increment
at each iteration of the loop.

```ruby
for name @ index in ["Simone" "Mario" "Luigi"] do {
	"The name $name is at index @index" -> _out
}

for _ @ index in ["Simone" "Mario" "Luigi"] do {
	index -> _out
}
```

The power of automatic counters is that they also work in nested patterns. A
counter an be specified for each pattern.

```ruby
for [[column @ columnCounter] @ rowCounter] in matrix do {
	"$column is at coordinate $rowCounter : $columnCounter" -> _out
}
```

NOTE: nested counters reset when the iteration is done

# Patterns

A pattern is a special language construct that describe a structure of data.

A pattern is used in redirections (assignments) and for loops to perform the
"deconstruction" of a value into the structure that the pattern describes.

```ruby
getPerson() -> <name, age, favoriteColor <r, g, b>>
"$name is $age years old and his favorite color is <$r $g $b>" -> _out
```

There are five kinds of pattern that allow you to deconstruct any type of data:

- Terminal patterns
  - **Placeholder pattern**: `_`
  - **Unary pattern**: `someIdentifier`
- Product patterns:
  - **Positional**: `<a, b, c>`
  - **Named**: `<x:a, y:b, z:c>`
- Iterator patterns:
  - **List pattern**: `[someIdentifier]`
  - **Map pattern**: `[key => value]`

A value can be deconstructed with a pattern only when the pattern is "equal or
narrower" than the value; the rules are similar to types widening rules.

For example a record `<name:"simone", age:26, favoriteColor:<255,0,0>>` could
be deconstructed as such

```ruby
<name,age> <- <name:"simone", age:26, favoriteColor:<255,0,0>>
```

## Nesting patterns

Non-terminal patterns can have other patterns nested.

An extreme example: a value of type `[Text=>[tuple<Int,Int,Int>]]` (map with
`Text` keys and a list of tuples as value) could be iterated with a pattern
`[colorName=>[<r,_,b>]]` is a map pattern with a unary pattern as key and a list
pattern as value which itself has a positional product pattern nested, where
the second field pattern is a placeholder

### Limitations

- Product patterns can only have terminal patterns (placeholder, unary) or
other product patterns nested
- In map patterns, the pattern for the key can only be a terminal or a product
pattern; the pattern for the value can be of any kind (other iterator patterns
as well)

## Terminal patterns

A terminal pattern is called as such because it cannot have nested patterns,
therefore it is not deconstructed further.

### Placeholder pattern

The simplest kind of pattern is the placeholder pattern (denoted by an
underscore `_`).

It basically acts as a sinkhole; redirecting to it does nothing. It can be
useful to explicitly discard a function return value, or when nested in other
patterns.

```ruby
foo() => Int { => 69 }
foo() -> _
```

### Unary pattern

The most common pattern is the "unary pattern" (a single identifier), where the
whole value is assigned to the destination

```ruby
foo() -> someVariable
```

A unary pattern can also have a type; in that case, upon deconstruction, the
value is also widened to the specified type

```ruby
69 -> someRealNumber Real
```

If this feels familiar, it's because variable declarations and redirections
are patterns in disguise!

## Product pattern

A product pattern describes the data structure of a product type, hence it is
meant to be used with product values (tuples, records, structs).

Given the following:

```ruby
struct Color<r Int, g Int, b Int>
struct Person<name Text, age Int, favoriteColor Color>
simon Person.<"Simone", 26, <255, 0, 0>>
```

You could use this pattern:

```ruby
simon -> <name, age, favoriteColor>
"$name is $age years old and he likes $favoriteColor" -> _out
# NOTE: you're effectively declaring variables, and as such, it follows the
# same rules of a normal variable declaration
```

In the previous example, `name`, `age` and `favoriteColor` are actually "unary
patterns"; patterns (of different type as well) can be nested.

```ruby
simon -> <name, _, favoriteColor<r, g, b>>
"$name likes <$r $g $b>" -> _out
```

It is often needed to deconstruct a value and at the same time access the
"whole" value. A pattern for the "whole" value can be used

```ruby
findSomePerson() -> simon<name, _, favoriteColor<r, g, b>>
"$name likes <$r $g $b>" -> _out
simon.greet()
```

Product patterns can be used to "emulate" multiple return values from a
function (even though you're technically still returning a single value)

```ruby
getPoint() => <Int, Int> {
	=> <69, 420>
}
getPoint() -> <x, y>
```

Since unary patterns can also specify the type, you could also do this

```ruby
getPoint() -> <x Real, y Real>
```

Like mentioned above, the patterns follow the same rules of types
compatibility. In order to be able to deconstruct all product values, you are
given the choice of two deconstruction approaches: positional and named.

### Positional

With a positional product pattern, the fields of a product value are
deconstructed in the same order they're defined in the pattern.

The positional product pattern can be used to deconstruct all product types.

```ruby
simon Person.<name:"Simone", age:26, favoriteColor:<255, 0, 0>>
simon -> <arg1, arg2, arg3>
# arg1 is the name
# arg2 is the age
# arg3 is the favoriteColor
```

A narrower pattern can be used

```ruby
simon -> <arg1, arg2>
# arg1 is the name
# arg2 is the age
# favoriteColor is ignored
```

Although, it's good practice to be explicit when discarding fields using the
placeholder pattern

```ruby
simon -> <arg1, arg2, _>
```

The placeholder pattern can also be used for "skipping" a field

```ruby
simon -> <arg1, _, arg3>
# arg1 is the name
# age is ignored
# arg3 is the favoriteColor
```

The positional product pattern can be used with all product types (tuples,
records, structs)

### Named

With the named approach you're deconstructing the value based on the field's
names (the order won't matter), therefore the pattern labels must be the same
of the field's names.

Obviously, named product patterns can only be used with product types with
named fields (i.e. records, structs)

```ruby
simon Person.<name:"Simone", age:26, favoriteColor:<255, 0, 0>>
simon -> <name:arg1, favoriteColor:arg2, age:arg3>
"$arg1 is $arg3 years old and he likes $arg2" -> _out
# NOTE: how arg2 and arg3 are swapped
```

Like for the positional approach, the pattern can be narrower...

```ruby
simon -> <name:arg1, favoriteColor:arg2>
"$arg1 likes $arg2" -> _out
```

...and can be nested

```ruby
simon -> <name:arg1, age:_, favoriteColor:<r, g, b>>
"$arg1 likes <$r, $g, $b>" -> _out
# age is explicitly ignored
```

Most of the time, you want the pattern names and field names to be the same;
the names in the pattern can be omitted

```ruby
simon -> <_:name, _:favoriteColor>
```

## Iterator patterns

Iterator patters can only be used in a for loop statement (hence the name). For
each iteration of the loop, the iterated value is deconstructed into the
specified pattern.

### List pattern

The list pattern is used to iterate over a list; it's basically a unary
pattern, but allows nested patterns.

```ruby
# iterate elements of a list
for [i] in [0 1 2 3] do somethingWith(i)

# iterate elements of a nested list
identityMatrix [[Real]] <- [
	[1 0 0]
	[0 1 0]
	[0 0 1]
]
for [[i]] in identityMatrix do somethingWith(i)
```

Since it is very common to iterate the elements of a list, the brackets can be
omitted for non-nested patterns

```ruby
for i in [0 1 2 3] do somethingWith(i)
```

### Map pattern

The map pattern is used to iterate over maps; it's a pair of two patterns, one
for the key and one for the value respectively.

```ruby
# iterate over a map
for [key => value] in ["Simone"=>69 "Luca"=>420 "Paolo"=>10] do {
	somethingWith(key, value)
}

# iterate over a nested map
graph [Text => [Text => Int]] <- [
	"a" => ["b"=>5 "e"=>3]
	"b" => ["a"=>5 "c"=>1 "d"=>9 "f"=>2]
	"c" => ["b"=>1 "e"=>6]
	"d" => ["b"=>9 "e"=>7]
	"e" => ["a"=>3 "c"=>6 "d"=>7 "f"=>8]
	"f" => ["b"=>2 "e"=>8]
]

for nodeA => [nodeB => edgeCost] in graph do {
	"$nodeA ---$edgeCost---> $nodeB" -> _out
}
```

Like for the list pattern, the brackets can be omitted for non-nested patterns

```ruby
for key => value in ["Simone"=>69 "Luca"=>420 "Paolo"=>10] do {
	somethingWith(key, value)
}
```

# Functions

Functions are code blocks that can be re-invoked at a later time.

```
<function name>(<param name> <Param type> <default value>, <other params>) => <Return type> {
	<body>
	=> <return value>
}
```

Functions names must start with a letter and can contain letters, digits and
underscores.

By convention, they're written in camelCase

```ruby
printHelloWorld() {
	"Hello World" -> _out
}

greetPerson(name Text, surname Text) {
	"Greetings $name, $surname" -> _out
}

getFunLanguage() => Text {
	=> "Giovi"
}

sum(x Int, y Int) => Int {
	=> x + y
}

division(x Real, y Real) => Real {
	=> x / y
}
```

```ruby
printHelloWorld()
greetPerson()
sum(2, 2) -> sumResult Int
division(10, 3) -> divisionResult Real
```

To return a value, you can alternatively use the return keyword

```ruby
intToBool(i Int) => Bool {
	return i > 0
}
```

When invoking a function, you can use named parameters; the order won't matter

```ruby
greet(name Text, age Natural) {
	"My name is $name" -> _out
	"My age is $age" -> _out
}

# positional parameters
greet("Simone", 22)

# named parameters
greet(name:"Simone", age:22)
greet(age:22, name:"Simone")
```

Function parameters can also have default values.<br>
We'll refer to them as "optional parameters", while we'll call "required
parameters" those which do not have a default value.

```ruby
count(num Natural default 10) { }
# if num is not specified when calling the
# function, num will be 10

count()
count(69)

greet(name Text default _ ) { }
# if name is not specified when calling the function
# its type default value will be used
# it's equivalent of writing "name Text default Text.default"

greet()
greet("Simone")
```

Required parameters have to be specified.<br>
It's possible to mix optional and required parameters in the signature

```ruby
processPizzaOrder(
  kind Text default "Margherita",
  tableNumber Int,
  withPineapple Bool default false,
  ) {
  	if withPineapple do return
	makePizza(kind) -> pizza Pizza
	serve(pizza, tableNumber)
}
```

but when invoking the function with positional parameters, only terminal
optional parameters can be omitted.<br>
Using the placeholder symbol `_` (underscore) will pass the default value of
parameter type, or eventually the default parameter value if specified

```ruby
processPizzaOrder("Diavola", 69) # "Diavola" to table 69
processPizzaOrder(_, 69) # "Margherita" to table 69
processPizzaOrder(_, _) # "Margherita" to table 0
processPizzaOrder(_, 69, true) # "Margherita" with pineapple to table 69
processPizzaOrder(69) # ERROR: expecting pizza kind, but got 69
```

When invoking the function with named parameters, all required parameters value
have to be specified.<br>
Also, as long as all required parameters have been specified, remaining
optional parameters can be omitted, even if they are not terminal

```ruby
processPizzaOrder(kind:"Diavola", tableNumber: 69)
processPizzaOrder(kind:_, tableNumber: 69)
processPizzaOrder(tableNumber: 69)
```

## Function invocation labels

When invoking a function, parameters names can specified. The name to be used
at invokation can optionally be changed by providing a label

```giovi
someFunction(
	label1: arg1 Int,
	label2: arg2 Int,
	label3: arg3 Int,
) {
	arg1 + arg2 + arg3 -> _out
}

someFunction(
	label1: 1,
	label2: 2,
	label3: 3,
)
```

Why? Sometimes you have to decide whether to name a parameter to either favor
readability in the function body...

```ruby
processPizzaOrder(
	kind Text,
	tableNumber Int,
	hasPineapple Bool,
) {
	if hasPineapple do return
	makePizza(kind) -> pizza Pizza
	serve(pizza, tableNumber)
}

processPizzaOrder(
	kind: "Diavola",
	tableNumber: 69,
	hasPineapple: false
)
```

... or at invocation

```ruby
processPizzaOrder(
	ofKind Text
	atTableNumber Int,
	withPineapple Bool,
) {
	if withPineapple do return
	makePizza(ofKind) -> pizza Pizza
	serve(pizza, atTableNumber)
}

processPizzaOrder(
	ofKind: "Diavola",
	atTableNumber: 69,
	withPineapple: false
)
```

Using invokation labels may improve readability, so that a nicer signature is
exposed at invocation, while still being readable in the implementation body

```ruby
processPizzaOrder(
	ofKind: kind Text,
	atTable: tableNumber Int,
	withPineapple: hasPineapple Bool,
) {
	if hasPineapple do return
	makePizza(kind) -> pizza Pizza
	serve(pizza, tableNumber)
}

processPizzaOrder(
	ofKind: "Diavola",
	atTable: 69,
	withPineapple: false
)
```

## @candidate Overloading

Function overloading is possible, as long as all required parameters are
different (different name and different type)

```ruby
makePizza(kind Text) { }
makePizza(kind Text, withPineapple Bool) { }
makePizza(ingredients [Text]) { }

# ERROR makePizza(kind Text) already defined
makePizza(kind Text, withPineapple Bool default false) { }
```

## @candidate Statement functions

Functions can have a single statement instead of a body; in case the function
returns a value, its return type can be omitted as it will be inferred

```ruby
getName() => "Simone"
sum(x Int, y Int) => x + y
isEven(x Int) => x % 2 = 0
greet(name Text) name -> _out
```

## Functions as first-class citizens

Functions are first-class citizens. This means they behave like any other
value: they have a type, can be assigned to variables, can be passed as
arguments to other functions and returned, etcetera.

```ruby
calculator ::(lhs Int, rhs Int) => Int

calculator <- giovi.util.Math::sum
calculator(10, 59) -> _out # 69

calculator <- ::{ => lhs * rhs }
calculator(10, 59) -> _out # 590
```

See [function type](#function-type).

# Data types

## Primitive Types

| Type name | Possible values                  | Default value |
| --------- | -------------------------------- | ------------- |
| Natural   | 0 .. +2,147,483,647              | 0             |
| Int       | -2,147,483,648 .. +2,147,483,647 | 0             |
| Real      | up to 16 decimal digits          | 0.0           |
| Bool      | false / true                     | false         |
| Text      |                                  | (empty text)  |

### Numbers

Numbers type (i.e. Natural, Int, Real) can be defined in more advanced ways.<br>
You can add a type suffix

```ruby
0n # Natural
0i # Int
0r # Real
```

You can specify in which base they're represented

```ruby
0b01000101 # Base 2 (binary)
0o105      # Base 8 (octal)
0x10F2C    # Base 16 (hexadecimal)
```

You can use underscores to separate digits groups for readability

```ruby
1_000_000_000 # a billion
0b1000_0110_0010_1100
```

You can use the exponent notation

```ruby
1e+8 # 1 * 10^8
1e-8 # 1 * 10^-8
```

### Text type

#### Operators

| Operation                      | Symbol | Example                      | Output                       |
| ------------------------------ | ------ | --------------------------   | --------------------------   |
| Concatenation                  | `+`    | `"hello" + " " + "world"`    | `"hello world"`              |
| Intersection                   | `-`    | `"hello world" - "o"`        | `"hell wrld"`                |
| Split                          | `/`    | `"hello:world" / ":"`        | `["hello" "world"]`          |
| Repeat                         | `^`    | `"o" ^ 4`                    | `"oooo"`                     |
| Append to variable             | `->+`  | `"hello world" ->+ someText` | `"$someText hello world"`    |
| Remove substring from variable | `->-`  | `"substring" ->- someText`   | `someText without substring` |
| Contains                       | `=~`   | `"hello world" =~ "lo worl"` | `true`                       |
| Is contained                   | `~=`   | `"lo worl" ~= "hello world"` | `true`                       |

#### Text Access

| key      | output                     |
|----------|----------------------------|
| Int      | char at that index         |
| Range    | substring                  |
| `_count` | length of the text         |
| `_chars` | List of chars (Text)       |
| `_range` | Range from 0 to length - 1 |

```ruby
"hello world" -> text Text
text.0 -> _out   # "h"
text.1 -> _out   # "e"

# Negative indexes can be used to access last characters
text.{-1} -> _out  # "d" last character
text.{-2} -> _out  # "l" second-last character
text.{-3} -> _out  # "r" third-last character
text.{-11} -> _out # "h" 11 from last character

# A range can be used to access substring (indexes are inclusive)
text.{1..6} -> _out     # "ello w" from 1 to 6
text.{0..10..2} -> _out # "hlowrd" from 0 to 10 every 2
text.{10..0} -> _out    # "dlrow olleh" from 10 to 0
text.{text._count - 1 .. 0} -> _out  # "dlrow olleh" from text length - 1  to 0

text._count -> _out # 11 (length)
text._range -> _out # 0..10 (range)
text._chars -> _out # [ "h" "e" "l" "l" "o" " " "w" "o" "r" "l" "d" ]
```

#### Text block

Text blocks can span over multiple lines, without having to worry about
escaping quotes or other characters.<br>

```
"{
<text>
}"
```

```ruby
loremIpsum Text <- "{
	Aut quod excepturi officia tempore.
	  Quia non molestiae non aut.
		Sit quos saepe exercitationem dolor voluptatem.
	  Et culpa voluptatem quos eligendi.
	}"
```

White spaces (spaces, newlines, tabs) will be kept, unless they're "incidental".
Incidental white spaces are those needed for code indentation. <br>
The amount of "incidental" whitespaces is defined by the line that has less of
them.<br>
Only one type of white space can be used; in case of mixed types, it will be
used the type of the first incidental whitespace of the first line (excluding
the line with the opening text block tag).<br>
So be consistent with formatting to avoid ambiguities and undesired side
effects.

```ruby
aFunction() {
    if true do {
        html Text <- "{
            <html>
                <head></head>
                <body>
                    <p>Hello world</p>
                <body>
            </html>
            }"
#^^^^^^^^^^^
# these are "incidental" whitespaces
# and won't be counted
    }
}
```

Even though it's possible to open and close a text block on the same line, it's
recommended to immediately go on a new line after the opening text block tag,
followed by a 1-level deep indent; this is to avoid any possible ambiguities.

```ruby
t Text
t <- "{this is "fine" but...}"
t <- "{
	...this is preferred
	}"
```

A new line will be automatically be appended at the last line. If you don't
want that, put the closing tag on the previous line

```ruby
t Text <- "{
	hello world}"
```

#### Text interpolation

Double quotes will interpolate variables and expressions (dollar sign will need
escaping)<br>
Single quotes will not.

```
$<identifier>
${<expression>}
```

```ruby
name Text <- "Simone"
surname Text <- "Vicinanza"

fullName Text
fullName <- "$name $surname"   # Simone Vicinanza
fullName <- '$name $surname'   # $name $surname
fullName <- "$name \$surname"  # Simone $surname
```

If you need to have something immediately after the variable, without a space,
you can wrap the variable name in curly braces

```ruby
name Text <- "Mario"
surname Text <- "Rossi"
fullName Text <- "${name}_${surname}"

# Writing this would have been an error
fullName Text <- "$name_$surname"
          # ERROR ^^^^^ the name_ variable doesn't exists
          # (the underscore is a valid character for a variable name)
```

Text can also interpolate expressions

```ruby
x Int <- 59
y Int <- 10
"Sum is ${x + y}" -> _out
# Sum is 69

getName() => Text { => "simonvic" }

helloWorld Text <- "{
	Hello world
	I am ${getName()}
	}"
# Hello world
# I am simonvic
```

If you don't want variables/code to be interpolated, use single quotes (`'`)

```ruby
'{
Hello,
I have 69 $USD in my wallet
}'
```

#### Escapes

Certain characters can be escaped with `\\` (backslash)

```ruby
"Backslash: (\\)" -> _out
"Space: (\s)" -> _out
"New line: (\n)" -> _out
"Tab: (\t)" -> _out
"Formfeed: (\f)" -> _out
"Backspace: (\b)" -> _out
"Return: (\r)" -> _out
"Dollar \$sign" -> _out
"Braces \{\}" -> _out
```

##### Unicode escapes

Text can also contain Unicode escapes, which will be interpolated with the
character at the specified codepoint.

```ruby
"\u{0068}\u{0065}\u{006c}\u{006c}\u{006f}\u{0020}\u{0077}\u{006f}\u{0072}\u{006c}\u{0064}" -> _out
# hello world
```

It's possible to represent Unicode codepoints outside the basic multilingual plane without having to use surrogate code
points.

```ruby
"\u{1F4A9}" -> _out # 💩
"\u{D83D}\u{DCA9}" -> _out # 💩
```

#### @candidate Text types

```ruby
Raw."hello how are you?"
Sql."{
	SELECT * 
	FROM table
		FILTER BY name
	}"
Sql."SELECT * FROM table"

Json."{{"field": "value"}}"
Json."{
	{
		"field": "value",
		"field2": "value2"
	}
	}"

Xml."<test attr='true'>yeah</test>"
Xml."{
	<test attr="true">
		yeah
	</test>
	}"

fetchData(query Text.Sql) => Text.Json {}
```

##### @candidate Custom text type processors

```ruby
Text + Yaml (
	format() => Text {}
	isValid() => Bool {}
)
Yaml."{
	something:
	  - awfawf
	  - awfaw
	}"
```

## Collection types

### List

A list is a collection of homogeneous values indexed by an integer value.

The indexes are 0-based

#### Operators

| Operation     | Symbol  | Example             | Output        |
| ------------- | ------- | ------------------- | ------------- |
| Concatenation | `+`     | `[1 2 3] + [4 5]`   | `[1 2 3 4 5]` |
| Intersection  | `-`     | `[1 2 3 2] - [2 4]` | `[1 3]`       |

> @candidate
> 
> | Operation     | Symbol  | Example                 | Output            |
> | ------------- | ------- | ----------------------- | ----------------- |
> | Split         | `/`     | `[1 1 0 0 1 1] / [1 0]` | `[[1 1] [1 1]]`   |
> |               |         | `[1 1 1 0 1 1] / 0`     | `[[1 1 1] [1 1]]` |
> | Concatenation | `+`     | `[1 2 3 4] + 5`         | `[1 2 3 4 5]`     |
> | Intersection  | `-`     | `[1 2 3 2] - 2`         | `[1 3]`           |

<!-- TODO: what about a function!!!
	list / ::(value) => value%2=0
	Or maybe just add it as method
	list.split(::(value) => value % 2 = 0)
-->

##### Relational

| Operation    | Symbol | Example             |
| ------------ | ------ | ------------------- |
| Equal        | `=`    | `[1 2 3] = [1 2 3]` |
| Contains     | `=~`   | `list =~ 2`         |
|              |        | `list =~ [1 2]`     |
| Is contained | `~=`   | `2 ~= list`         |
|              |        | `[1 2] ~= list`     |

#### Syntax

```
<identifier> [<ElementType>]
```

```ruby
listOfNames [Text]

["Simone" "Giada"] -> listOfNames

# Add "Francesca"
"Francesca" ->+ listOfNames

# Add "Alessio" and "Luca"
["Alessio" "Luca"] ->+ listOfNames

# Remove "Giada"
"Giada" ->- listOfNames
```

List entries can be optionally separated by a comma (trailing comma is allowed)

```ruby
[1, 2, 3, 4,]
```

Default value can be used

```ruby
default -> someList # set someList to its default value
[default] ->+ someList # add default entry to someList
```

#### List Initialization shorthand

It is possible to initialize a list with a defined amount of values.<br>
The amount has to be a Natural number or an expression evaluating to it.

```
<identifier> [ <Type> ** <number> ]
<identifier> [ <Type> ** <expression> ]
```

```ruby
x [Int ** 5] # [0 0 0 0 0]

size Int <- 3
y [Bool ** size] # [false false false]
```

##### @candidate Fixed size lists

```ruby
x [Int ^ 3] # x has always 3 elements
```

#### List Access

| key      | output                     |
|----------|----------------------------|
| Int      | element at that index      |
| Range    | "slice" of list            |
| `_count` | elements count             |
| `_range` | Range from 0 to length - 1 |

```ruby
letters [Text] <- ["a" "b" "c" "d" "e" "f" "g" "h" "i" "j"]

letters.0 -> _out  # "a"

# Negative indexes can be used to access last elements
letters.{-1} -> _out  # "d" last character
letters.{-2} -> _out  # "l" second-last character
letters.{-3} -> _out  # "r" third-last character
letters.{-11} -> _out # "h" 11 from last character

# A range can be used to access a slice (indexes are inclusive)
letters.{2..5} -> _out     # ["c" "d" "e" "f"]
letters.{0..10..2} -> _out # ["a" "c" "e" "g" "i"]
letters.{10..0} -> _out    # ["j" "i" "h" "g" "f" "e" "d" "e" "c" "b" "a"] aka the drunk test :)
letters.{letters._count - 1..0} # ["j" "i" "h" "g" "f" "e" "d" "e" "c" "b" "a"] aka the drunk test :)

letters._count -> _out # 10 (elements count)
letters._range -> _out # 0..9 (range) useful when you need to iterate a list with indexes
```

> @candidate Out-of-bound access will not throw an error, but rather return a
> default entry value.
> 
> ```ruby
> numbers [Int] <- [1 2 3]
> numbers.69 -> _out
> # will print 0 (Int default)
> ```
> 
> Note that it does not mean a value is automatically added.
> 
> ```ruby
> numbers [Int] <- [1 2 3]
> numbers.69 -> _out
> numbers._count -> _out
> # will print 3 (entries count)
> ```

##### Multidimensional list (matrix)

A multidimensional list (matrix) can be defined as follows

```ruby
# A list of list of real
identityMatrix [[Real]] <- [
	[1 0 0]
	[0 1 0]
	[0 0 1]
]
```

Values can be accessed as normal lists

`nameOfList.{row}.{column}`

```ruby
# Example of a Rubik cube multidimensional list
# for simplicity, we're storing color name instead of a Color struct
rubikCube [[[Text]]] <- [
	[
		[ "Red" "Red" "Red" ]
		[ "Red" "Red" "Red" ]
		[ "Red" "Red" "Red" ]
	]
	[
		[ "White" "White" "White" ]
		[ "White" "White" "White" ]
		[ "White" "White" "White" ]
	]
	[
		[ "Green" "Green" "Green" ]
		[ "Green" "Green" "Green" ]
		[ "Green" "Green" "Green" ]
	]
	[
		[ "Yellow" "Yellow" "Yellow" ]
		[ "Yellow" "Yellow" "Yellow" ]
		[ "Yellow" "Yellow" "Yellow" ]
	]
	[
		[ "Blue" "Blue" "Blue" ]
		[ "Blue" "Blue" "Blue" ]
		[ "Blue" "Blue" "Blue" ]
	]
	[
		[ "Orange" "Orange" "Orange" ]
		[ "Orange" "Orange" "Orange" ]
		[ "Orange" "Orange" "Orange" ]
	]
]

rubikCube.{2}.{1}.{1} -> _out   # will refer to the central tile of green face
```

#### @candidate Multidimensional lists access

```ruby
cube [[[Int]]]
cube.{1}.{2}.{3} -> _out
cube.{1, 2, 3} -> _out
```

### @candidate Set

A set is an unordered collection of homogeneous values that doesn't allow
duplicate elements.

```ruby
[()]
[( 1 2 3 4 )]

(||)
(| 1 2 3 4 |)

[||]
[| 1 2 3 4 |]
```

### Map

A map (aka associative list or dictionary) is a collection of homogeneous
key-value pairs.<br>
A key is unique, meaning that it can only appear in one key-value pair.<br>
A key and value pair may also be called a map entry.

#### Operators

| Operation           | Symbol  | Example                                  | Output                        |
| ------------------- | ------- | ---------------------------------------- | ----------------------------- |
| Merge/Put           | `+`     | `["a"=>1, "b"=>2] + ["b"=>69, "c"=>420]` | `["a"=>1, "b"=>69, "c"=>420]` |
| Intersection        | `-`     | `["a"=>1, "b"=>2] - ["b"=>2, "c"=>420]`  | `["a"=>1]`                    |

> @candidate
> 
> | Operation             | Symbol  | Example                                       | Output             |
> | --------------------- | ------- | --------------------------------------------- | ------------------ |
> | Intersection (keys)   | `-`     | `["a"=>1, "b"=>2, "c"=>3] - ["b"=>_, "c"=>_]` | `["a"=>1]`         |
> |                       |         | `["a"=>1, "b"=>2, "c"=>3] - "c"`              | `["a"=>1, "b"=>2]` |
> |                       |         | `["a"=>1, "b"=>2, "c"=>3] - ["b", "c"]`       | `["a"=>1]`         |
> | Intersection (values) | `-`     | `["a"=>1, "b"=>2, "c"=>3] - [_=>3]`           | `["a"=>1, "b"=>2]` |

##### Relational

| Operation      | Symbol | Example                                     |
| -------------- | ------ | ------------------------------------------- |
| Equal          | `=`    | `["a"=>1 "b"=>2] = ["a"=>1 "b"=>2]`         |
| Contains key   | `=~`   | `["a"=>1 "b"=>2] =~ "a"`                    |
| Contains pairs | `=~`   | `["a"=>1 "b"=>2 "c"=>3] =~ ["b"=>2 "c"=>_]` |
| Contains keys  | `=~`   | `["a"=>1 "b"=>2 "c"=>3] =~ ["b" "c"]`       |

#### Syntax

```
<identifier> [<KeyType> => <ElementType>]
```

```ruby
carCount [Text => Int]
[ "Audi" => 1 ] ->+ carCount  # Put new key "Audi" with value 1
[ "Audi" => 5 ] ->+ carCount  # Set "Audi" key value to 5

carCount +<- [ # Put key-value pairs
	"Mercedes" => 10
	"Audi" => 7
	"BMW" => 15
	"Ferrari" => 20
]

carCount.{"Ferrari"} <- 26   # Set "Ferrari" value to 26
```

To avoid ambuigity with the syntax of an empty list, an empty map can be
defined as follows:

```ruby
[=>] -> carCount
```

<!-- TODO: if immutability is considered
"Ferrari" => 26 -> carCount
should be used instead of
26 -> carCount."Ferrari"
-->

Map entries can optionally be separated by a comma (trailing comma is allowed)

```ruby
[
	"Mercedes" => 10,
	"Audi" => 7,
	"BMW" => 15,
	"Ferrari" => 20,
]
```

Default values can be used

```ruby
[ "Fiat" => default ] ->+ carCount
default -> carCount.{"Fiat"}
```

> @candidate Default entry value can be overridden (but not keys)
> 
> ```ruby
> carCount [Text => Int default 69]
> default -> carCount.{"Ferrari"}
> ```

#### Map Access

| key           | output                     |
|---------------|----------------------------|
| map key value | element mapped to that key |
| `_count`      | entries count              |
| `_keys`       | List of map keys           |
| `_values`     | List of map elements       |

```ruby
carCount [Text => Int] <- [
	"Mercedes" => 10
	"Audi" => 7
	"BMW" => 15
	"Ferrari" => 20
]

carCount."Audi"  # 7
carCount._count  # 4
carCount._keys   # ["Mercedes" "Audi" "BMW" "Ferrari"]
carCount._values # [10 7 15 20]
```

> @candidate A map maps all possible values of its domain, so accessing a
> "non-existing" key will not throw an error, but rather return a default value.
> 
> ```ruby
> carCount [Text => Int]
> carCount."UnkownModel" -> _out
> # will print 0
> ```
> 
> This does not mean the entry is automatically added; using the containment
> operator will still return false
> 
> ```ruby
> carCount [Text => Int]
> carCount."UnkownModel" -> _out
> carCount =~ "UnkownModel" -> _out # false
> ```

Examples

```ruby
bank [Text => Real] <- [
	"Simone" => 69.0
	"Alessio" => 15.50
	"Francesco" => 125.15
]

for name => money in bank do {
	"$name has $money € in his wallet" -> _out
}

"List of names: " -> _out
for name in bank._keys do {
	"- $name" -> _out
}

sum Real
for money in bank._values do {
	money ->+ sum
}
"The bank has a total of $sum €" -> _out
```

## Product types

TODO: mention projections

### Tuples

A Tuple is an ordered collection of heterogeneous values.

```ruby
# Tuple with a Text, Bool and Real fields
<"a" true 420.69> -> _out
```

#### Syntax

A tuple type can be defined by writing its signature (list of types) after the
`tuple` keyword

```ruby
someTuple tuple<Text, Bool, Real>

getSomeTuple() => tuple<Text, Bool, Real> {
	=> <"a", true, 6.9>
}
```

The default value of a field can be overridden

```ruby
someTuple tuple<Text default "foo", Real default 69>
someTuple -> _out # <"foo", 69>
```

##### Creation

The creation (or instantiation) of a tuple can be done by simply listing the
values in the angular parenthesis `< >`

```ruby
someTuple tuple<Text, Real>
someTuple <- <"foo" 69>
```

Optionally, it can be prefixed with the `tuple` keyword and a dot `.`

```ruby
someTuple <- tuple.<"foo" 69>
```

#### Tuple Access

| key      | output                                       |
|----------|----------------------------------------------|
| Int      | field value at the index                     |
| Range    | Subset tuple with fields within the range    |
| `_count` | fields count                                 |
| `_range` | Range 0 to fields count - 1                  |

#### @candidate Tuple fields override

```ruby
tuple.<> -> struct # assign all fields, default for non specified
tuple.<> ->+ struct # assign only to specified fields
```

### Records

A Record is an unordered collection of named (labeled) heterogeneous values.

Can be seen as a specialization of Tuples

```ruby
<
	field1: "a"
	field2: true
	field3: 420.69
> -> _out
```

#### Syntax

A record type can be defined by writing its signature (list of field) after the
`record` keyword

```ruby
someRecord record<field1 Text, field2 Bool, field3 Real>

getSomeRecord() => record<field1 Text, field2 Bool, field3 Real> {
	=> <field1:"a", field2:true, field3:6.9>
}
```

The default value of a field can be overridden

```ruby
someRecord record<field1 Text default "foo", field2 Real default 69>
someRecord -> _out # <field1:"foo", field2:69>
```

##### Creation

The creation (or instantiation) of a record can be done by simply listing the
labeled fields in the angular parenthesis `< >`

```ruby
someRecord record<field1 Text, field2 Real>
someRecord <- <field1:"foo", field2:6.9>
```

Optionally, it can be prefixed with the `record` keyword and a dot `.`

```ruby
someRecord <- record.<field1:"foo", field2:69>
```

#### Record Access

| key       | output                                       |
|-----------|----------------------------------------------|
| Int       | field value at the index                     |
| Range     | Subset record with fields within the range   |
| `_count`  | fields count                                 |
| `_range`  | Range 0 to fields count - 1                  |
| `_fields` | List of fields names                         |

### Struct

A Struct is a structured data type that you can define; more formally, an
unordered collection of named (labeled) heterogeneous fields, with a typename
associated to it.

Under the hood, Structs are just Records with a typename associated to it; they
do have some differences though (e.g. casting).

#### Syntax

```
{Typename} <
	{fields}
>
```

The typename must start with a letter and can contain letters, digits and
underscores.<br>
By convention, typenames are written in CamelCase

Primitive types cannot be used as name.

```ruby
Color <
	red Natural
	green Natural
	blue Natural
>

Car <
	model Text
	paint Color
>

Person <
	name Text
	surname Text
	age Natural
	favoriteColor Color
	favoriteCar Car
	ownedCar Car
>
```

##### Creation

The creation (or instantiation) of a struct can be done with the typename,
followed by a dot, followed by a tuple with the fields

```ruby
red Color <- Color.<255 0 0>
me Person <- Person.<
	"Simon"
	"Vic"
	22
	red
	Car.<"Ferrari" red>
	Car.<"Fiat600" Color.<0 0 255>>
>
```

For consistency with other product types, it can optionally be prefixed by the
`struct` keyword and a `dot`

```ruby
me Person <- struct.Person.<>
```

The same syntax of records can be also be used. (note that fields order doesn't
matter when using record syntax)

```ruby
me Person <- Person.<
	age: 22
	surname: "Vic"
	name: "Simon"
	favoriteColor: Color.<
		red: 255
		green: 69
		blue: 42
	>
	favoriteCar: Car.<
		model: "Ferrari"
		paint: red
	>
>
```

You can also specify a subset of the fields; unspecified fields will be
initialized with their default value.
Note that this is not possible when using the tuple syntax.

```ruby
me Person <- Person.<
	age: 23
	favoriteCar: Car.<
		model: "Ferrari"
	>
>
```

Creating a struct with a type but no fields, will create a default struct of
that type

```ruby
Color.<> -> _out
```

When defining or creating a struct, the fields can optionally be separated by
a comma (trailing comma is allowed)

```ruby
Color <r Int, g Int, b Int,>
Color.<1, 2, 3,> -> c Color
```

Tuples and Records can be redirected to Structs, [as long as they can be widened](#tuples%2C-records-and-structs).

```ruby
color Color
color <- <255 255 255>
color <- <r:255 g:255 b:255>
color <- <255> # ERROR <Int> cannot be widened to Color
```

#### Struct Access

| key       | output                                       |
|-----------|----------------------------------------------|
| Int       | field value at the index                     |
| Range     | Subset record with fields within the range   |
| `_count`  | fields count                                 |
| `_range`  | Range 0 to fields count - 1                  |
| `_fields` | list of field names                          |

```ruby
Color <
	red Natural
	green Natural
	blue Natural
>

color Color <- <255 100 50>

color.0 -> _out  # 255

# Negative indexes can be used to access last fields
color.{-1} -> _out  # 50 (Last field)
color.{-2} -> _out  # 100 (Second-last field)
color.{-3} -> _out  # 255 (Third-last field)

color.{0..2} -> _out  # <red: 255, green: 100> (slice)

color._count -> _out  # 3 (fields count)
color._range -> _out  # 0..3 (range)
color._fields -> _out # ["red" "green" "blue"] (list of field names)

color.red -> _out # 255 (the field `red`)
color.blue <- 255  # setting blue field to 255
```

#### @candidate Nested struct

You can define struct within struct.

```ruby
Car <
	Engine <
		horsePower Real
		isElectric Bool
	>
	model Text
	primaryEngine Engine
	secondaryEngine Engine
>
Person <
	name Text
	favoriteCar Car
>
```

The nested struct definition will be evaluated immediately and can be used by
other fields. But it's good practice to put it on top.

You can access the nested struct using the dot notation

```ruby
engine Car.Engine
```

#### Recursive struct

You can define recursive struct (struct defined with itself) using the `self`
keyword

> @candidate allow to use typename instead of `self` keyword

```ruby
Node <
	data Text
	nextNode self
>
```

> @candidate An alias `Self` (with capital S) is available for consistency with
> types naming conventions
> 
> ```ruby
> Node <
> 	data Text
> 	nextNode Self
> >
> ```

In Giovi all values are initialized at declaration, but in these case a lazy
approach is used and the `nextNode` is initialized when accessed for the first
time

```ruby
root Node
root.nextNode.nextNode -> _out
```

#### Constant fields

Constants can be defined within structs and will be associated to its typename.

```ruby
Person <
	const ADULT_AGE Int <- 18
>

Color <
	const RED Color <- <255 0 0>
>

Person.ADULT_AGE -> _out
Color.RED -> _out
```

#### Struct functions

Functions can be defined within structs and will be associated to the type.
Beware that these are, by definition, NOT methods; it can be seen as simple
syntax sugar to better organize code using types as "namespaces" for these
functions. *In Java-land, we could compare them to "static methods".*

```ruby
Vehicle <
	speed Int
	
	accelerate(v Vehicle, amount Int) {
		amount ->+ v.speed
	}
	
	brake(v Vehicle) {
		v.speed -<- 1
	}

	speedToMilesPerHour(v Vehicle) => Int {
		=> v.speed / 1.6093
	}
>

car Vehicle
Vehicle.accelerate(car, 10)
"${car.speed} KMH" -> _out
"${Vehicle.speedToMilesPerHour(car)} MPH" -> _out
```

Note that, although functions can be invoked from an instance of a struct,
they're still only related to the type; the syntax is allowed because of the
`self` keyword.

`self` can be prefixed to the function, and it's a shortcut for defining a
function that takes as a first argument an instance of the struct in which the
function is defined

<!--NOTE: since parameters are passed by value, to make this work properly,
either treat self parameter as special, or more generally pass product types as
value but the fields by reference -->

In the function body, you can use `self` as a variable; it will be the instance
of the struct from which the function has been invoked.

> @candidate if we rework the struct to have an actual scope, allow omitting the
> `self` when accessing fields

```ruby
Car <
	speed Real

	self accelerate() {
		self.speed +<- 2
	}

	# the function above is a shortcut for this function
	# accelerate(car Car) {
	#	car.speed +<- 2
	# }
>
```

The function can now be invoked from an instance

```ruby
c Car
c.accelerate()
# which, again, is syntax sugar for `Car.accelarate(c)`
```

##### Self return

A struct function can also specify `self` as return type, to avoid repeating
the typename.<br>
This comes very handy when you want to make "chainable" functions.

```ruby
Color <
	r Int
	g Int
	b Int

	rgb(r Int, g Int, b Int) => self {
		=> Color.<r g b>
	}

	self brigthen() => self {
		self.r *<- 0.5
		self.g *<- 0.5
		self.b *<- 0.5
		=> self
	}

	self saturate() => self {
		# however you do it
		=> self
	}
>

Color.rgb(5, 20, 512)
	.brigthen()
	.saturate()
	.brighten()
```

#### Aggregation and composition

When modelling a certain domain, it is often needed to define an aggregation or
composition relationship between types. To achieve aggregation, pratically
speaking, you can simply define a field of a previously typed.

```ruby
Fullname <name Text, surname Text>
Person <age Int, fullname Fullname>
Person -> _out # Person<age Int, fullname Fullname>
```

At times, however, you may want to "flatten/inline" such aggregated fields;
instead of manually copying such fields in the new declaration, you can specify
the typename of the other type you want to aggregate.

```ruby
Fullname <name Text, surname Text>
Person <age Int> + Fullname
Person -> _out # <age Int, name Text, surname Text>
```

You can also specify the aggregate type before the new declaration; by doing
so, the fields will appear before the ones in the new declaration.

```ruby
Fullname <name Text, surname Text>
Fullname + Person <age Int>
Person -> _out # <name Text, surname Text, age Int>
```

Multiple aggregations are possible

```ruby
Vehicle, Engine + Car<brand Text> + AirCondition, ReclineableSeats
Car -> _out
# Car<
#	Vehicle fields...,
#	Engine fields...,
#	brand Text,
#	AirCondition fields...,
#	ReclineableSeats fields...,
#>
```

TODO: clarify overrides and defaults

##### @candidate Nested structs definition inheritance

Nested definition are "static" and are not inherited.

```ruby
Vehicle <
	engine Engine <
		horsePower Real
	>
	wheelsCount Int
>
Vehicle + Car <
	wheelsCount Int default 4
	plate Text default "xxx"
	# secondaryEngine Engine
	#                 ^^^^^^ ERROR Engine not defined
>
```

But you can use the dot notation...

```ruby
Vehicle <
	engine Engine <
		horsePower Real
	>
	wheelsCount Int
>
Vehicle + Car <
	wheelsCount Int default 4
	plate Text default "xxx"
	secondaryEngine Vehicle.Engine
>
```

... or you can also specialize the nested struct

```ruby
Vehicle <
	engine Engine <
		horsePower Real
	>
	wheelsCount Int
>
Vehicle + Car <
	wheelsCount Int default 4
	plate Text default "xxx"
	Vehicle.Engine + Engine <
		fuelType Text
	>
	secondaryEngine Engine
	#               ^^^^^^ Car.Engine, which inherits from Vehicle.Engine
>
```

## @candidate Enums

They can be simple enums...

```ruby
enum PizzaStatus <
	ORDERED <>
	READY <>
	DELIVERED <>
>
```

... or have values

```ruby
enum Color <
	RGB <r Natural, g Natural, b Natural>
	RGBA <r Natural, g Natural, b Natural, a Natural>
	ARGB <a Natural, r Natural, g Natural, b Natural>
	HSL <hue Real, saturation Real, lightness Real>
	HEX <hex Text>
>
```

... or both, which can be quite handy along the if statement

```ruby
enum Result <
	OK <>
	ERROR <reason Text>
>

enterClub(age Int) => Result {
	if age < 18 do => Result.ERROR.<"user is underage">
	=> Result.OK.<>
}

if enterClub(69) {
	is Result.OK do "Welcome" -> _out
	is error <reason> do "Can't enter because $reason" -> _out
}
```

Can also list types directly instead of declaring them

```giovi
struct RGB <r Natural, g Natural, b Natural>
struct RGBA <r Natural, g Natural, b Natural, a Natural>
enum Color {
	RGB,
	RGBA,
}
```

## @candidate Match statement

Pattern matching specific statement; exhaustive; expression;

```giovi
text Text <- match color {
	rgb RGB <r, g, b> => "$r,$g,$b"
	rgba RGB <r, g, b> => "$r,$g,$b"
}
text Text <- match opt {
	_ Some<i> => i
	_ None => "none"
}
```

## Other types

### @candidate Type type

The type `type` models types themeselves and holds any known information about
the type it models.

You can get a type by prefixing it with the `type.` syntax

```giovi
type.Int -> _out # Int
type.[Real] -> _out # [Real] list of Real
type.tuple<Text, Bool> -> _out # tuple.<Text,Bool>
```

You can "spawn" a value of a type by accessing its default

```giovi
type.Int.default -> _out # 0 (zero, the Int default)
type.record<x Text, y Bool>.default -> _out # <"", false>
```

You can declare a variable of type `type` using the `type` keyword

```giovi
someType type
someType -> _out # Void

someType <- type.[Text=>Int]
someType -> _out # [Text=>Int]
```

TODO: expand on this. Should it behaves specially and be allowed to hold any
type? Or use generics?

#### @candidate(type_rel_op) Relational operators as widening/narrowing check

```ruby
type.Int < type.Real -> _out
type.[Real] >= type.[Natural] -> _out
```

### Range

A Range models an "interval", that goes from a `start` to an `end`, with an
optional `step`.

```
<start> .. <end>
<start> .. <end> .. <step>
```

A range can be iterated by the for loop

```ruby
for i in 0..10..2 do i -> _out # 0 2 4 6 8 10
```

A range can also be put in a list, where its values will be expanded.

```ruby
[0..5] -> fromZeroToFive [Int]         # [0 1 2 3 4 5]
[3..5] -> fromThreeToFiveReal [Real]   # [3.0 4.0 5.0]
["a".."d"] -> fromAtoZ [Text]          # [a b c d]
```

Descending ranges can be defined

```ruby
[5..0] -> fromZeroToFive [Int]         # [5 4 3 2 1]
[5..3] -> fromThreeToFiveReal [Real]   # [5.0 4.0 3.0]
["d".."a"] -> fromAtoZ [Text]          # [d c b a]
```

A step value can also be used

```ruby
[0..10..2] -> evenNumbers [Int]        # [0 2 4 6 8 10]
[0..1..0.1] -> fromZeroToOne [Real]    # [0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.0]
["a".."g"..2] -> listOfLetters [Text]  # [a c e g]
```

Variables can be used

```ruby
start Int <- 0
end Int <- 10
step Int <- 2
list [Int] <- [start..end..step]  # [0 2 4 6 8 10]
```

#### @candidate Range return

```ruby
probability() => 0r..1r {
	=> 0.69 # OK
	=> 2.69 # ERROR: not in range
}
```

#### @candidate Range containment

```ruby
69 ~= 0..420
-5..5 =~ 0
6.9 ~= 6.0 .. 8.0

"b" ~= "a".."d"

3 ~= 0..10..2 # false
```

#### @candidate The range type

```giovi
someRange range <- 0..10
for i in someRange do i -> _out
```

#### @candidate Range as a struct

"Generic" struct

```giovi
someRange Range <- <start:0, end:0>
for i in someRange do i -> _out
someRange.start -> _out
someRange.end -> _out
someRange.step -> _out
```

Eventually to be intergrated with "interfaces/traits", allowing the `for` to
iterato on any struct that implements the `Iterable` interface

### Function type

Functions are first-class citizens. This means they behave like any other
value: they have a type, can be assigned to variables, can be passed as
arguments to other functions and returned, etcetera.

You can refer to a function simply by its name

```ruby
sum(x Int, y Int) => Int {
	=> x + y
}

sum -> _out # function sum(x Int, y Int) => Int {}
```

If a variable with the same name is shadowing the function, you can use the
`::` (double colon) syntax to explicitly refer to the function

```ruby
sum(x Int, y Int) => Int { => x + y }
sum Int default 69

sum -> _out   # 69
::sum -> _out # function sum(x Int, y Int) => Int {}
```

The same applies when accessing a function within a struct or module

```ruby
Color <
	rgb Int default 0xff0000
	rgb(r Int, g Int, b Int) => Color { => Color.<> } # pretend this function works
>
Color.rgb -> _out # 0xff0000
Color::rgb -> _out # function rgb(r Int, g Int, b Int) => Color {}

giovi.util.Color.rgb -> _out
giovi.util.Color::rgb -> _out
```

The double colon notation is recommended anyway for improved readability in
case of ambiguously or poorly named functions.

You can declare a variable with a function type like so:

```
<name> ::()
<name> ::( <formal_parameters> )
<name> ::( <formal_parameters> ) => <return_type>
```

```ruby
sum(x Int, y Int) => Int { => x + y }
sub(x Int, y Int) => Int { => x + y }
mul(x Int, y Int) => Int { => x * y }
div(x Int, y Int) => Int { => x / y }

someOperation ::(x Int, y Int) => Int

::sum -> someOperation
someOperation(5, 2) -> _out # 5 + 2

::sub -> someOperation
someOperation(5, 2) -> _out # 5 - 2

::mul -> someOperation
someOperation(5, 2) -> _out # 5 * 2

::div -> someOperation
someOperation(5, 2) -> _out # 5 / 2
```

Anonymous function references can also be defined

```
::{<statements>}
::() {<statements>}
::(<parameters>) {<statements>}
::(<parameters>) => <return type> {<statements>}
```

```ruby
someFunctionRef ::()

# Assign an anonymous function reference to someFunctionRef
someFunctionRef <- ::{
	"hello world" -> _out
}

# I can now invoke someFunctionRef
someFunctionRef()
```

#### Default value of a function ref

Like other data types, a function reference can have a default value (a default
implementation in this case)

```ruby
someFunctionRef ::(txt Text) default ::(txt Text) {
	txt -> _out
}
```

Unless specified, the default value of a function ref will be an "empty"
function with no body.

If the signatures has a return value, its default will be returned.

```ruby
Color <
	r Int default 69
	g Int
	b Int
>
someFunctionRef ::() => Color
someFunctionRef() -> _out # Color.<69 0 0>
```


# Data widening, narrowing and explicit casting

Often we need to work with different data types toghether and we may need
to transform data from one type to another (casting).

There are two kinds of casting:
- **widening**: lossless casting from a "narrower" type to a "wider" one.
  Some examples:
    - `Natural` to `Int`
    - `Int` to `Real`
    - `[Natural]` to `[Real]`
    - `[Natural => [Int]]` to `[Int => [Real]]` *A map with `Natural` keys and
    values of list of `Int` to a map with `Int` keys and values of list of
    `Real`*
- **narrowing**: lossy casting from a "wider" type to a "narrower" one
(lossy). Same examples as above, but inverted. This operation can lead to
possible data loss

Widening happens automatically when necessary (e.g. redirections)

```ruby
69 -> r Real # Int widened to Real
[1 2 3] -> l [Real] # list of Int widened to list of Real
```

Narrowing, given its lossy nature, can be only achieved with explicit casting.
For example narrowing a `Real` of value 6.9 to `Int` would yield a value of 6

## Explicit casting

It's possible to explicitly casting a variable to another type (if supported).

Widening or narrowing will be performed accordingly.

### Syntax

```
<value> as <Type>
```

```ruby
69 as Real -> r Real # widening
6.9 as Int -> i Int # narrowing
"420.69" as Real -> r # "narrowing"
Point.<x:1 y:2> as Point3D -> p3d Point3D # widening
Point3D.<x:1 y:2 z:3> as Point -> p Point # narrowing
```

> @candidate alternative syntax
> 
> ```ruby
> Real.of(69n)
> Point3D.of(Point.<>)
> ```

## Type conversion table

| Symbol | Meaning                                     |
| ------ | ------------------------------------------- |
| =      | Identity                                    |
| w      | Wideneable                                  |
| n      | Narrowable                                  |
| W      | Wideneable if its components are wideneable |
| N      | Narrowable if its components are narrowable |
| !      | Operation needs explicit cast               |


| from \\ to | Void | Type | Bool | Natural | Int | Real | Text |
|:----------:|:----:|:----:|:----:|:-------:|:---:|:----:|:----:|
|   Void     |   =  |   w  |   w  |    w    |  w  |   w  |  w   |
|   Type     |      |   =  |      |         |     |      |      |
|   Bool     |      |      |   =  |         |     |      |      |
|  Natural   |      |      |      |    =    |  w  |   w  |      |
|    Int     |      |      |      |    n!   |  =  |   w  |      |
|   Real     |      |      |      |    n!   |  n! |   =  |      |
|   Text     |      |      |      |         |     |      |   =  |

| from \\ to | Void | List | Map  | Function | Tuple | Record | Struct |
|:----------:|:----:|:----:|:----:|:--------:|:-----:|:------:|:------:|
|   Void     |  =   |  w   |  w   |    w     |   w   |   w    |   w    |
|   List     |      | N! W |      |          |       |        |        |
|    Map     |      |      | N! W |          |       |        |        |
| Function   |      |      |      |   N! W   |       |        |        |
|   Tuple    |      |      |      |          |  N! W |   W    |   W    |
|  Record    |      |      |      |          |   N!  |  N! W  |   W    |
|  Struct    |      |      |      |          |   N!  |   N!   | N! W!  |

## Tuples, Records and Structs

Since the widening/narrowing is crucial for type inference, Tuples, Records and
Structs require some additional attention as they have some differences.

In order to quickly understand why they behave the way they do, ask yourself:
*what information does this data carry?*

- `<1 2 3 "foo">` is a tuple with tree Int and a Text

  ```ruby
  <1 2 3 "foo"> = <1 2 3 "foo"> -> _out # are equal
  <1 2 3 "foo"> != <"foo" 1 2 3> -> _out # are NOT equal
  ```

- `<a:1, b:2, c:3, foo:"foo">` is a record with tree Int fields named a, b, c
respectively and one Text field named foo

  ```ruby
  <a:1 b:2 b:3 foo:"foo"> = <a:1 b:2 c:3 foo:"foo"> -> _out # are equal
  <a:1 b:2 b:3 foo:"foo"> = <foo:"foo" b:2 a:1 c:3> -> _out # are also equal
  
  <a:1 b:2 b:3> != <x:1 y:2 z:3> -> _out # are NOT equal
  ```

- `Color.<r:1, g:2, b:3, foo:"foo">` is a struct Color which has a Int field
for the red, green and blue channels named r, g, b respectively, and one Text
field named foo *(eventually representing the name of the color)*<br>

  ```ruby
  Color.<r:1 g:2 b:3 foo:"foo"> = Color.<r:1 g:2 b:3 foo:"foo"> -> _out # equal
  Color.<1 2 3 "foo"> = Color.<foo:"foo" r:1 g:2 b:3> -> _out # equal
  
  Color.<1 2 3 "foo"> = <r:1 g:2 b:3 foo:"foo"> -> _out # equal
  Color.<1 2 3 "foo"> = <foo:"foo" r:1 g:2 b:3> -> _out # equal
  Color.<1 2 3 "foo"> != <x:1 y:2 z:3 foo:"foo"> -> _out # NOT equal
  
  Color.<1 2 3 "foo"> = <1 2 3 "foo"> -> _out # equal
  Color.<1 2 3 "foo"> != <"foo" 1 2 3> -> _out # NOT equal
  ```

- `Color.<r:1, g:2, b:3, foo:"foo">` is a struct Color which has a Int field
for each red, green and blue channel a field representing the common name of
the color<br>
  `Rgb.<r:1, g:2, b:3, foo:"foo">` is a struct Rgb which has a Int field
for each red, green and blue channel a field representing the common name of
the color<br>
  `Point.<x:1, y:2, z:3, foo:"foo">` is a struct Point which has a tree Int
field for each dimension and a label

  ```ruby
  Color.<> != Point.<> -> _out # NOT equal
  Color.<1 2 3 "foo"> != Point.<1 2 3 "foo"> -> _out # NOT equal

  Color.<> != Rgb.<> -> _out # NOT equal
  Color.<1 2 3 "foo"> != Rgb.<1 2 3 "foo"> -> _out # NOT equal (despite having equal fields)

  Color.<> = Rgb.<> as Color -> _out # equal
  Color.<> = Point.<> as Color -> _out # equal
  ```

Let's get back to widening.

### Tuples

If a tuple is a subset of another tuple, record or struct, then it can be
safely widened to it, with "subset" meaning that **it has less or equal amount
of fields of narrower or equal type in the same order**.
- `<69 true "foo">` can be widened to a tuple, record or struct with signature
`<a Real, b Bool, c Text, d Int>`
- `<true 69 "foo">` canNOT be widened to a tuple, record or struct with
signature `<a Real, b Bool, c Text>`

### Records

If a record is a subset of another record or struct, then it can be
safely widened to it, with "subset" meaning that **it has less or equal amount of
equally named fields of narrower or equal type**.<br>
- `<b:true a:69 c:"foo">` can be widened to a record or struct with signature
`<a Real, b Bool, c Text, d Int>`

### Struct

Structs can only be (losslessly) widened to structs of the same type (e.g. a
`Color` can only be widened to a `Color`)

This is a unique case of lossy widening.<br>
Let's define two structs `Color` and `Point` (with poorly named fields for the
sake of the example)

```ruby
Color<a Int, b Int, c Int>
Point<a Int, b Int, c Int>
```

Despite having the same fields with the same types, one cannot be widened to
the other without losing information: what the struct itself represents.<br>
In the example, one represents a color, the other a position in a 3D coordinate
system; a list `[Color.<1 1 1>, Point.<1 1 1>]` wouldn't make sense.

If you're ok with losing such information, widening between different structs
can still be achieved via explicit casting

```ruby
Color<r Int, g Int, b Int>
Rgb<r Int, g Int, b Int>

Color.<> as Rgb -> _out
Rgb.<> as Color -> _out
```

### Narrowing

TODO: complete

#### @candidate Downcast syntax sugar

If you need to explicitly downcast a product value to a narrower type with the
same signature, you can simply state the type without the signature, which will
be implied to be the same.

```ruby
Color.<> as record -> _out
# equivalent to
Color.<> as record<r Int, g Int, b Int> -> _out
```

```ruby
Color.<> as tuple -> _out
# equivalent to
Color.<> as tuple<Int, Int, Int> -> _out
```

## Functions

Like any other type, a function reference type can be widened/narrowed/casted
where possible; they behave very similarly to [product types](#product-types):
a function reference can be converted if its parameters and return type can be
converted

```ruby
someFunctionRef    ::(x Real,    y [Real]) => Real
someFunctionRef <- ::(x Natural, y [Int])  => Int { => 69 }
```

In this example, `x` will be widened from `Natural` to `Real`, `y` from `[Int]`
to `[Real]` and the return type from `Int` to `Real`.

Some more examples

```ruby
someFunctionRef    ::(x Real,    y [Real]) => Real

someFunctionRef <- ::(x Natural, y [Int])  => Int { => 69 }
someFunctionRef <- ::(x Natural) => Int { => 69 }
someFunctionRef <- ::(y [Natural]) => Natural { => 69n }
someFunctionRef <- ::(x Real) { => 69n }
someFunctionRef <- ::{ => 69 }
```

TODO: clarify about parameters optionality and labels

Note that an optional parameter cannot be widened to a non-optional parameter;
the opposite is possible.

```ruby
greet ::(someone Text) => Text
goodMorning(someone Text) => Text {
	=> "Good morning $someone"
}
goodNight(someone Text default "") => Text {
	if someone = default do => "Good night everybody!"
	=> "Good night $someone"
}
greet <- ::goodMorning # OK!
greet <- ::goodNight # ERROR!
```

```ruby
greet ::(someone Text default "")
greet <- ::goodMorning # OK!
greet <- ::goodNight # OK!
```

A function reference with many parameters, a return type and a default
implementation could be very verbose and cluttered

```ruby
# A verbose definition of a function reference which takes a Int, return an Int,
# with a default implementation which returns the sum of the parameters

# identifier    ::(params)       => return         ::(params)       => return
someFunctionRef ::(x Int, y Int) => Int    default ::(x Int, y Int) => Int {
	=> x + y
}
```

so leveraging type widening, the declaration can be much more concise

```ruby
someFunctionRef ::(x Int, y Int) => Int default ::{
	=> x + y
}
```

# Type inference

In certain scenarios the type of a value is not known, so it's necessary to
infer it. Giovi relies on types widening information to infer the correct type.

Unlike other object oriented languages where a list of a `Natural`, `Integer`
and `Real` may be inferred to be a list of `Number`, Giovi will infer the
widest type. Let's create a list as an example.

```ruby
_out <- [69n 420 6.9]
```

Here we have a list of a `Natural`, a `Int` and a `Real`, so the list entry
type will be `Real` since it's the widest among the entries.<br>
All other entries will be widened accordingly to ensure type safety.
So the list will finally be equal to `[69.0 420.0 6.9]`

The same applies to other complex scenarios.

```ruby
Person <name Text, age Natural>
Account <money Real, isLocked Bool>

# Each person can have multiple accounts
bankAccounts [Person => [Account]] <- [
	Person.<"Simon" 24n>  => [Account.<6.9 false> Account.<420000 true>]
	<name:"Jake" age:19n> => [<money:20.5>]
	<"Joe" 69n>           => [<100_000, false>]
]
```

# Default value

TODO: this is rather important lol Expand this section

The default keyword can be used in redirections and other statements

```ruby
number Natural <- 69  
anotherNumber Integer <- -420  
someOtherNumber Real <- 69.69  
someText Text <- "This is a text"  
someBoolean Bool <- true  

default -> number            # This will set number to 0
default -> anotherNumber     # This will set anotherNumber to 0
default -> someOtherNumber   # This will set someOtherNumber to 0.0
default -> someText          # This will set someText to empty string
default -> someBoolean       # This will set someBoolean to false
```

A variable's default value (but only at declaration)

```ruby
number Natural default 420
someOtherNumber Real default 4.20
someText Text default "default text"
someBoolean Bool default true

69 -> number
6.9 -> someOtherNumber
"hello" -> someText
false -> someBoolean

default -> number            # This will set number to 420
default -> someOtherNumber   # This will set someOtherNumber to 4.20
default -> someText          # This will set someText to "default text"
default -> someBoolean       # This will set someBoolean to true
```

You can also get a variable default value using the dot notation

```ruby
someNumber Int default 69
someText Text default "default text"
someBoolean Bool default true

someNumber.default -> _out  # 69
someText.default -> _out    # "default text"
someBoolean.default -> _out # true
```

Doing the same on a Type will instead return the default value of a variable of
that type, which might be useful to check wether or not a variable's default
has been overridden

```ruby
Natural.default -> _out # 0n
Int.default -> _out     # 0i
Real.default -> _out    # 0r
Text.default -> _out    # "" (empty string)
Bool.default -> _out    # false

someNumber Int default 69
if someNumber.default != Int.default do {
	"someNumber's default has been overriden" -> _out
}
```

<!-- TODO: combine this with the .type candidate
if someVariable.default != someVariable.type.default do {}
-->

## Product types default value

The default value of a product type (tuple, record, struct) is a value with all
the type's fields set to their respective default value

```ruby
someColor Color
<255 255 0> -> someColor
default -> someColor  # This will set someColor to <0 0 0>
```

```ruby
# Color with overridden defaults
Color <
	red Natural default 255
	green Natural default 255
	blue Natural default 255
>

someColor Color < <0 255 0>  
_ -> someColor  # Set someColor to default (255 255 255)
```

If the default is not defined, the type default will be used

```ruby
Person <
	Car <
		model Text
		paint Color default <40 40 40> 
	>
	name Text default "No name"
	surname Text default "No surname"
	age Natural
	favoriteColor Color default <255 0 0>
	favoriteCar Car 
	ownedCar Car
>

somebody Person

# somebody.name is "No name"
# somebody.surname is "No surname"
# somebody.age is 0 <zero, Natural default>
# somebody.favoriteColor is <255 0 0>
# somebody.favoriteCar is <"" <40 40 40>>
# somebody.ownedCar is <"" <40 40 40>>

somebody.ownedCar <- <"Fiat 600" <10 100 20>>  
# somebody.ownedCar is now <"Fiat 600" <10 100 20>>

default -> somebody.ownedCar
# somebody.ownedCar is now <"" <40 40 40>>


somebody.favoriteCar <- <"Ferrari" <255 255 255>>  
# somebody.favoriteCar is now <"Ferrari" <255 255 255>>

default -> somebody.favoriteCar.paint
# somebody.favoriteCar is now <"Ferrari" <40 40 40 >>
```

A default value of a specific attribute can be accessed via the struct type

```ruby
Person.name -> defaultPersonName Text # "No name"
Person.favoriteColor -> defaultFavoriteColor Color # <255 0 0>
```

# Aliasing

Sometimes a type, a function or a constant might be verbosely named. You can
alias them to another name with the `alias` statement

```
alias some_identifier as some_alias
```

You can alias types, functions, constants and modules

```ruby
AVeryVerboseAndLongStructName <i Int>
alias AVeryVerboseAndLongStructName as SomeStruct
SomeStruct.<> -> _out

aVeryLonglyNamedFunction() => Text { => "hello world" }
alias aVeryLonglyNamedFunction as f
f() -> _out


const A_VERY_LONGLY_NAMED_CONSTANT <- 3.14
alias A_VERY_LONGLY_NAMED_CONSTANT as PI
PI -> _out
```

## @candidate variable aliasing

Would it even make sense?

# Module system

A module is a "container" for code and shares the same behavior of a Scope: it
can hold code, variables, functions, constants, types definition etcetera; in
fact it can be seen as a "named scope".

Each file is implicitly a module, whose name is the filename containing it.

```ruby
# Foo.giovi
"hello from Foo module" -> _out
const SOME_CONSTANT Real <- 3.14
someFunction() => Int {
	"hello from Foo.someFunction" -> _out
	=> 69
}
```

Nested modules can be defined with the `module` keyword.

```ruby
# someDir/Bar.giovi
"hello from Bar module" -> _out
SomeStruct <x Int, y Int>

module SomeModule {
	"hello from Bar.SomeModule" -> _out
	someFunction() {}

	module SomeDeeplyNestedModule {
		"hello from Bar.SomeModule.SomeDeeplyNestedModule" -> _out
	}
}
```

## Importing a module

Before using a module you will have to import it with the `import` statement.

```ruby
import giovi.util.Random
```

You can import multiple modules using the list syntax (comma is optional)

```ruby
import [
	giovi.util.Random
	giovi.util.Math
	giovi.util.Color
]
```

You can now access the module components (e.g. functions, constants, variables
etc.) using the dot notation on the fully qualified module

```ruby
giovi.util.Math.PI -> _out
giovi.util.Random.integer() -> _out
color giovi.util.Color
```

A module can be aliased during import

```ruby
import giovi.util.Random as Random
Random.real() -> _out
Random.integer() -> _out

import [
	someDir.Bar as Bar
	someDir.Bar.SomeModule as SomeModule
]
```

which is a shorthand for

```ruby
immport some.very.deep.Module
alias some.very.deep.Module as Module
```

### @candidate Import behaviour

Import as object vs in-place import

```giovi
import foo.bar # import whole module
foo.bar.FOO -> _out

import foo.bar # import module in current scope
FOO -> _out
```

### @candidate Parent module visibility

If modules are like named scopes, parent scopes should be accessible, hence we
can't import nested modules without importing the parents.

Either we make the import statement automatically visit all modules in the URI
(possible unwanted side effects if the module contains code) or we require the
user to import manually (annoying and easy to break)

## @candidate Module return value

```giovi
# foo.bar
return 69
```

```giovi
# main
import foo.bar -> _out
```

### Module URI

The URI of a module can be a simple identifier...

```ruby
import Foo
```

... or a Text literal.

Both Text and exact Text literals are permitted, and they follow the same rules
of a normal Text literal, allowing text interpolation, escaping etc.

But with great power comes greate responasibilty; use this carefully

```ruby
import '$Foo' # dollar sign followed by Foo

moduleToImport Text <- "Foo"
import "$moduleToImport" # "Foo"
```

### File modules

The module URI can also specify a *scheme*. Currently only the `file` scheme is
supported

Accessing the file module internals requires an alias

```ruby
import "file://some/dir/to/some/Module" as Module
Module.foo -> _out
```

It's also possible to import modules nested within a file module, without
having to import the whole file module

```ruby
import "file://some/Module".Foo.Bar as Bar
Bar.foo -> _out
```

### @candidate Remote modules

The import statement can also import "remote" modules; you can specify the
scheme in the URI of the module

```ruby
import "http://some.server/some/remote/Module" as RemoteModule
```

### @candidate Import caching

A util function is available for importing and caching a module.

```ruby
# some.module
"hello from some.module" -> _out
```

```ruby
import "some.module" # will print hello message
import "some.module" # will print hello message again

import("some.module") # will print hello message
import("some.module") # will NOT print hello message
```

### Module lifetime

The `import` statement can be performed anywhere just like any other statement.

The imported module lifetime, like for variables and other definitions, will be
bound to the scope in which the import statement has been invoked. This allows
you to defer the import of a module as late as you wish:

```ruby
# Main.giovi
import giovi.lang.Random as Random
# Random is imported as soon as Main.giovi is executed
Random.float() -> probability Real
if probability > 0.5 do {
	import giovi.lang.Math as Math
	# Math is now loaded and available to use
	Math.floor(6.9) -> _out
}
# Math is no longer available
```

### @candidate Cycling imports 

The import statement will throw an error when a cycle is detected

```ruby
# A.giovi
import B
```

```ruby
# B.giovi
import A
```

```ruby
# Main.giovi
import A # ERROR: cycle detected
```

## @candidate Prelude

Like in rust

# @candidate Other

## @candidate Directives

You can "tag" a tool, to tell the comment is aimed at them

```ruby
#@formatter disable
_out   <-        "this will not be formatted"
#@formatter enable

foo() {
	return;
	#@lsp ignore:dead-code
	_out <- "this is deadcode"
}
```

Opening and closing directives

```ruby
#@formatter align:true {
[
	[0 0.0 0]
	[0 0   0]
]
#@formatter }

#@formatter minimize:true {
someFunction(x Int,y Int)=>Int{=>x+y}
#@formatter }
```

## @candidate Infinity and NaN

```ruby
inf -> _out
-inf -> _out
nan -> _out
```

## @candidate Launch entry point (args)

```shell
giovi myFile.giovi -s --long --long_attr=69 -abc
```

```ruby
# main() {}
# main() => Int {}
# main(args Args) {}
main(args Args) => Int {
	args.s -> shortFlag Bool
	args.long -> longFlag Bool
	args.long_attr -> longAttrOption Text
	args.a -> aFlag Bool
	args.b -> bFlag Bool
	args.c -> cFlag Bool
}
```

Alternatively use reserved identifier and let user handle the parsing

```ruby
_args -> _out # ["-s", "--long", "--long_attr=69", "-abc"]
for arg in _args do {
}
```

## @candidate Files

```ruby
# /<path>
# ./<path>
# ../<path>

"hello" -> ./somefile.txt
"hello" -> ./somedir/somefile.txt
"hello" -> /somefileInRoot.txt
"hello" -> ../somefile.txt
"hello" -> ./somedir/$dirname/somefile_$date.txt

"appended" ->+ ./somefile.txt

./somefile.txt -> fileContent Txt

# or just use structs and funcs
<"somefile.txt"> -> f File
for line in f.lines() do line -> _out
```

## @candidate Regex

```ruby
# /<pattern>/
if "cpu temp: 69C" =~ /^[a-zA-Z]+:\s*([0-9]+).*$/ do {}
# What about groups?
```

```ruby
Regex."^[a-zA-Z]+:\s*([0-9]+).*$" -> regex Text.Regex
# What about groups?
```

```ruby
<"^[a-zA-Z]+:\s*([0-9]+).*$"> -> regex Regex
if regex.matches("cpu temp: 69C") do {
	regex.groups.0 -> _out
}
```

```ruby
Regex.replace("my text 69 lol", "^my (.*)", "something $1")
Regex.replace("my text 69 lol", "/^my (.*)/something $1/g")
```

## @candidate Parallel programming

```ruby
fork(::fetchData) -> result Text.Json
fork(::(){doSomethingBlocking()})
fork(::doSomethingBlocking)
join()
```

```ruby
fork ::fetchData > result Text.Json
fork ::{doSomethingBlocking()}
fork ::doSomethingBlocking
fork ::{
	"yeah" > _out
	doSomethingBlocking();
}
join
```

## @candidate Generics

```ruby
Person {T} <
	name Text
	money Real
	favoriteColor T
>

Person{RGB}.<"simone" 69 <1 2 3>>
Person{Text}.<"simone" 69 "red">
Person{Int}.<"simone" 69 0xff0000>
```

```ruby
me Person{Int} <- <"simone" 69 0xff0000>
iColor Int <- me.favoriteColor
```

```ruby
me Person{_} <- <"simone" 69 0xff0000>
color Int <- me.favoriteColor # ERROR
iColor Int <- me.favoriteColor as Int

printPersons(persons [Person{_}]) {
	for person in persons do {
		_out <- "${person.name} has ${person.money} and likes ${person.favoriteColor}"
	}
}

printFavColor(persons [Person{_}]) {
	for person in persons do {
		"${person.name} likes " ->+ _out
		if person {
			is p Person{Int} do p.favoriteColor > _out
			is p Person{RGB} do "${p.favoriteColor.r} ${p.favoriteColor.g} ${p.favoriteColor.b}" -> _out
		}
	}
}
```

```ruby
Optional{T} <value T>

doSomething(optional Optional{_}) {
	if optional {
		is opt Optional{Text} do opt.value -> _out
		is opt Optional{Int} do opt.value -> _out
	}
}
```

### @candidate Alternative syntax

```ruby
Optional{{T}} <value T>
```

### @candidate Generics inheritance

```ruby
Box{T} <color Text, something T>
Box{Car} + CarBox < >
Box{T} + MagicChest{T} < >

cardboardBox Box{Book} <- <"brown" Book.<"Moby Dick">>
shelf Box{[Book]} <- <"black" [Book.<"Moby Dick"> Book.<"Metro 2033">]>
garage CarBox <- <"grey" Car.<"Ferrari">>
chest MagicChest{Gift} <- <"blue" Gift.<"socks">>
```

### @candidate Generics upper and lower bounds

```ruby
Color <name Text>
Color + RGB <r Int, g Int, b Int>
Color + CMYK <c Int, m Int, y Int, k Int>
# Upper bounded by color
Box{T < Color} <something T>

# Lower bounded by Color
Box{T > Color} <something T>
```

## @candidate Generics but with types as first class citizen

```ruby
doSomethingGeneric(someType SomeType) {
	someValue someType <- someType.<>
	someValue -> _out
}
```

### @candidate Generic functions

If function widening gets restricted to have equal types, generic functions
could be used to allow parameter types widening

```ruby
doSomethingGeneric{T}(foo T) {
	foo is T -> _out
	if T {
		= Int do {}
		< Real do {}
		> Natural do {}
	}
}

doSomethingGeneric{Int}(69)
doSomethingGeneric{_}("hello")
```

## @candidate If expression (ternary operator like)

Has to be exhaustive

```ruby
x Int <- if true yield 69 else 420
x Int <- if something {
	= "awf" yield 69
	= "awawfwf" yield 420
} else 69420
```

otherwise an actual ternary operator

```ruby
x Int <- true ? 69 : 420
x Int <- true ? 69 else 420
```


## @candidate 1-based array indexing

### Accessing via index (1-based) vs accessing via offset (0-based)

```ruby
list [GioviText] <- "abcdefgh"._chars

# INDEX
list.1 # "a"
list.8 # "g"
list.{-1} # "g"
list.{-8} # "a"
list.{list._count} # "g"
for i in 1..8 do list.{i}
for i in list._range do list.{i}

# OFFSET
list.0 # "a"
list.7 # "g"

## the following are invalid
list.{-1} # would cause confusion with index
list.{-7} # makes no sense
list.{list._count} # syntax 

for i in 0..7 do list.{i}
```

## @candidate Struct querying

Something like xpath or jq? Or maybe language syntax itself?

## @candidate Emoji handling in Text

```ruby
"💩" -> _out
"💩"._count -> _out # should be 1
"💩".0 -> _out # should be :poop:
"💩".0 -> _out # should be single char
"💩".1 -> _out # should be single char
```

## @candidate Hoisting

Structs and functions in a scope will be visited first, so we can use them
before defining them

```ruby
someColor Color <- <255 255 255>
print(someColor)

print(c Color) {
	"{
	red: ${c.red}
	green: ${c.green}
	blue: ${c.blue}
	}" -> _out
}

Color <red Int, green Int, blue Int>
```

## @candidate Raw text

No interpolation and no escapes

```ruby
windowsPath Text <- `C:\some\path\to\some\file`
_out <- `{
	Writing \n will print the \ character and the n character
	}`
```

It can be used as an identifier for variables, functions, and types

```ruby
69 -> `the expected value` Int

`test that the + operator sums two numbers`() {
	assertThat(59 + 10).isEqualTo(`the expected value`) # is this Text or variable identifier?
}

`Some struct` <
	foo Int
	bar Int
>
```

## @candidate Lazily evaluated text

```ruby
i Int <- 69
t Text <- ''hello $i world''
i <- 420
t -> _out # hello 420 world
```

## @candidate Alternative text block delimiters

```giovi
if true do {
	_out <- """<p class="foo">hello world</p>"""
	_out <- """"hello world" is a very common phrase"""
}
```

## @candidate Alternative interpolation delimiters

```giovi
if true do {
	_out <- "hello \{user\}"
	_out <- "hello \{user.name()\}"
	_out <- "{<p class="foo">\{helloMsg\}</p>}"
	_out <- "{"\{helloMsg\}" is a very common phrase}}"
	_out <- "{
		"\{helloMsg.toUpperCase()\}" is a very common phrase}
		}"
	_out <- "{the { is called opening brace while } is a closing brace}"
}
```

## @candidate Flattened fields labels

```ruby
Person <
	name Fullname <
		first Text
		second Text
	>
	prefs Preferences <
		color Color
		car Car <
			model Text
			paint Color
		>
	>
>

p Person <- <
	name.first: "Foo"
	name.second: "Foo"
	prefs.color: <255 0 0>
	prefs.car.model: "Ferrari"
	prefs.car.paint: <255 0 0>
>

# <
# 	name: <
# 		first: "Foo"
# 		second: "Foo"
# 	>
# 	prefs: <
# 		color: <255 0 0>
# 		car: <
# 			model: "Ferrari"
# 			paint: <255 0 0>
# 		>
# 	>
# >
```

## @candidate Union type

```ruby
x Int|Text
x <- 69
x <- "hello world"

someFun(x Int|Text) => Int|Text {
}

if x {
	is not y Int|Text do => "$y is neither Int nor Text" -> _out
}
```

## @candidate Error handling

### @candidate Exceptions

Exceptions are used to handle unexpected bad code paths. All code related to
exception handling should be "foreign code", extraneous to the business logic.

```
try <statement or block>

try <statement or block> if catch <identifier> <Type> do {}

try <statement or block>
if catch <identifier> <Type> do {}
else if catch <identifier> <Type> do {}
else {}

try <statement or block> if catch <identifier> {
	is <Type> do {}
	is <Type> do {}
} else {}
```

```
~> Exception
throw Exception
```

```ruby
writeToFile(message Text, filepath Text) ~> LogException {
	if message =~ F_WORD do throw <message: "No swearing!">
	try open(filepath) -> file File if catch ex {
		is NoFile do throw <message: "File doesn't exists">
		is FileLocked do throw <message: "Can't open file", cause: ex>
		# if SomeOtherIOException do throw <cause: ex>
	}
	std.fs.echo(message, file)
}

try writeToFile("hello world", "somefile.log")
if catch ex LogException do {
	ex.message -> _out
	ex.cause.message -> _out
}
```

The catch expression can be non-exhaustive. The uncaught exceptions will be
wrapped as a cause and re-thrown

> @candidate what if we use a "trailing" catch statement without `try`?
> 
> ```ruby
> doSomething() if catch ex {
> 	is Exception1 do {}
> 	is Exception2 do {}
> }
> ```

### @candidate Errors

Errors are instead used for expected good/bad code paths, and they are part of
the business logic

_APIs design still to be defined_

```ruby
Optional{T} <value T, found Bool>
fetch() => Optional{Int} { => Optional.<69, true> }
if fetch() = <value: _, found: true> do "A value $value has been found" -> _out
```

à la Rust

```ruby
Result{T, E} <
	Ok <value T>
	Err <error E>
>
parseDate(text Text) => Result{Date, ParsingError} {
	if text = "" do => Err{ParsingError}.<"Input is empty">
	parsedDate Date # blah blah blah
	=> Ok{Date}.<parsedDate>
}
if parseDate("69/69/69") {
	= <value:_> do value -> _out
	= <error:_> do error -> _err
}
```

à la Go

```ruby
parseDate(text Text) => <value Date, err ParsingError> {
	if text = "" do => <err: <"Can't parse empty string">>
	parsedDate Date # blah blah blah
	=> <value: parsedDate>
}
parseDate("69/69/69") -> <value, err>
if err != default {
	err -> _err
}
```

union types

```ruby
parseDate(text Text) => Date|ParsingError {
	if text = "" do => ParsingError.<"Can't parse empty string">
	parsedDate Date # blah blah blah
	=> parsedDate
}
if parseDate("69/69/69") {
	is err ParsingError do err -> _err
	is date Date do date -> _out
}
```

## @candidate Deferring

```ruby
someFunc() => Int {
	someFile File.<"some/path/to/file">
	defer someFile.close()
	# ...
	=> 69
	# someFile.close() will be invoked
}
```

## @candidate Interfaces and implicit implementation

Interfaces describe a set of function signatures.

```ruby
interface Vec <
	self magnitude() => Real
	self normalize() => Vec
	distance(from Vec, to Vec) => Real
>

i Vec # variable of interface Vec
```

> @candidate Alternative syntax with no interface keyword. Any Struct with no
> field and zero or more abstract functions is an interface
> 
> ```ruby
> Any<>
> Vec <
> 	self magnitude() => Real
> 	self normalize() => Vec
> 	distance(from Vec, to Vec) => Real
> >
> ```

Unlike other variables where in an assignment the operand needs to be narrower
or equal which gets widened, with interface variables the assignment can be
seen as narrowing operation: an interface variable can hold any value whose
type implements those function signatures

```ruby
Vec2 <
	x Real
	y Real
	self magnitude() => Real { #{ actual implementation }# }
	self normalize() => Vec { #{ actual implementation }# }
	distance(from Vec, to Vec) => Real { #{ actual implementation }# }
>

Vec3 <
	x Real
	y Real
	z Real
	self magnitude() => Real { #{ actual implementation }# }
	self normalize() => Vec { #{ actual implementation }# }
	distance(from Vec, to Vec) => Real { #{ actual implementation }# }
>

v Vec
v <- Vec2.<69 420>
v <- Vec3.<69 420 420.69>
```

### Empty interfaces

An empty interface variable can hold any value, since all types implements at
least zero functions

```ruby
interface Any <>

i Any
i <- 69
i <- "hello world"
i <- [1 2 3]
i <- Vec.<>
i <- Int
```

### Textifier

```ruby
interface Textifiable <
	toText() => Text
>
```

### @candidate(requires:generics?) Iterable

```ruby
interface Iterable{T} {
	self iterator() => Iterator{T}
	self forEach(consumer ::(entry T))
}
```

```ruby
interface Iterator{T} {
	self hasNext() => Bool
	self next() => T
}
```

### Interface type check

```ruby
a Any
if a {
	is i Int do i -> _out
	is r Real do r -> _out
	is t Text do t -> _out
}
```

## @candidate(conflicts:interfaces) Traits

like in rust

## @candidate Multiple inheritance

```ruby
Car <
	licensePlate Text
	fuelTankSize Int
	wheels Int default 4
>
Bike <
	licensePlate Text
	wheels Int default 2
>

Car,Bike + ApeCar <
	wheels Int default 3 # NOTE: default is mandatory since we don't know which one to inherit
>
```


```ruby
Color1 <r Int, g Int, b Int>
Color2 <r Natural, g Natural, b Natural>
Color1,Color2 + Rgb <
	# all Int
>
```

```ruby
Food <calories Int>
Edible <calories Text>

Food,Edible + Apple <>
# ERROR: can't inherit both calories
```

## @candidate Unified loop keyword

```ruby
loop {
	"hello world" -> _out
}
loop "hello world" -> _out
loop i in 0..10 do "hello world $i" -> _out
loop entry in list do "hello world $i" -> _out
loop key => value in map do "hello world $key => $value" -> _out
loop <r g b> in colors do "hello world <$r $g $b>" -> _out
loop color<r g b> in colors do "hello world <$r $g $b>" -> _out
```

## @candidate Casting custom implementation

```ruby
SomeStruct <
	someField Bool
>

MyStruct <
	myField Int

	$as(SomeStruct) => SomeStruct {
		=> SomeStruct.<someField: myField >= 1>
	}

>
```

Eventually to be removed in favor of generic interfaces

## @candidate Operators override

```ruby
Vector <
	x Real
	y Real
	z Real

	self $plus(rhs Vector) => Vector {
		=> Vector.<
			x: self.x + rhs.x
			y: self.y + rhs.y
			z: self.z + rhs.z
		>
	}

	self $minus(rhs Vector) => Vector {
		=> Vector.<
			x: self.x - rhs.x
			y: self.y - rhs.y
			z: self.z - rhs.z
		>
	}

	self $multiply(rhs Real) => Vector {
		=> Vector.<
			x: self.x * rhs
			y: self.y * rhs
			z: self.z * rhs
		>
	}

>

<69 1 420> -> v1 Vector
<0 1 0> -> v2 Vector

v1 + (v2 * 2) -> _out
```

## @candidate Function arguments as a record

Like in math, invoking a function with multiple arguments it's like saying it
has a domain of a Cartesian product (a record).
This would allow using the same symbols for functions and record

```ruby
# f : (IxN) --> R
#     (i,n) |-> r
f(i Int, n Natural) => Real {}

# f : (Ix(NxN)) --> R
#     (i,(n,m)) |-> r
f(i Int, record <n Natural, m Natural>) => Real {}
f(i Int, record (n Natural, m Natural)) => Real {}
f(i Int, record Record) => Real {}
```

## @candidate Build/Packaging (and eventually compile) tool

```ruby
import [
	giovi.build
	giovi.build.licenses
	giovi.build.versioning
	giovi.build.packaging.formats
]

build() => Build {
	=> <
		group: "it.simonvic"
		name: "MyApplication"
		version: <0,1,0>
		description: "{
			A sample application that does nothing.
			Pretty interesting, right?
			}"
		url: "simonvic.it"
		author: "simonvic"
		license: MIT
		main: "main.giovi"
		dependencies: [
			"test" => [
				<id: "org.gunit.gupiter", version: <1,69,0>>
			]
			"compile" => [
				<id: "it.simonvic.MyLibrary", version: <4,2,0>>
				<id: "org.some.useful.Library", version: <"2024.exp">>
			]
		]
		onBuild: ::{
			"I'm building MyApplication!" -> _out
		}
	>
}

package() => Package {
	=> <
		format: JAR
		include: ["*.*"]
		exclude: [".git" ".gitignore"]
		onPackage: ::(package File) {
			"Package complete" -> _out
			"Publishing the package" -> _out
			publish(package, "https://some.website.com")
			"Done" -> _out
		}
	>
}
```

## @candidate Aside documentation

A function with a complex behavior may require lots of comments and
documentation to describe it.

Interleaving comments/documentation with code may hinder readability (for both
code and documentation)

From the [giovi implementation of the Konway's game of
life](https://github.com/simonvic/GioviExamples/blob/main/game_of_life_random.giovi)

```ruby
#? Abstraction struct that represents the state of a generation
State <

	#? Actual state data (a matrix of cells)
	state [[Int]]

	#? Convert the state to a text representation using braille characters
	#? - parameters:
	#?	- state: the state to convert
	#? - returns: text representation
	toBraille(state [[Int]]) => Text {
		output Text
		rows Int <- state._count
		columns Int <- state.0._count
		# Iterate the 3 rows and
		for chunkRowIdx in 0..rows-1..3 do {
			# and 2 columns (3x2 chunk) that makes a braille character
			for chunkColIdx in 0..columns-1..2 do {
				#? Binary of braille char index
				"0b" -> char Text
				# Iterate first and second column of the chunk
				for colIdx in chunkColIdx..chunkColIdx + 1 do {
					# Iterate first, second and third row of the chunk's column
					for rowIdx in chunkRowIdx..chunkRowIdx + 2 do {
						if rowIdx >= rows | colIdx >= columns do {
							char +<- "0"
						} else if state.{rowIdx}.{colIdx} {
							<= 0 do char +<- "0";
							>= 1 do char +<- "1";
						}
					}
				}
				output +<- CODEX.{char as Int}
			}
			output +<- "\n"
		}
		=> output
	}
>
```

Alternatively, we can put comments/documentations aside.

Pros:
- We can read uninterrupted both the code and documentation in parallel.
- More efficient use of screen widths
- When commenting a statement or a line of code, the comment could be above,
but it might be ambiguous: is it related to the statement before or after the
comment?
- Incentivize writing vertical code which is better for reading, visualizing on
narrow screens (splits), easier to document, easier to diff
- who documents as soon as you write code? This allows to add documentation
after the code has been written, without heavily modifying the code structure

Cons:
- hinders writing; mainly suited for "stable" code that doesn't change
- requires tooling for formatting
- how to handle comments spanning on multiple lines?
- it's ugly af

```ruby
State <                                                                        #?< Abstraction struct that represents the state of a generation

	state [[Int]]                                                              #?< Actual state data (a matrix of cells)

	toBraille(                                                                 #?< Convert the state to a text representation using braille characters
		state [[Int]]                                                          #?< the state to convert
	) => Text {                                                                #?< text representation
		output Text
		rows Int <- state._count
		columns Int <- state.0._count
		for chunkRowIdx in 0..rows-1..3 do {                                   # Iterate the 3 rows and
			for chunkColIdx in 0..columns-1..2 do {                            # and 2 columns (3x2 chunk) that makes a braille character
				"0b" -> char Text                                              #?< Binary of braille char index
				for colIdx in chunkColIdx..chunkColIdx + 1 do {                # Iterate first and second column of the chunk
					for rowIdx in chunkRowIdx..chunkRowIdx + 2 do {            # Iterate first, second and third row of the chunk's column
						if rowIdx >= rows | colIdx >= columns do {
							char +<- "0"
						} else if state.{rowIdx}.{colIdx} {
							<= 0 do char +<- "0";
							>= 1 do char +<- "1";
						}
					}
				}
				output +<- CODEX.{char as Int}
			}
			output +<- "\n"
		}
		=> output
	}
>
```

### Alternative easier to write syntax

```ruby
State <                                                                        #?? Abstraction struct that represents the state of a generation

	state [[Int]]                                                              #?? Actual state data (a matrix of cells)

	toBraille(                                                                 #?? Convert the state to a text representation using braille characters
		state [[Int]]                                                          #?? the state to convert
	) => Text {                                                                #?? text representation
		output Text
		rows Int <- state._count
		columns Int <- state.0._count
		for chunkRowIdx in 0..rows-1..3 do {                                   # Iterate the 3 rows and
			for chunkColIdx in 0..columns-1..2 do {                            # and 2 columns (3x2 chunk) that makes a braille character
				"0b" -> char Text                                              #?? Binary of braille char index
				for colIdx in chunkColIdx..chunkColIdx + 1 do {                # Iterate first and second column of the chunk
					for rowIdx in chunkRowIdx..chunkRowIdx + 2 do {            # Iterate first, second and third row of the chunk's column
						if rowIdx >= rows | colIdx >= columns do {
							char +<- "0"
						} else if state.{rowIdx}.{colIdx} {
							<= 0 do char +<- "0";
							>= 1 do char +<- "1";
						}
					}
				}
				output +<- CODEX.{char as Int}
			}
			output +<- "\n"
		}
		=> output
	}
>
```

## @candidate Function documentation alternatives

default

```ruby
#? Sum two numbers
#? - parameters:
#?	- x: first operand
#?	- y: second operand
#? - returns: sum of x and y
sum(x Int, y Int) => Int {
	=> x + y
}
```

inline

```ruby
#? Sum two numbers
sum(
	#? first operand
	x Int,
	#? second operand
	y Int,
#? the sum of x and y
) => Int {
	=> x + y
}
```

aside

```ruby
#? Sum two integer numbers
sum(
	x Int, #?< Some random value
	y Int, #?< Some other random value
) => Int { #?< Returns the sum of x and y
	=> x + y
}
```

## @candidate Pipe operator

```ruby
reverse(t Text) => Text {}
split(t Text, separator Text) => [Text] {}
countLetters(a [Text]) => [Int] {}
sum(a [Int]) => Int {}

"Hello world my name is Simone"
>> reverse(_)
>> split(_, " ")
>> countLetters(_)
>> sum(_)

"Hello world" >> reverse(_) >> split(_) >> countLetters(_) >> sum(_)
```

```ruby
# textual alternative
"Hello world my name is Simone"
then reverse(_)
then split(_)
then filter(_, ::(i) => i =~ "aeiou")
then map(_, ::(i) => "($i)")
then countLetters(_)
then sum(_)

"Hello world" then reverse(_) then split(_) then countLetters(_) then sum(_)
```

```ruby
filter(a [Text], f ::(Text) => Bool) => [Text] {}
map(a [Text], f ::(Text) => Text) => [Text] {}

"Hello world my name is Simone"
>> reverse(_)
>> split(_)
>> filter(_, ::(i) => i =~ "aeiou")
>> map(_, ::(i) => "($i)")
>> countLetters(_)
>> sum(_)
```


## @candidate ref keyword

```ruby
ref {}
ref (){}
ref ()
ref () {} 
ref () => Int {}


f ref() <- ref {}

foo(){}
ref foo -> _out
```

```ruby
foo(ref x Int) => Int { }
x Int
foo(ref x)
```

## @candidate super abstract types

```ruby
n Number
n <- 69n
n <- 69i
n <- 69r

a Any
a <- 69
a <- "hello"
a <- [1 2 3]
a <- <"hello" 69 true>
```

## @candidate self support in function refs

```ruby
Foo <
	i Int

	foo ::(self) => self default ::(self) => self {
		=> self.i
	}
>
```

## @candidate safe dot access

```ruby
i Int <- someTuple?someField?someOtherField
# if any of the access fails, short circuit and return void, default or something
```

> @candidate accessing a value with an unknown identifier will return a Void value.
> 
> ```ruby
> Color <r Int, g Int, b Int>
> color Color
> color.foo -> _out # void
> if color.foo is not Void do {
> 	color.foo -> _out
> }
> if color.r is red Int do {
> 	red -> _out
> }
> if color.r {
> 	is red Int do red -> _out
> 	is red Real do red -> _out
> 	is red Natural do red -> _out
> 	is Void do "field r not present" -> _out
> }
> ```

## @candidate Docs part of the code

Docs are parsed like code and not skipped.
Can be read with "reflection".

```ruby
#? This function does something
someFun() {}

someFun._doc -> _out
someFun.# -> _out
someFun.? -> _out
```

It might return a struct made of the various parts of a doc

```ruby
#? This function computes the sum of two numbers
#? @param x first operant
#? @param y second operant
#? @return the sum of x and y
sum(x Int, y Int) {=> x + y}
sum._doc -> doc Doc
doc.body -> _out
doc.params.0 -> _out
doc.params.1 -> _out
doc.return -> _out
```

## @candidate(explicit_decl_keyword) More explicit keyword for definition/declaration

Current:

```giovi
module SomeModule {
	const PI <- 3.14

	someFunction() => Text {
		=> "hello world"
	}

	SomeStruct <x Int, y Int>

	SomeOtherStruct <
		x Int
		y Int

		const TAU <- PI * 2

		self swap() {
			temp Int <- self.x
			self.x <- self.y
			self.y <- self.x
		}
	>
}
```

vs dedicated keywords:

```giovi
module SomeModule {
	const PI <- 3.14

	function someFunction() => Text {
		=> "hello world"
	}

	struct SomeStruct <x Int, y Int>

	struct SomeOtherStruct <
		var x Int
		var y Int

		const TAU <- PI * 2

		self function swap() {
			var temp Int <- self.x
			self.x <- self.y
			self.y <- self.x
		}
	>
}
```

vs generic def:

```giovi
def SomeModule {
	def PI <- 3.14

	def someFunction() => Text {
		=> "hello world"
	}

	def SomeStruct <x Int, y Int>

	def SomeOtherStruct <
		x Int
		y Int

		def TAU <- PI * 2

		def self sum() => Int {
			=> x + y
		}
	>
}
```

More consistent but a lot more noisy

## @candidate Function and Type instantiation disambiguation

A lot more consistent with product types declaration and instantiation

It also fixes ambiguation with types and list of types

```giovi
Point<x Int, y Int>
point Point
point <- Point.<x:1 y:2>

foo tuple<Int Int>
foo <- tuple.<1 2>

bar record<x Int y Int>
bar <- record.<x:1 y:2>

calculator function(x Int, y Int) => Int
calculator <- function.(x Int, y Int) => Int {
	=> x + y
}
calculator <- function.{ => x - y }
# allow old :: syntax?
# function.someIdentifier looks bad

someType type
someType <- type.Int

listOfTypes [type]
listOfTypes <- [type.Int, type.Real]
listOfTypes <- [type.[Int], type.[Real]]

someListType type []
someListType <- type.[Int]

someMapType type [=>]
someMapType <- type.[Text=>Int]
```

### @candidate Same for list and maps?

```giovi
someList list[Int]
someList <- list.[1 2 3]

someMap map[Text=>Int]
someMap <- map.["a"=>1 "b"=>2 "c"=>3]
```

### @candidate Alternative syntax with keywords

More consistent with "braces as code things" philosophy

```giovi
_out <- type{Int}
_out <- type{[Int]}
_out <- function{(x Int, y Int) => Int { => x + y }}
_out <- function{{"hello world" -> _out}}
_out <- list{[1 2 3]}
_out <- map{["a"=>1 "b"=>2 "c"=>3]}
_out <- tuple{<1 2 3>}
_out <- record{<x:1 y:2 z:3>}
_out <- Point{<x:1 y:2 z:3>}
```

```giovi
# ambiguitiy between definition and instantiation expression
someVariable type{Int}
someVariable type{[Int]}
someVariable function{(x Int, y Int) => Int}
someVariable function{(x Int, y Int)}
someVariable list{[Int]}
someVariable map{[Text=>Int]}
someVariable tuple{<Int Int Int>}
someVariable record{<x Int, y Int, z Int>}
someVariable Point
```

### @candidate Optional keyword for non primitive types

```giovi
# collection types
someList [Int]
someMap [Text=>Int]
```

### @candidate(requires:explicit_decl_keyword) Product types

This conflicts with product iterators. Eventually product types won't be
allowed in iterators

With mandatory comma

```giovi
someTuple <Int, Text>
someRecord <foo Int, bar Text>
```

Alternatively

```giovi
# product types
someTuple <Int Text>
someRecord <foo:Int bar:Text>
```

## @candidate Use semicolon for instantiation

```ruby
Point<x Int, y Int>
origin Point
origin <- Point:<x:0, y:0>
```

### together with instantiation disambiguation

```giovi
Point<x Int, y Int>
point Point
point <- Point:<x:1 y:2>

foo Tuple<Int Int>
foo <- Tuple:<1 2>

bar Record<x Int y Int>
bar <- Record:<x:1 y:2>

calculator Function(x Int, y Int) => Int
calculator <- Function:(x Int, y Int) => Int {
	=> x + y
}
calculator <- Function:{ => x - y }

someType Type
someType <- Type:Int

listOfTypes [Type]
listOfTypes <- [Type=>Int, Type=>Real]
listOfTypes <- [Type=>[Int], Type=>[Real]]

someListType Type []
someListType <- Type:[Int]

someMapType Type [=>]
someMapType <- Type=>[Text=>Int]

# for even more consistency:
Point<x Int, y Int>
point Point
point <- Struct:Point:<x:1 y:2>
```

#### with keywords

```giovi
Point<x Int, y Int>
point Point
point <- Point:<x:1 y:2>

foo tuple<Int Int>
foo <- tuple:<1 2>

bar record<x Int y Int>
bar <- record:<x:1 y:2>

calculator function(x Int, y Int) => Int
calculator <- function:(x Int, y Int) => Int {
	=> x + y
}
calculator <- function:{ => x - y }

someType type
someType <- type:Int

listOfTypes [type]
listOfTypes <- [type:Int, type:Real]
listOfTypes <- [type:[Int], type:[Real]]

someListType type []
someListType <- type:[Int]

someMapType type [=>]
someMapType <- type:[Text=>Int]

# for even more consistency:
Point<x Int, y Int>
point Point
point <- struct:Point:<x:1 y:2>
```

## @candidate Type, struct invocation (constructor)

Allow the invocation to be applied to types or struct. This could be seen as
constructor invocation so we could expose function-like parameters for product
types

If a constructor is not defined, the canonical constructor signature is with
all fields as optional

```giovi
Point <
	x Int default 69
	y Int default 420
>
p Point <- Point() # <69, 420>
```

```giovi
Point <
	x Int
	y Int

	# strawman syntax
	self(x Int, y Int) => self {
		=> Point.<x:x, y:y>
	}

>
p Point <- Point(y:2) # ERROR: x not specified
```

## @candidate At keyword

```ruby
for name at index in someList do something()
someList at 1 -> _out
```

## @candidate Multiple aliases

Like for the imports

```ruby
alias [
	giovi.util.Random::integer as randInt
	giovi.util.Random::real as randReal
]
```

## @candidate Import/alias "glob" pattern

```ruby
import giovi.util.[
	Random
	Math
	Color
]

alias giovi.util.Ansi::[
	moveTo as ansiMoveTo
	fg as ansiFG
	bg as ansiBG
]
```

## @candidate Conditional import

```ruby
try import "$foo"

if something do import "$foo" # ?????
```

## @candidate Default access operator

For consistency, `._default` could be used on types for spawning, and
`.default` to get its default

Or we use default as rhs

```giovi
default.Int -> _out
```

## @candidate List initialization

with functions (like lamdas in jep)

```ruby
someList [Int] <- [ ::(i Int) => Int do {=> i * 2} ]
someOtherList  <- [ ::{=> i * 2} ]
```

with `for` (like in python)

```ruby
someList [Int] <- [ for i in 0..10 do => i * 2 ]
```

Extend the behaviour to maps as well?

## @candidate Empty record syntax

Like for empty maps, it can be used to disambiguate with empty tuple (but is it
necessary? probably not, but it is consistent)

```ruby
<:> -> _out
```

## @candidate Alternative Struct default override syntax

```giovi
# with tuple
struct Person <
	name Text
	surname Text
	age Int
> default <
	"Nobody"
	Text.default
	18
>
```

```giovi
# with record
struct Person <
	name Text
	surname Text
	age Int
> default <
	name: "Nobody"
	age: 18
>
```

## @candidate Visibility modifiers

Instead of having a small set of predefined modifiers (e.g. public, private,
protected), the visibility can be controlled with much more granularity

```giovi
module SomeModule {

 	# defaults to everyone (public)
	visible struct Color <

		# only visible to this struct
		visible(struct) red Int
		visible(struct) green Int
		visible(struct) blue Int

		# visible only to this module (SomeModule)
		# strawman syntax
		visible(module) self toRGB() => Int { => 69 }
	>

	# visible only to SomeModule and SomeOtherModule
	visible(SomeModule,SomeOtherModule) newColor(r Int, g Int, b Int) => Color {
		=> <r g b>
	}
}

# only visible to this module (file module)
visible(module) module SomeOtherModule {
	SomeModule.newColor(1,2,3) -> someColor Color
	someColor.toRgb() -> _out # ERROR: toRgb is only visible to module SomeModule
}
```

With symbol

```giovi
module SomeModule {

 	# defaults to everyone (public)
	struct Color <

		# only visible to this struct
		@(struct) red Int
		@(struct) green Int
		@(struct) blue Int

		# visible only to this module (SomeModule)
		# strawman syntax
		@(module) self toRGB() => Int { => 69 }
	>

	# visible only to SomeModule and SomeOtherModule
	@(SomeModule,SomeOtherModule) newColor(r Int, g Int, b Int) => Color {
		=> <r g b>
	}
}

# only visible to this module (file module)
@(module) module SomeOtherModule {
	SomeModule.newColor(1,2,3) -> someColor Color
	someColor.toRgb() -> _out # ERROR: toRgb is only visible to module SomeModule
}
```

Or with some kind of "preprocessor directive" / annotation system

## @candidate Immutable tuples and records

if feat/redir_rework is done, and list and maps are made "immutable", tuples
and records could be made immutable as well, with the exception of structs

## @candidate Named return

Functions formal parameters have a name, why not the return as well? It better
explains that is the meaning of the value that is being returned, in case the
function name is ambiguous

```ruby
darken(color Color) => darkenedColor Color {
	darkenedColor.r *<- 0.5
	darkenedColor.g *<- 0.5
	darkenedColor.b *<- 0.5
	=> darkenedColor
}
```

## @candidate Function composition/concatenation operators

```ruby
trim(t Text) => Text { => t.trim(); }
lowercase(t Text) => Text { => t.lowercase(); }
{trim+lowercase}("   HELLO WORLD    ") -> _out # "hello world"
```

## @candidate `with` statement

Similar to try-with resources

```ruby
with x Int do {
	x -> _out
}
with alias giovi.util.random.Integer as randInt do {
	randInt() -> _out
}
```

## @candidate Function return type bivariance

If we allow implicit information loss in this instance, we could "safely" allow
bivariance on the return type.

```giovi
getPoint3D() => <Int, Int, Int> { => <1 2 3> }

getPoint2D ::() => <Int, Int>
getPoint2D <- getPoint3D

getPoint2D() -> <Int, Int> # it's safe, but we're implicitly discarding the third value
```

Alternatively, we could use some syntax sugar to ease downcasting

```giovi
getPoint3D <- getPoint2D as getPoint3D.type

getPoint3D <- function(() => Int)

# like rust
getPoint3D into -> getPoint2D
getPoint2D <- into getPoint2D
```

### @candidate Default return value

Would allow explicit bivariance on return type

```giovi
produceInt ::() => Int default 69
produceInt <- ::{
	=> 420
}
produceInt() -> _out # 420

produceInt <- ::{
	"hello world" -> _out
	# no return statement; defaults to 69
}
produceInt() -> _out # 69
```

Syntax conflict with function references variable declaration

```giovi
produceInt ::() => Int default 69 # what precendence?
```

## @candidate(label_separator) Different label separator

if types are separated with `:`, labels could be separated with `=`

```ruby
simon:Person.<name="Simone", age=26, favoriteColor=<255, 0, 0>>
simon -> <name=arg1, favoriteColor=arg2, age=arg3>

processPizzaOrder(
	ofType = type:Text,
	atTable = tableNumber:Int,
	withPineapple = hasPineapple:Bool,
) {
	if hasPineapple do return
	makePizza(type) -> pizza:Pizza
	serve(pizza, tableNumber)
}

processPizzaOrder(
	ofType = "Diavola",
	atTable = 69,
	withPineapple = false
)
```

### @candidate Different equal sign

To avoid ambiguity, eventually change `=` to `==`

```ruby
foo(label=val)
foo(notLabel==val)
```

## @candidate Explicit environment access

```giovi
var.foo -> _out
const.foo -> _out
function.foo -> _out
struct.foo -> _out
module.foo -> _out
type.foo -> _out
```

```giovi
var(foo) -> _out
const(foo) -> _out
function(foo) -> _out
struct(foo) -> _out
module(foo) -> _out
type(foo) -> _out
```

```giovi
var{foo} -> _out
const{foo} -> _out
function{foo} -> _out
struct{foo} -> _out
module{foo} -> _out
type{foo} -> _out
```

## @candidate Keywords in patterns

```giovi
Person <
	name Text
	age Int
	foo ::()
>

Person.<> -> <var name, const AGE Int, function foo ::()>
AGE -> _out
```

## @candidate closures

as an actual closure

```giovi
funcs [function()=>Int]
for i in 0..10 do {
	# strawman syntax
	funcs +<- closure.() => Int { => i^2 }
}
{funcs.2}() -> _out # 9
{funcs.3}() -> _out # 16
```

or via constant arguments

```giovi
funcs [function(const i Int)=>Int]
for i in 0..10 do {
	# strawman syntax
	funcs +<- function.(i) => Int { => i^2 }
}
{funcs.2}() -> _out # 9
{funcs.3}() -> _out # 16
```

or via const keyword

```giovi
funcs [const function(i Int)=>Int]
for i in 0..10 do {
	# strawman syntax
	funcs +<- const function.(i) => Int { => i^2 }
}
{funcs.2}() -> _out # 9
{funcs.3}() -> _out # 16
```

## @candidate(requires:type_rel_op) List patterns

```ruby
csv / "," -> [first, second, third]
if someList {
	is [a, b, c] do -> "[$a $b $c]" -> _out
	is [_, b] do -> "[_ $b]" -> _out
	is [foo] do -> "[foo]" -> _out
	is type.[foo] do -> "the type is foo" -> _out
}
```

How to specify type?

```ruby
csv / "," -> [first, second, third][Text]
if someList {
	is [a, b, c][Int] do -> "[$a $b $c]" -> _out
	is [_, b][Real] do -> "[_ $b]" -> _out
	is [foo][Text] do -> "[foo]" -> _out
	is type.[foo] do -> "the type is foo" -> _out
}
```

Also is ambiguous with iterator pattern

```ruby
for [a,b,c] in matrix do a -> _out # first cell
for [a] in matrix do a -> _out # ????
```

## @candidate Reserved identifiers for arguments

```ruby
# giovi foo.giovi a b c
_0 -> _out # giovi
_1 -> _out # foo.giovi
_2 -> _out # a
_3 -> _out # b
_4 -> _out # c
```

or with args

```ruby
# giovi foo.giovi a b c
_args.0 -> _out # giovi
_args.1 -> _out # foo.giovi
_args.2 -> _out # a
_args.3 -> _out # b
_args.4 -> _out # c
```

## @candidate Type inference from default

```ruby
var foo default 69
```

<!-- 
vim: noet
-->

