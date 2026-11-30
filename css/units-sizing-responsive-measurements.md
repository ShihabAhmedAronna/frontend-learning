# CSS Units, Sizing & Responsive Measurements

## 1. What are CSS Units?

CSS units define measurements used for styling HTML elements.

They control:
- Width and height
- Font size
- Margin and padding
- Border thickness
- Layout dimensions
- Responsive sizing

CSS units are divided into two main categories:

1. Absolute units
2. Relative units

## 2. Absolute Units

Absolute units represent fixed measurements.

| Unit | Meaning |
|---|---|
| `px` | CSS pixel |
| `cm` | Centimeter |
| `mm` | Millimeter |
| `in` | Inch |
| `pt` | Point |
| `pc` | Pica |

Example:

```css
.box {
    width: 300px;
    height: 150px;
    padding: 20px;
}
```

### Important: CSS Pixel

A CSS pixel (`px`) is not necessarily equal to one physical screen pixel.

The browser maps CSS pixels to physical display pixels depending on device characteristics and scaling.

## 3. Relative Units

Relative units depend on another measurement or context.

Important relative units:

| Unit | Meaning |
|---|---|
| `%` | Relative to a relevant reference dimension |
| `em` | Relative to the element's computed font size for font-size |
| `rem` | Relative to the root element's font size |
| `vw` | 1% of viewport width |
| `vh` | 1% of viewport height |
| `vmin` | 1% of the smaller viewport dimension |
| `vmax` | 1% of the larger viewport dimension |

## 4. Percentage (%)

Percentage values depend on the property and its reference context.

Example:

```css
.container {
    width: 80%;
}
```

If the containing block is 1000px wide, the container's width is 800px.

Another example:

```css
.child {
    width: 50%;
}
```

If its containing block is 600px wide, the child's width is 300px.

Percentage height has an important difference: it generally depends on the containing block's height. If that height is not explicitly established, a percentage height may not behave as expected.

## 5. EM Unit

`em` is a relative unit.

For `font-size`, it is calculated relative to the inherited or parent font size.

Example:

```css
.parent {
    font-size: 20px;
}

.child {
    font-size: 2em;
}
```

The child font size becomes:

2 × 20px = 40px

For other properties, such as padding, `em` is generally based on the element's own computed font size.

Example:

```css
button {
    font-size: 20px;
    padding: 1em;
}
```

The padding is 20px on each side.

## 6. REM Unit

`rem` stands for root em.

It is relative to the computed font size of the root HTML element.

Example:

```css
html {
    font-size: 16px;
}

h1 {
    font-size: 2rem;
}
```

The heading font size becomes:

2 × 16px = 32px

Another example:

```css
.container {
    padding: 1.5rem;
    margin: 2rem;
}
```

With a 16px root font size:
- Padding = 24px
- Margin = 32px

### EM vs REM

| EM | REM |
|---|---|
| Relative to the element's font-size context | Relative to root font size |
| Can compound through nested elements | Does not compound through parent font sizes |
| Useful for component-relative sizing | Useful for consistent site-wide sizing |

## 7. Viewport Units

The viewport is the visible area of a browser window.

### VW — Viewport Width

`1vw` equals 1% of the viewport width.

```css
.container {
    width: 80vw;
}
```

If viewport width is 1000px:

80vw = 800px

### VH — Viewport Height

`1vh` equals 1% of the viewport height.

```css
.hero {
    height: 100vh;
}
```

This sets the element's height to the viewport height.

### VMIN

`1vmin` equals 1% of the smaller viewport dimension.

### VMAX

`1vmax` equals 1% of the larger viewport dimension.

Example:

```css
.heading {
    font-size: 5vmin;
}
```

### Modern Mobile Viewport Units

Mobile browsers have changing browser interface areas.

Modern CSS provides:

- `svh`: small viewport height
- `lvh`: large viewport height
- `dvh`: dynamic viewport height

Example:

```css
.hero {
    min-height: 100dvh;
}
```

`dvh` follows the dynamic viewport height as browser interface areas change.

## 8. Width and Height

CSS provides several properties to control element dimensions.

### Width

```css
.box {
    width: 300px;
}
```

### Height

```css
.box {
    height: 200px;
}
```

### Min-Width

Sets the minimum allowed width.

```css
.container {
    min-width: 200px;
}
```

### Max-Width

Sets the maximum allowed width.

```css
.container {
    max-width: 1200px;
}
```

### Min-Height

```css
.container {
    min-height: 300px;
}
```

### Max-Height

```css
.container {
    max-height: 600px;
}
```

### Common Pattern

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

This creates a container that:
- Uses 90% of the available width.
- Never exceeds 1200px.
- Is centered horizontally when space is available.

## 9. The CSS calc() Function

`calc()` performs calculations inside CSS property values.

Example:

```css
.container {
    width: calc(100% - 40px);
}
```

This calculates the available width minus 40px.

Another example:

```css
.box {
    height: calc(100vh - 80px);
}
```

This subtracts 80px from the viewport height.

Different compatible units can be combined.

```css
.heading {
    font-size: calc(1rem + 2vw);
}
```

