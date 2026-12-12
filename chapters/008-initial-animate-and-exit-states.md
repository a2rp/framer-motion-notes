# Chapter 008: Initial, Animate, and Exit States

An animation often has three meaningful moments: where an element starts, where it should go, and what it should do when it leaves. Motion names these targets `initial`, `animate`, and `exit`.

## Initial and animate

`initial` describes the starting visual state. `animate` describes the target state after the component appears:

    import { motion } from "motion/react";

    export function IntroTitle() {
      return (
        <motion.h1
          initial={{ opacity: 0, y: 16 }}
          animate={{ opacity: 1, y: 0 }}
        >
          Welcome to the course
        </motion.h1>
      );
    }

The heading starts transparent and 16 pixels lower than its normal position, then becomes visible in place. You can use other values too:

    <motion.div
      initial={{ scale: 0.9, rotate: -3 }}
      animate={{ scale: 1, rotate: 0 }}
    />

If you omit `initial`, the element can appear directly at its animated target rather than entering from a visibly different state. To make server-rendered or already visible content skip the first entrance, you can use `initial={false}` on a motion component. Use that only when it matches the intended behavior.

## Exit requires the element to remain mounted

When React removes an element, its DOM node normally disappears immediately. An `exit` target needs the node to stay around long enough for its animation to finish. `AnimatePresence` provides that behavior:

    import { AnimatePresence, motion } from "motion/react";
    import { useState } from "react";

    export function HelpTip() {
      const [visible, setVisible] = useState(true);

      return (
        <div>
          <button onClick={() => setVisible((value) => !value)}>
            Toggle tip
          </button>
          <AnimatePresence>
            {visible && (
              <motion.p
                key="help-tip"
                initial={{ opacity: 0, y: 8 }}
                animate={{ opacity: 1, y: 0 }}
                exit={{ opacity: 0, y: -8 }}
              >
                You can change this later in settings.
              </motion.p>
            )}
          </AnimatePresence>
        </div>
      );
    }

When `visible` becomes false, React stops rendering the paragraph, and `AnimatePresence` lets it run its `exit` animation before removing it. In a list, each item needs a stable key so Motion can tell which item left.

## Entrance and exit can tell a story

Usually, an element should leave in a way related to how it entered. A toast that rises and fades in might fade out and move slightly upward. A modal may fade and scale down. Avoid a dramatic exit that distracts from the task.

The targets need not be exact reversals. For example:

    <motion.aside
      initial={{ opacity: 0, x: 20 }}
      animate={{ opacity: 1, x: 0 }}
      exit={{ opacity: 0, x: 10 }}
    />

This enters from the right and leaves partway to the right. A later lesson covers presence modes and sequencing multiple entering and exiting components.

## The DOM and React still matter

`exit` does not decide when your application considers content gone. React state controls whether the element is rendered. `AnimatePresence` only delays physical removal for the visual exit. If you need to pause media, cancel a request, or change focus when a dialog closes, handle those behaviors in your React logic too.

For important content, consider what happens when the user has reduced motion enabled. A later chapter shows a central way to make motion accessible.

## Exercise 1: Identify the targets

**Question:** What is the difference between `initial={{ opacity: 0 }}` and `animate={{ opacity: 1 }}`?

**Answer:** The first says how the element starts; the second says the target state it animates toward.

## Exercise 2: Diagnose a missing exit

**Question:** A paragraph has an `exit` prop but disappears immediately when a boolean becomes false. What important component may be missing?

**Answer:** Wrap the conditional child in `AnimatePresence`, imported from `motion/react`, so Motion can run the exit before removal.

## Coding challenge: Create a dismissible notice

**Task:** Build a notice that fades and moves into view, then fades out when dismissed.

**Solution:**

    import { useState } from "react";
    import { AnimatePresence, motion } from "motion/react";

    export function DismissibleNotice() {
      const [shown, setShown] = useState(true);

      return (
        <AnimatePresence>
          {shown && (
            <motion.aside
              key="notice"
              role="status"
              initial={{ opacity: 0, y: 12 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -8 }}
            >
              <p>Your draft is saved.</p>
              <button type="button" onClick={() => setShown(false)}>
                Dismiss
              </button>
            </motion.aside>
          )}
        </AnimatePresence>
      );
    }

The button changes React state. `AnimatePresence` allows the notice's exit target to finish before removing it.

## Chapter checklist

- [ ] I can distinguish a start state from an animation target.
- [ ] I know that conditional exit animations need `AnimatePresence`.
- [ ] I understand React state controls whether content should be rendered.
- [ ] I use stable keys for elements that enter or leave a list.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation)
