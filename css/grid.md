# CSS Grid — Complete Guide

## 1. What is CSS Grid?

CSS Grid is a two-dimensional CSS layout system used to arrange elements into rows and columns.

It is useful for:
- Website layouts
- Dashboards
- Image galleries
- Product grids
- Complex responsive layouts

To create a grid container:

```css
.container {
    display: grid;
}
```

The container becomes a **Grid Container**, and its direct children become **Grid Items**.

## 2. Rows and Columns

CSS Grid works with two dimensions:

- Rows: Horizontal tracks.
- Columns: Vertical tracks.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 200px 200px;
    grid-template-rows: 100px 100px;
}
```

This creates:
- 2 columns, each 200px wide.
- 2 rows, each 100px high.

## 3. grid-template-columns

Defines the number and size of columns.

```css
.container {
    display: grid;
    grid-template-columns: 200px 300px 200px;
}
```

This creates three columns with different widths.

You can also use percentages:

```css
.container {
    display: grid;
    grid-template-columns: 50% 50%;
}
```

## 4. grid-template-rows

Defines the number and size of rows.

```css
.container {
    display: grid;
    grid-template-rows: 100px 200px 100px;
}
```

This creates three rows.

## 5. The fr Unit

`fr` means a fraction of the available space in the grid container.

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

This creates three equal-width columns.

Another example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

The middle column gets twice the available fractional space of either outside column.

## 6. repeat() Function

The `repeat()` function avoids writing the same column or row size multiple times.

Without repeat:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr 1fr;
}
```

Using repeat:

```css
.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
}
```

Both create four equal columns.

## 7. gap

Creates space between grid rows and columns.

```css
.container {
    display: grid;
    gap: 20px;
}
```

You can control them separately:

```css
.container {
    display: grid;
    row-gap: 10px;
    column-gap: 20px;
}
```

## 8. minmax() Function

The `minmax()` function defines a minimum and maximum size for a grid track.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, minmax(150px, 1fr));
}
```

Each column has a minimum size of 150px and can grow to share available space.

## 9. auto-fit and auto-fill

These keywords help create responsive grids.

### auto-fit

Fits as many columns as possible and expands existing columns to use available space.

```css
.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}
```

### auto-fill

Creates as many column tracks as can fit, preserving empty tracks when there is extra room.

```css
.container {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 20px;
}
```

**Difference:** `auto-fit` collapses empty tracks, while `auto-fill` keeps them.

## 10. grid-column

Controls which columns a grid item occupies.

```css
.item-one {
    grid-column: 1 / 3;
}
```

This item starts at grid column line 1 and ends at line 3, so it spans two columns.

You can also write:

```css
.item-one {
    grid-column: span 2;
}
```

## 11. grid-row

Controls which rows a grid item occupies.

```css
.item-one {
    grid-row: 1 / 3;
}
```

This item occupies two row tracks.

## 12. justify-items and align-items

These properties align grid items inside their grid areas.

### justify-items

Controls alignment along the inline axis, usually horizontal in English-language layouts.

```css
.container {
    display: grid;
    justify-items: center;
}
```

Values include:
- start
- end
- center
- stretch

### align-items

Controls alignment along the block axis, usually vertical.

```css
.container {
    display: grid;
    align-items: center;
}
```

Values include:
- start
- end
- center
- stretch

## 13. place-items

A shorthand for `align-items` and `justify-items`.

```css
.container {
    display: grid;
    place-items: center;
}
```

This centers grid items inside their grid areas along both axes.

## 14. justify-content and align-content

These properties align the entire grid inside its container when there is extra space.

### justify-content

Controls the grid along the inline axis.

```css
.container {
    display: grid;
    justify-content: center;
}
```

### align-content

Controls the grid along the block axis.

```css
.container {
    display: grid;
    align-content: center;
}
```

**Remember:**
- `justify-items` and `align-items` align items inside their grid areas.
- `justify-content` and `align-content` align the grid itself inside the container.

## 15. grid-template-areas

Allows you to design a layout using named areas.

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr;
    grid-template-rows: 80px 300px 60px;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```

This creates a layout with:
- Header across both columns.
- Sidebar on the left.
- Main content on the right.
- Footer across both columns.

## 16. grid-area

The `grid-area` property can assign an item to a named area or specify its row and column boundaries.

Named area:

```css
.header {
    grid-area: header;
}
```

Line-based placement:

```css
.item {
    grid-area: 1 / 1 / 3 / 3;
}
```

The values represent:

`row-start / column-start / row-end / column-end`

## 17. Responsive Grid Layout

CSS Grid can create responsive layouts without writing many media queries.

```css
.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}
```

The browser automatically adjusts the number of columns according to the available width.

## 18. Complete CSS Grid Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Grid</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background-color: #f2f2f2;
        }

        h1 {
            text-align: center;
        }

        .container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }

        .item {
            padding: 40px 20px;
            background-color: steelblue;
            color: white;
            text-align: center;
            border-radius: 8px;
        }
    </style>
</head>

<body>

    <h1>CSS Grid Layout</h1>

    <div class="container">
        <div class="item">Item 1</div>
        <div class="item">Item 2</div>
        <div class="item">Item 3</div>
        <div class="item">Item 4</div>
        <div class="item">Item 5</div>
        <div class="item">Item 6</div>
    </div>

</body>
</html>
```

## 19. Flexbox vs Grid

| Feature | Flexbox | Grid |
|---|---|---|
| Layout | One-dimensional | Two-dimensional |
| Main focus | Row or column | Rows and columns |
| Item placement | Mainly content-driven | Row and column track-based |
| Best use | Navigation, alignment | Page layouts, dashboards |
| Responsive design | Supported | Supported |

Both systems can be used together in the same project.

## 20. Important Points to Remember

1. `display: grid` creates a grid container.
2. `grid-template-columns` defines columns.
3. `grid-template-rows` defines rows.
4. `fr` distributes available space.
5. `repeat()` reduces repeated code.
6. `gap` creates spacing between grid tracks.
7. `minmax()` defines minimum and maximum track sizes.
8. `auto-fit` collapses empty tracks.
9. `auto-fill` preserves empty tracks.
10. `grid-column` controls column placement.
11. `grid-row` controls row placement.
12. `place-items` combines item alignment properties.
13. `grid-template-areas` creates named layout regions.
14. CSS Grid is a two-dimensional layout system.

**Lesson completed: CSS Grid Fundamentals, Properties & Layout.**
