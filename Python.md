This is the Wiki for Python where I'll be adding code and information as I learn it. 

# Expressions, Statements, Variables
## Variables 
A variable refers to a value. The value could be a letter, object, number, or anything. Learning how to manipulate variables in your code is the essential foundation pillar to learning any coding language.

Before learning to manipulate variables, you need to create one. In Python, an assignment statement creates a new variable and assigns it a value. Unlike Java, at the end of a statement, you don't use a ";" to mark the end. Also, you don't specify the type of variable you are creating. 

### Creating a variable named number of type int and assigning it a value of 10.
````java
int number = 10;
````

### Creating a variable named number and assigning it a value of 10.
````py
number = 10
````

### When picking a variable name these are guidelines to follow:

| Example code | Explanation |
| ------------ | ----------- |
| `num123 ` | You can use numbers and letters but you can't begin with a number. |
| `45num` | Invalid Syntax (Starts with a number)|
| `num#$` | Invalid Syntax (Includes a illegal character '#' and '$') |
| `finally`| Invalid Syntax (Uses one a Python's keywords) |

## Expressions

An expression is a combination of values, variables, and operators which the interpreter evaluates.
### Example: `x` has a value of 4 so 24-x evaluates to 20.  
````py
x = 4
````

````py
24-x
````

## Statements

A statement represents an action which the interpreter executes.
### Example: Creating a variable `y` and assigning it a word, then displaying it using `print()`.
````py
y = 'Hello World!
print(y)
````
## Mathematical Operations

When code contains more than one operation to execute, Python uses the PEDMAS acronym.
### P
Expressions in between parentheses are evaluated first. 
### E
Expressions using exponents are evaluted next.
### D & M
Expressions using multiplication and division are evaluated next.
### A & S
Expressions using addition and subtraction are evaluated next.

### Example: The first output uses proper order of operations and the second doesn't.
````py
13+2/5
````
equals 13.4 ✅
***
equals 3 ❌

## Strings 

You can `+` with two strings to add them into one. The `*` can also be used for repetition of a single string. 

### Example: Two strings `a` and `b` and added to make `c`. 
````py
a = 'Hel'
b = 'lo'
c = a+b
print(c)
print(c*4)
````
Output: Hello

### Example: `*` is used to repeat the `c` string 4 times. 
````py
c = 'Repeat'
print(c*4)
````
Output: HelloHelloHelloHello

# Compiling and Running
# Formatting Output
# File I/O
# Conditionals
# Looping
# Anonymous Functions
# Lists, Dictionaries, Tuples
# Comprehensions
# Modules
# Object-Oriented Programming
# Unit Testing with pytest