# Chapter 040 — Velocity and Gesture Feedback

## What you will learn

Position tells you where an element is. Velocity tells you how quickly that position is changing and in which direction. Motion's `useVelocity` creates a MotionValue that tracks the velocity of another MotionValue.

Velocity is useful for directional effects, swipe feedback, and adding subtle follow-through. It is measured in units per second: if the source is pixels, the velocity is approximately pixels per second.

## 1. Read a value's velocity

```jsx
import { motion, useMotionValue, useVelocity } from "motion/react";

function VelocityReadout() {
  const x = useMotionValue(0);
  const velocityX = useVelocity(x);

  return (
    <section>
      <motion.div drag="x" style={{ x }} className="handle">Drag</motion.div>
      <p>Current velocity: {Math.round(velocityX.get())} px/s</p>
    </section>
  );
}
```

As with any MotionValue, reading `.get()` during render only reads a snapshot. To make the text live, subscribe and store an appropriate value in React state, or attach the velocity MotionValue to a Motion style.

```jsx
import { useState } from "react";
import { motion, useMotionValue, useMotionValueEvent, useVelocity } from "motion/react";

function LiveVelocityReadout() {
  const x = useMotionValue(0);
  const velocityX = useVelocity(x);
  const [speed, setSpeed] = useState(0);

  useMotionValueEvent(velocityX, "change", (latest) => {
    setSpeed(Math.round(latest));
  });

  return (
    <section>
      <motion.div drag="x" style={{ x }} className="handle">Drag</motion.div>
      <p aria-live="polite">Velocity: {speed} px/s</p>
    </section>
  );
}
```

For a quick demonstration, this is fine. For a high-frequency decorative effect, avoid rendering React text every frame. Use the MotionValue to drive the decoration directly.

## 2. Direction-aware rotation

The sign of velocity indicates direction: positive means increasing `x`; negative means decreasing `x`. Map velocity to a small rotation, clamping the input range so fast movement cannot produce an extreme tilt.

```jsx
import { motion, useMotionValue, useTransform, useVelocity } from "motion/react";

function DirectionTile() {
  const x = useMotionValue(0);
  const velocityX = useVelocity(x);
  const rotate = useTransform(velocityX, [-1200, 0, 1200], [-8, 0, 8]);

  return (
    <motion.div
      drag="x"
      dragConstraints={{ left: -180, right: 180 }}
      style={{ x, rotate }}
      className="tile"
    >
      Drag quickly left or right
    </motion.div>
  );
}
```

Because the mapping is clamped by default, velocities outside -1200 to 1200 stay at the endpoints. The tile responds to motion speed, not just its final location.

## 3. Use velocity for a small trail

Velocity can drive a glow or scale. Keep the range modest and clamp it so the effect stays controlled.

```jsx
const velocityX = useVelocity(x);
const glowOpacity = useTransform(velocityX, [-900, 0, 900], [0.45, 0, 0.45]);
const scale = useTransform(velocityX, [-900, 0, 900], [1.04, 1, 1.04]);
```

Apply these derived values to a child decoration or the dragged element. If positive and negative directions should look different, use separate three-point ranges, as above.

## 4. Thresholds and noise

Velocity can change rapidly, especially near the moment a gesture starts or stops. Don't treat every tiny value as meaningful. Use a threshold:

```jsx
const isMovingFast = Math.abs(velocityX.get()) > 700;
```

The expression above is a snapshot, so use it inside an event callback or derive a MotionValue for live behavior:

```jsx
const fastAmount = useTransform(velocityX, [-1000, -300, 300, 1000], [1, 0, 0, 1]);
```

If a state change should happen only once on release, make the decision in the drag-end handler using the gesture information or the final value. Do not repeatedly trigger a one-shot action from a continuously changing velocity subscription.

## 5. Do not confuse speed with position

- A card may be far to the right but moving left; position is positive while velocity is negative.
- A card may be at the center and moving quickly; position is near zero while velocity is large.
- A spring can keep moving after the pointer stops; its velocity can remain nonzero while it settles.

These are different signals and should drive different decisions. Use position for placement and boundaries; use velocity for responsiveness or momentum-sensitive feedback.

## Exercises — with answers

### Exercise 1: Velocity hook

Create a velocity MotionValue from a horizontal MotionValue named `x`.

**Answer:** `const velocityX = useVelocity(x);`

### Exercise 2: Direction

If horizontal velocity is -500 pixels per second, which direction is the value changing?

**Answer:** Toward smaller `x` values, which is typically leftward on screen.

### Exercise 3: Limit rotation

Map velocity from -1000, 0, 1000 to rotation -6, 0, 6 degrees.

**Answer:** `const rotate = useTransform(velocityX, [-1000, 0, 1000], [-6, 0, 6]);`

## Coding challenge — solved: Speed-reactive draggable card

Make a draggable card that tilts slightly based on its current horizontal speed and grows subtly when moving quickly. Keep position independent from the effects.

### Solution

```jsx
import { motion, useMotionValue, useTransform, useVelocity } from "motion/react";

export default function SpeedCard() {
  const x = useMotionValue(0);
  const velocityX = useVelocity(x);
  const rotate = useTransform(velocityX, [-1000, 0, 1000], [-7, 0, 7]);
  const scale = useTransform(velocityX, [-1000, 0, 1000], [1.04, 1, 1.04]);

  return (
    <motion.article
      drag="x"
      dragConstraints={{ left: -170, right: 170 }}
      style={{ x, rotate, scale, touchAction: "none" }}
      className="speed-card"
    >
      <h2>Speed-sensitive card</h2>
      <p>Move it slowly, then quickly. The tilt follows velocity.</p>
    </motion.article>
  );
}
```

```css
.speed-card { width: 20rem; padding: 1.5rem; border-radius: 1rem; background: white; color: #172033; box-shadow: 0 1rem 3rem #0002; cursor: grab; }
.speed-card:active { cursor: grabbing; }
```

The output ranges keep the effect subtle and bounded. For touch screens, preserve a clear drag affordance and avoid making this decorative feedback the only way to understand the interaction.

## Chapter checklist

- [ ] I understand the difference between position and velocity.
- [ ] I can read velocity from a MotionValue.
- [ ] I can map signed velocity to a small visual response.
- [ ] I clamp effects so fast gestures do not create extreme styles.
- [ ] I can build and explain the solved speed-reactive card.

## References

- [Motion values](https://motion.dev/docs/react-motion-value)
