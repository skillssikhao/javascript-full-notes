# JavaScript Full Notes – From Basics to Advanced

Welcome to the **Skills Sikhao JavaScript Notes** 


Learning JavaScript is like unlocking a superpower. With it, you can bring websites to life, build apps, and even create full projects that people use every day. 


This guide is made to be **simple, practical, and motivating**. You don’t need to know anything about coding before starting. Step by step, you will go from beginner to someone who can build real projects confidently.


Here’s what you’ll find inside:
- **Clear explanations** in plain language
- **Code examples** you can copy, run, and play with
- **Practice sets** at the end of each chapter to test yourself
- **Mini-projects** to apply everything you learn


These notes are for **everyone** — students, teachers, or self-learners. The only thing you need is **curiosity** and the will to practice a little every day.


**Tip:** Don’t just read—try the code, break it, and fix it. That’s how real learning happens.


Now, let’s begin this journey together and discover the amazing world of JavaScript!


--- (Basics + Advanced)


*A full course guide to JavaScript. Covers beginner to advanced topics with explanations, examples, practice sets, and mini-projects.*

---

## Table of Contents

### Part 1 – Basics
1. Introduction: What is JavaScript?
2. Brief History & Standards (ECMAScript)
3. How JavaScript Runs (Browser & Node)
4. Writing & Running Your First Code
5. Syntax Essentials (Statements, Semicolons, Comments)
6. Variables & Constants (var, let, const)
7. Data Types: Primitive vs Non‑Primitive
8. Type Conversion & Truthy/Falsy
9. Operators (Arithmetic, Comparison, Logical)
10. Strings (Template Literals & Common Methods)
11. Numbers & Math (NaN, Infinity, Math object)
12. Control Flow (if/else, switch, ternary)
13. Loops & Iteration (for, while, do…while)
14. Functions (Params, Return, Scope, Function Expression)
15. Arrays (Basics & Useful Methods)
16. Objects (Literals, Access, Update)
17. Basic I/O in the Browser (alert, prompt, confirm)
18. (Light) DOM Basics to Connect JS to a Page
19. Debugging & Common Errors
20. Style Guide & Best Practices
21. Mini-Projects (Counter App, Calculator, To‑Do List)

### Part 2 – Advanced
22. Functions Deep Dive (Closures, Callbacks, Higher-Order)
23. ES6+ Features (let/const, arrow functions, spread, rest, destructuring, modules)
24. Advanced Arrays (map, filter, reduce, forEach, find, some, every, sort)
25. Advanced Objects (Object methods, destructuring, `this`, prototypes)
26. Classes & OOP (constructor, methods, inheritance)
27. Error Handling (try…catch, throw, finally, custom errors)
28. Asynchronous JS (setTimeout, setInterval, callbacks, promises)
29. Async/Await (modern async code)
30. DOM Advanced (events, event bubbling, delegation, forms, storage)
31. Fetch API & AJAX (fetch, JSON, API calls)
32. ES Modules & Import/Export
33. JavaScript in the Browser (localStorage, sessionStorage, cookies, geolocation)
34. JSON & Data Handling
35. Advanced Projects (Weather App, Currency Converter, Quiz App)

---

# Part 1 – Basics

---

## Chapter 1 – Introduction: What is JavaScript?

**Goal:** Understand what JS does and why we use it.

**JavaScript (JS)** is the programming language of the web. It makes web pages **interactive** (buttons that react, forms that validate, content that updates without reloading).

**The Web’s Three Layers**

* **HTML** – Structure & content (headings, paragraphs, images).
* **CSS** – Presentation & design (colors, fonts, layout).
* **JavaScript** – Behavior & logic (interactions, calculations, dynamic updates).

**Where else is JS used?**

* **Front‑end** websites (in the browser)
* **Back‑end** servers via **Node.js**
* Mobile apps (React Native), desktop apps (Electron), scripts, and tools.

### Practice Set – Chapter 1

1. In one sentence, explain the role of JavaScript on a web page.
2. Name the three core technologies of the web and their roles.
3. Give two examples of things JS can do on a web page.

