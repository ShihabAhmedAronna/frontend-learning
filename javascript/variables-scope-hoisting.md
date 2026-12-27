# JavaScript Variables, Scope & Hoisting

## 1. What Is a Variable?

A variable is a named container used to store data in a program.

For example:

```javascript
let name = "Shihab";
let age = 20;

console.log(name);
console.log(age);
```

Here:
- `let` declares a variable.
- `name` and `age` are variable names.
- `"Shihab"` and `20` are values.
- `=` is the assignment operator.

Variables allow us to store and reuse information.

## 2. Declaring Variables

JavaScript provides three keywords for declaring variables:

1. `var`
2. `let`
3. `const`

Each has different rules.

### A. var

`var` is the older way of declaring variables.

```javascript
var name = "Ahmed";

console.log(name);
```

A `var` variable can be redeclared and reassigned.

```javascript
var age = 20;

var age = 25;

age = 30;

console.log(age);
```

Output:

```text
30
```

### B. let

`let` is used when a variable's value may change.

```javascript
let age = 20;

age = 25;

console.log(age);
```

Output:

```text
25
```

A `let` variable can be reassigned, but it cannot be redeclared in the same scope.

```javascript
let name = "Ahmed";

// let name = "Shihab"; // Error

name = "Shihab"; // Allowed
```

### C. const

`const` is used when a variable should not be reassigned.

```javascript
const country = "Bangladesh";

console.log(country);
```

This is not allowed:

```javascript
const country = "Bangladesh";

country = "India"; // Error
```

A `const` variable must be initialized when declared.

```javascript
const age = 20;
```

This is invalid:

```javascript
const age; // Error
```

## 3. Difference Between var, let and const

| Feature | var | let | const |
|---|---|---|---|
| Reassignment | Yes | Yes | No |
| Redeclaration in same scope | Yes | No | No |
| Function scoped | Yes | No | No |
| Block scoped | No | Yes | Yes |
| Must initialize immediately | No | No | Yes |
| Hoisted | Yes | Yes | Yes |

**Modern JavaScript best practice:**

- Use `const` by default.
- Use `let` when reassignment is necessary.
- Avoid `var` in modern JavaScript unless working with older code.

## 4. Variable Naming Rules

JavaScript variable names must follow certain rules.

### Valid names

```javascript
let name = "Ahmed";
let studentAge = 20;
let _total = 100;
let $price = 500;
let user2 = "John";
```

### Invalid names

```javascript
// let 2user = "John";
// let student-name = "Ahmed";
// let let = 20;
// let user name = "John";
```

Rules:

1. Names cannot start with a number.
2. Names cannot contain spaces.
3. Names can contain letters, numbers, `_` and `$`.
4. Reserved keywords cannot be used as variable names.
5. Names are case-sensitive.

### Naming Convention: camelCase

JavaScript commonly uses camelCase for variable names.

```javascript
let firstName = "Ahmed";
let totalPrice = 500;
let studentInformation = "CSE";
```

The first word starts with a lowercase letter. Each following word starts with an uppercase letter.

## 5. Variable Declaration Without a Value

Variables declared using `let` or `var` can initially have no assigned value.

```javascript
let name;

console.log(name);
```

Output:

```text
undefined
```

`undefined` means that a variable has been declared but has not been assigned a value.

A `const` variable cannot be declared without initialization.

## 6. Scope in JavaScript

Scope determines where a variable can be accessed in a program.

JavaScript has three commonly discussed types of scope:

- Global scope
- Function scope
- Block scope

### A. Global Scope

A variable declared outside functions and blocks is generally available throughout its accessible script or module.

```javascript
let name = "Ahmed";

function showName() {
    console.log(name);
}

showName();
```

Output:

```text
Ahmed
```

The function can access the global variable.

### B. Function Scope

Variables declared inside a function are accessible within that function.

```javascript
function calculate() {
    let result = 100;

    console.log(result);
}

calculate();
```

Output:

```text
100
```

The variable `result` cannot be accessed outside the function.

### C. Block Scope

A block is a section of code enclosed in curly braces `{}`.

Variables declared with `let` and `const` inside a block are accessible only within that block.

```javascript
{
    let age = 20;
    const name = "Ahmed";

    console.log(age);
    console.log(name);
}
```

Outside the block, these variables cannot be accessed.

### var and Block Scope

`var` does not follow block scope.

```javascript
{
    var age = 20;
}

console.log(age);
```

Output:

```text
20
```

However, `let` and `const` do follow block scope.

```javascript
{
    let age = 20;
}

// console.log(age); // ReferenceError
```

