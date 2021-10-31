## Variables

To create a variable you must use `let` followed by the variable name (case sensitive) and then a `;`. You can assign a value to it using `=` after the variable name and before the `;`. You can assign multiple variables using a comma to separate them. To make a constant variable that once assigned a value, can't change (like `final` in java), use `const` before defining the variable.
### Example: Creating a variable named num, assigning it a value of 10 and a constant variable named word and assigning it the text "Hello". Trying to change it will return an error. 

````js
let num = 10, const word = "Hello";
````

## Output
To see what value a variable is assigned to, use the `alert()` method and in the parenthesis the name of the variable in question. To print values, text, or the returned items from a method, use the `console.log()` method. To print multiple values in one line, use the `+` operator between each value.

### Example: Displaying the value of num using alert. Also, printing out "Hello world! " with the num variable.
````js
let num = 10;
alert(num);
console.log("Hello world! " + num);
````
Output:
````
10
Hello world! 10
````

## Methods 
To write a method you start off with the name and the parameters enclosed in `()` and the content of the method is in `{}`. The variables in the parameters are local and can only be used in the method. To refer to a constructor variable in a method, use the `self.`"variable name" function. 

### Example: A method called getName that takes a name as a parameter and returns it as well as a last name which would be found in the constructor.
````js
getName(name){
 alert("Name: " + name + " " + this.lastName);
}
````

While writing code I found it is very helpful to use the `split("")` method. What it does is takes the string you use with the method and split it into an array. In the parameters, you can include a string (ex. ",") to force the method to split it at those points. Most of the time you want all the different words in a body of words so you can use " " as the parameters. You can then store the strings in variables. This is very helpful when you want to use different parts of a string for different actions. 

### Example: Given a string of "Hello my name is Mridul.", the `split(" ")` method splits the string into an array, and then the code prints the first item in the array formed. Then I add a comma in the string resulting in "Hello my name is, Mridul." I also add a parameter of "," so the string spits when it reaches the "," not " ".
````js
let str = "Hello my name is Mridul.";
const myArray = str.split(" ");
alert(myArray[0]);
````
Output:
````
Hello
````
````js
let str = "Hello my name is, Mridul.";
const myArray = str.split(",");
alert(myArray[0]);
````
Output:
````
Hello my name is
````


## Class

To write code in a class, you need to define the class and constructor with the correct syntax. Use the `class` keyword and then the name of the class. All the contents of the class must be between `{}`. Each class should have a constructor and inside the constructor, you need to define all the values that need to be initialized for each object made using that constructor. After defining the name of the constructor and parameters, the contents of the constructor must be between `{}`. You must assign the variable name using `self` and `;` as shown in the example below. 
### Example: Creating a class named Hello and the constructor takes a name and stores it under the name variable. It has a sayHi method that uses the name variable and prints "Hello " and the name. 
````js
class Hello{
 constructor(name){
  this.name = name;
 }
 
 sayHi(){
  return('Hello ' + this.name);
 }
}

test = new Hello("Mridul");
alert(test.sayHi());
````
Output:
````
Hello Mridul
````
To use inheritance correctly, in the child class after the class's name, use the `extends` keyword and then the name of the parent class. If you want to use the same parameters as the parent class, use the `super` keyword, and in parenthesis add a comma-separated list of variables which should also be defined in the child class constructor. If there are new variables that need to be in the constructor then add them as you would normally. To use a method from the parent class simply call it but if you make a new method with the same name, it will override the previous one.  

### Example: A child class Bye which extends from the Hello class above. It overrides the sayHi method and prints "Bye " and the name.

````js
class Bye extends Hello{
 constructor(name){
  super(name);
 }
 
 sayHi(){
  alert("Bye " + this.name);
 }
}
test = new Bye("Helen");
test.sayHi();
````
Output:
````
Bye Helen
````

## Objects

To create a new object you start off by naming the object, putting it equal to (`=`), `new` keyword, the class name, and then adding appropriate parameters. You can also change the values of the object by putting them equal to the new value.

### Example: Creating a Hello object called changer using the class above and then changing the value to "Not Mridul".
````js
changer = new Hello("Mridul");
changer.name = "Not Mridul";
````

## Loops

The for loop for JavaScript is identical to the Java one. The parameters and basic buildup are the same as the java for loop but instead of specifying the variable that increases or decreases you can use var. It's best to understand this using an example.

### Example: Using the `split(" ")` method I'd talked about before, now I've implemented a for loop that prints out all the contents of the array created (myArray). 

````js
let str = "Hello my name is Mridul.";
const myArray = str.split(" ");
for(var i = 0; i<myArray.length; i++){
    alert(myArray[i]);
}
````
Output:
````
Hello
my
name
is
Mridul.
````

## Mathematical Operations

When code contains more than one operation to execute, Javascript uses the PEDMAS acronym.
### P
Expressions in between parentheses are evaluated first. 
### E
Expressions using exponents are evaluted next.
### D & M
Expressions using multiplication and division are evaluated next.
### A & S
Expressions using addition and subtraction are evaluated next.

### Example: The first output uses proper order of operations and the second doesn't.
````js
var num = 13+2/5;
alert(num);
````
equals 13.4 ✅
equals 3 ❌

## Strings 

You can `+` with two strings to add them into one. The `+` can also be used for the repetition of a single string when printing it. 

### Example: Two strings `a` and `b` and added to make `c`. 
````js
a = 'Hel';
b = 'lo';
c = a+b;
alert(c);
````
Output: Hello

### Example: `+` is used to repeat the `c` string 3 times. 
````js
c = 'Repeat';
alert(c + c + c);
````
Output: RepeatRepeatRepeat 

## Comments
Using comments when writing code allows you or any user to understand the logic behind the code. I find it most helpful when taking a break from coding an assignment so when I come back I know where I left off and can read the notes made for the methods I had made. To write comments you must include a `//` before for a single line comment. Use `/**` to start a comment that can extend down to many lines and then use `*/` to stop commenting. Also, you can use the `/**` and `*/` to comment out code to try incremental coding to narrow down where a problem may be occuring.

### Example: A comment about the code.
````js
//Assigning numeric value to variable 'num'
num = 23;

/**
This 
is 
a 
longer
comment
*/
````

## Time to run

To find out how long it takes for a method or block of code to run, you must use the following methods:

````js
console.time('Time');
//insert block of code or method call here 
console.timeEnd('Time');
````

# Insight (Final Thoughts)

References:
https://www.w3schools.com/js/default.asp
https://javascript.info/variables
https://javascript.info/class
https://javascript.info/class-inheritance