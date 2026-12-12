# Chapter 038 — Mapping Values with `useTransform`

## What you will learn

`useTransform` creates a derived MotionValue from another MotionValue. Instead of manually updating a second value whenever the first changes, you describe the relationship once. Motion keeps the derived value in sync.

You will learn to:

- map one numeric range onto another;
- map scroll or drag position to opacity, scale, rotation, and color;
- choose output ranges that match the input range;
- avoid surprising values outside the mapped range.

## 1. A value mapping in plain language

Suppose a card moves from 0 to 200 pixels. You want its opacity to change from 1 to 0.5 over that same distance. This describes a relationship:

| Input `x` | Output opacity |
| ---: | ---: |
| 0 | 1 |
| 100 | 0.75 |
| 200 | 0.5 |

`useTransform` creates this mapping:

```jsx
import { motion, useMotionValue, useTransform } from "motion/react";

function FadingCard() {
  const x = useMotionValue(0);
  const opacity = useTransform(x, [0, 200], [1, 0.5]);

  return <motion.div drag="x" style={{ x, opacity }} className="card">Drag me</motion.div>;
}
```

As `x` changes, `opacity` changes automatically. There is no React state update for every movement frame.

## 2. Input and output ranges

The first array is the input range; the second is the output range. Corresponding positions pair together. Both ranges must contain the same number of values.

```jsx
const rotate = useTransform(x, [0, 100, 200], [0, 10, 45]);
```

This gives three points: `x = 0` maps to `0` degrees, `x = 100` maps to `10` degrees, and `x = 200` maps to `45` degrees. Values between the points are interpolated.

You can map to CSS-compatible strings too:

```jsx
const color = useTransform(x, [0, 200], ["#2563eb", "#f97316"]);
const width = useTransform(x, [0, 200], ["120px", "220px"]);
```

Then apply them just like other MotionValues:

```jsx
<motion.div style={{ x, backgroundColor: color, width }} />
```

## 3. Clamp or allow continuation

By default, mapping is clamped to the output endpoints. If input goes below or above its range, the output stays at the nearest endpoint.

```jsx
const opacity = useTransform(x, [0, 100], [1, 0]);
// x = 120 still produces opacity 0.
```

Set `{ clamp: false }` when you want the same mapping pattern to continue beyond the range:

```jsx
const repeatedRotation = useTransform(x, [0, 100], [0, 360], { clamp: false });
```

With this mapping, `x = 200` continues to approximately 720 degrees. Use unclamped ranges deliberately, because a large input can produce a very large output.

## 4. Transform with a function

For calculations that are easier to describe with a function, pass a transform callback. Read source values with `.get()` inside the callback. The hook tracks values read there and updates the derived result when they change.

```jsx
const x = useMotionValue(0);
const y = useMotionValue(0);
const distance = useTransform(() => Math.sqrt(x.get() ** 2 + y.get() ** 2));
```

Here, the derived value is the distance from the origin. Use this form for calculations that do not fit a simple linear range.

```jsx
const x = useMotionValue(0);
const brightness = useTransform(() => {
  const limited = Math.min(Math.abs(x.get()), 100);
  return 1 - limited / 200;
});
```

Keep transform callbacks small and predictable. They calculate derived values; they are not a place for logging loops, state updates, network requests, or other side effects.

## 5. Multiple outputs from one input

One source can drive many derived values. This is a simple way to create a coordinated interaction.

```jsx
import { motion, useMotionValue, useTransform } from "motion/react";

function InteractiveTile() {
  const x = useMotionValue(0);
  const opacity = useTransform(x, [-160, 0, 160], [0.4, 1, 0.4]);
  const rotate = useTransform(x, [-160, 0, 160], [-12, 0, 12]);
  const scale = useTransform(x, [-160, 0, 160], [0.85, 1, 0.85]);

  return (
    <motion.div
      drag="x"
      dragConstraints={{ left: -160, right: 160 }}
      style={{ x, opacity, rotate, scale }}
      className="tile"
    >
      Drag in either direction
    </motion.div>
  );
}
```

The three effects are all derived from the same `x`. Each mapping uses the same center point, making the neutral state easy to reason about.

## 6. Common mistakes

- The input and output arrays have different lengths.
- A degree value is assigned to `rotate` while a value in radians was expected. Motion's rotate style uses degrees; provide values such as `12` or `"12deg"`.
- A CSS property gets a number where it expects a length. For width, prefer output strings such as `"100px"` or use a numeric value only where CSS accepts it.
- The output changes too early because the input range is too small.
- `{ clamp: false }` is enabled when the value should stop at its endpoint.
- A mapping is recomputed manually in React state even though it can be a derived MotionValue.

## Exercises — with answers

### Exercise 1: Fade while moving

Map `x` from 0–100 to opacity 1–0.

**Answer:** `const opacity = useTransform(x, [0, 100], [1, 0]);`

### Exercise 2: Three-point rotation

Map -100, 0, and 100 pixels to -20, 0, and 20 degrees.

**Answer:** `const rotate = useTransform(x, [-100, 0, 100], [-20, 0, 20]);`

### Exercise 3: Clamp behavior

With `useTransform(x, [0, 100], [0, 1])`, what is the output for `x = 140` by default?

**Answer:** `1`, because the mapping is clamped to the final output.

## Coding challenge — solved: Swipe-responsive product card

Create a horizontally draggable card. At the center it is fully opaque and upright. At either edge it becomes smaller, slightly rotated toward that edge, and less opaque.

### Solution

```jsx
import { motion, useMotionValue, useTransform } from "motion/react";

export default function ProductCard() {
  const x = useMotionValue(0);
  const rotate = useTransform(x, [-180, 0, 180], [-14, 0, 14]);
  const scale = useTransform(x, [-180, 0, 180], [0.88, 1, 0.88]);
  const opacity = useTransform(x, [-180, 0, 180], [0.55, 1, 0.55]);

  return (
    <motion.article
      drag="x"
      dragConstraints={{ left: -180, right: 180 }}
      style={{ x, rotate, scale, opacity, touchAction: "none" }}
      className="product-card"
    >
      <h2>Trail Bottle</h2>
      <p>One card, four MotionValues: position plus three derived effects.</p>
    </motion.article>
  );
}
```

```css
.product-card {
  width: min(22rem, 85vw);
  padding: 2rem;
  border-radius: 1rem;
  background: #fff;
  color: #172033;
  box-shadow: 0 1rem 3rem #0002;
  cursor: grab;
}
.product-card:active { cursor: grabbing; }
```

To make this a real swipe-dismiss card, add a separate decision when release velocity or final position passes a threshold. The visual mapping itself should remain separate from the dismissal decision.

## Chapter checklist

- [ ] I understand input and output ranges.
- [ ] I can clamp a mapping or allow it to continue.
- [ ] I can derive values with a callback.
- [ ] I can use one source MotionValue for several visual effects.
- [ ] I can build and explain the solved product card.

## References

- [useTransform](https://motion.dev/docs/react-use-transform)
