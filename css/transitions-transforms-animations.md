# CSS Transitions, Transforms & Animations

## 1. Introduction

CSS provides several features to create movement and visual effects on webpages.

Three important concepts are:

1. **Transition:** Makes a property change smoothly over time.
2. **Transform:** Changes an element's position, size, rotation, or shape.
3. **Animation:** Creates a sequence of visual changes using keyframes.

These features help make websites more interactive and visually engaging.

## 2. CSS Transition

A transition controls how smoothly a CSS property changes from one value to another.

Without a transition, a hover effect usually happens immediately.

### Basic Example

```css
.box {
    width: 150px;
    height: 150px;
    background-color: blue;
    transition: background-color 0.5s;
}

.box:hover {
    background-color: red;
}
```

When the mouse moves over the box, its background color changes smoothly.

### Transition Properties

| Property | Purpose |
|---|---|
| transition-property | Selects which property changes |
| transition-duration | Sets the transition time |
| transition-timing-function | Controls the speed pattern |
| transition-delay | Sets a waiting time before transition |

### transition-duration

Controls how long the transition takes.

```css
.box {
    transition-duration: 1s;
}
```

The transition takes one second.

### transition-timing-function

Controls how the transition progresses over time.

| Value | Meaning |
|---|---|
| ease | Starts slowly, speeds up, then slows down |
| linear | Constant speed |
| ease-in | Starts slowly |
| ease-out | Ends slowly |
| ease-in-out | Starts and ends slowly |
| cubic-bezier() | Custom speed curve |

Example:

```css
.box {
    transition: all 0.5s ease-in-out;
}
```

### transition-delay

Specifies how long to wait before starting the transition.

```css
.box {
    transition: transform 0.5s ease;
    transition-delay: 0.2s;
}
```

The transition starts after 0.2 seconds.

### Transition Shorthand

```css
.box {
    transition: transform 0.5s ease 0.2s;
}
```

The order is:

`property duration timing-function delay`

**Best practice:** Prefer transitioning specific properties instead of using `all` when possible.

## 3. CSS Transform

The `transform` property changes the visual appearance of an element without changing the normal document flow.

It can:
- Move elements.
- Rotate elements.
- Increase or decrease size.
- Slant elements.

## 4. translate()

Moves an element from its original position.

```css
.box {
    transform: translate(50px, 20px);
}
```

Meaning:
- 50px to the right.
- 20px downward.

Other forms:

```css
transform: translateX(50px);
transform: translateY(20px);
```

## 5. rotate()

Rotates an element around its transform origin.

```css
.box {
    transform: rotate(45deg);
}
```

The element rotates 45 degrees clockwise.

Negative values rotate in the opposite direction.

```css
transform: rotate(-45deg);
```

## 6. scale()

Changes the size of an element.

```css
.box {
    transform: scale(1.5);
}
```

The element becomes 1.5 times its original size.

Other forms:

```css
transform: scaleX(2);
transform: scaleY(1.5);
```

- `scaleX()` changes horizontal size.
- `scaleY()` changes vertical size.

## 7. skew()

Slants an element along an axis.

```css
.box {
    transform: skew(20deg);
}
```

Other forms:

```css
transform: skewX(20deg);
transform: skewY(20deg);
```

## 8. Combining Transforms

Multiple transformations can be applied together.

```css
.box {
    transform: translateX(30px) rotate(20deg) scale(1.2);
}
```

The order of transform functions matters because transformations are applied in sequence.

## 9. transform-origin

Controls the point around which an element is transformed.

By default, the origin is the center.

```css
.box {
    transform-origin: top left;
    transform: rotate(45deg);
}
```

The element rotates around its top-left corner.

Other examples:

```css
transform-origin: center;
transform-origin: bottom right;
transform-origin: 50% 50%;
```

## 10. CSS 3D Transform

CSS also supports transformations in three dimensions.

Important functions:

| Function | Purpose |
|---|---|
| translateZ() | Moves along the Z-axis |
| rotateX() | Rotates around the X-axis |
| rotateY() | Rotates around the Y-axis |
| rotateZ() | Rotates around the Z-axis |
| scaleZ() | Scales along the Z-axis |

Example:

```css
.box {
    transform: rotateY(45deg);
}
```

### perspective

The `perspective` property controls the apparent depth of 3D elements.

```css
.container {
    perspective: 500px;
}

.box {
    transform: rotateY(45deg);
}
```

A smaller perspective value generally creates a stronger depth effect.

## 11. CSS Animation

Unlike a transition, an animation can run automatically without requiring a hover or another property change.

CSS animations use `@keyframes` to define different stages of an animation.

### Basic Syntax

```css
@keyframes animationName {
    from {
        property: initialValue;
    }

    to {
        property: finalValue;
    }
}
```

Example:

```css
@keyframes changeColor {
    from {
        background-color: blue;
    }

    to {
        background-color: red;
    }
}

.box {
    animation: changeColor 2s;
}
```

The box changes color over two seconds.

## 12. Using Percentage Keyframes

Animations can have multiple stages.

```css
@keyframes moveBox {
    0% {
        transform: translateX(0);
    }

    50% {
        transform: translateX(100px);
    }

    100% {
        transform: translateX(200px);
    }
}
```

Percentage values represent points in the animation timeline.

- 0%: Start
- 50%: Middle
- 100%: End

## 13. Animation Properties

| Property | Purpose |
|---|---|
| animation-name | Selects the keyframes |
| animation-duration | Sets animation time |
| animation-timing-function | Controls speed pattern |
| animation-delay | Delays the animation |
| animation-iteration-count | Sets repetition count |
| animation-direction | Controls playback direction |
| animation-fill-mode | Controls styles before or after animation |
| animation-play-state | Pauses or runs animation |

### animation-iteration-count

Controls how many times an animation runs.

```css
.box {
    animation: moveBox 2s infinite;
}
```

`infinite` means the animation repeats continuously.

### animation-direction

Controls the playback direction.

| Value | Meaning |
|---|---|
| normal | Plays forward |
| reverse | Plays backward |
| alternate | Forward, then backward |
| alternate-reverse | Backward, then forward |

Example:

```css
.box {
    animation-direction: alternate;
}
```

### animation-fill-mode

Controls which animation styles apply before or after the animation.

| Value | Meaning |
|---|---|
| none | No styles are retained outside the animation |
| forwards | Keeps the final keyframe styles |
| backwards | Applies the first relevant keyframe styles during the delay |
| both | Applies both backwards and forwards behavior |

Example:

```css
.box {
    animation: changeColor 2s forwards;
}
```

### animation-play-state

Controls whether an animation is running or paused.

```css
.box {
    animation-play-state: paused;
}
```

To resume:

```css
.box {
    animation-play-state: running;
}
```

## 14. Animation Shorthand

Multiple animation settings can be written in one declaration.

```css
.box {
    animation: moveBox 2s ease-in-out 0.5s infinite alternate;
}
```

This includes:
- Animation name: `moveBox`
- Duration: `2s`
- Timing function: `ease-in-out`
- Delay: `0.5s`
- Iteration count: `infinite`
- Direction: `alternate`

## 15. Transition vs Transform vs Animation

| Feature | Transition | Transform | Animation |
|---|---|---|---|
| Main purpose | Smooth property changes | Changes visual appearance | Creates timed sequences |
| Needs a trigger | Usually a property change | No | No external trigger required |
| Uses keyframes | No | No | Yes |
| Can repeat automatically | No | Not applicable | Yes |
| Example | Smooth hover effect | Rotate a card | Moving loader |

Remember: Transform changes an element's appearance, while transition and animation control how changes happen over time.

## 16. Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CSS Effects</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            padding: 40px;
            background-color: #f4f4f4;
        }

        .box {
            width: 150px;
            height: 150px;
            margin: 40px auto;
            background-color: steelblue;
            border-radius: 10px;

            transition: transform 0.5s ease,
                        background-color 0.5s ease;
        }

        .box:hover {
            transform: rotate(10deg) scale(1.1);
            background-color: tomato;
        }

        .circle {
            width: 50px;
            height: 50px;
            margin: 40px auto;
            border-radius: 50%;
            background-color: green;

            animation: move 2s infinite alternate ease-in-out;
        }

        @keyframes move {
            from {
                transform: translateX(-80px);
            }

            to {
                transform: translateX(80px);
            }
        }
    </style>
</head>

<body>

    <h1>CSS Transitions and Animations</h1>

    <h2>Hover over the box</h2>
    <div class="box"></div>

    <h2>Automatic Animation</h2>
    <div class="circle"></div>

</body>
</html>
```

## 17. Performance and Accessibility

- Prefer animating `transform` and `opacity` when possible.
- Avoid unnecessary animations that distract users.
- Keep animations short and meaningful.
- Consider users who prefer reduced motion.

Example:

```css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
    }
}
```

This reduces motion for users whose operating system requests reduced motion.

## 18. Important Points to Remember

1. `transition` makes property changes smooth.
2. `transform` changes an element's visual appearance.
3. `translate()` moves an element.
4. `rotate()` rotates an element.
5. `scale()` changes its size.
6. `skew()` slants an element.
7. `transform-origin` controls the transformation point.
8. `@keyframes` defines animation stages.
9. `animation-duration` controls animation time.
10. `animation-iteration-count` controls repetition.
11. `animation-direction` controls playback direction.
12. `animation-fill-mode` controls styles outside the animation.
13. `animation-play-state` pauses or runs an animation.
14. `prefers-reduced-motion` helps support users who prefer less motion.

**Lesson completed: CSS Transitions, Transforms & Animations.**