---

## Chapter 2 – Brief History & Standards (ECMAScript)

**Goal:** Know the naming and versioning so docs make sense.

* Created by **Brendan Eich** in **1995** at Netscape.
* Names: Mocha → LiveScript → **JavaScript**.
* Standardized by **ECMA** as **ECMAScript (ES)**.
* Major update **ES6 (2015)** added many features. Since then, features come yearly.

> We’ll stick to features that are widely supported and **basic** for beginners.

### Practice Set – Chapter 2

1. Who created JavaScript and in which year?
2. What is ECMAScript (ES)?
3. What is ES6 in simple words?

---

## Chapter 3 – How JavaScript Runs (Browser & Node)

**Goal:** Understand where code executes.

* **Browser**: Your code runs inside an engine (e.g., Chromium’s V8). You can run JS in the **Console** or with `<script>` tags.
* **Node.js**: Lets you run JS **outside** the browser (useful for back‑end and tools).

**Execution Model (very basic)**

* JS runs **top to bottom**, one thing at a time (single‑threaded).
* The browser provides **Web APIs** (like `setTimeout`), but those are outside the core JS language.

### Practice Set – Chapter 3

1. Name one place JS runs inside your computer besides the browser.
2. What’s the difference between browser JS and Node.js?
3. Where can you quickly try code in the browser?

---

## Chapter 4 – Writing & Running Your First Code

**Goal:** Be able to write, save, and execute basic JS.

**Option A: Browser Console**

* Open DevTools → **Console** tab → type:

```js
console.log('Hello, JavaScript!');
```

**Option B: `<script>` in HTML**

```html
<!doctype html>
<html>
  <head><meta charset="utf-8"><title>JS Demo</title></head>
  <body>
    <h1>My Page</h1>
    <script>
      console.log('Hello from a script tag');
    </script>
  </body>
</html>
```

**Option C: External File**

* `index.html` links to `app.js`:

```html
<script src="app.js"></script>
```

* Put your JS code in **app.js**.

### Practice Set – Chapter 4

1. Print your name using `console.log`.
2. Create an HTML file and log “Page loaded”.
3. Link an external JS file and log “External file working!”.

---

## Chapter 5 – Syntax Essentials (Statements, Semicolons, Comments)

**Goal:** Read and write clean, correct code.

* **Case‑sensitive**: `myVar` ≠ `myvar`.
* **Statements** end with a semicolon `;` (optional but recommended).
* **Whitespace**: Spaces and newlines make code readable.
* **Comments** are ignored by JS but help humans:

```js
// Single‑line comment
/* Multi‑line
   comment */
```

### Practice Set – Chapter 5

1. Add single‑line and multi‑line comments in a short script.
2. Why is JavaScript case‑sensitive important to remember?
3. Where would you put semicolons in your last script?

---

## Chapter 6 – Variables & Constants (var, let, const)

**Goal:** Store and update values correctly.

* **Variables** hold data for later use.
* **`let`**: block‑scoped variable you can **reassign**.
* **`const`**: block‑scoped **constant** you **cannot reassign**.
* **`var`**: older way; **function‑scoped** and has tricky behavior (avoid for beginners).

**Examples**

```js
let age = 18;        // you can change it later
age = 19;            // OK

const pi = 3.14159;  // cannot reassign
// pi = 4;           // ❌ Error

var oldWay = 'use sparingly';
```

**Where are variables used?**

* To keep user input (name, age), counts (score), settings (theme), or any temporary values during calculation.

**Scope (beginner view)**

* Variables exist **inside** the block `{ ... }` they are declared in (for `let`/`const`).

### Practice Set – Chapter 6

1. Declare your favorite color with `let`, then change it.
2. Declare `const country = 'Pakistan'`. Try to reassign it. What happens?
3. Explain in your own words: why prefer `let/const` over `var`?

---

## Chapter 7 – Data Types: Primitive vs Non‑Primitive

**Goal:** Know the kinds of values and how they behave.

### Primitive Types (basic set)

