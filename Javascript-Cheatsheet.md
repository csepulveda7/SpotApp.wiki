## Introduction
### console.log()
The `console.log()` method is used to log or print messages to the console. It can also be used to print objects and other info.
```javascript
console.log('Hi there!');
// Prints: Hi there!
```

### JavaScript
JavaScript is a programming language that powers the dynamic behavior on most websites. Alongside HTML and CSS, it is a core technology that makes the web run.

### Methods
Methods return information about an object, and are called by appending an instance with a period `.`, the method name, and parentheses.
```javascript
// Returns a number between 0 and 1
Math.random();
```

### Libraries
Libraries contain methods that can be called by appending the library name with a period `.`, the method name, and a set of parentheses.
```javascript
Math.random();
// ☝️ Math is the library
```
### Numbers
Numbers are a primitive data type. They include the set of all integers and floating-point numbers.
```javascript
let amount = 6;
let price = 4.99;
```
### String .length
The `.length` property of a string returns the number of characters that make up the string.
```javascript
let message = 'good nite';
console.log(message.length);
// Prints: 9
 
console.log('howdy'.length);
// Prints: 5
```
### Data Instances
When a new piece of data is introduced into a JavaScript program, the program keeps track of it in an instance of that data type. An instance is an individual case of a data type.

### Data Types
JavaScript variables can hold many data types: numbers, strings, objects and more:
```javascript
var length = 16;                               // Number
var lastName = "Johnson";                      // String
var x = {firstName:"John", lastName:"Doe"};    // Object
```

### Booleans
Booleans are a primitive data type. They can be either `true` or `false`.
```javascript
let lateToWork = true;
```

### Null
Null is a primitive data type. It represents the intentional absence of value. In code, it is represented as `null`.
```javascript
let x = null;
```

### Strings
Strings are a primitive data type. They are any grouping of characters (letters, spaces, numbers, or symbols) surrounded by single quotes `'` or double quotes `"`.
```javascript
let single = 'Wheres my bandit hat?';
let double = "Wheres my bandit hat?";
```
### String Interpolation
String interpolation is the process of evaluating string literals containing one or more placeholders (expressions, variables, etc).

It can be performed using template literals: `text ${expression} text`.
```javascript
let age = 7;
 
// String concatenation
'Tommy is ' + age + ' years old.';
 
// String interpolation
`Tommy is ${age} years old.`;
```

### Variables
Variables are used whenever there’s a need to store a piece of data. A variable contains data that can be used in the program elsewhere. Using variables also ensures code re-usability since it can be used to replace the same value in multiple places.
```javascript
// examples of variables
let name = "Tammy";
const found = false;
var age = 3;
console.log(name, found, age);
// Tammy, false, 3
```

### Undefined
`undefined` is a primitive JavaScript value that represents the lack of a defined value. Variables that are declared but not initialized to a value will have the value `undefined`
```javascript
var a;
 
console.log(a); 
// Prints: undefined
```
### Declaring Variables
To declare a variable in JavaScript, any of these three keywords can be used along with a variable name:
* `var` is used in pre-ES6 versions of JavaScript. (Do not use plz ☺️)
* `let` is the preferred way to declare a variable when it can be reassigned.
* `const` is the preferred way to declare a variable with a constant value.
```javascript
var age;
let weight;
const numberOfFingers = 20;
```
### Template Literals
Template literals are strings that allow embedded expressions, `${expression}`. While regular strings use single `'` or double `"` quotes, template literals use backticks instead.
```javascript
let name = "Codecademy";
console.log(`Hello, ${name}`); 
// Prints: Hello, Codecademy
 
console.log(`Billy is ${6+8} years old.`) 
// Prints: Billy is 14 years old.
```
### let Keyword
`let` creates a local variable in JavaScript & can be re-assigned. Initialization during the declaration of a `let` variable is optional. A `let` variable will contain `undefined` if nothing is assigned to it.
```javascript
let count; 
console.log(count); // Prints: undefined
count = 10;
console.log(count); // Prints: 10
```
### const Keyword
A constant variable can be declared using the keyword `const`. It must have an assignment. Any attempt of re-assigning a `const` variable will result in a JavaScript runtime error.
```javascript
const numberOfColumns = 4;
numberOfColumns = 8;
// TypeError: Assignment to constant variable.
```
### String Concatenation
In JavaScript, multiple strings can be concatenated together using the `+` operator. In the example, multiple strings and variables containing string values have been concatenated. After the execution of the code block, the `displayText` variable will contain the concatenated string.
```javascript
let service = 'credit card';
let month = 'May 30th'; 
let displayText = 'Your ' + service  + ' bill is due on ' +  month + '.';
 
console.log(displayText);
// Prints: Your credit card bill is due on May 30th.
```
## Conditionals
### if & else statements
```javascript
const isTaskCompleted = false;
 
if (isTaskCompleted) {
  console.log('Task completed');
} else {
  console.log('Task incomplete');
}
```

