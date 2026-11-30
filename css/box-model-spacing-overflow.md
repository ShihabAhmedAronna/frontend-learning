# CSS Box Model, Margin, Padding & Overflow

## 1. What is the CSS Box Model?

The CSS Box Model describes how the browser calculates the space occupied by an HTML element.

Every HTML element is represented as a rectangular box.

The box consists of four layers:

1. Content
2. Padding
3. Border
4. Margin

### Box Model Structure

```text
+--------------------------------------+
|               MARGIN                 |
|  +--------------------------------+  |
|  |             BORDER             |  |
|  |  +--------------------------+  |  |
|  |  |         PADDING          |  |  |
|  |  |  +--------------------+  |  |  |
|  |  |  |      CONTENT       |  |  |  |
|  |  |  +--------------------+  |  |  |
|  |  +--------------------------+  |  |
|  +--------------------------------+  |
+--------------------------------------+
```

## 2. Content

Content is the actual material inside an element.

It may include:

- Text
- Images
- Other HTML elements

Example:

```css
div {
    width: 300px;
    height: 150px;
}
```

Here, the content area has a width of 300px and a height of 150px under the default box-sizing model.

## 3. Padding

Padding is the space between the content and the border.

Example:

```css
div {
    padding: 20px;
}
```

This adds 20px of padding on all four sides.

### Individual Padding Properties

```css
div {
    padding-top: 10px;
    padding-right: 20px;
    padding-bottom: 30px;
    padding-left: 40px;
}
```

### Padding Shorthand

CSS supports four shorthand patterns.

**One value:**

```css
div {
    padding: 20px;
}
```

All four sides receive 20px.

**Two values:**

```css
div {
    padding: 10px 20px;
}
```

- First value: top and bottom.
- Second value: left and right.

**Three values:**

```css
div {
    padding: 10px 20px 30px;
}
```

- First: top.
- Second: left and right.
- Third: bottom.

**Four values:**

```css
div {
    padding: 10px 20px 30px 40px;
}
```

Order: top → right → bottom → left.

Remember: **TRBL**.

## 4. Border

A border surrounds the content and padding.

Example:

```css
div {
    border: 2px solid black;
}
```

The shorthand contains:

- Border width
- Border style
- Border color

### Individual Border Properties

```css
div {
    border-width: 2px;
    border-style: solid;
    border-color: black;
}
```

### Border on Individual Sides

```css
div {
    border-top: 2px solid red;
    border-right: 2px solid blue;
    border-bottom: 2px solid green;
    border-left: 2px solid black;
}
```

### Border Radius

Controls the rounding of corners.

```css
div {
    border-radius: 10px;
}
```

A fully rounded circular shape can be created for a square element:

```css
.circle {
    width: 100px;
    height: 100px;
    border-radius: 50%;
}
```

## 5. Margin

Margin is the space outside an element's border.

It separates an element from surrounding elements.

Example:

```css
div {
    margin: 20px;
}
```

### Individual Margin Properties

```css
div {
    margin-top: 10px;
    margin-right: 20px;
    margin-bottom: 30px;
    margin-left: 40px;
}
```

### Margin Shorthand

The same four shorthand patterns used by padding apply to margin.

```css
div {
    margin: 10px;
}
```

```css
div {
    margin: 10px 20px;
}
```

```css
div {
    margin: 10px 20px 30px;
}
```

```css
div {
    margin: 10px 20px 30px 40px;
}
```

The four-value order is also TRBL.

### Centering an Element Horizontally

```css
.container {
    width: 600px;
    margin: 0 auto;
}
```

`auto` distributes the available horizontal space equally on both sides when the element has a suitable width and its containing block has available space.

## 6. Margin vs Padding

| Margin | Padding |
|---|---|
| Space outside the border | Space inside the border |
| Separates elements | Separates content from border |
| Background does not extend into margin | Background extends through padding |
| Can be negative | Cannot be negative |

Example:

```css
.card {
    margin: 20px;
    padding: 20px;
    border: 2px solid black;
}
```

- Margin creates space outside the card.
- Padding creates space inside the card.

## 7. Box Sizing

The `box-sizing` property controls how the browser calculates an element's declared width and height.

There are two important values.

### A. content-box

This is the default value.

The declared width and height apply only to the content area.

```css
div {
    box-sizing: content-box;
    width: 300px;
    padding: 20px;
    border: 5px solid black;
}
```

Total width:

300 + 20 + 20 + 5 + 5 = **350px**

### B. border-box

The declared width and height include content, padding and border.

```css
div {
    box-sizing: border-box;
    width: 300px;
    padding: 20px;
    border: 5px solid black;
}
```

Total width = **300px**

The content area becomes smaller to accommodate padding and border.

### Comparison

| content-box | border-box |
|---|---|
| Default CSS value | Commonly used in modern layouts |
| Width applies to content only | Width includes content, padding and border |
| Padding increases total width | Padding does not increase declared width |
| Border increases total width | Border does not increase declared width |

### Common Best Practice

Many developers use:

```css
* {
    box-sizing: border-box;
}
```

This makes sizing easier to manage across a website.

## 8. Width and Height Calculation

Consider:

```css
.box {
    width: 200px;
    height: 100px;
    padding: 10px;
    border: 5px solid black;
    margin: 20px;
}
```