* **string** – text like `'Ali'`, `"Hello"`
* **number** – `10`, `3.14`, `-5`
* **boolean** – `true` or `false`
* **undefined** – a variable declared but **no value** assigned yet
* **null** – intentional “**no value**”

*(FYI only)*: `bigint`, `symbol` exist but are **advanced**; skip for now.

### Non‑Primitive (Reference) Types

* **object** – key‑value pairs
* **array** – ordered list (actually a special kind of object)
* **function** – callable object (we treat as a building block)

### Key Differences

* **Stored by value vs by reference**

  * **Primitive** values are copied **by value**:

    ```js
    let a = 5;
    let b = a;   // b gets a copy
    b = 7;
    console.log(a); // 5 (unchanged)
    ```
  * **Non‑primitive** values (objects/arrays) are copied **by reference**:

    ```js
    const arr1 = [1,2];
    const arr2 = arr1; // both point to the same array
    arr2.push(3);
    console.log(arr1); // [1,2,3]
    ```
* **Mutability**

  * Primitive values themselves don’t change (you replace them).
  * Objects/arrays **can be mutated** (properties/items changed) even if the variable is `const`:

    ```js
    const user = { name: 'Sana' };
    user.name = 'Aisha'; // ✅ allowed (mutating the object)
    // user = {}         // ❌ not allowed (reassigning the variable)
    ```

### Practice Set – Chapter 7

1. Classify each: `42`, `'42'`, `true`, `null`, `undefined`, `{}`, `[]`.
2. Show (with code) how changing a copied primitive does **not** affect the original.
3. Show (with code) how two variables can point to the same array and both see changes.

---

## Chapter 8 – Type Conversion & Truthy/Falsy

**Goal:** Predict how JS converts values and handle user input safely.

### Explicit Conversion

* `Number('42') // 42`
* `String(42)   // '42'`
* `Boolean(0)   // false`, `Boolean('hello') // true`

### Implicit Conversion (Coercion)

```js
'5' + 2   // '52'  (string concatenation)
'5' - 2   // 3     (number subtraction)
true + 1  // 2
```

### Truthy & Falsy (in conditions)

* **Falsy** values: `false`, `0`, `''` (empty string), `null`, `undefined`, `NaN`.
* Everything else is **truthy**.

### Practice Set – Chapter 8

1. Convert `'123'` to a number in two ways.
2. Predict: what is `"10" + 5` and `"10" - 5`?
3. List all falsy values and give a code example using one in an `if`.

---

## Chapter 9 – Operators (Arithmetic, Comparison, Logical)

**Goal:** Use operators correctly and avoid common mistakes.

**Arithmetic**: `+`, `-`, `*`, `/`, `%` (remainder), `**` (power)

**Assignment**: `=`, `+=`, `-=`, `*=`, `/=`, `%=`

**Comparison**: `>`, `<`, `>=`, `<=`, `==`, `!=`, `===`, `!==`

* Prefer **strict** equality `===` and inequality `!==` to avoid coercion surprises.

**Logical**: `&&` (AND), `||` (OR), `!` (NOT)

**Examples**

```js
const a = 10, b = 3;
console.log(a % b); // 1
console.log(5 === '5'); // false
console.log(5 == '5');  // true (coerces) – avoid
console.log(true && false); // false
```

### Practice Set – Chapter 9

1. Use `+=` to add 7 to a variable `score` starting at 0.
2. Write a condition that is true only if `age` is between 13 and 19 (inclusive).
3. Check strict vs loose equality between `0` and `false`.

---

## Chapter 10 – Strings (Template Literals & Common Methods)

**Goal:** Work with text easily.

**Creating Strings**

```js
const s1 = 'single quotes';
const s2 = "double quotes";
const name = 'Ali';
const msg = `Hello, ${name}!`; // template literal (backticks)
```

**Useful Properties & Methods**

```js
const text = '  JavaScript Basics  ';
text.length        // 20
text.toUpperCase() // '  JAVASCRIPT BASICS  '
text.toLowerCase() // '  javascript basics  '
text.trim()        // 'JavaScript Basics'
text.includes('Script') // true
text.indexOf('a')  // first index
text.slice(2, 6)   // substring from 2 to 5
'one,two,three'.split(',') // ['one','two','three']
['a','b'].join('-')       // 'a-b'
```

