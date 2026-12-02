# CSS Positioning, z-index & Stacking Context

## 1. What is CSS Positioning?

CSS positioning controls where an HTML element appears on a webpage.

The `position` property determines how an element is positioned relative to its normal location, its parent, or the browser viewport.

CSS provides five main position values:

- `static`
- `relative`
- `absolute`
- `fixed`
- `sticky`

## 2. Static Position

`static` is the default position of every HTML element.

Elements appear in their normal document flow. The `top`, `right`, `bottom`, and `left` properties do not affect static elements.

```css
.box {
    position: static;
}
```

## 3. Relative Position

`relative` positions an element relative to its original position.

The element keeps its original space in the document flow, even after being visually moved.

```css
.box {
    position: relative;
    top: 20px;
    left: 30px;
}
```

Here:
- `top: 20px` moves the element 20px down.
- `left: 30px` moves it 30px to the right.

Its original space remains reserved.

## 4. Absolute Position

`absolute` removes an element from the normal document flow.

It is positioned relative to its nearest ancestor that has a position value other than `static`.

If no such ancestor exists, it is positioned relative to the initial containing block.

### Example

```html
<div class="parent">
    <div class="child">Child</div>
</div>
```

```css
.parent {
    position: relative;
    width: 300px;
    height: 200px;
    background-color: lightblue;
}

.child {
    position: absolute;
    top: 10px;
    right: 10px;
    background-color: tomato;
}
```

The child appears 10px from the parent's top and right edges.

**Important:** A parent commonly uses `position: relative` to establish the positioning reference for an absolutely positioned child.

## 5. Fixed Position

`fixed` positions an element relative to the viewport.

It stays in the same screen position when the page scrolls.

```css
.header {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
}
```

Common uses:
- Fixed navigation bars
- Floating buttons
- Persistent page controls

A transformed or otherwise containing-block-establishing ancestor can change the reference used by a fixed element.

## 6. Sticky Position

`sticky` behaves like a relatively positioned element until it reaches a specified scroll position. Then it sticks within its scrolling container.

```css
.navbar {
    position: sticky;
    top: 0;
    background-color: black;
    color: white;
}
```

The `top: 0` value tells the element where to stick.

**Important:** Sticky positioning usually needs a scrollable area and a non-auto inset such as `top: 0`. Its behavior can be affected by the overflow settings of its ancestors.

## 7. Difference Between Position Values

| Property | Behavior |
|---|---|
| static | Normal document flow |
| relative | Moves relative to original position |
| absolute | Removed from normal flow; positioned against a containing block |
| fixed | Positioned relative to viewport or its fixed-position containing block |
| sticky | Switches between relative positioning and sticking during scrolling |

## 8. top, right, bottom & left

These properties control the offset of positioned elements.

```css
.box {
    position: relative;
    top: 10px;
    right: 15px;
}
```

- `top`: offset from the top
- `right`: offset from the right
- `bottom`: offset from the bottom
- `left`: offset from the left

These offsets work with positioned elements, not ordinary static elements.

## 9. Understanding z-index

`z-index` controls the stacking order of overlapping elements.

An element with a higher stacking level can appear in front of an element with a lower stacking level, provided they are compared within the same stacking context.

```html
<div class="box box-one">Box One</div>
<div class="box box-two">Box Two</div>
```

```css
.box {
    position: absolute;
    width: 150px;
    height: 150px;
}

.box-one {
    background-color: red;
    top: 20px;
    left: 20px;
    z-index: 1;
}

.box-two {
    background-color: blue;
    top: 70px;
    left: 70px;
    z-index: 2;
}
```

The blue box appears in front because its `z-index` is higher within the same stacking context.

## 10. What is a Stacking Context?

A stacking context is a group of elements that are stacked independently from elements outside that context.

Some common ways to create a stacking context include:

- The root HTML element.
- A positioned element with a `z-index` other than `auto`.
- An element with `position: fixed` or `position: sticky`.
- An element with `opacity` less than `1`.
- An element with `transform` other than `none`.
- An element with certain other properties, such as `filter`, `isolation: isolate`, or `will-change`.

### Important Example

```html
<div class="parent">
    <div class="child">Child</div>
</div>

<div class="other">Other</div>
```

```css
.parent {
    position: relative;
    z-index: 1;
}

.child {
    position: absolute;
    z-index: 999;
}

.other {
    position: relative;
    z-index: 2;
}
```

Even though the child has `z-index: 999`, it cannot appear above `.other` because its parent stacking context has a lower stacking level.

**Remember:** A very high `z-index` cannot escape its parent's stacking context.

## 11. Common Positioning Uses

| Requirement | Suitable Position |
|---|---|
| Normal content | static |
| Slightly move an element | relative |
| Place an icon inside a parent | absolute |
| Keep a button in the viewport | fixed |
| Keep a heading visible while scrolling | sticky |
| Control overlapping elements | z-index |

## 12. Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Positioning</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding-top: 60px;
        }

        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 20px;
            background-color: black;
            color: white;
            z-index: 10;
        }

        .container {
            position: relative;
            width: 300px;
            height: 200px;
            margin: 50px;
            background-color: lightblue;
        }

        .badge {
            position: absolute;
            top: 10px;
            right: 10px;
            padding: 8px;
            background-color: red;
            color: white;
        }

        .sticky-title {
            position: sticky;
            top: 60px;
            padding: 10px;
            background-color: lightgreen;
        }

        .content {
            height: 1000px;
            padding: 20px;
        }
    </style>
</head>

<body>

    <nav class="navbar">
        My Website
    </nav>

    <div class="container">
        Parent Container

        <div class="badge">
            New
        </div>
    </div>

    <h2 class="sticky-title">
        Sticky Heading
    </h2>

    <div class="content">
        Scroll the page to understand positioning.
    </div>

</body>
</html>
```

## 13. Key Points to Remember

1. `static` is the default position.
2. `relative` moves an element without removing its original space.
3. `absolute` removes an element from normal document flow.
4. An absolute element uses its nearest suitable positioned ancestor as its reference.
5. `fixed` generally stays in the same viewport position during scrolling.
6. `sticky` sticks after reaching its specified scroll offset.
7. `z-index` controls stacking order within stacking contexts.
8. A child cannot escape its parent's stacking context just by using a larger `z-index`.
9. `top`, `right`, `bottom`, and `left` do not affect static elements.

**Lesson completed: CSS Positioning, z-index & Stacking Context.**
