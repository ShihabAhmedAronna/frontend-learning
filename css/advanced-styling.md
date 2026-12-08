# CSS Advanced Styling — Complete Guide

## 1. Introduction

CSS provides many advanced features that help developers create attractive, reusable, and maintainable designs.

In this lesson, we will cover:

1. CSS Variables
2. Pseudo-classes
3. Pseudo-elements
4. Box Shadow
5. Text Shadow
6. CSS Filters
7. Gradients
8. CSS Outline
9. Cursor Properties
10. Scroll Behavior

## 2. CSS Variables (Custom Properties)

CSS variables allow developers to store reusable values and use them throughout a stylesheet.

They are useful for maintaining consistent colors, spacing, and font sizes.

### Defining Variables

CSS variables usually start with two hyphens (`--`).

```css
:root {
    --primary-color: steelblue;
    --secondary-color: orange;
    --main-padding: 20px;
    --main-radius: 8px;
}
```

`:root` represents the document's root element. Variables defined here can generally be accessed throughout the document.

### Using Variables

Use the `var()` function to access a variable.

```css
button {
    background-color: var(--primary-color);
    padding: var(--main-padding);
    border-radius: var(--main-radius);
}
```

### Changing Variables

Variables can be overridden inside another selector.

```css
:root {
    --primary-color: blue;
}

.dark-theme {
    --primary-color: black;
}
```

Elements inside `.dark-theme` use black as the primary color.

### Fallback Values

A fallback value is used when a variable is unavailable or invalid.

```css
.box {
    background-color: var(--unknown-color, gray);
}
```

Here, gray is used if `--unknown-color` cannot provide a valid value.

## 3. CSS Pseudo-classes

A pseudo-class selects an element based on its state or position.

Pseudo-classes begin with a single colon (`:`).

### Common Pseudo-classes

| Pseudo-class | Purpose |
|---|---|
| `:hover` | When the pointer is over an element |
| `:active` | While an element is being activated |
| `:focus` | When an element receives focus |
| `:visited` | A previously visited link |
| `:first-child` | An element that is its parent's first child |
| `:last-child` | An element that is its parent's last child |
| `:nth-child()` | Selects children by position or pattern |
| `:not()` | Excludes elements matching a selector |
| `:checked` | A checked checkbox or radio button |
| `:disabled` | A disabled form control |

### :hover

```css
button:hover {
    background-color: orange;
}
```

Changes the button's background when the pointer is over it.

### :focus

```css
input:focus {
    border: 2px solid blue;
    outline: none;
}
```

Applies when the input receives focus.

For accessibility, always provide a visible focus indicator when removing the default outline.

### :nth-child()

```css
li:nth-child(2) {
    color: red;
}
```

Selects the second child when it is an `li` element.

More examples:

```css
li:nth-child(odd) {
    background-color: lightgray;
}

li:nth-child(even) {
    background-color: white;
}
```

### :not()

```css
button:not(.primary) {
    background-color: gray;
}
```

Selects buttons that do not have the `primary` class.

## 4. CSS Pseudo-elements

Pseudo-elements style a specific part of an element or create generated content.

They generally use two colons (`::`).

### Common Pseudo-elements

| Pseudo-element | Purpose |
|---|---|
| `::before` | Inserts generated content before an element's content |
| `::after` | Inserts generated content after an element's content |
| `::first-letter` | Styles the first letter |
| `::first-line` | Styles the first line |
| `::selection` | Styles selected text |
| `::placeholder` | Styles placeholder text |

### ::before

```css
h2::before {
    content: "★ ";
    color: orange;
}
```

Adds a star before the heading's content.

### ::after

```css
h2::after {
    content: " ✓";
    color: green;
}
```

Adds a check mark after the heading's content.

**Important:** The `content` property is required for generated content using `::before` and `::after`.

### ::first-letter

```css
p::first-letter {
    font-size: 30px;
    font-weight: bold;
    color: red;
}
```

Styles the first letter of a paragraph.

### ::selection

```css
::selection {
    background-color: yellow;
    color: black;
}
```

Changes the appearance of selected text.

## 5. Pseudo-class vs Pseudo-element

| Pseudo-class | Pseudo-element |
|---|---|
| Selects an element based on its state or position | Styles a specific part of an element or creates generated content |
| Uses one colon | Usually uses two colons |
| Example: `:hover` | Example: `::before` |
| Example: `:focus` | Example: `::first-letter` |

## 6. Box Shadow

The `box-shadow` property adds a shadow around an element's box.

### Syntax

```css
box-shadow: offset-x offset-y blur-radius spread-radius color;
```

Example:

```css
.card {
    box-shadow: 5px 5px 10px 2px gray;
}
```

Meaning:

- `5px`: Horizontal offset.
- `5px`: Vertical offset.
- `10px`: Blur radius.
- `2px`: Spread radius.
- `gray`: Shadow color.

### Multiple Shadows

```css
.card {
    box-shadow: 2px 2px 5px gray,
                0 0 10px lightblue;
}
```

Multiple shadows can be applied to one element.

### Inset Shadow

The `inset` keyword places the shadow inside the element.

```css
.box {
    box-shadow: inset 0 0 10px gray;
}
```

## 7. Text Shadow

The `text-shadow` property adds a shadow to text.

### Syntax

```css
text-shadow: offset-x offset-y blur-radius color;
```

Example:

```css
h1 {
    text-shadow: 2px 2px 5px gray;
}
```

