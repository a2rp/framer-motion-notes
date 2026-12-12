# Chapter 009: Transition Fundamentals

Animation targets say **where** a value should end up. A transition says **how** it should get there. You can customize the speed, easing, delay, repeat behavior, or spring feel with the `transition` prop.

## Set one transition

    import { motion } from "motion/react";

    export function SlideInCard() {
      return (
        <motion.article
          initial={{ opacity: 0, x: -20 }}
          animate={{ opacity: 1, x: 0 }}
          transition={{ duration: 0.4, ease: "easeOut" }}
        >
          A card with a gentle entrance
        </motion.article>
      );
    }

The `duration` is measured in seconds, so `0.4` means four tenths of a second. The easing controls the changing pace. `easeOut` starts quickly and slows near the target, which often feels natural for an element settling into place.

## Delay and repeat

A delay waits before beginning. Repeats can be helpful for a small attention cue, but avoid making every effect loop forever:

    <motion.div
      animate={{ rotate: 360 }}
      transition={{ duration: 1.2, delay: 0.2, repeat: 1 }}
    />

This rotates once, waits 0.2 seconds first, and repeats one additional time. For a spinner that should continue until loading finishes, an infinite repeat can make sense. Always stop or remove it when the loading state ends.

## Transitions can differ per value

One element can animate several properties with different timing. For example, move with a spring but fade at a fixed duration:

    <motion.div
      initial={{ x: 0, opacity: 0 }}
      animate={{ x: 80, opacity: 1 }}
      transition={{
        x: { type: "spring", stiffness: 180, damping: 18 },
        opacity: { duration: 0.25, ease: "linear" },
      }}
    />

Each property's transition is named by its property. Motion also supports a `default` transition for other values when you need a mix. Start with one shared transition unless you have a clear reason to tune values separately.

## Choose between a tween and a spring

A tween follows a specified duration and easing curve. It is useful when timing must be predictable, such as a short fade. A spring models physical movement and can feel more responsive for dragging or position changes. The next lessons explain each in more detail.

For instance, opacity often works well as a short tween:

    transition={{ opacity: { duration: 0.18 } }}

Position may feel more natural as a spring:

    transition={{ x: { type: "spring", stiffness: 220, damping: 24 } }}

The best choice depends on the motion's job. A notification should not take so long that it delays reading it. A draggable object should feel connected to the pointer.

## Share transition settings

If several components share a style, you can extract it:

    const quickFade = { duration: 0.2, ease: "easeOut" };

    <motion.p
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      transition={quickFade}
    >
      Saved
    </motion.p>

This keeps values consistent and makes future adjustments easier. Avoid building an overly complex global system before you have repeated needs.

## Exercise 1: Read a duration

**Question:** What does `duration: 0.25` mean?

**Answer:** The tween lasts one quarter of a second.

## Exercise 2: Pick a transition style

**Question:** You need a fade that should consistently complete in 200 milliseconds. Which is a sensible choice?

**Answer:** A tween with `duration: 0.2`, optionally with an easing such as `easeOut`.

## Coding challenge: Give a toast two timings

**Task:** Make a toast slide upward with a spring while its opacity fades in over 0.2 seconds.

**Solution:**

    import { motion } from "motion/react";

    export function Toast() {
      return (
        <motion.div
          role="status"
          initial={{ y: 12, opacity: 0 }}
          animate={{ y: 0, opacity: 1 }}
          transition={{
            y: { type: "spring", stiffness: 240, damping: 22 },
            opacity: { duration: 0.2 },
          }}
        >
          Changes saved
        </motion.div>
      );
    }

The independent transitions let the movement feel springy while the fade stays short.

## Chapter checklist

- [ ] I know targets describe end values and transitions describe timing/behavior.
- [ ] I can set duration, easing, and delay.
- [ ] I can use different transitions for different properties.
- [ ] I can choose a tween for predictable timing or a spring for physical movement.

## References

- [Motion for React: Transitions](https://motion.dev/docs/react-transitions)
