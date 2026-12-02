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

These properties control the offset
