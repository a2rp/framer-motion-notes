# Chapter 010: Tweens, Duration, and Easing

A tween moves a value from one point to another over a known duration. Its easing curve decides how the movement speed changes during that time. Tweens are useful for fades, color changes, and interactions where you want predictable timing.

## Set a duration

    import { motion } from "motion/react";

    export function FadeLabel() {
      return (
        <motion.span
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ duration: 0.3 }}
        >
          Ready
        </motion.span>
      );
    }

`duration: 0.3` means the tween should take 0.3 seconds. A duration that is too short can be hard to notice; one that is too long can make the interface feel sluggish. Small feedback often works best when it completes promptly.

## Understand easing

Easing changes speed across the tween:

- `linear`: moves at a steady rate.
- `easeIn`: begins slowly and speeds up.
- `easeOut`: begins quickly and slows down at the end.
- `easeInOut`: starts and ends gently, moving faster in the middle.

Example:

    <motion.div
      initial={{ x: -100 }}
      animate={{ x: 0 }}
      transition={{ duration: 0.5, ease: "easeOut" }}
    />

The element moves toward its target and settles gently. A linear curve is often useful for a progress indicator or continuous rotation. An ease-out curve often feels good for an element entering and stopping.

## Custom easing curve

You can pass a cubic-bezier array to describe a custom easing curve:

    transition={{ duration: 0.45, ease: [0.22, 1, 0.36, 1] }}

The four numbers represent the curve's two control points. You do not need to memorize these numbers to use the library. Start with named easing values, and use a custom curve only when you can explain what you want it to feel like.

## Different values, different easing

You can animate several properties and give each its own tween:

    <motion.div
      initial={{ opacity: 0, scale: 0.92 }}
      animate={{ opacity: 1, scale: 1 }}
      transition={{
        opacity: { duration: 0.2, ease: "linear" },
        scale: { duration: 0.35, ease: "easeOut" },
      }}
    />

Opacity fades at a steady rate; scale slows near its final size. Use per-value settings only when the distinction improves the result. Otherwise one clear transition is easier to maintain.

## Delay and a repeated tween

A delay can create a small pause. Repeating a tween can create a loader or pulse:

    <motion.div
      animate={{ opacity: [0.4, 1, 0.4] }}
      transition={{ duration: 1.1, repeat: Infinity, ease: "easeInOut" }}
    />

This cycles through opacity values. Infinite motion should have a purpose, such as showing that work is in progress. Respect reduced-motion preferences and avoid using a loop as a substitute for a real progress indicator when progress data is available.

## Exercise 1: Match the easing

**Question:** Which easing starts quickly and slows before reaching its target?

**Answer:** `easeOut`.

## Exercise 2: Select timing

**Question:** A small status label fades in and should finish in 250 milliseconds. What duration should you use?

**Answer:** `duration: 0.25`, because Motion's duration is in seconds.

## Coding challenge: Animate a progress message

**Task:** Make the word “Uploading” fade in over 0.25 seconds with a linear tween. Then describe how to make it fade out when removed.

**Solution:**

    import { motion } from "motion/react";

    export function UploadingLabel() {
      return (
        <motion.p
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ duration: 0.25, ease: "linear" }}
          role="status"
        >
          Uploading
        </motion.p>
      );
    }

To animate it out, conditionally render it inside `AnimatePresence` and add an `exit={{ opacity: 0 }}` target. The component must remain mounted long enough for that exit transition to run.

## Chapter checklist

- [ ] I can explain what a tween's duration controls.
- [ ] I know the difference between linear, ease-in, ease-out, and ease-in-out.
- [ ] I can use a custom easing array when needed.
- [ ] I keep looping animations purposeful and not distracting.

## References

- [Motion for React: Transitions](https://motion.dev/docs/react-transitions)
