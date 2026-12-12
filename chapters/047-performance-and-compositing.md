# Chapter 047 — Animation Performance and Compositing

## What you will learn

Smooth animation depends on more than choosing a short duration. The browser must calculate styles, layout, paint, and composite pixels. Good animation choices reduce unnecessary work and keep interactions responsive.

Performance is a user experience concern: a stuttering motion can make an otherwise clear interface feel broken.

## 1. Prefer transform and opacity

For many effects, `transform` and `opacity` are efficient because the browser can often update a composited layer without recalculating the page layout for every frame.

```jsx
<motion.div animate={{ x: 100, scale: 1.05, opacity: 1 }} />
```

Properties such as `width`, `height`, `top`, and `left` may cause layout or paint work as they change. Sometimes they are necessary, especially for layout transitions, but use them intentionally and test the actual page.

```jsx
// Usually a better movement choice than changing left repeatedly:
<motion.div animate={{ x: 100 }} />
```

This is a guideline, not a guarantee. Complex filters, huge shadows, large surfaces, and many simultaneous elements can still be expensive.

## 2. Keep React renders out of animation frames

Let Motion update animated styles through MotionValues and animation props. Avoid setting React state on every pointer event or animation frame unless the rendered text genuinely needs each update.

```jsx
const x = useMotionValue(0);
<motion.div drag="x" style={{ x }} />
```

This is preferable to copying every `x` update into state and rerendering a large component tree. Keep state for application decisions, not for every visual frame.

## 3. Animate only what matters

Many visible animations at once can overwhelm the CPU, GPU, and the user's attention. Keep the number of simultaneous effects reasonable; avoid animating every list item, icon, and background detail without a clear purpose.

```jsx
<motion.button whileTap={{ scale: 0.97 }}>Submit</motion.button>
```

Small feedback on the control that was used may communicate more effectively than animating the entire page.

## 4. Use `will-change` carefully

`will-change` hints that a property may change soon. It can help in some cases, but creating too many layers consumes memory. Do not add `will-change: transform` to every element by default.

If profiling shows a short-lived animated element benefits from it, apply the hint only while needed and remove it afterward. Often the browser already makes a good decision without the hint.

## 5. Reduce layout measurement work

Layout animations need to measure elements before and after a change. Keep the number of elements in a shared layout transition controlled. Avoid repeatedly forcing synchronous layout reads and writes in custom effects.

```jsx
<motion.li layout>{item.title}</motion.li>
```

Use `layout` on elements whose position or size genuinely changes. If a stable decorative icon does not change layout, it does not need a layout animation.

## 6. Images and large surfaces

Large images, blurred layers, filters, and shadows can be expensive. Use appropriately sized assets, avoid animating a full-screen blur every frame, and test on a lower-powered device. Use a subtle opacity or transform when it can communicate the same change.

## 7. Measure instead of guessing

Use browser performance tools to record the actual interaction. Look for long tasks, repeated layout, paint-heavy effects, dropped frames, and excessive React commits. Then change one cause and record again.

Useful questions:

- Does the page stay responsive while the animation runs?
- Are many React components rendering on every pointer move?
- Is the animation changing a layout property unnecessarily?
- Do large shadows, filters, or images cause paint work?
- Does the animation remain useful on a smaller device?

## Exercises — with answers

### Exercise 1: Movement property

For moving a box across the screen, which is generally preferable: changing `left` each frame or animating `x`?

**Answer:** Animating `x` (a transform) is generally preferable because it often avoids repeated layout work.

### Exercise 2: State updates

Should a component call a React state setter for every animation frame just to move a decorative dot?

**Answer:** Usually no. Use a MotionValue for the dot's visual position.

### Exercise 3: `will-change`

Should every element receive `will-change: transform`?

**Answer:** No. It can increase memory use; apply it only when profiling demonstrates a benefit.

## Coding challenge — solved: Efficient draggable marker

Build a small draggable marker whose visual movement uses a MotionValue. Show a readable label but update it only when the marker crosses into a different 50-pixel bucket.

### Solution

```jsx
import { useState } from "react";
import { motion, useMotionValue, useMotionValueEvent } from "motion/react";

export default function EfficientMarker() {
  const x = useMotionValue(0);
  const [bucket, setBucket] = useState(0);

  useMotionValueEvent(x, "change", (latest) => {
    const nextBucket = Math.floor(latest / 50);
    setBucket((current) => current === nextBucket ? current : nextBucket);
  });

  return (
    <section>
      <div className="track">
        <motion.div
          className="marker"
          drag="x"
          dragConstraints={{ left: 0, right: 250 }}
          style={{ x, touchAction: "none" }}
        />
      </div>
      <p aria-live="polite">Zone: {bucket + 1}</p>
    </section>
  );
}
```

```css
.track { width: 250px; height: 36px; border-radius: 999px; background: #dbeafe; }
.marker { width: 36px; height: 36px; border-radius: 50%; background: #2563eb; cursor: grab; }
.marker:active { cursor: grabbing; }
```

The marker movement stays in Motion. React only updates when the zone changes rather than for every intermediate pixel. A production UI should include a keyboard-operable alternative if precise dragging is part of the task.

## Chapter checklist

- [ ] I understand why transform and opacity are often efficient.
- [ ] I avoid unnecessary React renders during continuous motion.
- [ ] I use `will-change` sparingly.
- [ ] I animate layout only when it communicates a real change.
- [ ] I can build and explain the solved efficient marker.

## References

- [Motion performance](https://motion.dev/docs/performance)
