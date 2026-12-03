# CSS Flexbox — Complete Guide

## 1. What is Flexbox?

Flexbox (Flexible Box Layout) is a CSS layout system used to arrange elements in a row or column.

It makes it easier to:
- Align elements horizontally and vertically.
- Distribute available space.
- Create responsive layouts.
- Control the size and order of elements.

To use Flexbox, apply:

```css
.container {
    display: flex;
}
```

The element becomes a **Flex Container**, and its direct children become **Flex Items**.

## 2. Main Axis and Cross Axis

Flexbox has two axes:

- **Main Axis:** The direction in which flex items are arranged.
- **Cross Axis:** The direction perpendicular to the main axis.

By default:
- Main axis = Horizontal
- Cross axis = Vertical

```css
.container {
    display: flex;
    flex-direction: row;
}
```

## 3. flex-direction

Controls the direction of flex items.

| Value | Description |
|---|---|
| row | Left to right |
| row-reverse | Right to left |
| column | Top to bottom |
| column-reverse | Bottom to top |

Example:

```css
.container {
    display: flex;
    flex-direction: column;
}
```

Now the items appear vertically.

## 4. justify-content

Controls the alignment and distribution of items along the **main axis**.

| Value | Description |
|---|---|
| flex-start | Start of main axis |
| flex-end | End of main axis |
| center | Center |
| space-between | Equal space between items; no outer space |
| space-around | Equal space around each item |
| space-evenly | Equal space between items and container edges |

Example:

```css
.container {
    display: flex;
    justify-content: center;
}
```

The items move to the center of the main axis.

**Remember:** `justify-content` works along the main axis, not always horizontally. Its direction depends on `flex-direction`.

## 5. align-items

Controls the alignment of items along the **cross axis**.

| Value | Description |
|---|---|
| stretch | Stretches items when their cross size is auto |
| flex-start | Aligns items at the cross-axis start |
| flex-end | Aligns items at the cross-axis end |
| center | Centers items |
| baseline | Aligns text baselines |

Example:

```css
.container {
    display: flex;
    height: 300px;
    align-items: center;
}
```

Items become vertically centered when the main axis is horizontal.

## 6. flex-wrap

Controls whether items stay on one line or move to another line.

| Value | Description |
|---|---|
| nowrap | All items stay on one line |
| wrap | Items move to another line when needed |
| wrap-reverse | Items wrap in the reverse cross-axis direction |

Example:

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

Useful for responsive layouts.

## 7. align-content

Controls the spacing between multiple flex lines along the cross axis.

It works when:
- Flex items wrap onto multiple lines.
- The container has extra space along the cross axis.

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
}
```

**Difference:**
- `align-items` aligns items within a flex line.
- `align-content` distributes multiple flex lines.

## 8. gap

Adds space between flex items.

```css
.container {
    display: flex;
    gap: 20px;
}
```

You can also use:

```css
.container {
    display: flex;
    row-gap: 10px;
    column-gap: 20px;
}
```

Unlike margins, `gap` creates spacing only between items.

## 9. align-self

Overrides the `align-items` setting for one individual flex item.

```css
.container {
    display: flex;
    align-items: center;
}

.item-two {
    align-self: flex-end;
}
```

Only the second item gets different cross-axis alignment.

## 10. flex-grow

Controls how much an item can grow when extra space is available.

```css
.item-one {
    flex-grow: 1;
}

.item-two {
    flex-grow: 2;
}
```

The second item receives twice the share of the available extra space compared with the first, assuming the same starting conditions.

Default value: `0`.

## 11. flex-shrink

Controls how much an item can shrink when there is not enough space.

```css
.item {
    flex-shrink: 1;
}
```

Default value: `1`.

To prevent an item from shrinking:

```css
.item {
    flex-shrink: 0;
}
```

## 12. flex-basis

Sets the initial main size of a flex item before remaining space is distributed.

```css
.item {
    flex-basis: 200px;
}
```

If the main axis is horizontal, it generally sets the initial width. If the main axis is vertical, it generally sets the initial height.

## 13. flex Shorthand

The `flex` property combines:

- `flex-grow`
- `flex-shrink`
- `flex-basis`

Example:

```css
.item {
    flex: 1;
}
```

This is commonly used to let items share available space.

Another example:

```css
.item {
    flex: 1 1 200px;
}
```

Meaning:
- Grow: 1
- Shrink: 1
- Basis: 200px

## 14. order

Changes the visual order of flex items without changing their HTML order.

```css
.item-one {
    order: 2;
}

.item-two {
    order: 1;
}
```

The second item appears before the first visually.

Default order: `0`.

Use this carefully because visual order may differ from keyboard and screen-reader reading order.

## 15. Centering an Element with Flexbox

One common use of Flexbox is centering an element both horizontally and vertically.

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
```

Here:
- `justify-content: center` centers along the main axis.
- `align-items: center` centers along the cross axis.
- `100vh` makes the container as tall as the viewport.

## 16. Complete Flexbox Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flexbox Layout</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
        }

        .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
            min-height: 300px;
            padding: 20px;
            background-color: lightgray;
        }

        .item {
            flex: 1 1 150px;
            padding: 30px;
            text-align: center;
            background-color: steelblue;
            color: white;
        }

        .special {
            align-self: flex-start;
        }
    </style>
</head>

<body>

    <h1>CSS Flexbox</h1>

    <div class="container">
        <div class="item">Item 1</div>
        <div class="item special">Item 2</div>
        <div class="item">Item 3</div>
    </div>

</body>
</html>
```

## 17. Flexbox vs CSS Grid

| Flexbox | CSS Grid |
|---|---|
| One-dimensional layout | Two-dimensional layout |
| Works mainly with a row or column | Works with rows and columns together |
| Good for navigation bars | Good for complete page layouts |
| Distributes items along one main axis | Controls both rows and columns |

## 18. Important Points to Remember

1. `display: flex` creates a flex container.
2. Direct children become flex items.
3. `flex-direction` controls the main axis direction.
4. `justify-content` aligns items along the main axis.
5. `align-items` aligns items along the cross axis.
6. `flex-wrap` controls wrapping.
7. `align-content` distributes multiple flex lines.
8. `gap` creates space between items.
9. `align-self` overrides alignment for one item.
10. `flex-grow` controls growing.
11. `flex-shrink` controls shrinking.
12. `flex-basis` sets the initial main size.
13. `order` changes visual order.

**Lesson completed: CSS Flexbox.**