### Practice Set – Chapter 10

1. Create `firstName` and `lastName` and build `fullName` using a template literal.
2. Given `'  hello world  '`, remove extra spaces and make it `HELLO WORLD`.
3. Split `'apple-banana-mango'` into an array.

---

## Chapter 11 – Numbers & Math (NaN, Infinity, Math object)

**Goal:** Do safe numeric work.

**Numbers in JS** are floating‑point by default.

**Special Values**: `NaN` (Not‑a‑Number), `Infinity`, `-Infinity`.

**Math Object** (common methods)

```js
Math.round(4.6) // 5
Math.floor(4.6) // 4
Math.ceil(4.1)  // 5
Math.max(1,9,3) // 9
Math.min(1,9,3) // 1
Math.random()   // 0 <= n < 1
```

**Tip:** Create random integers in a range `[min, max]`:

```js
function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
```

### Practice Set – Chapter 11

1. Round `5.5` down and up.
2. Generate a random integer from 1 to 6 (dice).
3. What is `0/0` in JS? What about `1/0`?

---

## Chapter 12 – Control Flow (if/else, switch, ternary)

**Goal:** Make decisions in code.

```js
const marks = 78;
if (marks >= 80) {
  console.log('A');
} else if (marks >= 60) {
  console.log('B');
} else {
  console.log('C');
}
```

**`switch`** for multiple specific cases:

```js
const day = 2;
switch (day) {
  case 1: console.log('Mon'); break;
  case 2: console.log('Tue'); break;
  default: console.log('Other');
}
```

**Ternary** (short if/else):

```js
const age = 18;
const canVote = age >= 18 ? 'Yes' : 'No';
```

### Practice Set – Chapter 12

1. Write an `if/else` that prints “Even” or “Odd”.
2. Use `switch` to print month names for numbers 1–3.
3. Convert a simple `if/else` into a ternary.

---

## Chapter 13 – Loops & Iteration (for, while, do…while)

**Goal:** Repeat tasks with control.

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}

let j = 1;
while (j <= 3) {
  console.log('loop', j);
  j++;
}

do {
  console.log('runs at least once');
} while (false);
```

**`break`** ends a loop; **`continue`** skips to next iteration.

### Practice Set – Chapter 13

1. Print numbers 10 down to 1.
2. Compute the sum of numbers 1..100 using a loop.
3. Print the multiplication table of 7.

---

## Chapter 14 – Functions (Params, Return, Scope, Function Expression)

**Goal:** Group reusable logic.

**Function Declaration**

```js
function greet(name) {
  return `Hello, ${name}!`;
}
console.log(greet('Aisha'));
```

**Parameters & Return**

* Parameters are input variables.
* `return` sends back a result and **stops** the function.

**Default Parameters**

```js
function add(a = 0, b = 0) {
  return a + b;
}
```

**Function Expression** (assigned to a variable)

```js
const square = function (n) {
  return n * n;
};
```

**Arrow Function** (basic intro)

```js
const double = n => n * 2; // compact form
```

> *Note:* Arrow functions have some differences with `this` (advanced). For now, use them for short utilities.

**Scope (beginner view)**

* Variables declared **inside** a function are **local** and not visible outside.

**Pure vs Impure (idea)**

* **Pure**: same input → same output, no outside changes.
* **Impure**: modifies outside values or depends on them.

### Practice Set – Chapter 14

1. Write `isAdult(age)` that returns `true` if age ≥ 18.
2. Write `max(a, b)` that returns the larger number.
3. Turn a function declaration into a function expression.
4. Create `sumTo(n)` that adds numbers 1..n.

---

## Chapter 15 – Arrays (Basics & Useful Methods)

**Goal:** Store ordered lists.

```js
const fruits = ['apple', 'banana'];
fruits.push('mango');   // ['apple','banana','mango']
fruits.pop();           // removes last
fruits.shift();         // removes first
fruits.unshift('kiwi'); // adds to start
fruits.includes('kiwi') // true
fruits.indexOf('banana')// index or -1
fruits.slice(0,2)       // copy portion (does NOT change original)
fruits.splice(1,1)      // remove 1 item at index 1 (changes array)
```

> **slice vs splice**: `slice` **copies** (non‑destructive), `splice` **modifies** the original.

**Looping arrays** (beginner ways)

```js
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}

