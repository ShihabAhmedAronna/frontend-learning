# JavaScript Fundamentals

## 1. What Is JavaScript?

JavaScript is a programming language used to make websites interactive and dynamic.

HTML defines the structure of a webpage.

CSS controls its appearance.

JavaScript controls its behavior.

For example:

- HTML creates a button.
- CSS makes the button look attractive.
- JavaScript makes something happen when the button is clicked.

JavaScript is also used outside browsers, including backend development, mobile applications, desktop applications and server-side programming.

## 2. JavaScript vs Java

JavaScript and Java are two different programming languages.

| JavaScript | Java |
|---|---|
| Commonly used for web development | Used for many types of applications |
| Runs in browsers | Runs on the Java Virtual Machine (JVM) |
| Dynamically typed | Statically typed |
| Uses prototypes for inheritance | Uses class-based inheritance |

Despite the similar names, they are separate languages.

## 3. How JavaScript Works in a Browser

A browser contains a JavaScript engine that executes JavaScript code.

Examples:

- Chrome and Edge use V8.
- Firefox uses SpiderMonkey.
- Safari uses JavaScriptCore.

When a browser loads a webpage:

1. It receives the HTML document.
2. It parses HTML and builds the DOM.
3. It processes CSS and builds the CSSOM.
4. It combines the document structure and styles to render the page.
5. JavaScript can interact with the page through browser APIs such as the DOM.

The DOM stands for Document Object Model. It represents an HTML document as a tree of objects.

## 4. Adding JavaScript to HTML

There are three common ways to add JavaScript to an HTML document.

### A. Inline JavaScript

JavaScript can be written directly inside an HTML element.

```html
<button onclick="alert('Hello!')">Click Me</button>
```

This is simple but not recommended for organizing larger applications.

### B. Internal JavaScript

JavaScript can be written inside a `script` element.

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Example</title>
</head>
<body>

    <h1>Hello World</h1>

    <script>
        alert("Welcome to JavaScript!");
    </script>

</body>
</html>
```

### C. External JavaScript

JavaScript can be stored in a separate `.js` file.

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>External JavaScript</title>
</head>
<body>

    <h1>My Website</h1>

    <script src="script.js"></script>
</body>
</html>
```

**script.js**

```javascript
alert("JavaScript is connected!");
```

External JavaScript is generally preferred because it keeps HTML and JavaScript separate.

## 5. The `defer` Attribute

When an external script is placed in the HTML head, it may run before the browser has finished parsing the HTML.

The `defer` attribute solves this problem.

```html
<head>
    <script src="script.js" defer></script>
</head>
```

With `defer`:

- The browser downloads the JavaScript file while parsing HTML.
- The script executes after HTML parsing is complete.
- Deferred scripts execute in document order.
- The DOM is available when the script runs.

Another option is placing the script just before the closing body tag.

```html
<body>

    <h1>Hello</h1>

    <script src="script.js"></script>
</body>
```

For most beginner projects, either approach is suitable.

## 6. JavaScript Syntax

Syntax means the rules for writing code in a programming language.

Example:

```javascript
console.log("Hello World");
```

Here:

- `console` refers to the browser's console.
- `log()` is a method that displays information.
- `"Hello World"` is a string.
- `;` is a semicolon.

JavaScript generally allows semicolons to be omitted in many situations through Automatic Semicolon Insertion (ASI). However, using semicolons consistently is a common coding convention.

## 7. Comments in JavaScript

Comments are notes written inside code. They are ignored during normal execution.

### Single-line comment

```javascript
// This is a single-line comment
console.log("Hello");
```

### Multi-line comment

```javascript
/*
This is a
multi-line comment
*/

console.log("Welcome");
```

Comments help explain code and make it easier to maintain.

## 8. Output in JavaScript

JavaScript provides different ways to display information.

### console.log()

Displays information in the browser console.

```javascript
console.log("Hello World");
console.log(100);
```

### alert()

Displays a browser alert box.

```javascript
alert("Welcome!");
```

### document.write()

Writes directly into the HTML document.

```javascript
document.write("Hello World");
```

`document.write()` is generally avoided in modern applications because it can replace or disrupt an already loaded document.

### Updating HTML Content

JavaScript can change the content of an HTML element.

```html
<p id="message">Old Message</p>

<script>
    document.getElementById("message").textContent = "New Message";
</script>
```

This is an introduction to DOM manipulation, which will be covered in more detail later.

## 9. Case Sensitivity

