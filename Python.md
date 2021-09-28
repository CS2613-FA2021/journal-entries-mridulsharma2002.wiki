This is the Wiki for Python where I'll be adding code and information as I learn it. 

# Syntax and Semantics 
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
| `num test`| Invalid Syntax (variable name should not that any spaces, use `_`) |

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

## Comments
Using comments when writing code not allows you or any user to understand the logic behind the code. To write comments you must include a `#` before.

### Example: A comment about the code.
````python
# Assigning numeric value to variable 'num'
num = 23
````

# Data Structures and Libraries


## Math
Just like java, you can use the built in functions to execute math problems in python. See the following examples for further clarification. To see all the different functions you can visit the [Python library](https://docs.python.org/3/library/).

````python
# Taking the log with base 10 of 20.
log_test = math.log(20)

# Taking the cos of 45
num = 45
cos_test = math.cos(num)

# If you'd like to use pi use:
real_pi = math.pi
````

## Methods
After defining your variables to start using them you need to implement methods in your code. You can call methods to repeat an action as many times as you'd like. To start your method, type `def` followed by the method name, parameters, and finally a `:`. When using your method, you don't put the `:` at the end. Then, you simply write the method name and fill in the parameters with appropriate values (if needed). Also, just like java the variables you define or in the method or parameters and local and cannot be used out the method block. 

### Example: Making a method that prints out whatever is in the parameters three times. 
````python
def print_thrice(var):
print(var)
print(var)
print(var)

print_thrice('Hello World')
````
### Output: 
````python
Hello World
Hello World
Hello World
````



# Under the hood 

Unlike java, you don't need to compile your code every time you want to run it. There are two ways to test code in python. 

## Interactive Mode
The first way is called interactive mode which can be accessed straight through the terminal window. The steps are as follows:
1. Open command prompt
2. Type in python3
3. After the `>>>` type in the code you wish to see the output of.
4. At the end, type `exit()` to exit from the interactive mode. 

Things to note: This mode is helpful when working with small blocks of code and to quickly see if the code gives the desired output. 

## Traditional Mode
The second way is after writing the code in any software and saving it as a python file. For that just add ".py" after the name of the file. Then in the terminal window type "python3 ", and the name of your file including the ".py"

### Example: The following is a block of code saved as test.py.

````python
word = 'hello world'
print(word)
`````
### Input:
````` command prompt
python3 test.py
`````
### Output:
````` command prompt
hello world
`````