### Ternary Operator
The ternary operator allows for a compact syntax in the case of binary (choosing between two choices) decisions. It accepts a condition followed by a `?` operator, and then two expressions separated by a `:`. If the condition evaluates to truthy, the first expression is executed, otherwise, the second expression is executed.
```javascript
let price = 10.5;
let day = "Monday";
 
day === "Monday" ? price -= 1.5 : price += 1.5;
```
### switch Statement
The `switch` statements provide a means of checking an expression against multiple `case` clauses. If a case matches, the code inside that clause is executed.

The `case` clause should finish with a `break` keyword. If no case matches but a `default` clause is included, the code inside `default` will be executed.

**Note:** If `break` is omitted from the block of a `case`, the `switch` statement will continue to check against `case` values until a `break` is encountered or the flow is broken.
```javascript
const food = 'salad';
 
switch (food) {
  case 'oyster':
    console.log('The taste of the sea 🦪');
    break;
  case 'pizza':
    console.log('A delicious pie 🍕');
    break;
  default:
    console.log('Enjoy your meal');
}
 
// Prints: Enjoy your meal
```
### Comparison Operators
Comparison operators are used to comparing two values and return `true` or `false` depending on the validity of the comparison:

* `===` strict equal
* `!==` strict not equal
* `>` greater than
* `>=` greater than or equal
* `<` less than
* `<=` less than or equal
```javascript
1 > 3       // false
3 > 1       // true
250 >= 250  // true
1 === 1     // true
1 === 2     // false
1 === '1'   // false
```
## Functions
Functions are one of the fundamental building blocks in JavaScript. A function is a reusable set of statements to perform a task or calculate a value. Functions can be passed one or more values and can return a value at the end of their execution. In order to use a function, you must define it somewhere in the scope where you wish to call it.

The example code provided contains a function that takes in 2 values and returns the sum of those numbers.
```javascript
// Defining the function:
function sum(num1, num2) {
  return num1 + num2;
}
 
// Calling the function:
sum(3, 6); // 9
```

### Arrow Functions (ES6)
Arrow function expressions were introduced in ES6. These expressions are clean and concise. The syntax for an arrow function expression does not require the `function` keyword and uses a fat arrow `=>` to separate the parameter(s) from the body. 

(Try to mainly use these throughout the frontend ☺️)

There are several variations of arrow functions:
* Arrow functions with a single parameter do not require `()` around the parameter list.
* Arrow functions with a single expression can use the concise function body which returns the result of the expression without the `return` keyword.

```javascript
// Arrow function with two arguments 
const sum = (firstParam, secondParam) => { 
  return firstParam + secondParam; 
}; 
console.log(sum(2,5)); // Prints: 7 
 
// Arrow function with no arguments 
const printHello = () => { 
  console.log('hello'); 
}; 
printHello(); // Prints: hello
 
// Arrow functions with a single argument 
const checkWeight = weight => { 
  console.log(`Baggage weight : ${weight} kilograms.`); 
}; 
checkWeight(25); // Prints: Baggage weight : 25 kilograms.
 
 
// Concise arrow functions
const multiply = (a, b) => a * b; 
console.log(multiply(2, 30)); // Prints: 60 
```
### Anonymous Functions
Anonymous functions in JavaScript do not have a name property. They can be defined using the `function` keyword or as an arrow function. See the code example for the difference between a named function and an anonymous function.
```javascript
// Named function
function rocketToMars() {
  return 'BOOM!';
}

// Anonymous function
const rocketToMars = function() {
  return 'BOOM!';
}
```
### Function Expressions
Function expressions create functions inside an expression instead of as a function declaration. They can be anonymous and/or assigned to a variable.
```javascript
const dog = function() {
  return 'Woof!';
}
```
### Function Parameters
Inputs to functions are known as parameters when a function is declared or defined. Parameters are used as variables inside the function body. When the function is called, these parameters will have the value of whatever is passed in as arguments. It is possible to define a function without parameters.
```javascript
// The parameter is name
function sayHello(name) {
  return `Hello, ${name}!`;
}
```

### return Keyword
Functions return (pass back) values using the `return` keyword. `return` ends function execution and returns the specified value to the location where it was called. A common mistake is to forget the `return` keyword, in which case the function will return `undefined` by default.
```javascript
// With return
function sum(num1, num2) {
  return num1 + num2;
}
 
// Without return, so the function doesn't output the sum
function sum(num1, num2) {
  num1 + num2;
}
```
### Function Declaration
Function declarations are used to create named functions. These functions can be called using their declared name. Function declarations are built from:

* The `function` keyword.
* The function name.
* An optional list of parameters separated by commas enclosed by a set of parentheses `()`.
* A function body enclosed in a set of curly braces `{}`.
```javascript
function add(num1, num2) {
  return num1 + num2;
}
```
### Calling Functions
Functions can be called, or executed, elsewhere in code using parentheses following the function name. When a function is called, the code inside its function body runs. Arguments are values passed into a function when it is called.
```javascript
// Defining the function
function sum(num1, num2) {
  return num1 + num2;
}
 
// Calling the function
sum(2, 4); // 6
```