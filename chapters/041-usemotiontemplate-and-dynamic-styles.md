# Chapter 041 — Building Dynamic Styles with `useMotionTemplate`

## What you will learn

CSS properties sometimes need a string assembled from changing values. `useMotionTemplate` lets you write a template literal with MotionValues inside it and returns a MotionValue string that updates as those inputs change.

You can use it for a dynamic `box-shadow`, a CSS `filter`, a transform string, or a gradient position. Prefer individual style properties when Motion already supports them directly; use a template when the CSS value is genuinely one combined string.

## 1. Template a changing shadow

For example, `x` is a pixel position and should not be inserted directly as an alpha channel. Map it to a valid opacity range first:

```jsx
import { motion, useMotionValue, useMotionTemplate, useTransform } from "motion/react";

function ShadowTile() {
  const x = useMotionValue(0);
  const shadowOpacity = useTransform(x, [-100, 100], [0.1, 0.45]);
  const shadow = useMotionTemplate`0px 12px 30px rgba(20, 40, 80, ${shadowOpacity})`;

  return (
    <motion.div drag="x" dragConstraints={{ left: -100, right: 100 }} style={{ x, boxShadow: shadow }} className="tile">
      Drag to change the shadow
    </motion.div>
  );
}
```

Now `x` controls placement, while the derived `shadowOpacity` controls a valid CSS alpha value.

## 2. Combine several values

You can include more than one MotionValue in a template. For example, construct a CSS filter from brightness and blur values.

```jsx
import { motion, useMotionValue, useMotionTemplate, useTransform } from "motion/react";

function FilterImage() {
  const x = useMotionValue(0);
  const brightness = useTransform(x, [-120, 0, 120], [0.7, 1, 1.2]);
  const blur = useTransform(x, [-120, 0, 120], ["2px", "0px", "2px"]);
  const filter = useMotionTemplate`brightness(${brightness}) blur(${blur})`;

  return (
    <motion.img
      src="/images/mountain.jpg"
      alt="Mountain ridge at sunrise"
      drag="x"
      dragConstraints={{ left: -120, right: 120 }}
      style={{ x, filter }}
    />
  );
}
```

In an actual project, make sure the local image path exists. The alt text describes the image for users who cannot see it.

## 3. Dynamic gradient position

```jsx
const x = useMotionValue(50);
const center = useTransform(x, [0, 100], ["0%", "100%"]);
const background = useMotionTemplate`radial-gradient(circle at ${center} 50%, #fff 0%, #60a5fa 45%, #172554 100%)`;
```

Attach `background` to a Motion component's style and update `x` from a range input or gesture. The resulting CSS string is regenerated as the source MotionValue changes.

## 4. When not to use a template

If a property has its own supported MotionValue, pass it directly:

```jsx
<motion.div style={{ x, rotate, opacity }} />
```

This is usually clearer than assembling `transform: translateX(...) rotate(...)` yourself. Direct style properties are easier to read and allow Motion to manage transform composition.

Use `useMotionTemplate` when one CSS property needs a composed string, such as `boxShadow`, `filter`, or a gradient. Ensure the resulting string is valid CSS for all values in the source ranges.

## 5. Debugging generated CSS

If a style does not appear:

1. Check that the CSS string is valid when the values are replaced by ordinary numbers or strings.
2. Check units: blur needs a length such as `"4px"`, while brightness is a unitless number.
3. Clamp numeric values to ranges that make sense for that CSS property.
4. Inspect the element's computed style in browser developer tools.
5. Temporarily simplify the template until the invalid section is found.

## Exercises — with answers

### Exercise 1: Shadow template

Create a shadow string using a MotionValue named `alpha` as the final alpha channel in `rgba(0, 0, 0, ...)`.

**Answer:**

```jsx
const shadow = useMotionTemplate`0 8px 24px rgba(0, 0, 0, ${alpha})`;
```

### Exercise 2: Include units

If `blur` is a MotionValue containing a CSS length string, how should it appear inside a filter template?

**Answer:**

```jsx
const filter = useMotionTemplate`blur(${blur})`;
```

Here, `blur` produces values such as `"0px"` or `"4px"`.

### Exercise 3: Choose a direct style

For a moving and rotating element, should you compose a transform string yourself or pass `x` and `rotate` directly?

**Answer:** Pass `style={{ x, rotate }}` directly to a Motion component, unless a custom CSS string is specifically required.

## Coding challenge — solved: Spotlight card

Create a card whose horizontal drag position moves a radial highlight and adjusts a subtle shadow. Keep all values valid and bounded.

### Solution

```jsx
import { motion, useMotionValue, useMotionTemplate, useTransform } from "motion/react";

export default function SpotlightCard() {
  const x = useMotionValue(0);
  const center = useTransform(x, [-140, 140], ["0%", "100%"]);
  const alpha = useTransform(x, [-140, 140], [0.15, 0.4]);
  const background = useMotionTemplate`radial-gradient(circle at ${center} 50%, #bfdbfe 0%, #ffffff 42%, #eff6ff 100%)`;
  const boxShadow = useMotionTemplate`0 16px 36px rgba(30, 64, 175, ${alpha})`;

  return (
    <motion.article
      drag="x"
      dragConstraints={{ left: -140, right: 140 }}
      style={{ x, background, boxShadow, touchAction: "none" }}
      className="spotlight-card"
    >
      <h2>Move the light</h2>
      <p>The gradient and shadow respond to one bounded MotionValue.</p>
    </motion.article>
  );
}
```

```css
.spotlight-card { width: min(24rem, 85vw); padding: 2rem; border: 1px solid #dbeafe; border-radius: 1.25rem; color: #172554; cursor: grab; }
.spotlight-card:active { cursor: grabbing; }
```

The card's drag position is also visible. If you want only the highlight to move while the card stays in place, do not apply `x` to the card; use a separate MotionValue source updated by pointer position.

## Chapter checklist

- [ ] I know when a CSS value needs `useMotionTemplate`.
- [ ] I can combine multiple MotionValues into one valid CSS value.
- [ ] I can bound values and include correct units.
- [ ] I use direct Motion styles for ordinary transforms when possible.
- [ ] I can build and explain the solved spotlight card.

## References

- [useMotionTemplate](https://motion.dev/docs/react-use-motion-template)
