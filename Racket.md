# Syntax and Semantics

## Equality 
If you want to check if a value belongs to a certain datatype then use `<datatype>?` followed by the `value`. This procedure will return true if the value is the same as the datatype given and false if not. 

````rkt
> (null? '())
#t
> (null? (list 1 2 3))
#f
````

## Comments
Comments are a great way to describe your code or function. To add a comment in racket use `;;`.

## Variables
'define` can be used to store variables. Using `hc-append`, you can output several variables at the same time. 

````rkt
> (define r(circle 10))
O
> (define s (rectangle 20 40))
 __
|  |
|  |
 --
> (hc-append r s)
O  __
  |  |
  |  |
   --

````

## Colour/Fill 

To change the colour of a shape from black to any other you must use `(colorize )`. In the parameters you must include the shape and desired colour. If you wanted a circle with size 10 and in red you'd write:

````rkt
> (colorize (circle 10) "red")
`````

All the shapes we've made so far are hollow. If you wanted to make a filled square for instance you should use `(filled-rectangle ## ##)` with the same length and width. Like so:

`````rkt
> (colorize (filled-rectanale 10 10)
``````

# Under the hood

Racket is a scripting language. Compiles everything into bytecode and applies optimization with JIT compiler. There are 2 types of these compilers, CS and BS. Racket can be used for making macros and domain specific languages. 

# Data Structures and Libraries

## Pairs and lists

Pairs and two values that are bound together. Lists act very similar to an array in java or linked list in python. The two most common ways of defining a list is as follows:

````rkt
> (list 1 2 3)
> '(1 2 3)
````

## Libraries

Racket has many native libraries. Libraries allow interaction to and between http requests and net. 

## Primitive Data Types

Numbers, boolean, characters, strings are all primitive datatypes. 

# Supported Paradigms
Object Oriented since you can create classes and Imperative because one can create their own data structure. Very easy to debug code in racket due to the restrictions which allow for fewer bugs but it also makes tasks very hard to accomplish. 

# Insights 

All in all, racket is a very fun language to code in. There's a lot of potential within the language to create many unique programs. It is a little difficult to grasp onto at first for a beginner programmer since it's nothing like Java or Python. 
