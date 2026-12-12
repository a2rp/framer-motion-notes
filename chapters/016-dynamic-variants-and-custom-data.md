# Chapter 016: Dynamic Variants and Custom Data

Most variants contain fixed targets. A dynamic variant is a function that calculates a target when that variant becomes active. The `custom` prop passes a value into the function. This is useful when elements share one animation design but need different distances, directions, or delays.

## Pass custom data to a variant

    import { motion } from "motion/react";

    const slideVariants = {
      hidden: (direction) => ({
        opacity: 0,
        x: direction === "left" ? -24 : 24,
      }),
      visible: { opacity: 1, x: 0 },
    };

    export function DirectionalNotice({ direction = "left" }) {
      return (
        <motion.aside
          custom={direction}
          variants={slideVariants}
          initial="hidden"
          animate="visible"
          role="status"
        >
          New activity
        </motion.aside>
      );
    }

The `hidden` function receives the `direction` passed through `custom`. The `visible` state is the same for either direction. If no direction is provided, the component uses `"left"`.

## Use an index to create distinct targets

An index can calculate a delay for each item:

    const rowVariants = {
      hidden: { opacity: 0, y: 8 },
      visible: (index) => ({
        opacity: 1,
        y: 0,
        transition: { delay: index * 0.08 },
      }),
    };

    function ResultList({ results }) {
      return (
        <ul>
          {results.map((result, index) => (
            <motion.li
              key={result.id}
              custom={index}
              variants={rowVariants}
              initial="hidden"
              animate="visible"
            >
              {result.title}
            </motion.li>
          ))}
        </ul>
      );
    }

For a regular group of children controlled by one parent, `stagger()` can be cleaner. Use custom data when the target itself differs for each item, such as alternating left and right entrance directions.

## Dynamic exit information

Sometimes an element is removed while it needs information that changes at the same moment, such as the direction of a carousel. A removed child can no longer receive new regular props from its parent. `AnimatePresence` has a `custom` mechanism for supplying data to exiting variants:

    import { AnimatePresence, motion } from "motion/react";

    const pageVariants = {
      enter: (direction) => ({ x: direction > 0 ? 40 : -40, opacity: 0 }),
      center: { x: 0, opacity: 1 },
      exit: (direction) => ({ x: direction > 0 ? -40 : 40, opacity: 0 }),
    };

    <AnimatePresence custom={direction}>
      <motion.article
        key={pageId}
        custom={direction}
        variants={pageVariants}
        initial="enter"
        animate="center"
        exit="exit"
      >
        {pageContent}
      </motion.article>
    </AnimatePresence>

The numeric direction tells a page whether it should enter from or leave toward the left or right. This snippet shows the moving pieces; a full carousel also needs state to update `pageId` and `direction`, plus controls and focus behavior.

## Keep dynamic variant functions predictable

A variant function should calculate values from its input. It should not make network requests, update React state, or perform one-time side effects. Animation targets may be evaluated more than once. Keep the function deterministic: the same input should produce the same target.

Validate incoming values. For example, if a direction should only be `-1` or `1`, normalize any other value before passing it to the component. This makes unexpected props less likely to create strange movement.

## Exercise 1: Calculate the delay

**Question:** If `index` is 3 and the delay is `index * 0.08`, what delay is used?

**Answer:** `0.24` seconds.

## Exercise 2: Pick a technique

**Question:** All list items have the same target and only need sequential start times. Should you use a custom index function or `stagger()`?

**Answer:** Use `stagger()` on the parent. Use custom data when each item needs a distinct target based on its data.

## Coding challenge: Alternate list entrance direction

**Task:** Make even-indexed rows enter from the left and odd-indexed rows enter from the right.

**Solution:**

    import { motion } from "motion/react";

    const row = {
      hidden: (fromLeft) => ({ opacity: 0, x: fromLeft ? -18 : 18 }),
      visible: { opacity: 1, x: 0 },
    };

    export function AlternatingRows({ names }) {
      return (
        <ul>
          {names.map((name, index) => (
            <motion.li
              key={name}
              custom={index % 2 === 0}
              variants={row}
              initial="hidden"
              animate="visible"
            >
              {name}
            </motion.li>
          ))}
        </ul>
      );
    }

The boolean passed to `custom` selects the starting side. In a real list, use a stable unique ID for `key` rather than a possibly duplicated name.

## Chapter checklist

- [ ] I can define a variant as a function.
- [ ] I know `custom` passes data into a dynamic variant.
- [ ] I choose `stagger()` for sequencing and custom targets for per-item differences.
- [ ] I keep variant functions deterministic and free of side effects.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation#variants)
