# Chapter 036: Motion Values Fundamentals

A Motion value stores a changing visual value outside React's regular render cycle. Motion uses it to update styles efficiently as an animation or gesture progresses. You do not need Motion values for every basic animation; they become useful when multiple visual values should stay connected or update frequently.

## Create a Motion value

    import { motion, useMotionValue } from "motion/react";

    export function MovableDot() {
      const x = useMotionValue(0);

      return (
        <motion.div
          drag="x"
          style={{ x, width: 48, height: 48, borderRadius: "50%", background: "#2563eb" }}
        />
      );
    }

`useMotionValue(0)` creates an x-position value starting at zero. Passing it to the `style` prop connects the value to the transform. Drag updates the visual position without setting React state on every pointer movement.

## Read and set a value

Motion values have methods such as `.get()` and `.set()`:

    const x = useMotionValue(0);

    // Read the latest value when needed
    const currentX = x.get();

    // Move the linked visual value
    x.set(80);

Calling `.set()` updates connected motion styles. It does not make React rerender for every change. In a component, avoid calling `.get()` during render when you expect it to make React reactive; it is a snapshot, not React state.

## Share one value across visual properties

Use `useTransform` to derive one Motion value from another:

    import { motion, useMotionValue, useTransform } from "motion/react";

    export function ColorfulDrag() {
      const x = useMotionValue(0);
      const backgroundColor = useTransform(x, [-120, 0, 120], ["#f97316", "#2563eb", "#16a34a"]);

      return (
        <motion.div
          drag="x"
          dragConstraints={{ left: -120, right: 120 }}
          style={{ x, backgroundColor, width: 72, height: 72, borderRadius: 12 }}
        />
      );
    }

As the item moves, its color changes. The transform chain is reactive without a React state update each frame.

## Motion values can carry velocity

For numeric values, Motion can calculate velocity based on recent updates. A later chapter uses `useVelocity` to derive a velocity-based effect. For text or color values, velocity is not meaningful in the same way. Treat velocity as visual input, not as a trusted measurement for business or scientific calculations.

## When to use React state instead

Use React state for values that change which UI should exist or what the user has selected. Use a Motion value for continuous visual properties such as x/y position, scale, progress, or a value derived from scrolling. For example:

- `isOpen` belongs in React state because it controls whether a panel exists.
- `dragX` can be a Motion value because it updates repeatedly while a pointer moves.
- `selectedPlan` belongs in React state because it is meaningful application data.
- A decorative color based on `dragX` can be a derived Motion value.

## Exercise 1: Choose a value type

**Question:** A card's x-position changes on every pointer movement. Should you usually update React state for each frame?

**Answer:** No. A Motion value is a better fit for a frequently changing visual position.

## Exercise 2: Read or react

**Question:** Does calling `x.get()` inside a component make React rerender whenever `x` changes?

**Answer:** No. It returns the latest snapshot at that moment. Use React state when the rendered UI should respond as application state, or connect the Motion value directly to a motion style for visual updates.

## Coding challenge: Add a reset button

**Task:** Create a draggable dot connected to an x Motion value and a button that resets the dot to its starting position.

**Solution:**

    import { motion, useMotionValue } from "motion/react";

    export function ResettableDot() {
      const x = useMotionValue(0);

      return (
        <section>
          <motion.div
            drag="x"
            dragConstraints={{ left: -120, right: 120 }}
            style={{ x, width: 50, height: 50, borderRadius: "50%", background: "#7c3aed" }}
          />
          <button type="button" onClick={() => x.set(0)}>
            Reset position
          </button>
        </section>
      );
    }

The Motion value controls the dot's visual x-position. The button uses its `.set()` method to move it back to zero.

## Chapter checklist

- [ ] I can create a Motion value with `useMotionValue`.
- [ ] I can connect it to a motion component's style or SVG attribute.
- [ ] I know `.get()` reads a snapshot and `.set()` updates the value.
- [ ] I choose React state for application state and Motion values for continuous visual state.

## References

- [Motion values](https://motion.dev/docs/react-motion-value)