It creates a shadow behind the heading text.

Unlike `box-shadow`, text shadow does not have a spread-radius value.

## 8. CSS Filters

The `filter` property applies visual effects to an element.

| Filter | Purpose |
|---|---|
| `blur()` | Blurs an element |
| `brightness()` | Changes brightness |
| `contrast()` | Changes contrast |
| `grayscale()` | Converts colors to grayscale |
| `sepia()` | Applies a sepia effect |
| `opacity()` | Changes transparency |
| `saturate()` | Changes color intensity |
| `invert()` | Inverts colors |
| `hue-rotate()` | Rotates colors around the hue wheel |

Examples:

```css
img {
    filter: grayscale(100%);
}
```

```css
img {
    filter: blur(3px);
}
```

```css
img {
    filter: brightness(120%);
}
```

Multiple filters:

```css
img {
    filter: grayscale(50%) brightness(110%) contrast(120%);
}
```

## 9. CSS Gradients

Gradients create smooth transitions between colors.

CSS supports three main types.

### Linear Gradient

Creates a gradient along a straight line.

```css
.box {
    background: linear-gradient(to right, blue, purple);
}
```

Other directions:

```css
background: linear-gradient(to bottom, red, yellow);
background: linear-gradient(45deg, blue, green);
```

### Radial Gradient

Creates a gradient spreading outward from a central point.

```css
.box {
    background: radial-gradient(circle, yellow, orange, red);
}
```

### Conic Gradient

Creates a gradient around a central point.

```css
.box {
    background: conic-gradient(red, yellow, green, blue, red);
}
```

## 10. CSS Outline

An outline is a line drawn outside an element's border.

```css
button {
    border: 2px solid blue;
    outline: 3px solid orange;
}
```

### Border vs Outline

| Border | Outline |
|---|---|
| Part of the element's box | Drawn outside the border |
| Takes up space in the box model | Does not take up layout space |
| Can have rounded corners | Does not follow border radius in exactly the same way |
| Can be styled on individual sides | Generally applied around the element |

Outline is especially useful for keyboard focus indicators.

## 11. Cursor Property

The `cursor` property controls the pointer appearance when hovering over an element.

Common values:

| Value | Appearance or purpose |
|---|---|
| `pointer` | Hand pointer, commonly used for clickable controls |
| `default` | Normal pointer |
| `text` | Text selection cursor |
| `move` | Indicates movable content |
| `not-allowed` | Indicates an unavailable action |
| `wait` | Indicates waiting |
| `crosshair` | Crosshair pointer |

Example:

```css
button {
    cursor: pointer;
}

.disabled {
    cursor: not-allowed;
}
```

## 12. Scroll Behavior

The `scroll-behavior` property controls how scrolling happens when navigating to another position on a page.

```css
html {
    scroll-behavior: smooth;
}
```

When a user clicks a link to an element lower on the page, the browser scrolls smoothly instead of jumping immediately.

For accessibility, consider respecting reduced-motion preferences:

```css
@media (prefers-reduced-motion: reduce) {
    html {
        scroll-behavior: auto;
    }
}
```

## 13. Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Advanced CSS Styling</title>

    <style>
        :root {
            --primary-color: steelblue;
            --background-color: #f4f4f4;
            --card-radius: 10px;
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 30px;
            font-family: Arial, sans-serif;
            background-color: var(--background-color);
        }

        h1 {
            text-align: center;
            color: var(--primary-color);
        }

        h1::after {
            content: " ★";
            color: orange;
        }

        .card {
            max-width: 350px;
            margin: 30px auto;
            padding: 25px;
            background: white;
            border-radius: var(--card-radius);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card p::first-letter {
            font-size: 25px;
            font-weight: bold;
        }

        button {
            padding: 12px 20px;
            border: none;
            border-radius: 5px;
            background: var(--primary-color);
            color: white;
            cursor: pointer;
        }

        button:hover {
            background: darkblue;
        }

        button:focus-visible {
            outline: 3px solid orange;
            outline-offset: 3px;
        }

        input {
            padding: 10px;
            border: 1px solid gray;
        }

        input:focus {
            border-color: var(--primary-color);
        }

        input::placeholder {
            color: gray;
        }

        .gradient {
            height: 100px;
            margin-top: 20px;
            background: linear-gradient(to right, blue, purple);
            border-radius: 8px;
        }
    </style>
</head>

<body>

    <h1>Advanced CSS Styling</h1>

    <div class="card">
        <h2>CSS Card</h2>

        <p>
            CSS provides many features for creating
            attractive and reusable designs.
        </p>

        <button>Learn More</button>

        <div class="gradient"></div>
    </div>

    <input type="text" placeholder="Enter your name">

</body>
</html>
```

## 14. Important Points to Remember

1. CSS variables store reusable values.
2. `:root` is commonly used to define global variables.
3. `var()` accesses CSS variables.
4. Pseudo-classes select elements based on states or positions.
5. Pseudo-elements style parts of elements or generate content.
6. `::before` and `::after` commonly require the `content` property.
7. `box-shadow` creates shadows around boxes.
8. `text-shadow` creates shadows around text.
9. `filter` applies visual effects.
10. Gradients create smooth color transitions.
11. `outline` does not take up layout space.
12. `cursor` changes the pointer appearance.
13. `scroll-behavior: smooth` enables smooth scrolling.
14. Visible keyboard focus indicators are important for accessibility.

**Lesson completed: CSS Advanced Styling & Visual Effects.**
