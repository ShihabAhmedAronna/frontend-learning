# CSS Architecture & Best Practices

## 1. What is CSS Architecture?

CSS architecture is the way CSS code is organized, structured, and maintained in a project.

In small projects, writing all CSS in one file may be manageable. However, large projects can contain hundreds or thousands of styles.

Without proper organization, CSS can become:
- Difficult to understand.
- Difficult to maintain.
- Repetitive.
- Hard to debug.
- Full of conflicting styles.

CSS architecture helps developers write reusable and organized code.

## 2. Organizing CSS Files

A large project can separate CSS into different files based on responsibility.

Example structure:

```text
project/
│
├── index.html
│
├── css/
│   ├── reset.css
│   ├── variables.css
│   ├── layout.css
│   ├── components.css
│   ├── utilities.css
│   └── style.css
│
└── images/
```

### Purpose of Each File

| File | Responsibility |
|---|---|
| reset.css | Normalizes browser default styles |
| variables.css | Stores reusable CSS variables |
| layout.css | Controls page layout |
| components.css | Styles buttons, cards, navigation, etc. |
| utilities.css | Contains small reusable helper classes |
| style.css | Main stylesheet that connects other files |

A small project does not need this many files. The structure should match the project's size.

## 3. CSS Reset

Different browsers may apply different default styles to HTML elements.

A CSS reset helps reduce unwanted differences.

Example:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

This removes default margins and padding and makes width calculations easier.

A more complete basic reset:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

body {
    margin: 0;
}

img,
picture,
video {
    max-width: 100%;
    display: block;
}
```

## 4. CSS Variables for Consistency

Instead of repeating the same colors and spacing values, define variables.

```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #64748b;
    --text-color: #1e293b;
    --background-color: #f8fafc;

    --spacing-small: 8px;
    --spacing-medium: 16px;
    --spacing-large: 32px;

    --border-radius: 8px;
}
```

Use them throughout the stylesheet:

```css
button {
    background-color: var(--primary-color);
    padding: var(--spacing-medium);
    border-radius: var(--border-radius);
}
```

Benefits:
- Consistent design.
- Easier global changes.
- Less repeated code.
- Better maintainability.

## 5. What is BEM?

BEM stands for:

- Block
- Element
- Modifier

It is a naming convention used to organize CSS class names.

### Block

A standalone component.

Example:

```html
<div class="card"></div>
```

Here, `card` is the block.

### Element

A part of a block.

BEM uses two underscores (`__`) to separate an element from its block.

```html
<div class="card">
    <h2 class="card__title">Product Name</h2>
    <p class="card__description">Product details</p>
</div>
```

Here:
- `card` is the block.
- `card__title` is an element.
- `card__description` is an element.

### Modifier

A variation of a block or element.

BEM uses two hyphens (`--`) for modifiers.

```html
<button class="button button--primary">
    Submit
</button>
```

Here:
- `button` is the block.
- `button--primary` is a modifier.

### Complete BEM Example

```html
<div class="card card--featured">
    <h2 class="card__title">Laptop</h2>

    <p class="card__description">
        A programming laptop.
    </p>

    <button class="card__button">
        View Details
    </button>
</div>
```

```css
.card {
    padding: 20px;
    border: 1px solid gray;
}

.card--featured {
    border: 2px solid blue;
}

.card__title {
    font-size: 24px;
}

.card__description {
    color: gray;
}

.card__button {
    background-color: blue;
    color: white;
}
```

BEM makes class names easier to understand and reduces accidental style conflicts.

## 6. Reusable CSS Classes

A reusable class can be applied to multiple elements.

Example:

```css
.container {
    width: 90%;
    max-width: 1100px;
    margin: auto;
}

.text-center {
    text-align: center;
}

.hidden {
    display: none;
}
```

HTML:

```html
<div class="container">
    <h1 class="text-center">Welcome</h1>
</div>
```

Reusable classes reduce duplication.

However, avoid creating too many classes that have unclear purposes.

## 7. Avoid Excessive Specificity

CSS specificity determines which selector wins when multiple rules target the same element.

Example:

```css
p {
    color: blue;
}