for (const item of fruits) {
  console.log(item);
}
```

*(Optional preview)*: `map`, `filter`, `reduce` are powerful but can wait until later.

### Practice Set – Chapter 15

1. Create an array of 5 colors and print them one by one.
2. Remove the 3rd item using `splice`.
3. Copy the first 3 items using `slice`.

---

## Chapter 16 – Objects (Literals, Access, Update)

**Goal:** Group related data with names.

```js
const student = {
  name: 'Hassan',
  age: 19,
  isEnrolled: true
};

console.log(student.name);      // dot access
console.log(student['age']);    // bracket access

student.age = 20;               // update
student.course = 'JavaScript';  // add
delete student.isEnrolled;      // remove
```

**Nested Objects**

```js
const user = {
  profile: { firstName: 'Sana', lastName: 'Ali' },
  scores: [10, 20, 30]
};
console.log(user.profile.firstName);
```

### Practice Set – Chapter 16

1. Make an object `book` with `title`, `author`, and `year`.
2. Update `year`, then add a new property `pages`.
3. Access a nested property from a nested object you create.

---

## Chapter 17 – Basic I/O in the Browser (alert, prompt, confirm)

**Goal:** Interact quickly for demos.

```js
alert('Welcome!');
const name = prompt('What is your name?');
const ok = confirm('Do you accept the terms?');
console.log(name, ok);
```

> Some browsers may block these; they are fine for **learning** and quick demos.

### Practice Set – Chapter 17

1. Ask the user for two numbers with `prompt` and show their sum in `alert`.
2. Ask for a name and greet the user in the console.
3. Use `confirm` to ask “Are you sure?” and log the result.

---

## Chapter 18 – (Light) DOM Basics to Connect JS to a Page

**Goal:** Change the page using JavaScript (very basic).

**HTML**

```html
<button id="btn">Click me</button>
<p id="out"></p>
```

**JS**

```js
const btn = document.querySelector('#btn');
const out = document.querySelector('#out');

btn.addEventListener('click', function () {
  out.textContent = 'Button was clicked!';
});
```

### Practice Set – Chapter 18

1. Create a button that toggles text: "ON" ↔ "OFF" when clicked.
2. Make an input and a button; when clicked, show the input text in a paragraph.
3. Change the background color of the page when a button is clicked.

---

## Chapter 19 – Debugging & Common Errors

**Goal:** Read error messages and fix issues.

**Common Errors**

* **SyntaxError** – code shape is wrong (missing `}` or `)`).
* **ReferenceError** – variable not defined.
* **TypeError** – using a value in an invalid way (like calling a non‑function).

**Tips**

* Use `console.log` to print values.
* Read the error message and the **line number**.
* Comment out parts to isolate the bug.

### Practice Set – Chapter 19

1. Intentionally remove a `)` and read the error in the console.
2. Use `console.log` to inspect a variable in a loop.
3. Fix a `ReferenceError` by declaring the missing variable.

---

## Chapter 20 – Style Guide & Best Practices

**Goal:** Write clean, readable beginner code.

* Prefer `const` and `let`; avoid `var`.
* Use **meaningful names**: `totalMarks` not `tm`.
* Keep functions **short** and do one thing.
* Add **comments** for complex logic.
* Use **strict equality** `===`.
* Format code consistently (indentation, spaces).

### Practice Set – Chapter 20

1. Rename poorly named variables to clear names.
2. Split a long function into two smaller ones.
3. Add comments to explain a 5–10 line script.

---

## Chapter 21 – Mini‑Projects

1. **Counter App**
* Show a number starting at 0.
* Buttons: Increment, Decrement, Reset.
* Update the number on screen when buttons are clicked.

2. **Calculator**
* Two input fields for numbers.
* Buttons for +, −, ×, ÷.
* Show the result below when a button is clicked.

3. **To‑Do List**
* Input + Add button → append text as list items.
* Each item has a checkbox to mark as done.
* Add delete button to remove a task.

---

# Part 2 – Advanced

---

## Chapter 22 – Functions Deep Dive (Closures, Callbacks, Higher-Order)

**Goal:** Understand advanced ways of using functions.

### Closures
A closure is when a function remembers variables from its outer scope.

```js
function outer() {
  let counter = 0;
  return function inner() {
    counter++;
    return counter;
  };
}

