# Chapter 004: Using Motion in a React App

After installing Motion, you can use motion components anywhere you render React UI. A motion component behaves like its matching HTML or SVG element, with extra animation props. Start by converting only the element that needs motion; you do not have to rewrite the whole page.

## Add a motion element to existing JSX

Suppose you already have a regular card:

    export function CourseCard() {
      return <article className="course-card">React Basics</article>;
    }

Import `motion`, then replace just the `article` tag with `motion.article`:

    import { motion } from "motion/react";

    export function CourseCard() {
      return (
        <motion.article
          className="course-card"
          initial={{ opacity: 0, y: 12 }}
          animate={{ opacity: 1, y: 0 }}
        >
          React Basics
        </motion.article>
      );
    }

The `className` still reaches the element, so your normal CSS continues to control its layout, background, and typography. Motion adds an entrance animation.

## Keep the component readable

Animation props are ordinary component props. You can move repeated values to named constants:

    const cardEntrance = {
      hidden: { opacity: 0, y: 12 },
      visible: { opacity: 1, y: 0 },
    };

    export function CourseCard({ title }) {
      return (
        <motion.article
          initial={cardEntrance.hidden}
          animate={cardEntrance.visible}
          className="course-card"
        >
          {title}
        </motion.article>
      );
    }

This is useful when multiple cards share a visual treatment. Later, variants provide an even more reusable way to describe named states.

## Combine motion with React state

The `animate` target can depend on props or state:

    import { useState } from "react";
    import { motion } from "motion/react";

    export function ExpandableCard() {
      const [expanded, setExpanded] = useState(false);

      return (
        <motion.section
          animate={{ scale: expanded ? 1.02 : 1 }}
          transition={{ duration: 0.2 }}
        >
          <h2>Account summary</h2>
          <button onClick={() => setExpanded((value) => !value)}>
            {expanded ? "Show less" : "Show more"}
          </button>
          {expanded && <p>More account information appears here.</p>}
        </motion.section>
      );
    }

React state controls whether the additional paragraph exists. Motion animates the section scale when `expanded` changes. For content that appears or disappears, an exit animation requires extra handling; a later chapter introduces `AnimatePresence`.

## Use the right element

Choose semantic elements just as you would without animation. Use a heading for a heading, a button for an action, and a link for navigation. A `motion.div` is not automatically interactive or accessible. For example:

    <motion.a href="/courses" whileHover={{ x: 3 }}>
      Browse courses
    </motion.a>

This stays a link. The motion is a small visual response, while `href` supplies the navigation behavior.

## Component boundaries and props

You can pass custom props like `title` to your own component as usual. Do not assume a custom React component automatically accepts Motion's animation props. If you need to animate a reusable custom component directly, use Motion's component integration patterns; that is covered later. For now, put the motion component inside your custom component:

    export function Notice({ children }) {
      return (
        <motion.aside initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
          {children}
        </motion.aside>
      );
    }

## Exercise 1: Convert an element

**Task:** Convert a regular `h2` into a motion heading that fades in from 10 pixels below.

**Answer:**

    <motion.h2 initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }}>
      Recent lessons
    </motion.h2>

Remember to import `motion` from `motion/react`.

## Exercise 2: Preserve semantics

**Question:** A clickable control navigates to a profile page. Should it be a `motion.div` or a motion link?

**Answer:** Use a link such as `<motion.a href="/profile">Profile</motion.a>`. A link gives users expected keyboard and navigation behavior; the `whileHover` effect is optional decoration.

## Coding challenge: Animate a reusable notification

**Task:** Write a `Notification` component that accepts a `message` prop, fades in while rising a little, and uses a status role.

**Solution:**

    import { motion } from "motion/react";

    export function Notification({ message }) {
      return (
        <motion.p
          role="status"
          initial={{ opacity: 0, y: 8 }}
          animate={{ opacity: 1, y: 0 }}
        >
          {message}
        </motion.p>
      );
    }

Example use: `<Notification message="Draft saved" />`. The text comes from React props; the entrance is the motion behavior.

## Chapter checklist

- [ ] I can add motion to one element without rewriting the whole component.
- [ ] Existing CSS classes and semantic HTML still matter.
- [ ] React state controls application state; Motion animates visual values.
- [ ] I use a real link or button for interactive behavior.

## References

- [React motion component](https://motion.dev/docs/react-motion-component)