.text {
    color: red;
}
```

```html
<p class="text">Hello World</p>
```

The text becomes red because a class selector has greater specificity than a type selector.

Avoid unnecessarily complicated selectors:

```css
body div.container section.content p.text {
    color: red;
}
```

Prefer simpler selectors:

```css
.text {
    color: red;
}
```

Simple selectors are easier to maintain.

## 8. Avoid Excessive !important

The `!important` declaration gives a CSS declaration priority over normal declarations, including declarations with greater specificity.

Example:

```css
p {
    color: red !important;
}
```

This can make future changes difficult because ordinary CSS rules may not override it.

Use `!important` only when there is a clear reason.

## 9. CSS Inheritance

Some CSS properties are inherited from parent elements.

Common inherited properties include:
- `color`
- `font-family`
- `font-size`
- `line-height`
- `text-align`

Example:

```css
body {
    color: #333;
    font-family: Arial, sans-serif;
}
```

Child elements generally inherit these values unless another rule overrides them.

Properties such as `margin`, `padding`, and `border` are not normally inherited.

## 10. CSS Functions

CSS includes useful built-in functions.

### calc()

Performs calculations.

```css
.container {
    width: calc(100% - 40px);
}
```

### min()

Selects the smallest value.

```css
.container {
    width: min(90%, 1000px);
}
```

### max()

Selects the largest value.

```css
.container {
    width: max(300px, 50%);
}
```

### clamp()

Sets a flexible value between a minimum and maximum.

```css
h1 {
    font-size: clamp(24px, 4vw, 48px);
}
```

These functions help create flexible layouts.

## 11. CSS Nesting

Modern CSS supports nesting selectors inside other selectors.

Example:

```css
.card {
    padding: 20px;

    & h2 {
        color: blue;
    }

    &:hover {
        background-color: lightgray;
    }
}
```

The `&` represents the parent selector.

This is similar to writing:

```css
.card {
    padding: 20px;
}

.card h2 {
    color: blue;
}

.card:hover {
    background-color: lightgray;
}
```

Native CSS nesting is supported in modern browsers, but check compatibility when supporting older browsers.

## 12. CSS @import

The `@import` rule loads another stylesheet into a CSS file.

Example:

```css
@import url("variables.css");
@import url("components.css");
@import url("layout.css");
```

This can help organize CSS, but excessive imports can make stylesheet loading less efficient.

For many projects, using multiple `<link>` elements in HTML or a build tool is preferable.

## 13. CSS Naming Best Practices

Good class names should describe the purpose of an element.

Good examples:

```css
.product-card {}
.navigation-menu {}
.login-button {}
.page-header {}
```

Avoid unclear names:

```css
.box1 {}
.red-text {}
.big-div {}
.thing {}
```

Descriptive names make code easier to understand.

## 14. Performance Best Practices

Follow these principles:

1. Avoid unnecessary CSS rules.
2. Remove unused styles when appropriate.
3. Reuse common classes.
4. Avoid extremely complex selectors.
5. Use optimized images.
6. Prefer `transform` and `opacity` for many animations.
7. Keep CSS files organized.
8. Avoid unnecessary `!important`.
9. Use responsive units where appropriate.
10. Maintain consistent naming conventions.

## 15. Complete Organized CSS Example

### HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Organized CSS</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header class="header">
        <h1 class="header__title">My Website</h1>
    </header>

    <main class="container">

        <div class="card">
            <h2 class="card__title">Frontend Development</h2>

            <p class="card__description">
                Learning HTML, CSS and JavaScript.
            </p>

            <button class="button button--primary">
                Learn More
            </button>
        </div>

    </main>

</body>
</html>
```

### CSS (style.css)

```css
/* Variables */

:root {
    --primary-color: #2563eb;
    --text-color: #1e293b;
    --background-color: #f1f5f9;
    --spacing: 20px;
}

/* Reset */

*,
*::before,
*::after {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    color: var(--text-color);
    background-color: var(--background-color);
}

/* Layout */

.container {
    width: 90%;
    max-width: 1000px;
    margin: 40px auto;
}

/* Header */

.header {
    padding: var(--spacing);
    background-color: var(--primary-color);
    color: white;
    text-align: center;
}

/* Card Component */

.card {
    padding: var(--spacing);
    background-color: white;
    border-radius: 8px;
}

.card__title {
    margin-top: 0;
}

.card__description {
    color: gray;
}

/* Button Component */

.button {
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

.button--primary {
    background-color: var(--primary-color);
    color: white;
}

.button--primary:hover {
    background-color: #1d4ed8;
}
```

## 16. Important Points to Remember

1. CSS architecture organizes stylesheets for maintainability.
2. CSS resets reduce unwanted browser default differences.
3. CSS variables store reusable values.
4. BEM stands for Block, Element, Modifier.
5. BEM uses `__` for elements and `--` for modifiers.
6. Reusable classes reduce repeated code.
7. Simple selectors are easier to maintain.
8. Excessive `!important` creates maintenance problems.
9. Inheritance passes certain property values from parents to children.
10. `calc()`, `min()`, `max()`, and `clamp()` perform useful calculations.
11. Modern CSS supports native nesting.
12. Good naming and organization make projects easier to manage.

**Lesson completed: CSS Architecture & Best Practices.**
