# Chapter 001: Learning Roadmap and Prerequisites

This course teaches you to add useful motion to React interfaces. You will start with one animated element, then learn transitions, reusable animation states, gestures, layout changes, scrolling, accessibility, and performance. The last chapters combine these skills in practical interface patterns.

## What you need before starting

You do not need to be an animation expert. You should be comfortable with these React basics:

- A component is a JavaScript function that returns UI.
- JSX lets you describe that UI with HTML-like syntax.
- Props pass information into components.
- State represents information that can change while a component is on screen.
- Lists are commonly rendered with `.map()` and each item needs a stable `key`.
- CSS controls layout, color, typography, and other visual styles.

Here is a tiny component using state:

    import { useState } from "react";

    export function Message() {
      const [open, setOpen] = useState(false);
      return (
        <section>
          <button onClick={() => setOpen(!open)}>Toggle message</button>
          {open && <p>Hello, React!</p>}
        </section>
      );
    }

If you understand that the button changes `open` and React updates the screen, you have enough foundation to begin. If not, spend time learning components, props, state, event handlers, and conditional rendering first.

## What motion adds

Without an animation library, you can use CSS transitions for simple style changes. Motion for React adds animation props to React elements and helps coordinate animation with component state, gestures, layout changes, and elements entering or leaving the page.

For example, a normal button can become an animated button by using a motion component:

    import { motion } from "motion/react";

    export function SaveButton() {
      return (
        <motion.button whileHover={{ scale: 1.05 }} whileTap={{ scale: 0.96 }}>
          Save
        </motion.button>
      );
    }

The HTML behavior of a button remains. The added props describe how it should look during hover and press.

## Course map

The 60 lessons are arranged from basic to advanced:

1. **Start here:** setup, components, animatable values, and basic transitions.
2. **Describe animation states:** keyframes, variants, orchestration, and enter/exit behavior.
3. **Make interfaces respond:** hover, tap, focus, pan, drag, and in-view gestures.
4. **Animate changing layouts:** layout measurement, shared elements, and groups.
5. **Animate while scrolling:** reveal effects, scroll progress, and parallax.
6. **Use advanced tools responsibly:** SVG, motion values, hooks, imperative sequences, and defaults.
7. **Ship quality UI:** accessibility, performance, component reuse, Next.js, testing, and patterns.
8. **Put it together:** build a small animated application and review the full course.

You can jump to an individual topic later, but study the foundations first. For example, drag constraints are much easier after understanding gestures and motion values.

## A good practice routine

For each chapter, first read the explanation and predict what the example will do. Type the example into your own component instead of only copying it. Then change one value at a time: change `scale: 1.05` to `scale: 1.2`, remove a transition, or change a button label. Observe how the interface responds. Finally, solve the exercise before reading the answer.

Motion should communicate something. A small scale change can confirm a press; a gentle entrance can draw attention to new content. Avoid animating every element just because it is possible. Keep the interface usable while animation runs, and consider people who prefer reduced motion.

## Exercise 1: Check your React foundation

**Question:** A component renders a list of three cards. Which React concept helps React track each card when the list changes?

**Answer:** A stable `key` prop. For example, `<Card key={course.id} />`. The key should identify the item and should not change between renders.

## Exercise 2: Choose what should move

**Question:** A user presses a “Submit” button. Name one useful motion response and one distracting response.

**Answer:** A useful response is a subtle press scale such as `whileTap={{ scale: 0.97 }}`. A distracting response would be making the whole page spin on every press, because it does not help the user understand the action.

## Coding challenge: Add a motion response

**Task:** Make a button slightly grow when hovered and shrink while pressed. Include a label and an accessible button element.

**Solution:**

    import { motion } from "motion/react";

    export function AddToCartButton() {
      return (
        <motion.button
          type="button"
          whileHover={{ scale: 1.04 }}
          whileTap={{ scale: 0.97 }}
        >
          Add to cart
        </motion.button>
      );
    }

The `<button>` provides keyboard and assistive-technology behavior. Motion adds only the visual response. In a real cart, the button's click handler would update the cart separately.

## Chapter checklist

- [ ] I can explain components, props, state, and event handlers at a basic level.
- [ ] I understand that motion decorates interface behavior; it does not replace React state.
- [ ] I can run a small React example and inspect the result.
- [ ] I can explain why an animation should help communicate a change.

## References

- [Motion for React: Quick start](https://motion.dev/docs/react)
