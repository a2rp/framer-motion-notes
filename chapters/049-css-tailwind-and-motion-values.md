# Chapter 049 — CSS, Tailwind, and MotionValues

## What you will learn

Motion and CSS work together. Use CSS for static visual design, layout, and ordinary hover/focus styles. Use Motion for state-driven transitions, gestures, layout changes, and MotionValues. Tailwind utility classes can style a Motion component just like a regular React element.

The key is to give each system a clear responsibility instead of letting multiple systems compete for the same property.

## 1. Use Tailwind classes on a Motion component

```jsx
import { motion } from "motion/react";

function SaveButton() {
  return (
    <motion.button
      type="button"
      className="rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white shadow hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2"
      whileTap={{ scale: 0.97 }}
    >
      Save
    </motion.button>
  );
}
```

Tailwind supplies color, spacing, focus, and shadow styles; Motion supplies the tap animation. The classes still behave like normal classes on a button.

## 2. Keep transform ownership clear

If CSS and Motion both set `transform` on the same element, one can overwrite the other. Prefer Motion's individual transform properties for animated values and put static visual transforms on a wrapper when possible.

```jsx
<div className="-rotate-2">
  <motion.article whileHover={{ scale: 1.03 }} className="rounded-xl bg-white p-6">
    The wrapper owns the static tilt; Motion owns the card scale.
  </motion.article>
</div>
```

Motion composes its own transform properties such as `x`, `y`, `rotate`, and `scale`. For static Tailwind rotation plus dynamic motion, a wrapper makes ownership obvious and avoids class/style conflicts.

## 3. MotionValues with CSS custom properties

You can pass a MotionValue through a CSS custom property and use it in CSS. This is useful when the custom property affects several related CSS declarations.

```jsx
import { motion, useMotionValue, useTransform } from "motion/react";

function ProgressCard() {
  const x = useMotionValue(0);
  const progress = useTransform(x, [0, 200], ["0%", "100%"]);

  return (
    <motion.section
      drag="x"
      dragConstraints={{ left: 0, right: 200 }}
      style={{ x, "--progress": progress }}
      className="progress-card"
    >
      <div className="progress-card__bar" />
      <p>Drag to update the custom property.</p>
    </motion.section>
  );
}
```

```css
.progress-card__bar {
  height: 0.5rem;
  width: var(--progress, 0%);
  border-radius: 999px;
  background: #2563eb;
}
```

In TypeScript, custom CSS properties may require a type assertion or a style type that includes custom properties. Keep the assertion local and narrow rather than disabling style type checking across the app.

## 4. Use CSS for simple, static interactions

Not every hover effect needs Motion. A color shift or underline can be handled by CSS:

```css
.link { color: #1d4ed8; transition: color 160ms ease; }
.link:hover { color: #1e40af; }
.link:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
```

Use Motion when you need gesture data, keyframes, layout animation, sequencing, or consistent coordination with component state. A plain CSS transition is often simpler for a single color change.

## 5. Avoid competing transitions

If Tailwind's `transition-all` is applied to an element Motion controls, CSS may also try to transition style changes that Motion already animates. This can make the response feel delayed or inconsistent. Prefer a specific CSS transition for non-Motion properties, and let Motion control its own animated properties.

```jsx
<motion.button
  className="bg-slate-800 text-white transition-colors hover:bg-slate-700"
  whileTap={{ scale: 0.97 }}
>
  Continue
</motion.button>
```

Here CSS transitions the color, and Motion animates the scale. Separate the responsibilities.

## 6. Utility class states and animation states

Use Tailwind state variants for focus, disabled, and simple hover styles. Use Motion props for animated variants that depend on interaction or application state. Keep accessibility styles such as `focus-visible` in CSS even if Motion changes the visual scale.

## Exercises — with answers

### Exercise 1: Static color transition

For a simple link color change, is Motion required?

**Answer:** No. A CSS transition is usually enough.

### Exercise 2: Property conflict

Why can `transition-all` make Motion-controlled styles feel strange?

**Answer:** CSS may add a second transition around values Motion is already animating, producing delayed or competing timing.

### Exercise 3: Static and dynamic transforms

What is a clear way to combine a static CSS rotation with Motion scale?

**Answer:** Put the static rotation on a wrapper and let the inner Motion component own the dynamic scale.

## Coding challenge — solved: Tailwind drag progress widget

Build a compact draggable progress widget. Tailwind styles the layout, Motion maps drag position to a CSS custom property, and keyboard focus remains visible.

### Solution

```jsx
import { motion, useMotionValue, useTransform } from "motion/react";

export default function ProgressWidget() {
  const x = useMotionValue(0);
  const progress = useTransform(x, [0, 180], ["0%", "100%"]);

  return (
    <section className="w-80 rounded-xl bg-white p-5 shadow-lg">
      <h2 className="mb-4 text-lg font-semibold text-slate-900">Audio level</h2>
      <div className="mb-5 h-2 overflow-hidden rounded-full bg-slate-200">
        <motion.div className="h-full bg-blue-600" style={{ width: progress }} />
      </div>
      <motion.button
        type="button"
        drag="x"
        dragConstraints={{ left: 0, right: 180 }}
        style={{ x, touchAction: "none" }}
        className="rounded-full bg-blue-700 px-4 py-2 text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-800"
        aria-label="Drag to change audio level"
      >
        Drag level
      </motion.button>
    </section>
  );
}
```

This is a visual practice widget, not a complete accessible range control. In a real product, use a native range input for keyboard and assistive technology support, and connect its value to the visual progress.

## Chapter checklist

- [ ] I can style Motion components with Tailwind classes.
- [ ] I avoid CSS and Motion competing for the same transform.
- [ ] I know when CSS alone is sufficient.
- [ ] I keep CSS transitions specific rather than using `transition-all` blindly.
- [ ] I can build and explain the solved progress widget.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation)