const inc = outer();
console.log(inc()); // 1
console.log(inc()); // 2
```

### Callbacks
A function passed into another function.

```js
function greet(name, callback) {
  console.log("Hello, " + name);
  callback();
}

greet("Ali", function() {
  console.log("Welcome!");
});
```

### Higher-Order Functions
Functions that take other functions as arguments or return them.

```js
function applyTwice(fn, value) {
  return fn(fn(value));
}

const double = n => n * 2;
console.log(applyTwice(double, 5)); // 20
```

### Practice Set – Chapter 22
1. Write a closure that remembers your name and greets you when called.
2. Create a callback function that logs a message after a task is complete.
3. Write a higher-order function that takes a number and a function, and applies it three times.

---

## Chapter 23 – ES6+ Features

**Goal:** Use modern JavaScript features.

### Let/Const vs Var
- `let` and `const` are block scoped.

### Arrow Functions
```js
const add = (a, b) => a + b;
```

### Spread & Rest
```js
const arr = [1,2,3];
const newArr = [...arr, 4,5];

function sum(...nums) {
  return nums.reduce((a,b) => a+b, 0);
}
```

### Destructuring
```js
const user = { name: "Ali", age: 20 };
const { name, age } = user;
```

### Modules (Preview)
```js
// export
export const pi = 3.14;
// import
import { pi } from './math.js';
```

### Practice Set – Chapter 23
1. Rewrite a function using an arrow function.
2. Use spread to merge two arrays.
3. Use destructuring to extract `title` from an object `{title: 'JS'}`.

---

## Chapter 24 – Advanced Arrays

**Goal:** Use built-in array methods.

```js
const nums = [1,2,3,4,5];

nums.forEach(n => console.log(n));
const doubled = nums.map(n => n*2);
const evens = nums.filter(n => n%2===0);
const sum = nums.reduce((a,b) => a+b, 0);
const found = nums.find(n => n>3);
const allPositive = nums.every(n => n>0);
const someEven = nums.some(n => n%2===0);
```

### Practice Set – Chapter 24
1. Use `map` to square numbers in `[2,3,4]`.
2. Use `filter` to get odd numbers from `[1,2,3,4,5]`.
3. Use `reduce` to find the product of `[1,2,3,4]`.

---

## Chapter 25 – Advanced Objects

**Goal:** Work with objects in depth.

### Object Methods
```js
const person = {
  name: 'Sana',
  greet() { console.log('Hi ' + this.name); }
};
person.greet();
```

### Prototypes
```js
function Person(name) {
  this.name = name;
}
Person.prototype.sayHi = function() {
  console.log('Hi ' + this.name);
};
const p = new Person('Ali');
p.sayHi();
```

### Practice Set – Chapter 25
1. Create an object with a method that prints a message.
2. Create a constructor function `Car` and add a method with prototype.

---

## Chapter 26 – Classes & OOP

**Goal:** Use modern OOP syntax.

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    console.log(this.name + ' makes a sound');
  }
}

class Dog extends Animal {
  speak() {
    console.log(this.name + ' barks');
  }
}

const d = new Dog('Rex');
d.speak();
```

### Practice Set – Chapter 26
1. Create a `Student` class with `name` and `age`.
2. Extend it to `GraduateStudent` with `degree` property.

---

## Chapter 27 – Error Handling

