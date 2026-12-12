# Chapter 026: Layout Animation Fundamentals

Normal CSS layout moves elements immediately when content is added, removed, or reordered. Motion's `layout` prop detects the before-and-after layout and animates the visual change. You do not have to calculate every new x/y coordinate yourself.

## Animate a changing size

    import { useState } from "react";
    import { motion } from "motion/react";

    export function ExpandableCard() {
      const [expanded, setExpanded] = useState(false);

      return (
        <motion.article
          layout
          transition={{ layout: { duration: 0.3 } }}
          className="card"
        >
          <motion.h2 layout="position">Project summary</motion.h2>
          <button type="button" onClick={() => setExpanded((value) => !value)}>
            {expanded ? "Show less" : "Show more"}
          </button>
          {expanded && (
            <motion.p layout>
              This extra description changes the card height and shifts nearby content.
            </motion.p>
          )}
        </motion.article>
      );
    }

When `expanded` changes, React adds or removes the paragraph. The layout prop animates the card's size and the heading position. `layout="position"` tells the heading to animate its position without trying to animate its size.

## Animate reordering

Add `layout` to list items to animate their movement when the order changes:

    <ul>
      {tasks.map((task) => (
        <motion.li layout key={task.id}>
          {task.title}
        </motion.li>
      ))}
    </ul>

The items still need stable keys. Motion animates the layout change after React reorders them. Update the array in React state to define the new order; `layout` only animates the visual transition.

## How it stays smooth

Motion measures the old and new layout boxes, then visually transforms the element between them. This technique lets an element appear to move or resize without you writing a manual animation from old coordinates to new coordinates. Since transforms can scale content, text or children may appear stretched if only the outer box has `layout`.

If child content looks distorted during a size change, add `layout` to the relevant children so Motion can correct their scale. If you want only the element's position to animate while its dimensions snap to their new size, use `layout="position"`.

## Layout and transforms

The `layout` prop and a CSS transform can both affect the same visual element. Be careful when applying a separate `transform` style or animating `x`, `y`, or `scale` on the same node. If a style looks unexpected, inspect which element owns the transform and try placing the transform on a nested child.

Layout animations are for changes in the browser's layout, such as an accordion opening, a tab underline moving, or cards reordering. For a simple entrance that does not correspond to a layout change, `initial` and `animate` may be more appropriate.

## Exercise 1: Animate reordering

**Task:** What prop should you add to a rendered list item to animate its position after reorder?

**Answer:** Add `layout` to the motion list item and give it a stable `key`.

## Exercise 2: Prevent text stretching

**Question:** A card expands and its heading looks stretched. What can you try?

**Answer:** Add `layout` to the heading or relevant child so Motion can correct the child's scale, or use `layout="position"` when only its position should animate.

## Coding challenge: Animate a count panel

**Task:** Build a panel whose height changes when extra details appear. Use a button to toggle the details and animate the layout.

**Solution:**

    import { useState } from "react";
    import { motion } from "motion/react";

    export function CountPanel({ count }) {
      const [details, setDetails] = useState(false);

      return (
        <motion.section layout className="count-panel">
          <motion.h2 layout="position">Items: {count}</motion.h2>
          <button type="button" onClick={() => setDetails((value) => !value)}>
            {details ? "Hide details" : "Show details"}
          </button>
          {details && <motion.p layout>Updated just now.</motion.p>}
        </motion.section>
      );
    }

React owns the count and toggle. Motion animates the changed layout. Try placing other content beneath this panel to see it move smoothly as the panel changes height.

## Chapter checklist

- [ ] I know `layout` animates measured layout changes.
- [ ] I update content/order with React and use Motion for visual transitions.
- [ ] I keep stable keys on reordering items.
- [ ] I can use `layout="position"` or child `layout` to handle scaling artifacts.

## References

- [Motion layout animations](https://motion.dev/docs/react-layout-animations)
