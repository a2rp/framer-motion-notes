# Chapter 012: Keyframes, Repeat, and Delay

A simple animation changes a value from a start to an end. Keyframes let you describe several points along the way. This is useful for a short shake, a pulse, or an object that follows a planned path.

## Write keyframes

Use an array as the target for a property:

    import { motion } from "motion/react";

    export function Nudge() {
      return (
        <motion.button
          animate={{ x: [0, -4, 4, -3, 0] }}
          transition={{ duration: 0.35 }}
        >
          Check details
        </motion.button>
      );
    }

The button moves through each x position and returns to zero. This can communicate a small error nudge, but avoid frequent or forceful shaking because it can be uncomfortable and distracting.

Keyframes can also describe color and scale changes:

    <motion.div
      animate={{ scale: [1, 1.08, 1], backgroundColor: ["#dbeafe", "#bfdbfe", "#dbeafe"] }}
      transition={{ duration: 0.5 }}
    />

Each array describes values in order. Use compatible values that Motion can interpolate.

## Control keyframe timing

The `times` array can place keyframes at points between the start and end of an animation. Its entries are normalized from `0` to `1`:

    <motion.div
      animate={{ x: [0, 80, 100] }}
      transition={{
        duration: 1,
        times: [0, 0.75, 1],
        ease: "easeInOut",
      }}
    />

The element spends most of the animation reaching 80, then covers the last 20 units more quickly. The `times` array should have a timing position for each keyframe value.

## Repeat an animation

`repeat` controls how many times the animation repeats. `repeat: 2` means two additional repetitions after the first run. `repeat: Infinity` repeats until the component is removed or the animation changes.

    <motion.div
      animate={{ rotate: 360 }}
      transition={{ duration: 1.5, repeat: Infinity, ease: "linear" }}
    />

This makes a continuous rotation. Use it for an active loading indicator only while an operation is actually underway. Pair it with a text label or another understandable loading state.

## Choose a repeat type

`repeatType` changes how a repeated animation behaves:

- `loop` starts again from the beginning.
- `reverse` alternates direction on repeated runs.
- `mirror` mirrors the animation's values on repeat.

For a pulse, alternating direction avoids a sudden jump back to the initial scale:

    <motion.div
      animate={{ scale: 1.12 }}
      transition={{ duration: 0.7, repeat: Infinity, repeatType: "reverse" }}
    />

Add a `repeatDelay` when the animation should pause between runs. A pulse that repeats every moment may be distracting; a short rest gives the interface breathing room.

## Delay the beginning

`delay` waits before the first run begins:

    transition={{ duration: 0.3, delay: 0.15 }}

For a sequence of cards, a small intentional delay can create order. Avoid long delays that make users wait for content they need.

## Exercise 1: Count the runs

**Question:** How many total runs happen with `repeat: 3`?

**Answer:** Four total: the first run plus three repeats.

## Exercise 2: Choose a pulse repeat

**Question:** A dot grows to 1.1 scale and should smoothly return to normal repeatedly. Which repeat type is useful?

**Answer:** Use `repeatType: "reverse"` with `repeat: Infinity`, so it alternates between the target and its starting value.

## Coding challenge: Create a calm loading pulse

**Task:** Create a loading status with a dot that pulses gently between its starting scale and 1.08. Include text so the state is not communicated only by animation.

**Solution:**

    import { motion } from "motion/react";

    export function LoadingStatus() {
      return (
        <p role="status" style={{ display: "flex", alignItems: "center", gap: 8 }}>
          <motion.span
            aria-hidden="true"
            style={{ width: 10, height: 10, borderRadius: "50%", background: "#2563eb" }}
            animate={{ scale: 1.08, opacity: 0.7 }}
            transition={{ duration: 0.7, repeat: Infinity, repeatType: "reverse" }}
          />
          Loading your dashboard
        </p>
      );
    }

In a real app, render this only while the loading state is true. The visible text explains the meaning even if the motion is not perceived.

## Chapter checklist

- [ ] I can describe a multi-step target with keyframe arrays.
- [ ] I know `repeat` counts repetitions after the first run.
- [ ] I can choose between loop and reverse behavior.
- [ ] I use delays and infinite loops only when they help the user.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation)