## 10. The min(), max() and clamp() Functions

These functions help create flexible dimensions.

### min()

Returns the smallest value from the supplied expressions.

```css
.container {
    width: min(90%, 1200px);
}
```

The browser uses whichever value is smaller.

### max()

Returns the largest value.

```css
.container {
    width: max(80%, 600px);
}
```

The browser uses whichever value is larger.

### clamp()

Keeps a value within a minimum and maximum limit.

Syntax:

```css
clamp(minimum, preferred, maximum)
```

Example:

```css
h1 {
    font-size: clamp(24px, 5vw, 48px);
}
```

Meaning:
- Minimum font size: 24px
- Preferred font size: 5vw
- Maximum font size: 48px

This allows the heading to scale with the viewport without becoming too small or too large.

## 11. Responsive Measurements

Responsive design allows websites to adapt to different screen sizes.

Fixed dimensions can cause problems on smaller screens.

Example of a potentially problematic design:

```css
.container {
    width: 1200px;
}
```

A 1200px-wide container may overflow a narrow mobile screen.

A more flexible design:

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

This allows the container to shrink while keeping a maximum width.

### Responsive Images

Images should generally fit within their containers.

```css
img {
    max-width: 100%;
    height: auto;
}
```

- `max-width: 100%` prevents an image from exceeding its container's width.
- `height: auto` preserves the image's aspect ratio.

## 12. Aspect Ratio

The `aspect-ratio` property controls the proportional relationship between width and height.

Example:

```css
.video {
    width: 100%;
    aspect-ratio: 16 / 9;
}
```

This maintains a 16:9 proportion.

Other examples:

```css
.square {
    aspect-ratio: 1 / 1;
}

.portrait {
    aspect-ratio: 3 / 4;
}
```

## 13. Object Fit

`object-fit` controls how replaced content, such as images and videos, fits inside its element's dimensions.

### fill

Stretches the content to fill the box, potentially changing its proportions.

```css
img {
    object-fit: fill;
}
```

### contain

Fits the entire content inside the box while preserving its aspect ratio.

```css
img {
    object-fit: contain;
}
```

### cover

Fills the box while preserving the aspect ratio. Some content may be cropped.

```css
img {
    object-fit: cover;
}
```

### none

Uses the content's natural size.

### scale-down

Uses the smaller result between `none` and `contain`.

## 14. Common CSS Sizing Patterns

### Centered Container

```css
.container {
    width: 90%;
    max-width: 1100px;
    margin: 0 auto;
}
```

### Flexible Image

```css
img {
    max-width: 100%;
    height: auto;
}
```

### Flexible Heading

```css
h1 {
    font-size: clamp(24px, 4vw, 48px);
}
```

### Full Viewport Section

```css
.hero {
    min-height: 100vh;
}
```

### Fixed Maximum Card Width

```css
.card {
    width: 100%;
    max-width: 350px;
}
```

## 15. Complete Example

### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Responsive Measurements</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <main class="container">

        <section class="card">
            <img src="https://placehold.co/800x450" alt="Sample landscape">

            <h1>Responsive Design</h1>

            <p>
                CSS units and flexible measurements help
                websites adapt to different screen sizes.
            </p>

            <a href="#">Learn More</a>
        </section>

    </main>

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
    font-family: Arial, sans-serif;
    background-color: #f2f2f2;
}

.container {
    width: 90%;
    max-width: 1100px;
    margin: 0 auto;
}

.card {
    width: 100%;
    max-width: 500px;
    margin: 40px auto;
    padding: 1.5rem;
    background-color: white;
    border-radius: 10px;
}

.card img {
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
    border-radius: 8px;
}

.card h1 {
    font-size: clamp(24px, 4vw, 36px);
}

.card p {
    font-size: 1rem;
    line-height: 1.6;
}

.card a {
    display: inline-block;
    padding: 10px 20px;
    background-color: blue;
    color: white;
    text-decoration: none;
    border-radius: 5px;
}
```

## 16. Quick Revision

| Concept | Important Point |
|---|---|
| `px` | CSS pixel |
| `%` | Relative measurement |
| `em` | Relative font-size unit |
| `rem` | Relative to root font size |
| `vw` | 1% of viewport width |
| `vh` | 1% of viewport height |
| `vmin` | 1% of smaller viewport dimension |
| `vmax` | 1% of larger viewport dimension |
| `dvh` | Dynamic viewport height |
| `min-width` | Minimum width |
| `max-width` | Maximum width |
| `calc()` | Performs CSS calculations |
| `min()` | Returns the smallest value |
| `max()` | Returns the largest value |
| `clamp()` | Restricts a value within limits |
| `aspect-ratio` | Controls width-to-height proportion |
| `object-fit` | Controls image/video fitting |

## 17. Official Learning Resources

- CSS Values and Units: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units
- CSS Length: https://developer.mozilla.org/en-US/docs/Web/CSS/length
- CSS Functions: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units/CSS_Value_Functions
- CSS Aspect Ratio: https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio
- CSS Object Fit: https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit

**End of Day 04 — Lesson 03: CSS Units, Sizing & Responsive Measurements.**
