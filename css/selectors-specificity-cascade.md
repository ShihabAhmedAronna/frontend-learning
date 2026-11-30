# CSS Selectors, Specificity, Inheritance & Cascade — Day 04

## 1. What are CSS Selectors?

CSS selectors identify the HTML elements that a CSS rule will style.

Example:

```css
p {
    color: blue;
}
```

Here:
- `p` is the selector.
- `color` is the property.
- `blue` is the value.

CSS provides several types of selectors.

## 2. Basic Selectors

### Element Selector

Selects all elements with a particular HTML tag.

```css
h1 {
    color: blue;
}
```

Selects every `<h1>` element.

### Class Selector

Selects elements with a specific class.

```html
<p class="notice">Important information</p>
```

```css
.notice {
    color: red;
}
```

A class selector starts with `.`.

Multiple elements can share the same class.

### ID Selector

Selects an element with a specific ID.

```html
<h1 id="main-heading">Welcome</h1>
```

```css
#main-heading {
    color: green;
}
```

An ID selector starts with `#`.

An ID should be unique within an HTML document.

### Universal Selector

Selects all elements.

```css
* {
    box-sizing: border-box;
}
```

### Grouping Selector

Applies the same declarations to multiple selectors.

```css
h1, h2, p {
    font-family: Arial, sans-serif;
}
```

## 3. Combinator Selectors

Combinators describe relationships between elements.

### Descendant Combinator

Uses a space between selectors.

```css
div p {
    color: blue;
}
```

Selects every `<p>` element inside a `<div>`, including deeply nested paragraphs.

### Child Combinator

Uses `>`.

```css
div > p {
    color: red;
}
```

Selects only `<p>` elements that are direct children of a `<div>`.

### Adjacent Sibling Combinator

Uses `+`.

```css
h1 + p {
    color: green;
}
```

Selects the first `<p>` immediately following an `<h1>` when both share the same parent.

### General Sibling Combinator

Uses `~`.

```css
h1 ~ p {
    color: purple;
}
```

Selects all `<p>` siblings that appear after an `<h1>` under the same parent.

### Combinator Summary

| Combinator | Example | Meaning |
|---|---|---|
| Descendant | `div p` | Any paragraph inside a div |
| Child | `div > p` | Direct child paragraph |
| Adjacent sibling | `h1 + p` | Immediately following paragraph |
| General sibling | `h1 ~ p` | All following paragraph siblings |

## 4. Attribute Selectors

Attribute selectors target elements based on their attributes or attribute values.

### Attribute Exists

```css
input[required] {
    border: 1px solid red;
}
```

Selects inputs that have the `required` attribute.

### Exact Attribute Value

```css
input[type="email"] {
    background-color: lightyellow;
}
```

Selects email input elements.

### Attribute Starts With

```css
a[href^="https"] {
    color: green;
}
```

Selects links whose `href` value starts with `https`.

### Attribute Ends With

```css
a[href$=".pdf"] {
    color: red;
}
```

Selects links whose `href` value ends with `.pdf`.

### Attribute Contains

```css
a[href*="example"] {
    text-decoration: underline;
}
```

Selects links whose `href` contains the text `example`.

## 5. Pseudo-Classes

A pseudo-class selects an element based on its state or position.

Pseudo-classes use a single colon (`:`).

### :hover

Applies when the pointer is over an element.

```css
button:hover {
    background-color: blue;
    color: white;
}
```

### :active

Applies while an element is being activated, such as during a mouse click.

```css
button:active {
    background-color: darkblue;
}
```

### :focus

Applies when an element receives focus, such as through keyboard navigation.

```css
input:focus {
    border-color: blue;
    outline: 2px solid lightblue;
}
```

### :visited

Selects links that the browser considers visited.

```css
a:visited {
    color: purple;
}
```

### :first-child

Selects an element if it is the first child of its parent.

```css
li:first-child {
    color: red;
}
```