## 7. Lexical Scope

Lexical scope means that a function can access variables from its surrounding scope based on where the function is written.

```javascript
function outer() {
    let message = "Hello";

    function inner() {
        console.log(message);
    }

    inner();
}

outer();
```

Output:

```text
Hello
```

The inner function can access the variable declared in the outer function.

This concept is important for understanding closures, which will be covered later.

## 8. Hoisting in JavaScript

Hoisting is JavaScript's behavior of processing declarations before executing code.

It does not mean that JavaScript physically moves the code to the top.

Different declaration types behave differently.

### A. Hoisting with var

A `var` declaration is hoisted and initialized with `undefined`.

```javascript
console.log(age);

var age = 20;
```

Output:

```text
undefined
```

Conceptually, the declaration is processed like this:

```javascript
var age;

console.log(age);

age = 20;
```

### B. Hoisting with let

`let` declarations are also hoisted, but they cannot be accessed before initialization.

```javascript
console.log(age);

let age = 20;
```

This produces a `ReferenceError`.

### C. Hoisting with const

`const` behaves similarly to `let`.

```javascript
console.log(age);

const age = 20;
```

This also produces a `ReferenceError`.

## 9. Temporal Dead Zone (TDZ)

The Temporal Dead Zone is the period between entering a scope and initializing a `let` or `const` variable.

During this period, accessing the variable causes a `ReferenceError`.

```javascript
{
    // Temporal Dead Zone starts for age

    let age = 20;

    // Temporal Dead Zone ends after initialization

    console.log(age);
}
```

The variable cannot be accessed before its declaration is initialized.

## 10. Reassignment vs Mutation

These are two different concepts.

### Reassignment

Reassignment means giving a variable a different value.

```javascript
let age = 20;

age = 25;
```

### Mutation

Mutation means changing the contents or properties of an existing object or array.

```javascript
const student = {
    name: "Ahmed",
    age: 20
};

student.age = 21;

console.log(student.age);
```

Output:

```text
21
```

Although `student` is declared with `const`, its object's properties can change.

However, assigning a completely new object to the same variable is not allowed.

```javascript
const student = {
    name: "Ahmed"
};

// student = { name: "Shihab" }; // Error
```

**Important:** `const` prevents reassignment of the variable. It does not make objects or arrays immutable.

## 11. Variables and Data Types

JavaScript variables can store different data types.

```javascript
let name = "Ahmed";       // String

let age = 20;             // Number

let isStudent = true;     // Boolean

let address;              // Undefined

let result = null;        // Null
```

JavaScript is dynamically typed, so a `let` variable can store a different type later.

```javascript
let value = 100;

value = "Hello";

value = true;
```

## 12. Best Practices

- Prefer `const` when reassignment is unnecessary.
- Use `let` when a value needs to change.
- Avoid using `var` in new code.
- Use meaningful variable names.
- Follow camelCase naming conventions.
- Declare variables before using them.
- Keep variables within the smallest reasonable scope.
- Avoid unnecessary global variables.
- Do not use reserved keywords as variable names.

## 13. Complete Example

```javascript
"use strict";

const university = "BUBT";

let studentName = "Shihab";
let semester = 3;

function showStudentInformation() {
    const department = "CSE";

    console.log("University:", university);
    console.log("Name:", studentName);
    console.log("Semester:", semester);
    console.log("Department:", department);
}

showStudentInformation();
```

Output:

```text
University: BUBT
Name: Shihab
Semester: 3
Department: CSE
```

In this example:

- `university` is declared using `const`.
- `studentName` and `semester` use `let`.
- `department` is local to the function.
- The function can access variables from its surrounding scope.

## 14. Quick Revision

| Concept | Meaning |
|---|---|
| Variable | Named storage for data |
| `var` | Function-scoped declaration |
| `let` | Block-scoped, reassignable declaration |
| `const` | Block-scoped, non-reassignable declaration |
| Global scope | Accessible across its containing global environment |
| Function scope | Accessible within a function |
| Block scope | Accessible within a block |
| Lexical scope | Access determined by where code is written |
| Hoisting | Processing declarations before execution |
| TDZ | Period before `let` or `const` initialization |
| Reassignment | Giving a variable a new value |
| Mutation | Changing an object's or array's contents |

## 15. What Comes Next?

The next lesson covers **JavaScript Data Types and Type Conversion**, including:

- Primitive and non-primitive data types
- `typeof` operator
- Strings and numbers
- `undefined` vs `null`
- Type coercion
- Explicit type conversion
- Truthy and falsy values
