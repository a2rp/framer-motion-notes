# Chapter 005: Your First Motion Component

Let's create a complete first animation. It will begin slightly lower and transparent, then settle into place. This small effect teaches the three most common animation props: `initial`, `animate`, and `transition`.

## Start with a normal component

A normal React heading might be:

    export function Welcome() {
      return <h1>Welcome back</h1>;
    }

To animate it, import `motion` and change `h1` to `motion.h1`:

    import { motion } from "motion/react";

    export function Welcome() {
      return (
        <motion.h1
          initial={{ opacity: 0, y: 18 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.45 }}
        >
          Welcome back
        </motion.h1>
      );
    }

When the component mounts, Motion starts at `initial`, then animates to `animate`. The transition controls how it travels between those states. `opacity: 0` means invisible; `opacity: 1` means fully visible. `y: 18` means shifted down by 18 pixels; `y: 0` means its normal position.

## Add a second element

The same idea works for a card. Give it a different entrance so you can compare:

    export function TipCard() {
      return (
        <motion.article
          initial={{ opacity: 0, scale: 0.96 }}
          animate={{ opacity: 1, scale: 1 }}
          transition={{ duration: 0.3 }}
          className="tip-card"
        >
          <h2>Small steps work</h2>
          <p>Try one animation property at a time.</p>
        </motion.article>
      );
    }

The CSS class still styles the card. Motion controls the changing opacity and scale.

## Trigger an animation from state

An animation can respond to React state rather than only running on mount:

    import { useState } from "react";
    import { motion } from "motion/react";

    export function FavoriteButton() {
      const [favorite, setFavorite] = useState(false);

      return (
        <motion.button
          type="button"
          animate={{ scale: favorite ? 1.12 : 1 }}
          transition={{ duration: 0.18 }}
          onClick={() => setFavorite((value) => !value)}
          aria-pressed={favorite}
        >
          {favorite ? "♥ Saved" : "♡ Save"}
        </motion.button>
      );
    }

When `favorite` changes, React renders a new target. Motion animates toward it. `aria-pressed` tells assistive technology whether this toggle button is on.

## Use recognizable values

Motion accepts many kinds of values, including numbers, colors, and transform shortcuts such as `x`, `y`, `scale`, and `rotate`. In this lesson, focus on numbers and opacity. A common first effect is:

    initial={{ opacity: 0, x: 20 }}
    animate={{ opacity: 1, x: 0 }}

This means start 20 pixels to the right and invisible, then arrive at the regular position and full visibility. Try `x: -20` to enter from the left. Try `y: -20` to enter from above.

## Troubleshoot a motion that seems missing

1. Check the browser console and make sure the `motion` package is installed.
2. Confirm the import path is `motion/react` for this course's current examples.
3. Make sure `initial` and `animate` contain different values.
4. Look for CSS rules that override `transform` or `opacity`.
5. Test a larger value such as `y: 40` temporarily, so the effect is easier to see.
6. Confirm the component actually mounts. If it was already on screen, a mount animation has already happened.

## Exercise 1: Predict the result

**Question:** An element starts with `x: 24` and animates to `x: 0`. Does it enter from the left or right?

**Answer:** It starts 24 pixels to the right of its normal position and moves left into place.

## Exercise 2: Adjust the speed

**Task:** The animation feels too slow. What simple transition change could make it quicker?

**Answer:** Lower the duration, for example change `duration: 0.8` to `duration: 0.25`.

## Coding challenge: Create an entrance panel

**Task:** Make a panel fade in from the left, using an accessible section heading and a half-second transition.

**Solution:**

    import { motion } from "motion/react";

    export function AnnouncementPanel() {
      return (
        <motion.section
          initial={{ opacity: 0, x: -24 }}
          animate={{ opacity: 1, x: 0 }}
          transition={{ duration: 0.5 }}
          aria-labelledby="announcement-title"
        >
          <h2 id="announcement-title">New course available</h2>
          <p>Continue learning with the next lesson.</p>
        </motion.section>
      );
    }

The panel enters from the left and becomes visible. The heading gives the section a clear accessible name.

## Chapter checklist

- [ ] I can convert an HTML element to its `motion.*` form.
- [ ] I understand the roles of `initial`, `animate`, and `transition`.
- [ ] I can animate an element on mount and when React state changes.
- [ ] I can debug a simple animation that does not appear.

## References

- [React motion component](https://motion.dev/docs/react-motion-component)
