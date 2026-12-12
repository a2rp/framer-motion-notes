# Chapter 044 — Frame-by-Frame Updates with `useAnimationFrame`

## What you will learn

`useAnimationFrame` runs a callback on animation frames while its component is mounted. The callback receives elapsed time and the time since the previous frame. It is useful for custom continuous effects that cannot be expressed cleanly with `animate`, variants, or a derived MotionValue.

Use it carefully. A callback that runs about 60 times per second should perform a small amount of work. Prefer declarative animation for ordinary movement and transitions.

## 1. Understand the callback values

```jsx
import { useAnimationFrame } from "motion/react";

function FrameLogger() {
  useAnimationFrame((time, delta) => {
    // time is elapsed animation time in milliseconds.
    // delta is milliseconds since the previous frame.
    console.log({ time, delta });
  });

  return <p>Open the browser console to inspect frame timing.</p>;
}
```

Do not leave logging in a production frame callback; it can flood the console and slow down the page.

## 2. Animate a simple value

The callback can update a MotionValue. Motion updates the visual style without requiring React state to re-render each frame.

```jsx
import { motion, useMotionValue, useAnimationFrame } from "motion/react";

function Spinner() {
  const rotate = useMotionValue(0);

  useAnimationFrame((time) => {
    rotate.set((time / 12) % 360);
  });

  return <motion.div className="spinner" style={{ rotate }} aria-label="Loading" />;
}
```

For a normal spinner, CSS animation or a declarative repeating animation may be simpler. This example demonstrates a custom frame-driven value.

## 3. Use delta for frame-rate-independent movement

Adding a fixed amount each frame makes movement speed depend on frame rate. Instead, compute movement from `delta`, the time since the previous frame.

```jsx
import { motion, useMotionValue, useAnimationFrame } from "motion/react";

function ConstantSpeedDot() {
  const x = useMotionValue(0);
  const distancePerMillisecond = 0.08; // 80px per second

  useAnimationFrame((_time, delta) => {
    const next = x.get() + distancePerMillisecond * delta;
    x.set(next >= 300 ? 0 : next);
  });

  return <motion.div className="dot" style={{ x }} />;
}
```

At 60 frames per second, `delta` is roughly 16.7 ms. At a lower frame rate it is larger, so multiplying by delta keeps approximate speed consistent. Very large frame gaps can happen after a tab is suspended; cap delta when a huge jump would look wrong.

```jsx
useAnimationFrame((_time, delta) => {
  const safeDelta = Math.min(delta, 40);
  x.set(x.get() + speed * safeDelta);
});
```

## 4. Keep React state out of hot loops

This pattern is usually a poor choice for smooth visual movement:

```jsx
// Avoid for per-frame decoration:
useAnimationFrame(() => setAngle((angle) => angle + 1));
```

It asks React to render repeatedly. Use a MotionValue for the animated property, and reserve React state for meaningful interface information such as whether a simulation is running or the user's selected mode.

## 5. Stop or pause a custom loop

`useAnimationFrame` runs while the component is mounted. If the effect should only run while a feature is active, gate updates with state or a ref. For a simple pause toggle, the callback can return early.

```jsx
const running = useRef(true);

useAnimationFrame((_time, delta) => {
  if (!running.current) return;
  x.set(x.get() + speed * Math.min(delta, 40));
});
```

The hook still calls the callback while paused, so this is a logical pause, not a suspended callback. If the component is not needed, conditionally unmount it so its work stops.

## 6. Accessibility and reduced motion

Continuous motion can distract or cause discomfort. Stop or simplify decorative loops when reduced motion is requested. Provide a stable visual state and never communicate important information through motion alone.

```jsx
import { useReducedMotion } from "motion/react";

function OptionalAnimation() {
  const reduceMotion = useReducedMotion();
  // Render a static visual or do not mount the animated child when true.
  return reduceMotion ? <StaticMark /> : <MovingMark />;
}
```

## Exercises — with answers

### Exercise 1: Delta

What does `delta` represent in the animation-frame callback?

**Answer:** The elapsed time in milliseconds since the previous frame callback.

### Exercise 2: Frame-rate independence

Why is `position += 2` once per frame unreliable for a constant speed?

**Answer:** It moves faster on a device producing more frames per second. Multiply speed per millisecond by `delta` instead.

### Exercise 3: Visual update

Which is usually more suitable for a per-frame visual value: React state or a MotionValue?

**Answer:** A MotionValue, because Motion can update the animated style without triggering a React render for every frame.

## Coding challenge — solved: Looping progress marker

Animate a small marker left to right across a 240-pixel track at a steady rate, using elapsed delta. Reset it to the beginning after the end and respect reduced motion.

### Solution

```jsx
import { motion, useMotionValue, useAnimationFrame, useReducedMotion } from "motion/react";

function MovingMarker() {
  const x = useMotionValue(0);
  const reduceMotion = useReducedMotion();

  useAnimationFrame((_time, delta) => {
    if (reduceMotion) return;
    const safeDelta = Math.min(delta, 40);
    const next = x.get() + 0.06 * safeDelta; // 60px per second
    x.set(next > 240 ? 0 : next);
  });

  return (
    <div className="track" aria-label="Decorative moving marker">
      <motion.span className="marker" style={{ x }} aria-hidden="true" />
    </div>
  );
}

export default function ProgressDemo() {
  const reduceMotion = useReducedMotion();
  return reduceMotion ? <p>Progress animation is paused by your motion preference.</p> : <MovingMarker />;
}
```

```css
.track { width: 240px; height: 8px; position: relative; overflow: hidden; border-radius: 999px; background: #dbeafe; }
.marker { position: absolute; left: 0; top: -4px; width: 16px; height: 16px; border-radius: 50%; background: #2563eb; }
```

The marker is decorative, so the text communicates why it is absent when reduced motion is enabled. A real progress indicator should expose an actual numeric progress value and should not rely on this loop to imply progress.

## Chapter checklist

- [ ] I understand `time` and `delta`.
- [ ] I can calculate movement using `delta`.
- [ ] I use MotionValues rather than React renders for frame-by-frame visuals.
- [ ] I can pause or unmount unnecessary loops.
- [ ] I can respect reduced-motion preferences.

## References

- [useAnimationFrame](https://motion.dev/docs/react-use-animation-frame)