### :last-child

Selects an element if it is the last child of its parent.

```css
li:last-child {
    color: blue;
}
```

### :nth-child()

Selects an element based on its position among its parent's children.

```css
li:nth-child(2) {
    color: green;
}
```

This selects the second child if it is an `<li>`.

Other examples:

```css
li:nth-child(odd) {
    background-color: lightgray;
}

li:nth-child(even) {
    background-color: white;
}
```

### :not()

Selects elements that do not match a specified selector.

```css
p:not(.special) {
    color: gray;
}
```

Selects paragraphs that do not have the `special` class.

## 6. Pseudo-Elements

Pseudo-elements style a specific part of an element or create a generated part of its content.

They generally use double colons (`::`).

### ::before

Creates a generated part before an element's content.

```css
h2::before {
    content: "★ ";
}
```

### ::after

Creates a generated part after an element's content.

```css
h2::after {
    content: " ✓";
}
```

### ::first-letter

Styles the first letter of a text block.

```css
p::first-letter {
    font-size: 30px;
    color: red;
}
```

### ::first-line

Styles the first formatted line of a text block.

```css
p::first-line {
    font-weight: bold;
}
```

### ::selection

Styles the portion of text selected by the user.

```css
::selection {
    background-color: yellow;
    color: black;
}
```

### Pseudo-Class vs Pseudo-Element

| Pseudo-Class | Pseudo-Element |
|---|---|
| Selects an element based on state or position | Targets a specific part of an element |
| Uses `:` | Generally uses `::` |
| Example: `:hover` | Example: `::before` |
| Example: `:focus` | Example: `::first-letter` |

## 7. CSS Specificity

Specificity is the system browsers use to determine which competing CSS selector has higher priority.

When multiple declarations set the same property on the same element, specificity helps determine which declaration wins.

The main specificity categories are:

| Category | Examples | Specificity contribution |
|---|---|---|
| Inline styles | `style="color: red"` | 1-0-0-0 |
| ID selectors | `#header` | 0-1-0-0 |
| Class, attribute and pseudo-class selectors | `.box`, `[type="text"]`, `:hover` | 0-0-1-0 |
| Element and pseudo-element selectors | `p`, `::before` | 0-0-0-1 |

Universal selectors, combinators and the `:where()` pseudo-class contribute zero specificity.

### Specificity Example

HTML:

```html
<p id="intro" class="text">Hello World</p>
```

CSS:

```css
p {
    color: blue;
}

.text {
    color: green;
}

#intro {
    color: red;
}
```

The ID selector has higher specificity than the class and element selectors.

Therefore, the text is red.

### Specificity Comparison

For ordinary selectors, compare the categories from left to right:

1. Inline styles
2. ID selectors
3. Class, attribute and pseudo-class selectors
4. Element and pseudo-element selectors

A higher category takes priority over any number of selectors in lower categories.

For example:

```css
#content {
    color: red;
}

.container .box .text {
    color: blue;
}
```

The ID selector wins because its ID category is higher.

### Important Specificity Rule

Specificity is not calculated by simply counting all selectors.

For example:

```css
#main {
    color: red;
}

.container .box p {
    color: blue;
}
```

The first selector wins because it contains an ID selector.

## 8. The CSS Cascade

The cascade is the process browsers use to decide which CSS declarations apply when multiple declarations compete.

It considers several factors, including:

- Origin and importance
- Cascade layer priority
- Specificity
- Scoping proximity where applicable
- Source order

### Source Order

When declarations have equal priority and specificity, the later declaration generally wins.

```css
p {
    color: red;
}

p {
    color: blue;
}
```

The paragraph becomes blue because the second declaration comes later.

### !important

The `!important` annotation gives a declaration increased priority within the cascade.

```css
p {
    color: red !important;
}

p {
    color: blue;
}
```

The paragraph becomes red under these conditions.

Avoid using `!important` unnecessarily because it makes styles harder to maintain.