**Goal:** Handle runtime errors.

```js
try {
  throw new Error("Something went wrong");
} catch (e) {
  console.log("Caught: ", e.message);
} finally {
  console.log("Always runs");
}
```

### Practice Set – Chapter 27
1. Write code that divides by zero and catches error.
2. Throw a custom error if age < 18.

---

## Chapter 28 – Asynchronous JS (Callbacks & Promises)

**Goal:** Run tasks without blocking.

### setTimeout
```js
setTimeout(() => console.log("After 1s"), 1000);
```

### Promise
```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve("Done!"), 1000);
});

p.then(result => console.log(result));
```

### Practice Set – Chapter 28
1. Use `setTimeout` to log after 2 seconds.
2. Create a promise that resolves with your name.

---

## Chapter 29 – Async/Await

**Goal:** Cleaner async code.

```js
function delay(ms) {
  return new Promise(res => setTimeout(res, ms));
}

async function run() {
  console.log("Wait...");
  await delay(1000);
  console.log("Done!");
}

run();
```

### Practice Set – Chapter 29
1. Write an async function that fetches data from an API.
2. Use `await` with a custom delay.

---

## Chapter 30 – DOM Advanced

**Goal:** Work with events and forms.

```js
document.querySelector('#btn').addEventListener('click', e => {
  console.log("Button clicked", e.target);
});

// Event delegation
document.querySelector('#list').addEventListener('click', e => {
  if (e.target.tagName === 'LI') {
    console.log('Item:', e.target.textContent);
  }
});
```

### Practice Set – Chapter 30
1. Create a form that logs input on submit.
2. Use delegation on a list to log clicked items.

---

## Chapter 31 – Fetch API & AJAX

```js
fetch('https://jsonplaceholder.typicode.com/posts/1')
  .then(res => res.json())
  .then(data => console.log(data));
```

### Practice Set – Chapter 31
1. Fetch and log user data.
2. Handle error with `.catch`.

---

## Chapter 32 – ES Modules

**math.js**
```js
export function add(a,b) { return a+b; }
```

**main.js**
```js
import { add } from './math.js';
console.log(add(2,3));
```

### Practice Set – Chapter 32
1. Export a constant from a file and import it.

---

## Chapter 33 – JavaScript in the Browser

```js
localStorage.setItem('key', 'value');
console.log(localStorage.getItem('key'));
```

### Practice Set – Chapter 33
1. Save and retrieve username in localStorage.

---

## Chapter 34 – JSON & Data Handling

```js
const obj = {name: "Ali"};
const str = JSON.stringify(obj);
const parsed = JSON.parse(str);
```

### Practice Set – Chapter 34
1. Convert object to JSON and back.

---

## Chapter 35 – Advanced Projects

1. **Weather App** – Fetch API for live weather.
2. **Currency Converter** – Input amount, select currencies, fetch exchange rates.
3. **Quiz App** – Questions, options, score tracker.

---

# Closing Notes


### Tips for Learners
- **Practice daily**: Write small scripts every day to build muscle memory.
- **Predict outputs** before running code; this deepens understanding.
- **Debug actively**: Errors are normal—read messages carefully and fix step by step.
- **Build projects**: Apply concepts by creating apps, even simple ones.
- **Stay updated**: JavaScript evolves each year (ES2023, ES2024…). Keep learning.


### Mindset & Guidance
- Learning coding is like learning a new language: patience + consistency.
- Focus on understanding concepts instead of memorizing code.
- Ask “why” and experiment with variations.
- Share knowledge—teaching others strengthens your skills.


### License & Sharing
These notes are created by **Skills Sikhao** and are free to share with students, teachers, and the developer community.
You can use, copy, and distribute them for **learning and teaching purposes**.
If you share publicly (e.g., on GitHub, blogs, or social media), please give credit to **Skills Sikhao** as the original source. 


### Final Words
JavaScript opens doors to **web, mobile, and desktop development**. With consistent practice, you can become a professional developer. Stay curious, keep building, and enjoy the journey! 

---

# End of Complete Notes