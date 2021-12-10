# Syntax and Semantics
## Defining Functions
````Matlab
  function answer = multiply(a,b)
     answer = a*b;
end
````
## Logical Operators
Logical AND: &
Logical OR: |
Logical NOT: ~

## Comparative

equal: ==
Not equal: ~= 
Greater than: > 
Lesser than: < 
Lesser than or equal to: <= 
Greater than or equal to: >=

## Arithmetic Operators

Addition: + 
Subtraction:- 
Multiplication: * 
Division: / 
Exponentiation: ^ 


## Comments

To comment out a line use `%%` before the line of code.

# Data Structures

## Arrays

A cell array is a data type with indexed data containers called a cell that holds a value. A structural array groups similar data using data containers called fields. A vector is a one-dimensional array that holds numbers. There are two types; row and column. 

# Supported Paradigms

I believe Matlab supports procedural and object-oriented programming. Matlab uses inheritance from between classes. It can make and store methods used to create objects. It also follows a procedure when using IF and FOR blocks.

# Under the Hood

I'll be focusing on the general use of Matlab when optimizing vectors. MATLAB allocates a contiguous block of memory and stores the array data in that block when you assign a numeric or character array to a variable. In a small, distinct block of memory called a header, MATLAB maintains information about the array data, such as its class and dimensions.

# Final Thoughts

Matlab is a great programming language to learn and use. It can be used for working with math operations or using graphs to visualize data or read and write data.  I found it very similar to Racket but there are a lot of resources Matlab has online which Rakcet lacks. Overall, I'd give this language a solid 7/10. I will for sure use this for creating graphs when I have an excel sheet of data I need to visualize. 