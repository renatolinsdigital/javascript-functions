# JavaScript functions

*Essential notes by Renato Lins*

![Repository Banner](./img/banner.jpg)

JavaScript functions are the essential 20% of the language that delivers about 80% of the results. They let you bundle code into reusable pieces, and almost everything else in JavaScript (objects, events, asynchronous code) is built on top of them. In this guide, I'll share the essential points about functions, from basic syntax to closures and async/await, to help you understand the language better and build a foundation for good coding practices.

**How to read this guide:** the sections build on each other, so reading them in order works best. Most snippets run as-is in Node.js or in a browser console. A few use placeholder functions (like `getUser`) or the DOM to illustrate an idea, and those are pointed out where they appear.

## Table of Contents

**Part 1 - Foundations**

1. [Function Basics](#1-function-basics)
2. [Parameters and Arguments](#2-parameters-and-arguments)
3. [Hoisting](#3-hoisting)

**Part 2 - Scope and `this`**

4. [Scope](#4-scope)
5. [IIFE (Immediately Invoked Function Expression)](#5-iife-immediately-invoked-function-expression)
6. [`this`: Regular vs. Arrow Functions](#6-this-regular-vs-arrow-functions)
7. [Controlling `this` with `call`, `apply`, and `bind`](#7-controlling-this-with-call-apply-and-bind)
8. [Constructor Functions and Prototypes](#8-constructor-functions-and-prototypes)

**Part 3 - Functions as Values**

9. [Functions as First-Class Citizens](#9-functions-as-first-class-citizens)
10. [Higher-Order Functions](#10-higher-order-functions)
11. [Closures](#11-closures)

**Part 4 - Function Techniques**

12. [Pure Functions and Side Effects](#12-pure-functions-and-side-effects)
13. [Currying and Partial Application](#13-currying-and-partial-application)
14. [Function Composition](#14-function-composition)
15. [Memoization](#15-memoization)
16. [Recursion](#16-recursion)
17. [Generator Functions](#17-generator-functions)

**Part 5 - Asynchronous Functions**

18. [Callbacks](#18-callbacks)
19. [The Event Loop](#19-the-event-loop)
20. [Promises and async/await](#20-promises-and-asyncawait)

**Wrapping Up**

21. [Common Mistakes](#21-common-mistakes)
22. [Conclusion](#conclusion)

---

## Part 1 - Foundations

### 1. Function Basics

A function is a reusable block of code: it receives some input, does some work, and can return a result. There are two common ways to define one: function declarations and function expressions.

**Function declaration:** the `function` keyword, followed by a name, a list of parameters in parentheses, and a body in curly braces.

```javascript
// Defining the function
function add(x, y) {
  // Calculating the sum of x and y
  const sum = x + y;

  // Returning the calculated sum
  return sum;
}

// Calling the function and storing the returned value in a 'const'
const mySum = add(3, 7);

console.log(mySum); // Output: 10
```

In this example:

* `add` is the function name
* `(x, y)` are the **parameters**: placeholders for the data the function receives
* `3` and `7` are the **arguments**: the actual values passed in when the function is called
* `const sum = x + y;` is the function body, where the work happens
* `return sum;` sends the result back to whoever called the function

**Referencing vs. calling:** `add` (no parentheses) refers to the function itself, as a value. `add(3, 7)` *calls* it and gives you its result. This difference becomes important once we start passing functions around (sections 9 and 10).

**Return values:** `return` ends the function immediately and hands back a value. A function without a `return` (or with an empty `return;`) returns `undefined`.

```javascript
function logMessage(message) {
  console.log(message);
  // no return statement
}

const result = logMessage("Hi"); // prints "Hi"
console.log(result); // Output: undefined
```

**Function expression:** a function created as a value and assigned to a variable. You can write it with the `function` keyword or with the more modern arrow syntax (`=>`).

```javascript
// Example 1 - Using the function keyword

// Defining the function as a value (as part of an expression)
const subtract = function (x, y) {
  return x - y;
};

const mySubtract = subtract(7, 3);
console.log(mySubtract); // Output: 4
```

```javascript
// Example 2 - Using the arrow syntax

const subtract = (x, y) => x - y;

// Calling it looks exactly the same
const mySubtract = subtract(7, 3);
console.log(mySubtract); // Output: 4
```

In both examples the function is **anonymous**: there is no name after the `function` keyword. We reach it through the variable `subtract`, which holds the function as its value. JavaScript also copies the variable's name onto the function, so `subtract.name` is `"subtract"` and that name appears in error stack traces.

A function expression *can* have its own name too. That name is only visible inside the function, which is handy for recursion:

```javascript
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1);
};

console.log(factorial(4)); // Output: 24
```

**Declaration or expression?** Both work for everyday tasks, and modern engines run them equally fast. The practical differences are:

* **Hoisting:** declarations can be called before the line where they are written; expressions cannot (section 3).
* **`this`:** arrow functions handle `this` differently from regular functions (section 6).

A common style is to use declarations for main, named building blocks and `const` with arrow functions for short helpers and callbacks. Whatever you choose, be consistent.

**Arrow function syntax:** arrow functions come in two forms.

**Concise body (one-liners):** the expression after `=>` is returned automatically (an *implicit return*). No curly braces, no `return` keyword.

```javascript
const square = (x) => x * x;

// With exactly one parameter, the parentheses are optional
const double = x => x * 2;

// With no parameters, empty parentheses are required
const getRandom = () => Math.random();
```

**Block body:** curly braces `{}` allow multiple statements. In this form, `return` is required if you want to return a value.

```javascript
const greet = (timeOfDay) => {
  if (timeOfDay === "morning") {
    return "Good morning!";
  }
  return "Hello!";
};

console.log(greet("morning")); // Output: Good morning!
```

**Gotcha:** to return an object from a one-liner, wrap it in parentheses. Otherwise, JavaScript reads the curly braces as a block body.

```javascript
// Wrong: the braces are read as a block, so this returns undefined
const makeUserWrong = (name) => { name: name };

// Right: the parentheses make it an object
const makeUser = (name) => ({ name: name });

console.log(makeUserWrong("Ada")); // Output: undefined
console.log(makeUser("Ada"));      // Output: { name: 'Ada' }
```

---

### 2. Parameters and Arguments

ES6 (2015) added several features that make function inputs more flexible. First, it helps to know how JavaScript treats arguments by default.

**Missing and extra arguments:** JavaScript doesn't check how many arguments you pass. Missing ones become `undefined`; extra ones are ignored.

```javascript
function describe(name, age) {
  return `${name} is ${age}`;
}

console.log(describe("Ana"));           // Output: Ana is undefined
console.log(describe("Ana", 30, true)); // Output: Ana is 30
```

**Default parameters:** set a fallback value that is used when an argument is missing.

```javascript
function greet(name = "User") {
  return `Hello, ${name}!`;
}

console.log(greet());       // Output: Hello, User!
console.log(greet("John")); // Output: Hello, John!
```

Defaults only kick in for `undefined`. Passing `null` counts as a value: `greet(null)` returns `"Hello, null!"`.

**Rest parameters:** `...` before the last parameter collects all remaining arguments into a real array.

```javascript
function sum(...numbers) {
  // 'numbers' is an array with all the arguments passed in
  return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2, 3));        // Output: 6
console.log(sum(10, 20, 30, 40)); // Output: 100
```

**Spread syntax:** the same `...` does the opposite when *calling* a function: it expands an array into individual arguments. Rest gathers, spread expands.

```javascript
const scores = [12, 45, 7];

console.log(Math.max(...scores)); // Output: 45
// Same as: Math.max(12, 45, 7)
```

**Destructured parameters (options objects):** when a function needs several settings, accept a single object and unpack it right in the parameter list. Arguments get names, their order stops mattering, and each one can have its own default.

```javascript
function createUser({ name, role = "viewer", active = true }) {
  return `${name} (${role}, ${active ? "active" : "inactive"})`;
}

console.log(createUser({ name: "Ana" }));
// Output: Ana (viewer, active)

console.log(createUser({ role: "admin", name: "Bob" }));
// Output: Bob (admin, active)
```

Compare that with `createUser("Bob", "admin", true)`, where you need to remember what each position means.

---

### 3. Hoisting

Before running your code, the JavaScript engine scans each scope and registers its declarations. As a result, **function declarations can be called before the line where they appear**. A common way to picture this is that the declaration is "moved to the top" of its scope. The code isn't literally moved, but the effect is the same.

```javascript
greet("Alice"); // Works! Output: Hello, Alice!

function greet(name) {
  console.log(`Hello, ${name}!`);
}
```

The engine treats this as if you had written:

```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}

greet("Alice");
```

**Function expressions and arrow functions don't work this way.** Only the variable is hoisted, not the function assigned to it. What happens next depends on how the variable was declared:

```javascript
// With const or let: ReferenceError
sayHi("Alice");
// ReferenceError: Cannot access 'sayHi' before initialization

const sayHi = function (name) {
  console.log(`Hi, ${name}!`);
};
```

```javascript
// With var: TypeError (the variable exists, but it's still undefined)
sayHello("Alice");
// TypeError: sayHello is not a function

var sayHello = function (name) {
  console.log(`Hello, ${name}!`);
};
```

**The Temporal Dead Zone (TDZ):** `let` and `const` variables exist from the start of their scope, but you can't use them until the line that declares them has run. That stretch is the TDZ, and touching the variable inside it throws a `ReferenceError`:

```javascript
console.log(userName);
// ReferenceError: Cannot access 'userName' before initialization

const userName = "Alice";

console.log(userName); // Output: Alice
```

This is one reason to prefer `const`/`let` over `var`. With `var`, reading a variable too early silently gives you `undefined`. With `let`/`const`, you get a clear error right away, which pushes you toward the healthy habit of defining things before using them.

---

## Part 2 - Scope and `this`

### 4. Scope

Scope decides where a variable can be accessed. JavaScript has three main kinds:

* **Global scope:** variables declared outside any function or block are accessible everywhere.
* **Function scope:** variables declared inside a function are only accessible inside that function.
* **Block scope:** variables declared with `let` or `const` inside a block (any `{ }`, such as an `if` or a `for`) are only accessible inside that block. `var` ignores blocks and belongs to the whole function, another reason to avoid it.

```javascript
function printMessage() {
  const message = "Hello!";
  console.log(message); // Output: Hello!
}

printMessage();
console.log(message); // ReferenceError: message is not defined
```

```javascript
if (true) {
  const blockScoped = "only inside the block";
  var notBlockScoped = "leaks out of the block";
}

console.log(notBlockScoped); // Output: leaks out of the block
console.log(blockScoped);    // ReferenceError: blockScoped is not defined
```

**Lexical scope and the scope chain:** a function can use variables from the scopes that surround it *where it is written* in the code (that's what "lexical" means). To find a variable, JavaScript checks the current scope first, then the one around it, and so on up to the global scope. Inner scopes can see outward, never the other way around.

```javascript
const appName = "MyApp"; // global scope

function outer() {
  const user = "Ana"; // outer's scope

  function inner() {
    const greeting = "Hi"; // inner's scope
    // inner sees its own variables plus everything around it
    console.log(`${greeting} ${user}, welcome to ${appName}`);
  }

  inner();
  // console.log(greeting); // ReferenceError: outer can't see into inner
}

outer(); // Output: Hi Ana, welcome to MyApp
```

This rule is the foundation of closures (section 11).

**Scope vs. context:** these two are easy to mix up. *Scope* is about **which variables** a function can see, and it's fixed by where the code is written. *Context* (the value of `this`) is about **which object** a function is working with, and for regular functions it's decided when the function is called. We'll look at `this` in section 6.

---

### 5. IIFE (Immediately Invoked Function Expression)

An IIFE is a function that is defined and executed right away. Its main use is creating a private scope, so its variables don't leak into (or clash with) the global scope.

```javascript
// The first pair of parentheses turns the function into an expression;
// the final () calls it immediately
(function () {
  const privateVar = "This is private";
  console.log(privateVar); // Output: This is private
})();

console.log(privateVar); // ReferenceError: privateVar is not defined
```

The arrow version looks like this: `(() => { /* ... */ })();`

Before ES6, IIFEs were the standard way to avoid polluting the global scope. Today, block scope (`let`/`const`) and ES modules (where each file has its own scope) cover most of those cases. You'll still find IIFEs in older code, and sometimes they're used to run `async` code where top-level `await` isn't available:

```javascript
// fetchData is defined in section 20
(async () => {
  const data = await fetchData();
  console.log(data);
})();
```

---

### 6. `this`: Regular vs. Arrow Functions

`this` is a special keyword that points to the object a function is working with, its **context**. Regular functions and arrow functions get `this` in different ways:

* **Regular functions** (declarations and `function` expressions) get `this` **when they are called**, based on *how* they are called. Call one as `obj.method()` and `this` is `obj`.
* **Arrow functions** don't have their own `this`. They use the `this` of the place **where they were written**, and it never changes.

```javascript
const user = {
  firstName: "Ada",

  regular: function () {
    return this.firstName;
  },

  arrow: () => {
    // No own 'this': it uses the 'this' outside the object,
    // which is not 'user'
    return this.firstName;
  },
};

console.log(user.regular()); // Output: Ada
console.log(user.arrow());   // Output: undefined
```

So arrow functions are a poor choice for object methods. But the same behavior makes them the right choice for callbacks *inside* methods:

```javascript
const timer = {
  seconds: 0,

  // Method shorthand: same as 'startRegular: function () { ... }'
  startRegular() {
    setTimeout(function () {
      // A regular callback gets its own 'this', which is not 'timer'
      console.log(this.seconds); // Output: undefined
    }, 100);
  },

  startArrow() {
    setTimeout(() => {
      // The arrow uses the 'this' of startArrow, which is 'timer'
      console.log(this.seconds); // Output: 0
    }, 100);
  },
};

timer.startRegular();
timer.startArrow();
```

**Losing `this`:** since a regular function's `this` depends on how it's called, taking a method away from its object breaks it:

```javascript
const counter = {
  count: 5,
  getCount() {
    return this.count;
  },
};

console.log(counter.getCount()); // Output: 5

const getCount = counter.getCount; // just the function, without the object
console.log(getCount()); // Output: undefined (a TypeError in strict mode)
```

The same thing happens when you pass a method as a callback, like `setTimeout(counter.getCount, 100)`. Section 7 shows how to fix it.

**Regular vs. arrow functions at a glance:**

| | Regular function | Arrow function |
| --- | --- | --- |
| `this` | Set by how it's called | Taken from where it's written |
| As an object method | Yes | No |
| As a callback inside a method | Loses `this` unless you use `bind` | Keeps the method's `this` |
| Own `arguments` object | Yes | No (use rest parameters) |
| Can be called with `new` | Yes | No |
| Implicit return | No | Yes, with a concise body |
| Hoisted | Yes, when written as a declaration | No |

**Rule of thumb:** use regular functions (or method shorthand) for object methods and constructors. Use arrow functions for callbacks and short helpers, especially when you want to keep the surrounding `this`.

---

### 7. Controlling `this` with `call`, `apply`, and `bind`

Every regular function has three methods that let you choose its `this` yourself:

* **`.call(thisArg, arg1, arg2, ...)`** calls the function right away, with `this` set to `thisArg` and the arguments passed one by one.
* **`.apply(thisArg, [arg1, arg2, ...])`** does the same, but takes the arguments as an array.
* **`.bind(thisArg, ...args)`** doesn't call the function. It returns a **new function** with `this` (and optionally some arguments) locked in, to call later.

```javascript
const person = {
  firstName: "John",
  lastName: "Doe",
};

function greet(greeting, punctuation) {
  const fullName = `${this.firstName} ${this.lastName}`;
  console.log(`${greeting}, ${fullName}${punctuation}`);
}

greet.call(person, "Hello", "!"); // Output: Hello, John Doe!
greet.apply(person, ["Hi", "."]); // Output: Hi, John Doe.

const boundGreet = greet.bind(person);
boundGreet("Hey", "?"); // Output: Hey, John Doe?
```

**Why they're useful:**

**Fixing lost `this`:** `bind` solves the problem from section 6. A bound function keeps its `this` no matter how it's called later, which is exactly what callbacks and event handlers need.

```javascript
const counter = {
  count: 5,
  getCount() {
    return this.count;
  },
};

const getCount = counter.getCount.bind(counter);
console.log(getCount()); // Output: 5

// Typical use: button.addEventListener("click", obj.handle.bind(obj));
```

**Method borrowing:** run one object's method on another object.

```javascript
const john = {
  name: "John",
  introduce() {
    return `I'm ${this.name}`;
  },
};

const ana = { name: "Ana" }; // has no introduce method of its own

console.log(john.introduce.call(ana)); // Output: I'm Ana
```

**Partial application:** extra arguments given to `bind` are locked in as the first arguments of the new function (more on this in section 13).

```javascript
function multiply(a, b) {
  return a * b;
}

// 'this' isn't used here, so we pass null
const double = multiply.bind(null, 2);
console.log(double(5)); // Output: 10
```

Two notes:

* Arrow functions ignore `call`, `apply`, and `bind` when it comes to `this`. Their `this` always stays the one from where they were written. Passing arguments still works.
* `apply` used to be the way to pass an array as separate arguments (`Math.max.apply(null, numbers)`). Today, spread syntax does the same thing more readably: `Math.max(...numbers)`.

---

### 8. Constructor Functions and Prototypes

Regular functions can act as **constructors**: blueprints for creating many objects with the same shape. When you call a function with `new`, JavaScript:

1. creates a new, empty object,
2. links that object to the function's `prototype` (where shared methods live),
3. runs the function with `this` pointing to the new object,
4. returns the new object automatically.

```javascript
// By convention, constructor names start with a capital letter
function Person(name) {
  // 'this' is the new object being created
  this.name = name;
}

// Methods on the prototype are shared by all instances
Person.prototype.greet = function () {
  console.log(`Hello, my name is ${this.name}`);
};

const person1 = new Person("Alice");
const person2 = new Person("Bob");

person1.greet(); // Output: Hello, my name is Alice
person2.greet(); // Output: Hello, my name is Bob

// Both instances share the exact same greet function
console.log(person1.greet === person2.greet); // Output: true
```

**Why put methods on the prototype?** If `greet` were created inside the constructor (`this.greet = function () { ... }`), every instance would get its own copy. On the prototype, a single copy is shared by all instances. When you call `person1.greet()`, JavaScript doesn't find `greet` on `person1` itself, so it looks in `Person.prototype` and finds it there. This lookup is called the **prototype chain**.

Arrow functions can't be constructors (`new` throws a `TypeError`), and they shouldn't be used as prototype methods, because they wouldn't receive the instance as `this`.

**Classes are built on this:** the ES6 `class` syntax is a cleaner way to write the same thing. Under the hood, it still creates a constructor function and puts the methods on its prototype.

```javascript
class Person {
  constructor(name) {
    this.name = name;
  }

  greet() {
    console.log(`Hello, my name is ${this.name}`);
  }
}

const person1 = new Person("Alice");
person1.greet(); // Output: Hello, my name is Alice

console.log(typeof Person); // Output: function
```

In new code, prefer `class`. Knowing the constructor-and-prototype version shows you what classes actually do, and helps you read older code.

---

## Part 3 - Functions as Values

### 9. Functions as First-Class Citizens

In JavaScript, functions are **first-class citizens**: they are values, just like numbers, strings, or objects. Anything you can do with a value, you can do with a function:

```javascript
// 1. Assign it to a variable
const sayHi = () => "Hi!";

// 2. Store it in objects and arrays
const tools = { shout: (text) => text.toUpperCase() };
const list = [sayHi, tools.shout];

console.log(tools.shout("hey")); // Output: HEY
console.log(list[0]());          // Output: Hi!

// 3. Pass it as an argument to another function
function run(fn) {
  return fn();
}
console.log(run(sayHi)); // Output: Hi!

// 4. Return it from another function
function makeGreeter(greeting) {
  return (name) => `${greeting}, ${name}!`;
}
const sayHello = makeGreeter("Hello");
console.log(sayHello("Ana")); // Output: Hello, Ana!
```

Functions are actually a special kind of object (one you can call), so they even have properties: `sayHi.name` is `"sayHi"`.

Points 3 and 4 have names of their own. A function that receives or returns another function is a **higher-order function** (section 10). A returned function that remembers variables from where it was created is a **closure** (section 11). Together, they make JavaScript a great fit for functional programming.

**Passing vs. calling, again:** `run(sayHi)` passes the function itself. `run(sayHi())` would call `sayHi` first and pass its result, the string `"Hi!"`, and `run` would then fail with `TypeError: fn is not a function`.

---

### 10. Higher-Order Functions

A **higher-order function** is a function that takes another function as an argument, returns a function, or both. A function passed in as an argument is usually called a **callback**.

```javascript
function operateOnArray(arr, operation) {
  const result = [];
  for (const item of arr) {
    result.push(operation(item));
  }
  return result;
}

const numbers = [1, 2, 3];
const doubled = operateOnArray(numbers, (x) => x * 2);

console.log(doubled); // Output: [2, 4, 6]
```

Here, `operateOnArray` is the higher-order function. The callback `(x) => x * 2` is an ordinary function: it takes a number and returns a number. The power comes from splitting the work: `operateOnArray` handles *how to loop*, and the callback decides *what to do with each item*. Swap the callback and you get new behavior without touching the loop:

```javascript
const squared = operateOnArray(numbers, (x) => x * x);
console.log(squared); // Output: [1, 4, 9]
```

**Built-in higher-order functions:** arrays come with many of these, and you'll use them constantly. In fact, `operateOnArray` is a hand-made version of `map`:

```javascript
const prices = [10, 25, 40, 5];

// map: transform each item -> new array of the same length
const halved = prices.map((p) => p / 2);
console.log(halved); // Output: [5, 12.5, 20, 2.5]

// filter: keep only the items that pass a test
const expensive = prices.filter((p) => p > 20);
console.log(expensive); // Output: [25, 40]

// reduce: combine all items into a single value
const total = prices.reduce((sum, p) => sum + p, 0);
console.log(total); // Output: 80

// find: return the first item that passes a test
const firstCheap = prices.find((p) => p < 15);
console.log(firstCheap); // Output: 10
```

Because `map` and `filter` return new arrays, you can chain them:

```javascript
const totalOfExpensive = prices
  .filter((p) => p > 20)
  .reduce((sum, p) => sum + p, 0);

console.log(totalOfExpensive); // Output: 65
```

Other common examples are `forEach`, `some`, `every`, and `sort`, plus browser functions like `setTimeout` and `addEventListener`, which also take callbacks.

---

### 11. Closures

A **closure** is a function that remembers the variables from the scope where it was created, even after that outer scope has finished running. It's the lexical scope rule from section 4, extended over time: the inner function keeps access to the outer variables for as long as the inner function exists.

```javascript
function createMultiplier(factor) {
  // The returned function keeps access to 'factor'
  // even after createMultiplier has finished
  return function (value) {
    return value * factor;
  };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // Output: 10
console.log(triple(5)); // Output: 15
```

Each call to `createMultiplier` creates a new scope with its own `factor`. `double` remembers `factor = 2`, and `triple` remembers `factor = 3`.

Closures power many everyday patterns. Here are the most common ones.

#### Function factories

A function that builds and returns specialized functions is called a **function factory**. You configure it once, then reuse the small, focused function it gives back, a core idea in functional programming.

```javascript
function temperatureConverter(baseUnit) {
  return function (value) {
    if (baseUnit === "Celsius") {
      return value * 9/5 + 32;
    }
    if (baseUnit === "Fahrenheit") {
      return (value - 32) * 5/9;
    }
  };
}

const celsiusToFahrenheit = temperatureConverter("Celsius");
console.log(celsiusToFahrenheit(25)); // Output: 77

const fahrenheitToCelsius = temperatureConverter("Fahrenheit");
console.log(fahrenheitToCelsius(98.6)); // Output: 37
```

`temperatureConverter` is a higher-order function (it returns a function), and each function it returns is a closure that remembers its own `baseUnit`.

#### Data privacy

Variables inside a closure can't be reached from outside. The only way to read or change them is through the functions you choose to expose.

```javascript
function createCounter() {
  let count = 0; // private: not reachable from outside

  return {
    increment: () => ++count,
    decrement: () => --count,
    getValue: () => count,
  };
}

const counter = createCounter();
counter.increment();
counter.increment();
counter.decrement();

console.log(counter.getValue()); // Output: 1
console.log(counter.count);      // Output: undefined
```

#### Event handlers

This example needs a web page with a button whose id is `my-button`.

```javascript
function attachHandler(element, eventName) {
  element.addEventListener(eventName, function () {
    console.log(`Event ${eventName} on ${element.id}`);
  });
}

const button = document.getElementById("my-button");
attachHandler(button, "click");
// On each click: Event click on my-button
```

The listener runs later, when the user clicks, long after `attachHandler` has returned. It can still use `element` and `eventName` because it's a closure over `attachHandler`'s scope. This is why event handlers, timers, and other callbacks can use variables from the code that set them up.

#### Closures capture variables, not values

A closure keeps a live link to the variable itself, not a snapshot of its value. If the variable changes, the closure sees the new value:

```javascript
let greeting = "Hello";
const greet = () => console.log(greeting);

greeting = "Hi";
greet(); // Output: Hi
```

This explains a classic bug with `var` in loops:

```javascript
for (var i = 1; i <= 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 4, 4, 4
```

`var` creates a single `i` for the whole loop, and all three callbacks close over that same variable. By the time they run, the loop has finished and `i` is `4`. With `let`, each iteration gets its own `i`, so each callback remembers a different one:

```javascript
for (let i = 1; i <= 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Output: 1, 2, 3
```

Closures also make the next techniques possible, such as currying (section 13) and memoization (section 15).

---

## Part 4 - Function Techniques

### 12. Pure Functions and Side Effects

A **pure function** follows two rules:

1. Given the same inputs, it always returns the same output.
2. It has no **side effects**: it doesn't change anything outside itself. That means no modifying outside variables or its own arguments, no logging, no network requests, no DOM updates.

```javascript
// Pure: depends only on its inputs, changes nothing outside
const addTax = (price, rate) => price + price * rate;

// Impure: reads and modifies a variable outside itself
let total = 0;
const addToTotal = (amount) => {
  total += amount; // side effect
  return total;
};

console.log(addToTotal(10)); // Output: 10
console.log(addToTotal(10)); // Output: 20 (same input, different output)
```

A common, sneaky side effect is changing an argument that was passed in:

```javascript
// Impure: modifies the caller's array
function addItemImpure(cart, item) {
  cart.push(item);
  return cart;
}

// Pure: returns a new array and leaves the original alone
function addItem(cart, item) {
  return [...cart, item];
}

const cart = ["apple"];
const newCart = addItem(cart, "pear");

console.log(cart);    // Output: ['apple']
console.log(newCart); // Output: ['apple', 'pear']
```

**Why it matters:** pure functions are predictable, easy to test (just inputs and outputs, no setup), safe to reuse, and safe to cache (section 15). Real programs still need side effects, like saving data or updating the screen. The goal isn't to remove them, but to keep most of your logic pure and limit side effects to a few clear places.

---

### 13. Currying and Partial Application

**Currying** turns a function that takes several arguments into a chain of functions that each take one argument.

```javascript
// Regular version
function add(x, y) {
  return x + y;
}

// Curried version
function curriedAdd(x) {
  return function (y) {
    return x + y;
  };
}

console.log(add(5, 3));        // Output: 8
console.log(curriedAdd(5)(3)); // Output: 8

const add5 = curriedAdd(5); // 'x' is remembered by a closure
console.log(add5(3));  // Output: 8
console.log(add5(10)); // Output: 15
```

With arrow functions, the same curried function fits on one line:

```javascript
const curriedAdd = (x) => (y) => x + y;
```

**Why curry?** It lets you create specialized functions by fixing arguments one at a time, then reuse them, often as callbacks:

```javascript
const multiplyBy = (factor) => (value) => value * factor;

console.log([1, 2, 3].map(multiplyBy(2)));  // Output: [2, 4, 6]
console.log([1, 2, 3].map(multiplyBy(10))); // Output: [10, 20, 30]
```

**Partial application** is a close relative: fixing *some* of a function's arguments to get a new function that takes the rest. Currying is one way to do it; `bind` (section 7) is another. The two terms are often used interchangeably, but currying specifically means one argument at a time.

Both techniques rely entirely on closures.

---

### 14. Function Composition

**Composition** means building a bigger function out of small ones, where the output of each function becomes the input of the next. This is where first-class functions really pay off.

```javascript
const trim = (text) => text.trim();
const toLowerCase = (text) => text.toLowerCase();
const replaceSpaces = (text) => text.replace(/\s+/g, "-");

// Nested calls work, but they read inside-out
const slug = replaceSpaces(toLowerCase(trim("  Hello World  ")));
console.log(slug); // Output: hello-world
```

A small helper, usually called `pipe`, lets you list the steps in reading order:

```javascript
// pipe receives functions and returns a new function that
// passes a value through each of them, from left to right
const pipe = (...fns) => (input) =>
  fns.reduce((value, fn) => fn(value), input);

const toSlug = pipe(trim, toLowerCase, replaceSpaces);

console.log(toSlug("  Hello World  "));      // Output: hello-world
console.log(toSlug("JavaScript Functions")); // Output: javascript-functions
```

`pipe` uses almost everything covered so far: rest parameters, a higher-order function that returns a function, a closure over `fns`, and `reduce`.

**Why compose?**

* **Modularity:** each function does one small job, so it's easy to understand and maintain.
* **Reusability:** small, independent functions can be reused across a project, or even across projects.
* **Readability:** a pipeline like `pipe(trim, toLowerCase, replaceSpaces)` describes *what* happens, step by step.
* **Scalability:** new behavior means adding or swapping a step, not rewriting a large function.
* **Testability:** each small (ideally pure) function can be tested on its own.

---

### 15. Memoization

**Memoization** speeds up a function by caching its results. The first time the function runs with a given input, it computes the result and stores it. The next time it gets the same input, it returns the stored result instantly.

The Fibonacci sequence (0, 1, 1, 2, 3, 5, 8, ..., where each number is the sum of the two before it) is the classic example. A plain recursive version recalculates the same values over and over:

```javascript
// slowFib(5) calls slowFib(3) twice, slowFib(2) three times, and so on
function slowFib(n) {
  if (n <= 1) return n;
  return slowFib(n - 1) + slowFib(n - 2);
}
```

`slowFib(40)` makes over 300 million calls. With a cache, each number is computed only once:

```javascript
function fibonacci(n, memo = {}) {
  // Already computed? Return the cached result
  if (n in memo) {
    return memo[n];
  }

  // Base cases: fibonacci(0) is 0, fibonacci(1) is 1
  if (n <= 1) {
    return n;
  }

  // Compute once, store the result, then return it
  memo[n] = fibonacci(n - 1, memo) + fibonacci(n - 2, memo);
  return memo[n];
}

console.log(fibonacci(10)); // Output: 55
console.log(fibonacci(40)); // Output: 102334155 (instantly)
```

The `memo` object is created on the first call and passed down, so every recursive call shares the same cache.

**A reusable `memoize` helper:** by combining a higher-order function with a closure, you can add caching to any single-argument function:

```javascript
function memoize(fn) {
  const cache = new Map(); // kept private by the closure

  return function (arg) {
    if (cache.has(arg)) {
      return cache.get(arg);
    }
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}

const slowSquare = (n) => {
  console.log(`Computing ${n}...`);
  return n * n;
};

const fastSquare = memoize(slowSquare);

console.log(fastSquare(9)); // Logs "Computing 9...", then 81
console.log(fastSquare(9)); // Logs only 81 (from the cache)
```

**Only memoize pure functions.** Caching assumes the same input always produces the same output (section 12). Memoizing a function that depends on the current time or on outside state would return stale results. Also keep in mind that memoization trades memory for speed: the cache grows with every new input.

---

### 16. Recursion

Recursion is when a function calls itself to solve a problem. It fits problems that can be broken into smaller versions of the same problem. Every recursive function needs two parts:

**Base case:** a condition where the function returns a result directly, without calling itself. This is what stops the recursion.

**Recursive case:** the function calls itself with a smaller or simpler input, moving closer to the base case each time.

```javascript
function factorial(n) {
  // Base case
  if (n <= 1) {
    return 1;
  }

  // Recursive case
  return n * factorial(n - 1);
}

console.log(factorial(5)); // Output: 120
```

How `factorial(5)` unfolds:

```text
factorial(5) = 5 * factorial(4)
             = 5 * 4 * factorial(3)
             = 5 * 4 * 3 * factorial(2)
             = 5 * 4 * 3 * 2 * factorial(1)
             = 5 * 4 * 3 * 2 * 1          <- base case reached
             = 120
```

Each call waits on the **call stack** until the call it made returns (more on the call stack in section 19). Without a base case, or if the input never reaches it, calls keep piling up until JavaScript throws `RangeError: Maximum call stack size exceeded`.

**Where recursion shines:** nested structures whose depth you don't know in advance, such as folders, comment threads, or nested arrays:

```javascript
function sumNested(items) {
  let total = 0;
  for (const item of items) {
    // An array? Recurse into it. A number? Add it.
    total += Array.isArray(item) ? sumNested(item) : item;
  }
  return total;
}

console.log(sumNested([1, [2, 3], [4, [5, [6]]]])); // Output: 21
```

For simple tasks like factorial, a loop works just as well and avoids deep call stacks. Reach for recursion when it makes the code clearer.

---

### 17. Generator Functions

A generator function (declared with `function*`) can **pause** in the middle of running and **resume** later, producing values one at a time with `yield`.

```javascript
function* countToThree() {
  yield 1;
  yield 2;
  yield 3;
}

const counter = countToThree(); // nothing runs yet

console.log(counter.next()); // Output: { value: 1, done: false }
console.log(counter.next()); // Output: { value: 2, done: false }
console.log(counter.next()); // Output: { value: 3, done: false }
console.log(counter.next()); // Output: { value: undefined, done: true }
```

Calling a generator doesn't run its body. Instead, it returns an **iterator** object. Each call to `.next()` runs the code up to the next `yield`, pauses there, and returns `{ value, done }`. Local variables keep their values between calls.

Generators are iterable, so they also work with `for...of` and spread syntax:

```javascript
function* countTo(limit) {
  for (let i = 1; i <= limit; i++) {
    yield i;
  }
}

for (const n of countTo(3)) {
  console.log(n); // Output: 1, then 2, then 3
}

console.log([...countTo(5)]); // Output: [1, 2, 3, 4, 5]
```

**When to consider generators:**

**Lazy evaluation:** values are produced only when requested, which helps with expensive computations or large datasets.

**Infinite sequences:** a generator can contain an endless loop, because it only runs when you ask for the next value:

```javascript
function* createIdGenerator() {
  let id = 1;
  while (true) {
    yield id++;
  }
}

const ids = createIdGenerator();
console.log(ids.next().value); // Output: 1
console.log(ids.next().value); // Output: 2
console.log(ids.next().value); // Output: 3
```

**Memory efficiency:** you can process a large dataset one item at a time instead of loading all of it into memory.

**Stateful iteration:** the generator remembers where it stopped, so you don't need to manage that state yourself.

**A bit of history:** before `async`/`await` existed, libraries used generators to write asynchronous code in a sequential style. Today, `async`/`await` (section 20) handles that natively, using the same pause-and-resume idea.

---

## Part 5 - Asynchronous Functions

### 18. Callbacks

Some operations take time: fetching data, reading a file, waiting for a timer or a click. JavaScript doesn't stop and wait for them. Instead, you hand over a function, a **callback**, to be called when the operation finishes.

```javascript
function fetchData(callback) {
  // Simulate fetching data from a server
  setTimeout(() => {
    const data = { name: "John", age: 30 };
    callback(data);
  }, 1000);
}

function displayData(data) {
  console.log(data);
}

fetchData(displayData); // pass the function, don't call it
console.log("Fetching...");

// Output:
// Fetching...
// { name: 'John', age: 30 }   <- one second later
```

Notice that `"Fetching..."` prints first: the rest of the code keeps running while the data is on its way.

**Callback hell:** when each step depends on the previous one, callbacks end up nested inside callbacks, and the code drifts to the right. (`getUser`, `getOrders`, and `getOrderDetails` are placeholders here.)

```javascript
getUser(userId, (user) => {
  getOrders(user.id, (orders) => {
    getOrderDetails(orders[0].id, (details) => {
      console.log(details);
      // ...and handling errors at every level makes it even worse
    });
  });
});
```

This "pyramid of doom" is hard to read, and handling errors at each level is easy to get wrong. Promises (section 20) were created to solve it. But first, it helps to understand *how* JavaScript runs a callback later.

---

### 19. The Event Loop

JavaScript runs your code on a **single thread**: it can only do one thing at a time. If one piece of code takes a long time, everything else waits, and the page freezes. To avoid this, slow operations (timers, network requests, user events) are handled by the environment (the browser or Node.js) outside of your code, and their callbacks are scheduled to run later. Three pieces make this work:

**Call stack:** keeps track of the functions currently running. Calling a function pushes it onto the top of the stack; when it returns, it's popped off. The order is last-in, first-out (LIFO): the most recently called function is the first one to finish.

**Task queue** (also called the callback queue): when an async operation completes (a timer fires, a click happens), its callback waits in this queue.

**Event loop:** a process that keeps asking one question: *is the call stack empty?* If it is, the event loop takes the next callback from the queue and pushes it onto the stack to run.

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Inside setTimeout callback");
}, 0);

console.log("End");

// Output:
// Start
// End
// Inside setTimeout callback
```

Step by step:

1. `console.log("Start")` runs immediately.
2. `setTimeout` hands the callback to the browser's (or Node's) timer and returns right away. Even with a `0` delay, the callback goes to the task queue; it never runs on the spot.
3. `console.log("End")` runs immediately.
4. The script finishes, so the call stack is empty. The event loop moves the callback onto the stack, and it runs.

**Key takeaway:** async callbacks never interrupt running code. They wait until the call stack is empty. That's also why a long synchronous loop delays every timer and click handler on the page.

---

### 20. Promises and async/await

#### Promises

A **Promise** is an object that stands for a value that isn't available yet. It's always in one of three states:

* **pending:** the operation is still running
* **fulfilled:** the operation succeeded and has a result
* **rejected:** the operation failed and has an error

Instead of taking a callback, the function *returns* a promise, and you attach handlers to it: `.then()` for the result and `.catch()` for errors.

You create a promise with the built-in `Promise` constructor (using `new`, as in section 8). You give it a function with two parameters, `resolve` and `reject`, and call one of them to settle the promise:

```javascript
function fetchData() {
  return new Promise((resolve, reject) => {
    // Simulate a request that randomly succeeds or fails
    setTimeout(() => {
      const success = Math.random() > 0.5;

      if (success) {
        resolve({ name: "Alice", age: 25 }); // fulfill with data
      } else {
        reject(new Error("Operation failed!")); // reject with an error
      }
    }, 1000);
  });
}

// fetchData is still a regular function. Calling it returns
// a Promise, which we handle with .then() and .catch()
fetchData()
  .then((data) => console.log(data))
  .catch((error) => console.error(error.message));
```

Tip: reject with an `Error` object rather than a plain string. It carries a stack trace and behaves consistently with `try...catch`.

**Chaining fixes callback hell.** Each `.then()` returns a new promise, so steps can be chained in a flat list instead of nested. A single `.catch()` at the end handles an error from any step. (The placeholders from section 18 now return promises.)

```javascript
getUser(userId)
  .then((user) => getOrders(user.id))
  .then((orders) => getOrderDetails(orders[0].id))
  .then((details) => console.log(details))
  .catch((error) => console.error(error));
```

#### async/await

`async`/`await` is syntax built on top of promises that makes asynchronous code read like synchronous code:

* Putting `async` before a function makes it **always return a promise**.
* `await` (allowed inside `async` functions, and at the top level of ES modules) **pauses that function** until the promise settles. Then it gives you the result, or throws the error.

```javascript
async function fetchDataAsync() {
  try {
    // fetchDataAsync pauses here until the promise settles;
    // the rest of the program keeps running in the meantime
    const data = await fetchData();
    console.log(data);
  } catch (error) {
    // A rejected promise becomes a thrown error
    console.error(error.message);
  } finally {
    console.log("Done");
  }
}

fetchDataAsync();
```

The promise chain from above, rewritten with `async`/`await`, reads top to bottom like regular code:

```javascript
async function showOrderDetails(userId) {
  try {
    const user = await getUser(userId);
    const orders = await getOrders(user.id);
    const details = await getOrderDetails(orders[0].id);
    console.log(details);
  } catch (error) {
    console.error(error);
  }
}
```

Because an `async` function always returns a promise, you need `await` or `.then()` to get its value:

```javascript
async function getNumber() {
  return 42;
}

console.log(getNumber()); // Output: Promise { 42 } (not 42!)
getNumber().then((n) => console.log(n)); // Output: 42
```

**Running tasks in parallel:** each `await` waits for its promise to finish before the next line starts. When operations don't depend on each other, start them together with `Promise.all` (placeholders again):

```javascript
async function loadDashboard() {
  // Sequential: ~2 seconds if each request takes ~1 second
  // const user = await fetchUser();
  // const posts = await fetchPosts();

  // Parallel: ~1 second, both requests run at the same time
  const [user, posts] = await Promise.all([fetchUser(), fetchPosts()]);
  console.log(user, posts);
}
```

`Promise.all` rejects as soon as any of the promises rejects.

#### Promises and the event loop

Promise callbacks (`.then()`, `.catch()`, and the code after an `await`) don't go into the task queue from section 19. They go into a separate **microtask queue**, which has priority: every time the call stack empties, the event loop runs *all* pending microtasks before taking the next task, such as a `setTimeout` callback.

```javascript
console.log("1: sync");

setTimeout(() => console.log("4: setTimeout (task)"), 0);

Promise.resolve().then(() => console.log("3: promise (microtask)"));

console.log("2: sync");

// Output:
// 1: sync
// 2: sync
// 3: promise (microtask)
// 4: setTimeout (task)
```

The order is: synchronous code first, then microtasks (promises), then tasks (timers and events).

---

## Wrapping Up

### 21. Common Mistakes

A quick checklist of the bugs that catch people most often, with the section that explains each one:

1. **Calling a function instead of passing it.** `addEventListener("click", handleClick())` runs `handleClick` immediately and passes its return value. Pass the function itself: `addEventListener("click", handleClick)`. (Sections 1 and 9)
2. **Forgetting `return` in a block-body arrow function.** `(x) => { x * 2 }` returns `undefined`. Write `(x) => x * 2` or add `return`. (Section 1)
3. **Returning an object from a one-line arrow function without parentheses.** `() => { id: 1 }` returns `undefined`. Write `() => ({ id: 1 })`. (Section 1)
4. **Calling a function expression before it's defined.** Functions stored in `const` or `let` don't exist until their line runs. (Section 3)
5. **Using arrow functions as object methods.** They don't get the object as `this`. Use method shorthand: `{ greet() { ... } }`. (Section 6)
6. **Losing `this` when passing a method as a callback.** `setTimeout(user.greet, 100)` calls `greet` without its object. Use `user.greet.bind(user)` or `() => user.greet()`. (Sections 6 and 7)
7. **Using `var` in a loop with async callbacks.** Every callback sees the final value. Use `let`. (Section 11)
8. **Changing arguments in place.** Modifying an array or object that was passed in also changes the caller's data. Return a new copy instead. (Section 12)
9. **Recursion that never reaches its base case.** It ends in `Maximum call stack size exceeded`. (Section 16)
10. **Forgetting `await`.** `const data = fetchData();` gives you a pending promise, not the data. (Section 20)
11. **Not handling rejections.** Every promise chain needs a `.catch()`, and every `await` that can fail needs a `try...catch` (or a caller that handles the error). (Section 20)

---

### Conclusion

Functions are the backbone of JavaScript. They organize code into reusable pieces, they're values you can pass around and combine, they remember their surroundings through closures, and they drive everything asynchronous. With the concepts in this guide, from basic syntax to closures, composition, and async/await, you have the foundation to write code that is clean, predictable, and easy to maintain. Dive in, experiment with the examples, and level up! Happy coding!
