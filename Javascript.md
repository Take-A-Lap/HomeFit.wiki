* ## JavaScript
* pros and cons of JavaScript vs. other languages
Javascript Pros: dynamic, functional language, optimized for web development (especially chrome), compiled at run-time, can work with other languages, more of a general-purpose language (Node/Express for servers, React, Angular, other frameworks for front-end)
Javascript Cons: no true classes, requires transpiling with certain front-end frameworks, not strongly typed,
* event loop:
The event loop is a construct that issues events or messages in a program. The event loop makes a request to external or internal provider that will delay the event until the event handler is called to fulfill the request. The event loop is a program's highest level of control.
* scope / closures:
Scope is the current execution context of code. Values and functions declared inside of the scope are all executed when that specific block of code is invoked. Hoisting within scope can affect how the code runs. Scope can be global or limited to functions or even blocks inside of functions.
Closure is the ability for functions to access variables outside of their scope.
* loops:
Loops are functions that iterate through collections.
* hoisting:
Hoisting is when variables or functions are raised to the top of their lexical scopes. Variables are hoisted without their assignments, meaning they will be undefined. Functions expressions are treated the same way as they are variables assigned to functions. However, function declarations are hoisted to the top of their scopes (over variables) with their assignments. Prior to ES6, variables were declared with var and they were always hoisted to the top of their lexical scopes. However, let and const are block scoped, meaning they are hoisted only as high as their block in the scope. For example, if a variable is declared with let or const inside of an if statement, it will only be hoisted to the top of the if statement.
* instantiation patterns:
Javascript has 4 instantiation patterns to create objects: Functional, Functional-shared, Prototypal, and Pseudoclassical.
Functional: Create a function and then create an empty object inside to attach methods and properties. All of the properties are private, however, if a new instance of the object is created, it will share all of the properties and methods of the parent object. The two objects will then be pointing to separate references.
Functional-Shared: Methods are created and attached to the parent object outside of the parent object. When a new instance is created, the new instance will share all of the created methods. However, if anything is modified after the fact, then the objects will still have different references and the changes will not affect separate instances.
Prototypal: Methods are attached an object's prototype using Object.create(). All methods are available to all instances from the prototype without creating duplicates. However, the instance must be created and returned in a constructor function.
Pseudoclassical: Uses the prototype chain to create new methods on an object. It does not use the Object.create() method, rather it uses javascript's native new keyword to create a new instance. It is the most optimized of all instantiation patterns, but may also be slightly more complex.
* truthy and falsy:
Truthy and falsy are states that variables can be in. For a variable to be falsy, it must be equal to an empty string, false, 0, null, NaN, or undefined. If a variable is declared and equals something other than those 6 values, it will be considered truthy.
* type coercion:
Type coercion refers to the use of the '==' and '===' operators (or '!=' and '!=='). '==' refers to loose equality. When loose equality is used, javascript can interpret different data types. For example, the number 2 loosely equals a string of the number 2. Despite being different data types, javascript reads both as 2. However, when strict equality (===) is used, it will not look past the data types. So the number 2 and a string of the number 2 will not be equal.
* objects:
Objects are complex data types that use copy by reference. They are essentially containers to hold data types that can include other objects. No 2 objects can strictly equal each other as they are still different containers. An object is a collection inside of curly braces that stores data as a key-value pair. Arrays are object-like containers as well.
* prototypes:
A prototype is a javascript object that provides properties and methods that can be accessed by sub-classes and new instantiations of that object.
* this:
This is a keyword that refers to the current object being worked on. To determine what this refers to, we look to the left of the dot at call time. If there is nothing to the left of the dot, this refers to the global object.
* bind / currying:
Bind and currying are 2 ways to tie functions to a value. With bind, functions are tied to this at call time. Currying is the practice of binding certain arguments at the first function invocation so that they are static to all invocations allowing for others to be dynamic.
* Best practices:
Use strict equality, not loose equality.
Use higher order functions unless you don't need to.
Give clear, distinct, and identifiable variable names.
Keep code consolidated, use separation of concerns.
Use namespacing to differentiate similar values.
Minimize time complexity when possible.
Google is your friend.
Use a linter.
Minimize global usage.
Don't omit curly braces or semicolons.
Declare variables outside of a loop.
Pseudocode everything. Don't even start to write code until you've pseudocoded the problem.
Minimize using the new keyword, unless you creating a new instance of a prototype.
Learn how to use the debugger and then use it.
* Short-circuiting:
Short-circuiting is a technique for speeding up javascript processes. For example, if you are iterating through a collection to see if every value is true, we can actually check for falsehood instead. We only to check as far as the first false value. When it is found the function is ended. We have short-circuited our function and increased our efficiency.
* Switch / case: 
A switch statement is another way to write if/else statements. With a switch statement, a condition is passed in and then tested against various cases that each have their own condition. If a case matches then it will resolve based on that condition. If no case matches, the switch statement will refer to its default condition.
* Ternary operator:
The ternary operator can be used when 2 outcomes are predicated on an input condition. The condition will be input, followed by a question mark and 2 outcomes separated by a colon. For example, if a = 1 ? b : c. This is essentially saying if a = 1 then b will resolve, if not, c will resolve.
* Variables in for loops:
Variables in for loops must be declared with var or let as they have to be changeable to iterate through a collection. Variables declared within a for-loop are scoped to that loop and cannot be accessed again, once the loop ends. However, loops can access variables declared outside of their scope and those variables can still be accessed after the loop finishes.
* Recursion call stacks:
Recursion call stacks are the processes which allow a recursive function to fire. Recursion call stacks have a set limit that will prevent the recursive call from falling into an infinite loop. When that number is reached and exceeded an error message will be thrown saying maximum call stack exceeded. This prevents the program and your system from crashing.
* Namespacing:
Namespacing is the act of creating a javascript object to hold specific values and functions in order to differentiate them from other values. For example, if you have 2 sets of data and both sets of data have ids that need referencing, it can become easy to confuse them. Any easy way to fix this would be to attach them to their own namespaced objects: ObjectOne.id, ObjectTwo,id. This helps greatly with separation of concerns.
* ES6:
ES6 is the 2015 version of Javascript that brought major changes. It was designed to make javascript more closely resemble other more object-oriented languages. It brought arrow functions, classes to pseudoclassical instantiation, let/const, native functions and native promises.
* let vs const vs var:
Let, const, and var are 3 ways to declare variables. Var is the syntax for pre-ES6 javascript. All variables are declared with var when not using ES6. Var is always globally hoisted within its function scope. In ES6, let and const replace var. Let can be re-assigned, whereas const cannot. Let and const are block-scoped within their function scope.
* arrow functions:
Arrow functions are ES6 syntactic sugar for function expressions. They are essentially shorter ways to write functions. However, unlike normally written functions, this is lexically scoped inside of arrow functions rather than globally scoped.
* promises:
Promises are objects that return other objects to resolve or reject asynchronous function calls. Promises can be used to replace callbacks and avoid callback hell.
* generators:
Generators are iterative functions that look through and create generation objects until the yield keyword is invoked.
* iterators:
Iterators create a sequence to look through a collection to determine a return value.
* for-of vs. for-in loop:
For-of loops iterate over iterable objects, whereas, for-in loops iterate through a collection's (or string's) individual elements.
* classes:
Classes in JS, introduced in ES6, are nothing more than syntactic sugar to make pseudoclassical instantiation more closely resemble object classes from object-oriented languages such as Java. However, unlike in object-oriented languages, ES6 classes are just pseudoclassical instantiation patterns. 
* destructuring:
Destructing allows for the assignment of specific values in an array or an object to be assigned to variables without the need for iterations.
* string interpolation:
String interpolation is that act of modifying a string by adding dynamic variables. In Javascript this can be done in 2 ways. First, you can use normal single or double quotes and block off static sections of the string and use + signs to add in variables in between the static parts. Second, you can use back ticks to make the strings dynamic. Then you would add a $ in front of curly braces. This will allow you to add dynamic variables inside the curly braces.
* modules:
Modules are pieces of code that can be added or removed to programs to add functionality, but are not necessary for code to run. All node packages are contained within modules. Simply require or import the necessary files into your code and you are good to go.
* transpiling:
Transpiling is the act of converting code written in one programming language to another. This is commonly seen when working with front-end libraries and frameworks such as React and Angular 2+. React uses jsx which needs to transpile its code to plain javascript to run in the browser. Angular 2+ uses typescript, which also must be converted to javascript. Additionally, when ES6 released in 2015, many browsers were unable to natively run it and so the code had to be transpiled into ES5.
* Lesser-known
* Maps / Sets:
Set will add or update a property on the Map object.
* Proxies:
Proxies are objects used to demonstrate custom behaviors for operations in JS.
* Reflections:
Reflections are inspections and modifications of code at runtime. Examples of this can be checking the typeof a value or binding a function to an object.
* Augmented methods:
Augmented Methods are objects that can use methods to manipulate data types. These can either be native methods are user created methods attached to the object with the prototype keyword.
* Math:
The Math object contains math related properties and methods such as Math.random(), Math.floor(), Math.ceil(), and Math.sqrt(). They are used to compute mathematical equations and cannot be instantiated. For a complete list, refer to MDN.
* Number:
Number is a method, introduced in ES6, that converts strings of numbers to their number equivalent. It simplifies and replaces the parseInt method.
* Array:
Array is a method in javascript for working with arrays. One common method is Array.isArray() which will check a value's data type to determine if it is an array or not. Another is Array.length to check an array's length. Additionally, there are more methods that exist with Array.prototype. For a complete list, refer to MDN.
* Object (especially Object.assign):
Object can be used to call specific methods for working with objects such as Object.keys or Object.values to retrieve all of an object's keys or values, respectively, and collect them in an array. Object.assign can be used to copy all key-value pairs from input objects and collected into and returned in a new target object. Other Object methods include Object.hasOwnProperty, Object.create, and Object.prototype. A full list can be found on MDN.
* Strings and Unicode:
The String object is a wrapper for strings. You can create methods for strings and attach it to the String object using prototype. Unicode is an encoding technique for sending data. Characters have a specific unicode format. For example, utf-8 encoding is common for http requests.