### Important Note

The cascade is broader than specificity. A declaration with higher cascade priority can win even if its selector has lower specificity.

## 9. CSS Inheritance

Inheritance is the process through which some CSS properties pass from a parent element to its descendants.

Example:

```html
<div>
    <p>Hello World</p>
</div>
```

```css
div {
    color: blue;
    font-family: Arial, sans-serif;
}
```

The paragraph normally inherits the text color and font family from its parent.

### Commonly Inherited Properties

- `color`
- `font-family`
- `font-size`
- `font-style`
- `font-weight`
- `line-height`
- `text-align`

### Commonly Non-Inherited Properties

- `margin`
- `padding`
- `border`
- `width`
- `height`
- `background-color`

These properties generally apply to the element itself rather than automatically passing to its children.

## 10. CSS Special Values

CSS has special values that control how properties behave.

### inherit

Forces a property to take its parent's computed value.

```css
p {
    color: inherit;
}
```

### initial

Sets a property to its initial value as defined by CSS.

```css
p {
    color: initial;
}
```

### unset

Acts like `inherit` for inherited properties and `initial` for non-inherited properties.

```css
p {
    color: unset;
}
```

### revert

Rolls a property back to the value established by an earlier cascade origin or layer.

```css
p {
    color: revert;
}
```

## 11. The :where() and :is() Selectors

These modern selectors help organize CSS rules.

### :is()

Groups selectors and matches an element if it matches any selector in the list.

```css
:is(h1, h2, h3) {
    font-family: Arial, sans-serif;
}
```

Its specificity is based on the most specific selector in its argument list.

### :where()

Works similarly to `:is()`, but contributes zero specificity.

```css
:where(h1, h2, h3) {
    color: navy;
}
```

This makes it useful for writing styles that are easy to override.

## 12. Complete Example

HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Selectors</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <main class="container">
        <h1 id="heading">CSS Selectors</h1>

        <p class="description">
            Learning how CSS selectors work.
        </p>

        <button class="button">Read More</button>

        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </main>

</body>
</html>
```

CSS:

```css
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    color: #333333;
}

.container {
    max-width: 700px;
    margin: 40px auto;
    padding: 20px;
}

#heading {
    color: navy;
}

.description {
    font-size: 18px;
}

.button {
    background-color: blue;
    color: white;
    border: none;
    padding: 10px 20px;
    cursor: pointer;
}

.button:hover {
    background-color: darkblue;
}

li:first-child {
    color: red;
}

li:last-child {
    color: green;
}
```

This example demonstrates:
- Universal selector
- Element selector
- Class selector
- ID selector
- Pseudo-classes
- External CSS
- Specific styling for different elements

## 13. Quick Revision

| Concept | Meaning |
|---|---|
| Selector | Identifies HTML elements |
| Combinator | Defines relationships between elements |
| Attribute selector | Selects elements based on attributes |
| Pseudo-class | Selects an element based on state or position |
| Pseudo-element | Targets a specific part of an element |
| Specificity | Helps resolve competing declarations |
| Cascade | Determines which declarations apply |
| Inheritance | Passes certain property values from parent to child |
| `!important` | Raises declaration priority |
| `:is()` | Groups selectors |
| `:where()` | Groups selectors with zero specificity |

**Remember:**
- `.` selects a class.
- `#` selects an ID.
- `>` selects direct children.
- `+` selects the adjacent sibling.
- `~` selects following siblings.
- `:` introduces pseudo-classes.
- `::` generally introduces pseudo-elements.
- When specificity and other cascade factors are equal, later source order wins.

## 14. Official Learning Resources

- CSS Selectors: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors
- Specificity: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Specificity
- Cascade: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Cascade
- Inheritance: https://developer.mozilla.org/en-US/docs/Web/CSS/inheritance

**End of Day 04 — Lesson 01: CSS Selectors, Specificity, Inheritance & Cascade.**
