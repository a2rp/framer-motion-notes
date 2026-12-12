# Chapter 007: Animatable Values and Styles

Motion can animate many visual values. The most useful beginner set includes opacity, position, scale, rotation, colors, and dimensions. You provide a starting value and a target; Motion creates the transition between them.

## Transform shortcuts

Motion supports convenient transform values such as `x`, `y`, `scale`, and `rotate`:

    <motion.div
      initial={{ x: 0, rotate: 0, scale: 1 }}
      animate={{ x: 40, rotate: 8, scale: 1.1 }}
    />

This moves the element right by 40 pixels, rotates it 8 degrees, and grows it by 10 percent. Transforming an element does not change where surrounding elements are laid out; they keep their normal space.

Common values include:

- `x` and `y`: horizontal and vertical translation.
- `scale`, `scaleX`, and `scaleY`: size multipliers where `1` is the original size.
- `rotate`: rotation in degrees.
- `opacity`: transparency from `0` (invisible) to `1` (fully visible).

Prefer a small, purposeful movement. Large transforms can cover nearby content or make an interface feel unstable.

## Animate colors and dimensions

Motion can animate compatible color values and CSS dimensions:

    <motion.button
      initial={{ backgroundColor: "#1d4ed8", color: "#ffffff" }}
      animate={{ backgroundColor: "#15803d", color: "#ffffff" }}
    >
      Saved
    </motion.button>

    <motion.div
      initial={{ width: 80 }}
      animate={{ width: 220 }}
      style={{ height: 12, backgroundColor: "tomato" }}
    />

When a numeric width is provided, it is interpreted as pixels for CSS. Dimensions can trigger layout work in the browser. For many interface effects, transform properties such as `scale` and `x` are smoother because they do not move surrounding layout in the same way.

## Keep CSS and Motion responsibilities clear

Use a stylesheet for stable design choices such as spacing, typography, responsive layout, and colors that do not animate. Use Motion targets for values that should change over time. Example:

    <motion.article
      className="notification"
      initial={{ opacity: 0, y: 10 }}
      animate={{ opacity: 1, y: 0 }}
    >
      <h2>Saved</h2>
    </motion.article>

    /* CSS */
    .notification {
      padding: 1rem;
      border-radius: 0.75rem;
      background: white;
      box-shadow: 0 0.25rem 1rem rgb(0 0 0 / 12%);
    }

The CSS defines the card's normal appearance. Motion handles its entrance. Avoid setting the same property in conflicting places; a CSS `!important` rule, for example, can prevent an animated value from appearing as expected.

## Values must be compatible

Motion needs to interpolate from one value to another. Moving from `opacity: 0` to `opacity: 1` is straightforward. A color can interpolate to another color. But switching between unrelated values such as `display: "none"` and `display: "block"` is not a smooth numeric transition. For visibility, animate `opacity` and perhaps `scale`, and manage whether the element is rendered separately. Exit animations are covered later.

Units can matter. For example, changing a width from `100px` to `50%` mixes units that may not have a direct numeric interpolation in every context. Use consistent units when possible and verify the result in the actual layout.

## Exercise 1: Interpret scale

**Question:** What does `scale: 0.8` mean relative to `scale: 1`?

**Answer:** The element is scaled to 80 percent of its original visual size.

## Exercise 2: Choose a movement property

**Question:** You want a card to rise slightly without making space for other cards change. Which is a good starting property?

**Answer:** Use `y`, such as `y: -4`, because it is a transform and does not change the normal layout space.

## Coding challenge: Animate a progress bar

**Task:** Make a bar grow from 0 to 75 percent. Keep the track and bar semantic enough to expose progress to assistive technology.

**Solution:**

    import { motion } from "motion/react";

    export function UploadProgress() {
      const progress = 75;
      return (
        <div
          role="progressbar"
          aria-label="Upload progress"
          aria-valuemin={0}
          aria-valuemax={100}
          aria-valuenow={progress}
          style={{ width: 240, height: 12, background: "#e5e7eb" }}
        >
          <motion.div
            initial={{ width: 0 }}
            animate={{ width: `${progress}%` }}
            style={{ height: "100%", background: "#2563eb" }}
          />
        </div>
      );
    }

The visible bar grows to 75 percent and the ARIA attributes expose the same value. A real application would read `progress` from upload state.

## Chapter checklist

- [ ] I can use `x`, `y`, `scale`, `rotate`, and `opacity` targets.
- [ ] I know transform movement does not change the element's layout space.
- [ ] I separate stable CSS styling from values that animate.
- [ ] I choose compatible values and test mixed units in the real layout.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation)
