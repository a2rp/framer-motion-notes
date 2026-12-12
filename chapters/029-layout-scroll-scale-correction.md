# Chapter 029: Layout Scroll and Scale Correction

Layout animations measure where elements are before and after a React update. Scroll containers and fixed-position elements change the coordinate system Motion needs to consider. The `layoutScroll` and `layoutRoot` props provide that context. Child layout props can also help correct visual stretching during size changes.

## Track layout changes inside a scroll container

If an element with `layout` is inside a scrollable container, mark the scroll container with `layoutScroll`:

    import { motion } from "motion/react";

    export function ScrollableTasks({ tasks }) {
      return (
        <motion.ul
          layoutScroll
          style={{ height: 280, overflowY: "auto", position: "relative" }}
        >
          {tasks.map((task) => (
            <motion.li layout key={task.id}>
              {task.title}
            </motion.li>
          ))}
        </motion.ul>
      );
    }

`layoutScroll` lets Motion account for the container's scroll offset when measuring its layout. The children still need `layout` to animate when their size or position changes.

## Track layout inside a fixed root

For layout animations inside a fixed-position root, add `layoutRoot` to that root:

    <motion.div
      layoutRoot
      style={{ position: "fixed", inset: "0 auto auto 0" }}
    >
      <motion.aside layout>Fixed side panel</motion.aside>
    </motion.div>

This gives Motion the correct scroll-related coordinate information for the fixed region. Apply `layoutRoot` to the fixed container that owns the layout-animated content, not indiscriminately to every element.

## Correct visual scale changes

Layout animation may use a scale transform to visually move between old and new dimensions. Text, borders, or children can appear distorted when their parent scales. Add `layout` to a child whose content should be corrected:

    <motion.article layout className="card">
      <motion.h2 layout>Course title</motion.h2>
      <motion.p layout>Summary text stays visually crisp.</motion.p>
    </motion.article>

For an image or content whose proportions should snap while only the position animates, `layout="position"` can be a better choice:

    <motion.img layout="position" src={cover} alt="Book cover" />

Motion can correct certain scale-sensitive styles such as border radius and box shadow during layout animation. Provide sensible starting styles and test the actual visual result, especially when nested elements are transformed.

## Prefer a stable positioning context

`popLayout` and layout animation may use absolute positioning internally for exiting elements. If a positioned child appears in an unexpected place, set the intended parent to `position: relative` and inspect ancestor transforms. A transformed ancestor changes the containing block for absolutely positioned children.

Scrollable containers can show scrollbars that change available width. This may trigger real layout changes. If an animation seems to jump when a scrollbar appears, reserve scrollbar space or review the container's sizing strategy.

## Exercise 1: Add scroll context

**Question:** A list with layout-animated rows is inside `overflow: auto`. Which prop helps Motion account for its scroll offset?

**Answer:** Add `layoutScroll` to the scrollable motion container.

## Exercise 2: Fix stretched title text

**Task:** A card scales during a layout change and its heading becomes distorted. Name two options to try.

**Answer:** Add `layout` to the heading so its scale can be corrected, or use `layout="position"` when only its position should animate and its size can snap.

## Coding challenge: Animate a scrollable task board

**Task:** Make a scrollable list account for scrolling, and animate its rows when tasks are inserted or reordered.

**Solution:**

    import { motion } from "motion/react";

    export function TaskBoard({ tasks }) {
      return (
        <motion.ul
          layoutScroll
          style={{ maxHeight: 320, overflowY: "auto", position: "relative" }}
        >
          {tasks.map((task) => (
            <motion.li layout key={task.id}>
              <motion.span layout="position">{task.title}</motion.span>
            </motion.li>
          ))}
        </motion.ul>
      );
    }

Update `tasks` in React to insert or reorder a row. Scroll the board before changing it, then check that movement remains aligned within the container.

## Chapter checklist

- [ ] I mark scrollable layout containers with `layoutScroll`.
- [ ] I use `layoutRoot` for fixed-position roots with layout-animated content.
- [ ] I understand why scale transforms can distort children.
- [ ] I test scrollbars, overflow, and positioning contexts during layout animations.

## References

- [Motion layout animations](https://motion.dev/docs/react-layout-animations)