With the default `content-box`:

**Total width including margin:**

200 + 10 + 10 + 5 + 5 + 20 + 20 = 270px

**Total height including margin:**

100 + 10 + 10 + 5 + 5 + 20 + 20 = 170px

Remember:

- Content width = 200px
- Total border-box width = 230px
- Total width including margin = 270px

Margin is not part of the element's border-box dimensions.

## 9. Margin Collapsing

Vertical margins between certain block-level elements can collapse.

This means the margins do not always add together.

Example:

```css
.box-one {
    margin-bottom: 30px;
}

.box-two {
    margin-top: 20px;
}
```

When these are adjacent block elements in the same normal flow, their vertical margins can collapse to 30px rather than 50px.

For positive margins, the larger margin is used.

Important:
- Vertical margins can collapse in certain layouts.
- Horizontal margins do not collapse.
- Padding and borders do not collapse.

## 10. CSS Overflow

Overflow controls what happens when content is larger than an element's available content area.

Example:

```css
div {
    width: 200px;
    height: 100px;
    overflow: hidden;
}
```

### A. visible

Default value. Content can extend outside the element's box.

```css
div {
    overflow: visible;
}
```

### B. hidden

Content outside the element's overflow area is clipped.

```css
div {
    overflow: hidden;
}
```

### C. scroll

Provides scrolling mechanisms for the element, even when the content does not currently overflow.

```css
div {
    overflow: scroll;
}
```

### D. auto

The browser provides scrolling mechanisms when needed.

```css
div {
    overflow: auto;
}
```

### E. clip

Clips overflowing content without providing scrolling mechanisms.

```css
div {
    overflow: clip;
}
```

### Overflow Summary

| Value | Behavior |
|---|---|
| `visible` | Content can extend outside |
| `hidden` | Clips overflowing content |
| `scroll` | Provides scrolling mechanisms |
| `auto` | Provides scrolling when needed |
| `clip` | Clips content without scrolling |

### Horizontal and Vertical Overflow

You can control each direction separately.

```css
div {
    overflow-x: auto;
    overflow-y: hidden;
}
```

- `overflow-x` controls horizontal overflow.
- `overflow-y` controls vertical overflow.

## 11. Display and Box Behavior

The `display` property determines how an element participates in layout.

Three important values:

### Block

```css
div {
    display: block;
}
```

Common characteristics:
- Starts on a new line in normal flow.
- Normally occupies the available width.
- Width and height can be set.

Examples: `<div>`, `<p>`, `<h1>`.

### Inline

```css
span {
    display: inline;
}
```

Common characteristics:
- Does not normally start on a new line.
- Flows within surrounding text.
- Width and height do not control its layout in the same way as block elements.

Examples: `<span>`, `<a>`, `<strong>`.

### Inline-Block

```css
span {
    display: inline-block;
    width: 150px;
    height: 50px;
}
```

Common characteristics:
- Flows alongside inline content.
- Width and height can be set.
- Padding and borders are included in its box.

### Comparison

| Block | Inline | Inline-Block |
|---|---|---|
| Starts on a new line | Flows within a line | Flows within a line |
| Normally fills available width | Takes space needed by content | Takes space according to its dimensions |
| Width and height work | Width and height do not work normally | Width and height work |

## 12. Complete Example

### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Box Model</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="card">
        <h1>CSS Box Model</h1>

        <p>
            Every HTML element is represented as a box.
            Padding, border and margin control its spacing.
        </p>

        <button>Learn More</button>
    </div>

</body>
</html>
```

### style.css

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    background-color: #f2f2f2;
    font-family: Arial, sans-serif;
}

.card {
    width: 100%;
    max-width: 500px;
    margin: 40px auto;
    padding: 25px;
    background-color: white;
    border: 1px solid #dddddd;
    border-radius: 10px;
}

.card h1 {
    margin-top: 0;
    color: navy;
}

.card p {
    line-height: 1.6;
    color: #555555;
}

.card button {
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    background-color: blue;
    color: white;
}
```

## 13. Quick Revision

| Concept | Meaning |
|---|---|
| Content | Actual element content |
| Padding | Space between content and border |
| Border | Surrounds padding and content |
| Margin | Space outside the border |
| `content-box` | Width applies to content only |
| `border-box` | Width includes padding and border |
| Margin collapsing | Certain vertical margins combine |
| Overflow | Controls overflowing content |
| `visible` | Overflow remains visible |
| `hidden` | Overflow is clipped |
| `scroll` | Provides scrolling mechanisms |
| `auto` | Scrolling when needed |
| `clip` | Clips without scrolling |
| `block` | Starts on a new line |
| `inline` | Flows within a line |
| `inline-block` | Inline flow with block-like dimensions |

## 14. Official Learning Resources

- MDN Box Model: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model
- MDN Margin: https://developer.mozilla.org/en-US/docs/Web/CSS/margin
- MDN Padding: https://developer.mozilla.org/en-US/docs/Web/CSS/padding
- MDN Overflow: https://developer.mozilla.org/en-US/docs/Web/CSS/overflow
- MDN Display: https://developer.mozilla.org/en-US/docs/Web/CSS/display

**End of Day 04 — Lesson 02: CSS Box Model, Margin, Padding & Overflow.**
