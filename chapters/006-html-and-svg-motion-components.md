# Chapter 006: HTML and SVG Motion Components

Motion provides React components for common HTML and SVG elements. The element name follows `motion`, such as `motion.div`, `motion.button`, `motion.h2`, or `motion.circle`. You can add animation props while keeping the element's normal purpose.

## Animate HTML elements

Use the semantic element that fits the content:

    import { motion } from "motion/react";

    export function ProfileCard() {
      return (
        <motion.article
          className="profile-card"
          initial={{ opacity: 0, y: 10 }}
          animate={{ opacity: 1, y: 0 }}
        >
          <h2>Sam Rivera</h2>
          <p>Frontend developer</p>
          <motion.button whileHover={{ scale: 1.04 }} whileTap={{ scale: 0.97 }}>
            Follow
          </motion.button>
        </motion.article>
      );
    }

The article remains an article and the button remains a button. The parent and button can have separate motion behavior.

## Animate SVG elements

SVG describes vector graphics with elements such as `circle`, `rect`, and `path`. Motion provides motion versions of these too:

    export function PulsingDot() {
      return (
        <svg viewBox="0 0 40 40" role="img" aria-label="Activity is live">
          <motion.circle
            cx="20"
            cy="20"
            r="8"
            fill="#15803d"
            initial={{ scale: 0.7, opacity: 0.5 }}
            animate={{ scale: 1, opacity: 1 }}
            transition={{ duration: 0.6 }}
          />
        </svg>
      );
    }

The `viewBox` creates the SVG's coordinate area. The circle is centered at `(20, 20)` and has radius `8`. Motion animates its scale and opacity.

React uses camel-cased property names for many SVG attributes. For example, use `strokeWidth` in JSX:

    <motion.path
      d="M 5 20 L 15 30 L 35 8"
      fill="none"
      stroke="currentColor"
      strokeWidth={3}
      initial={{ pathLength: 0 }}
      animate={{ pathLength: 1 }}
    />

`pathLength` describes the visible proportion of the path and is useful for drawing effects. The detailed path-animation lesson appears later.

## Keep graphics understandable

An SVG icon that merely decorates text can be hidden from assistive technology with `aria-hidden="true"`. If the graphic conveys information on its own, give the SVG an accessible name, for example `role="img"` with `aria-label`, or provide equivalent visible text. Animation does not replace that description.

Use a button for an action even when its visible content is an animated SVG icon:

    <motion.button type="button" whileTap={{ scale: 0.95 }} aria-label="Close dialog">
      <svg aria-hidden="true" viewBox="0 0 24 24">
        <motion.path d="M 5 5 L 19 19 M 19 5 L 5 19" stroke="currentColor" />
      </svg>
    </motion.button>

The accessible name belongs to the button; the decorative icon is hidden from the accessibility tree.

## Choosing between CSS and Motion

For a single hover color change, CSS may be simpler. Motion is especially helpful when the effect should respond to React state, coordinate with other elements, or use gestures and layout. You can use CSS for static styling and Motion for animated values in the same component.

## Exercise 1: Choose an element

**Question:** You need an animated clickable “Expand” control. Which tag should you use?

**Answer:** Use `motion.button`, because the control performs an action and buttons provide keyboard and accessibility behavior.

## Exercise 2: Read SVG coordinates

**Question:** In `<circle cx="10" cy="12" r="4" />`, where is the circle centered?

**Answer:** At x-coordinate 10 and y-coordinate 12 in the SVG's coordinate system. Its radius is 4 units.

## Coding challenge: Make an animated check icon

**Task:** Create a small SVG check path that draws from zero visible length to fully visible. Give the SVG an accessible name.

**Solution:**

    import { motion } from "motion/react";

    export function SuccessMark() {
      return (
        <svg viewBox="0 0 32 32" role="img" aria-label="Completed">
          <motion.path
            d="M 5 17 L 13 25 L 28 7"
            fill="none"
            stroke="currentColor"
            strokeWidth={3}
            initial={{ pathLength: 0 }}
            animate={{ pathLength: 1 }}
            transition={{ duration: 0.5 }}
          />
        </svg>
      );
    }

The path shape and its stroke form the check. `pathLength` animates how much of it is revealed.

## Chapter checklist

- [ ] I can choose semantic HTML while using motion elements.
- [ ] I know Motion supports SVG elements such as circles and paths.
- [ ] I can provide accessible names or hide decorative graphics appropriately.
- [ ] I can identify when a small CSS transition may be sufficient.

## References

- [React motion component](https://motion.dev/docs/react-motion-component)
