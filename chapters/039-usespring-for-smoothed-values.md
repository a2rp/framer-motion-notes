# Chapter 039 — Smoothing Values with `useSpring`

## What you will learn

A direct value can jump immediately when its target changes. A spring follows the target with a natural, softened movement. `useSpring` can create a spring MotionValue from a number or follow another MotionValue.

Use it when you want a pointer follower, a smoothed counter, or a derived value that eases into changes. Avoid adding a spring to every property automatically: motion should make the interface clearer, not slower.

## 1. Animate a value toward a target

```jsx
import { useSpring } from "motion/react";

function SpringButton() {
  const scale = useSpring(1, { stiffness: 300, damping: 20 });

  return (
    <button
      onPointerEnter={() => scale.set(1.15)}
      onPointerLeave={() => scale.set(1)}
      style={{ transform: `scale(${scale.get()})` }}
    >
      Move over me
    </button>
  );
}
```

The example above reads the value into a regular React style only once, so it will not update the button smoothly. Instead, connect the MotionValue directly to a Motion component:

```jsx
import { motion, useSpring } from "motion/react";

function SpringButton() {
  const scale = useSpring(1, { stiffness: 300, damping: 20 });

  return (
    <motion.button
      onHoverStart={() => scale.set(1.15)}
      onHoverEnd={() => scale.set(1)}
      style={{ scale }}
    >
      Move over me
    </motion.button>
  );
}
```

The MotionValue is attached to the animated style. Calling `.set()` changes its target; the spring animates toward that target.

## 2. Smooth another MotionValue

A common pattern is to derive a value, then spring-follow it.

```jsx
import { motion, useMotionValue, useSpring } from "motion/react";

function SmoothPointer() {
  const pointerX = useMotionValue(0);
  const smoothX = useSpring(pointerX, { stiffness: 120, damping: 18 });

  function trackPointer(event) {
    pointerX.set(event.clientX - 40);
  }

  return (
    <main onPointerMove={trackPointer} className="pointer-area">
      <motion.div className="follower" style={{ x: smoothX }} />
      <p>Move the pointer through this area.</p>
    </main>
  );
}
```

`pointerX` stores the immediate pointer target. `smoothX` follows it with spring motion. The follower is animated directly without React state updates for each pointer event.

For a production pointer follower, consider limiting it to devices with a fine pointer, keep it decorative with `pointer-events: none`, and preserve the normal cursor and focus behavior.

## 3. Spring settings in simple terms

- **stiffness**: how strongly the spring pulls toward its target. Higher values usually feel quicker.
- **damping**: how much bouncing is reduced. Too little damping can make the value oscillate.
- **mass**: how heavy the moving value feels. Higher mass generally takes longer to respond.

```jsx
const quick = useSpring(target, { stiffness: 500, damping: 35 });
const soft = useSpring(target, { stiffness: 120, damping: 18, mass: 1.2 });
```

These settings are a starting point, not universal design tokens. Test on the actual interaction and adjust one parameter at a time. If the motion overshoots, increase damping or change stiffness/mass. If it feels sluggish, increase stiffness or reduce mass.

## 4. `useSpring` compared with `useTransform`

`useTransform` describes a relationship. `useSpring` describes how a value approaches a target.

```jsx
const opacityTarget = useTransform(x, [0, 200], [1, 0]);
const smoothOpacity = useSpring(opacityTarget, { stiffness: 200, damping: 30 });
```

This first maps position to an opacity target, then smooths the target. Add both steps only when the extra follow-through improves the result. Otherwise the additional spring can make the visual feel delayed.

## 5. Animate a numeric display

This example rounds a spring-following number for display. The visual bar is driven by the MotionValue; a React event listener updates only the text.

```jsx
import { useState } from "react";
import { motion, useMotionValue, useMotionValueEvent, useSpring } from "motion/react";

function SmoothedMeter() {
  const target = useMotionValue(25);
  const value = useSpring(target, { stiffness: 160, damping: 24 });
  const width = value;
  const [label, setLabel] = useState(25);

  useMotionValueEvent(value, "change", (latest) => {
    setLabel(Math.round(latest));
  });

  return (
    <section>
      <div className="meter-track">
        <motion.div className="meter-fill" style={{ width }} />
      </div>
      <p aria-live="polite">{label}%</p>
      <button onClick={() => target.set(85)}>Set to 85%</button>
    </section>
  );
}
```

This is a small meter, so updating the label during the spring is acceptable. If the displayed value is not needed frame-by-frame, update only after the spring settles instead.

## Exercises — with answers

### Exercise 1: Spring target

You have `const x = useSpring(0)`. How do you ask it to move to 120?

**Answer:** Call `x.set(120)`. The spring follows that target.

### Exercise 2: Follow another value

Create `smoothY` that follows a MotionValue named `pointerY` with stiffness 180 and damping 25.

**Answer:** `const smoothY = useSpring(pointerY, { stiffness: 180, damping: 25 });`

### Exercise 3: Reduce overshoot

A spring bounces too much after reaching its target. Which setting should you try increasing?

**Answer:** Increase `damping`, then test again. Make one change at a time.

## Coding challenge — solved: Smooth slider indicator

Build a range input where the thumb controls an immediate numeric MotionValue, while a colored fill smoothly follows the thumb. Show the target value as normal text.

### Solution

```jsx
import { useState } from "react";
import { motion, useMotionValue, useSpring } from "motion/react";

export default function SmoothSlider() {
  const [targetValue, setTargetValue] = useState(40);
  const target = useMotionValue(40);
  const smooth = useSpring(target, { stiffness: 180, damping: 26 });

  function handleChange(event) {
    const next = Number(event.target.value);
    setTargetValue(next);
    target.set(next);
  }

  return (
    <section>
      <label htmlFor="volume-control">Volume: {targetValue}</label>
      <input id="volume-control" type="range" min="0" max="100" value={targetValue} onChange={handleChange} />
      <div className="track" aria-hidden="true">
        <motion.div className="fill" style={{ width: smooth }} />
      </div>
    </section>
  );
}
```

## Chapter checklist

- [ ] I can create a spring MotionValue and set its target.
- [ ] I can make one MotionValue follow another.
- [ ] I understand stiffness, damping, and mass at a basic level.
- [ ] I can decide whether extra spring smoothing helps or adds delay.
- [ ] I can build and explain the solved slider.

## References

- [useSpring](https://motion.dev/docs/react-use-spring)
