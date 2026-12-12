# Chapter 011: Spring Physics

A spring animation behaves as if a value is attached to a spring. Instead of choosing only a fixed duration, you tune how strongly it moves and how quickly it settles. Springs often feel natural for position, scale, and drag interactions.

## A basic spring

    import { motion } from "motion/react";

    export function SpringCard() {
      return (
        <motion.article
          initial={{ y: 24, opacity: 0 }}
          animate={{ y: 0, opacity: 1 }}
          transition={{ type: "spring", stiffness: 180, damping: 20 }}
        >
          Spring into place
        </motion.article>
      );
    }

`stiffness` describes how strongly the spring pulls toward the target. `damping` describes how much it resists bouncing. A higher stiffness generally moves more forcefully. A higher damping generally settles with less bounce.

## Tune one value at a time

Try the following changes and observe them:

    transition={{ type: "spring", stiffness: 90, damping: 18 }}

This softer spring usually moves less forcefully than a higher stiffness value.

    transition={{ type: "spring", stiffness: 300, damping: 12 }}

This stronger pull with less damping may overshoot and oscillate more. The exact result also depends on the distance and velocity involved.

Change one parameter at a time. If you change stiffness and damping together, it is harder to learn which change produced the effect.

## Mass and bounce

Spring configurations can include mass. Greater mass makes the spring feel heavier and generally affects how quickly it moves. A bounce setting is a convenient way to describe the amount of overshoot for spring behavior in supported configurations. For example:

    transition={{ type: "spring", mass: 1.2, stiffness: 160, damping: 22 }}

    transition={{ type: "spring", bounce: 0.2, duration: 0.45 }}

The first config uses physical spring parameters. The second describes a spring with a bounded duration and bounce amount. Do not combine configuration styles randomly; pick parameters that make the motion's intent clear.

## Springs can respond to changing targets

When a user changes a target while a spring is moving, Motion can retarget the animation smoothly. For example, a toggle can use a spring to grow slightly when active:

    import { useState } from "react";
    import { motion } from "motion/react";

    export function LikeToggle() {
      const [liked, setLiked] = useState(false);

      return (
        <motion.button
          type="button"
          aria-pressed={liked}
          animate={{ scale: liked ? 1.12 : 1 }}
          transition={{ type: "spring", stiffness: 320, damping: 18 }}
          onClick={() => setLiked((value) => !value)}
        >
          {liked ? "Liked" : "Like"}
        </motion.button>
      );
    }

React owns the `liked` state. The spring only communicates the change visually.

## When a spring is not the best choice

A spring is not automatically better for every effect. A product's color changing to indicate success may be easier to control with a short tween. A spring can also feel too bouncy for a serious or dense interface. Choose based on meaning and test it at normal interaction speed.

## Exercise 1: Reduce bounce

**Question:** Your element oscillates too much after reaching its target. What parameter can you increase to reduce bounce?

**Answer:** Increase `damping` and observe the result.

## Exercise 2: Make a movement softer

**Question:** What might you try if the spring feels too forceful?

**Answer:** Lower `stiffness`, then test again. Tune one parameter at a time.

## Coding challenge: Spring a notification into view

**Task:** Make a notification rise from 20 pixels below and settle at its natural position with a spring. Let its opacity fade in over a short tween.

**Solution:**

    import { motion } from "motion/react";

    export function NewMessageNotice() {
      return (
        <motion.div
          role="status"
          initial={{ y: 20, opacity: 0 }}
          animate={{ y: 0, opacity: 1 }}
          transition={{
            y: { type: "spring", stiffness: 200, damping: 22 },
            opacity: { duration: 0.2 },
          }}
        >
          New message received
        </motion.div>
      );
    }

Movement uses a spring while the fade uses a predictable duration.

## Chapter checklist

- [ ] I can explain stiffness and damping in everyday terms.
- [ ] I change one spring setting at a time while tuning.
- [ ] I know a spring is useful for physical movement but not mandatory for every property.
- [ ] I keep React state separate from the animation's visual response.

## References

- [Motion for React: Transitions](https://motion.dev/docs/react-transitions)