JavaScript is case-sensitive.

This means uppercase and lowercase letters are treated differently.

```javascript
let name = "Shihab";

console.log(name); // Works

// console.log(Name); // Different variable name
```

`name`, `Name`, and `NAME` are different identifiers.

## 10. JavaScript Statements

A statement is an instruction that JavaScript executes.

```javascript
let age = 20;
let name = "Ahmed";

console.log(name);
console.log(age);
```

Each instruction is a separate statement.

Multiple statements can be written on separate lines.

## 11. JavaScript Expressions

An expression is a piece of code that produces a value.

Examples:

```javascript
10 + 20

"Hello" + " World"

5 * 4

age > 18
```

An expression can be used inside a statement.

```javascript
let result = 10 + 20;
```

Here, `10 + 20` is an expression and the complete line is a statement.

## 12. JavaScript Data Types — Introduction

A data type defines what kind of value is being stored or represented.

JavaScript has several built-in data types.

### Primitive Data Types

| Data Type | Example |
|---|---|
| String | `"Hello"` |
| Number | `25`, `3.14` |
| BigInt | `12345678901234567890n` |
| Boolean | `true`, `false` |
| Undefined | `undefined` |
| Null | `null` |
| Symbol | `Symbol("id")` |

### Non-Primitive Type

**Object** is the main non-primitive data type.

Examples include objects, arrays and functions.

```javascript
let person = {
    name: "Ahmed",
    age: 20
};

let numbers = [10, 20, 30];
```

We will study these data types in detail in upcoming lessons.

## 13. JavaScript Is Dynamically Typed

JavaScript is dynamically typed.

This means a variable can hold values of different data types at different times.

```javascript
let value = 100;

value = "Hello";

value = true;
```

The variable `value` first stores a number, then a string, and finally a boolean.

JavaScript does not require us to declare the variable's data type explicitly.

## 14. Strict Mode

Strict mode makes JavaScript follow some stricter rules and helps identify certain programming mistakes.

```javascript
"use strict";

let message = "Hello";

console.log(message);
```

It can prevent some unsafe or error-prone behaviors.

Strict mode can be enabled for an entire script or inside a function.

Modern JavaScript modules automatically use strict mode.

## 15. Browser Console and Developer Tools

Browser Developer Tools help developers inspect and debug webpages.

To open Developer Tools:

- Chrome or Edge: Press `F12` or `Ctrl + Shift + I`.
- Open the Console tab.
- View messages produced by `console.log()`.
- Check errors and warnings.

Example:

```javascript
console.log("JavaScript is running");
console.error("This is an error");
console.warn("This is a warning");
```

Different console methods help identify different types of messages.

## 16. Complete Example

### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Introduction</title>

    <script src="script.js" defer></script>
</head>
<body>

    <h1 id="heading">Welcome</h1>

    <p id="message">JavaScript is a programming language.</p>

</body>
</html>
```

### script.js

```javascript
"use strict";

console.log("JavaScript is connected!");

let studentName = "Shihab";
let age = 20;

console.log(studentName);
console.log(age);

document.getElementById("heading").textContent = "Hello, " + studentName;

document.getElementById("message").textContent =
    "You are learning JavaScript!";
```

### What Happens?

1. The browser loads the HTML document.
2. The external JavaScript file is downloaded.
3. The `defer` attribute ensures the script runs after HTML parsing.
4. JavaScript creates two variables.
5. `console.log()` displays their values in the console.
6. `getElementById()` selects HTML elements.
7. `textContent` changes their text.

## 17. Important Terms — Quick Reference

| Term | Meaning |
|---|---|
| JavaScript | Programming language used to create dynamic behavior |
| JavaScript Engine | Executes JavaScript code |
| Syntax | Rules for writing code |
| Statement | An instruction executed by JavaScript |
| Expression | Code that produces a value |
| DOM | Object representation of an HTML document |
| `console.log()` | Displays information in the console |
| `alert()` | Displays a browser alert |
| `script` | HTML element used to include JavaScript |
| `defer` | Runs an external script after HTML parsing |
| Strict Mode | Enables stricter JavaScript rules |
| Dynamic Typing | Variables can hold different types of values |

## 18. What Comes Next?

JavaScript fundamentals are introduced.

The next lesson will cover:

- Variables
- `var`, `let` and `const`
- Variable naming rules
- Scope introduction
- Hoisting introduction
- Best practices for declaring variables

These concepts are essential before learning JavaScript operators, conditions and programming logic.
