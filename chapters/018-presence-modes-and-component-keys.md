# Chapter 018: Presence Modes and Component Keys

`AnimatePresence` has modes that control how entering and exiting children are coordinated. React keys determine whether a child is the same component or a new one. Together, mode and key choice shape page transitions, tabs, and changing lists.

## The three common modes

- **`sync`** is the default. Entering and exiting children animate at the same time. If they occupy the same space, they may overlap; use layout or positioning intentionally.
- **`wait`** holds the new child until the old child finishes exiting. It is useful for a single step, tab panel, or piece of content shown one at a time. It supports one child at a time.
- **`popLayout`** lets an exiting child leave the normal layout flow immediately while its exit animation continues. Other items can reflow without waiting for the exit.

## Use wait for one panel at a time

    import { useState } from "react";
    import { AnimatePresence, motion } from "motion/react";

    const pages = ["Overview", "Details", "Settings"];

    export function StepPanel() {
      const [step, setStep] = useState(0);

      return (
        <section>
          <button type="button" onClick={() => setStep((step + 1) % pages.length)}>
            Next step
          </button>
          <AnimatePresence mode="wait">
            <motion.article
              key={pages[step]}
              initial={{ opacity: 0, x: 16 }}
              animate={{ opacity: 1, x: 0 }}
              exit={{ opacity: 0, x: -16 }}
            >
              <h2>{pages[step]}</h2>
              <p>Step {step + 1} of {pages.length}</p>
            </motion.article>
          </AnimatePresence>
        </section>
      );
    }

The changing key tells React and Motion that one panel is leaving and another is entering. `mode="wait"` makes the entering panel wait for the exit. In a larger app, compute the next index using the current state inside the setter to avoid stale values: `setStep((current) => (current + 1) % pages.length)`.

## Use popLayout for removable list items

    <motion.ul layout>
      <AnimatePresence mode="popLayout">
        {tasks.map((task) => (
          <motion.li key={task.id} layout exit={{ opacity: 0, x: -12 }}>
            {task.title}
          </motion.li>
        ))}
      </AnimatePresence>
    </motion.ul>

The exiting item is popped out so the remaining items can take its space. The `layout` props animate the layout changes of the list and rows. A custom React component used as the immediate child in `popLayout` mode needs to forward the provided ref to the DOM element that should be popped.

## Understand why keys matter

If a `key` remains the same, React treats an item as the same component and updates its props. If the key changes, React treats it as a different child, allowing the old one to exit and the new one to enter. Use a meaningful stable value:

    key={product.id}

Avoid keys that change on every render, such as `Math.random()`, because they cause unnecessary remounting. For a changing page, a page ID is a good key. For a list, use the item's stable ID.

## Choose the mode deliberately

Use `sync` when overlap or simultaneous movement is desired. Use `wait` when one item must finish leaving before the next appears. Use `popLayout` when a list should close the gap immediately while the old item fades away. A mode does not solve focus management or page semantics; those remain part of the application design.

## Exercise 1: Select the mode

**Question:** A wizard shows only one step at a time. The next step should enter after the previous one leaves. Which mode fits?

**Answer:** `mode="wait"`, with a stable changing key on the single step component.

## Exercise 2: Identify a poor key

**Question:** Why is `key={Math.random()}` a poor choice for a card?

**Answer:** It changes on every render, so React thinks the card is always new. This can restart its animation and discard component state.

## Coding challenge: Remove an item with list reflow

**Task:** Render a removable list using `popLayout` and layout animation.

**Solution:**

    import { AnimatePresence, motion } from "motion/react";

    export function TaskList({ tasks, removeTask }) {
      return (
        <motion.ul layout>
          <AnimatePresence mode="popLayout">
            {tasks.map((task) => (
              <motion.li
                key={task.id}
                layout
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                exit={{ opacity: 0, x: -12 }}
              >
                <span>{task.title}</span>
                <button type="button" onClick={() => removeTask(task.id)}>
                  Remove
                </button>
              </motion.li>
            ))}
          </AnimatePresence>
        </motion.ul>
      );
    }

The parent supplies a `removeTask` function that updates the `tasks` state. Stable IDs let Motion identify the exiting row.

## Chapter checklist

- [ ] I can describe `sync`, `wait`, and `popLayout` in plain language.
- [ ] I know `wait` is for a single child at a time.
- [ ] I use stable keys that represent item identity.
- [ ] I understand `popLayout` works well with layout animation and list reflow.

## References

- [AnimatePresence](https://motion.dev/docs/react-animate-presence)
