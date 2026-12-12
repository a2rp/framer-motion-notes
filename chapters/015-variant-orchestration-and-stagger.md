# Chapter 015: Variant Orchestration and Staggering

Variants can coordinate a group of child animations. Instead of every child starting at the same time, a parent can delay them or stagger them in order. This creates a clear rhythm for menus, lists, and grouped cards.

## Stagger a list from its parent

The `stagger` helper calculates a small delay for each child. Here is a list where items appear one after another:

    import { motion, stagger } from "motion/react";

    const listVariants = {
      hidden: { opacity: 0 },
      visible: {
        opacity: 1,
        transition: { delayChildren: stagger(0.12) },
      },
    };

    const itemVariants = {
      hidden: { opacity: 0, y: 10 },
      visible: { opacity: 1, y: 0 },
    };

    export function LessonList() {
      const lessons = ["Install Motion", "Animate a heading", "Tune a spring"];

      return (
        <motion.ul variants={listVariants} initial="hidden" animate="visible">
          {lessons.map((lesson) => (
            <motion.li key={lesson} variants={itemVariants}>
              {lesson}
            </motion.li>
          ))}
        </motion.ul>
      );
    }

The parent's `visible` variant delays its child animations. The list items define the same `hidden` and `visible` labels, so they respond to the parent's state. The `key` helps React identify each list entry.

## Set a starting delay or direction

You can delay the start of the stagger or change where it begins:

    delayChildren: stagger(0.08, { startDelay: 0.2 })

This waits 0.2 seconds before the first child, then adds 0.08 seconds between child starts.

    delayChildren: stagger(0.08, { from: "last" })

This starts from the last child and works backward. Other useful origins include `"center"`, `"edges"`, `"random"`, or a particular index. These options can make a grid or menu feel like it has a deliberate direction.

## Coordinate parent and child timing

Variants can specify whether the parent's own animation happens before or after its children with `when`:

    const panelVariants = {
      closed: {
        opacity: 0,
        transition: { when: "afterChildren" },
      },
      open: {
        opacity: 1,
        transition: {
          when: "beforeChildren",
          delayChildren: stagger(0.07, { startDelay: 0.1 }),
        },
      },
    };

With `beforeChildren`, the parent's target animation is arranged before the children. With `afterChildren`, the parent waits until child animations finish. Use this when the order matters, for example when collapsing menu items before shrinking their panel.

## Stagger entrance and exit differently

An opening menu might reveal the first item first, while closing might remove the last item first. Set separate child timing in each parent variant:

    const menuVariants = {
      open: {
        transition: { delayChildren: stagger(0.06) },
      },
      closed: {
        transition: { delayChildren: stagger(0.04, { from: "last" }) },
      },
    };

Keep the delays short. A long cascade can make the interface feel slow, especially when the user expects to act immediately.

## Exercise 1: Calculate the rhythm

**Question:** Five children use `stagger(0.1)`. How much later does the fifth child start than the first, ignoring any `startDelay`?

**Answer:** Four intervals separate the first and fifth child, so the fifth starts about 0.4 seconds later.

## Exercise 2: Reverse a closing list

**Task:** Write a transition setting that staggers closing animations from the last child first, with 0.05 seconds between children.

**Answer:** `transition: { delayChildren: stagger(0.05, { from: "last" }) }` inside the closing parent variant.

## Coding challenge: Build an animated navigation group

**Task:** Create three navigation labels that fade and move into place when the parent becomes visible, each with a short stagger.

**Solution:**

    import { motion, stagger } from "motion/react";

    const navVariants = {
      hidden: {},
      visible: { transition: { delayChildren: stagger(0.09) } },
    };
    const linkVariants = {
      hidden: { opacity: 0, y: 8 },
      visible: { opacity: 1, y: 0 },
    };

    export function NavigationItems() {
      return (
        <motion.nav aria-label="Main" variants={navVariants} initial="hidden" animate="visible">
          <ul>
            {["Home", "Courses", "About"].map((label) => (
              <motion.li key={label} variants={linkVariants}>
                <a href={`/${label.toLowerCase()}`}>{label}</a>
              </motion.li>
            ))}
          </ul>
        </motion.nav>
      );
    }

The parent controls the named child states and their start times. In a real app, use your router's link component and correct destinations.

## Chapter checklist

- [ ] I can use parent variants to coordinate children.
- [ ] I understand `delayChildren` and the `stagger` helper.
- [ ] I can stagger from the first, last, or another origin.
- [ ] I keep group animations short enough to avoid delaying interaction.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation#variants)
