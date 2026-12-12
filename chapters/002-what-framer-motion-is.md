# Chapter 002: What Framer Motion Is and How It Works

Framer Motion is the former name of the animation library now called **Motion for React**. You may see both names in tutorials and projects. The library adds animation and interaction tools to React components. New projects commonly install the `motion` package and import React APIs from `motion/react`. Existing projects may use the older `framer-motion` package and imports from `framer-motion`.

Motion is not a replacement for React. React still decides which components exist and what data they display. Motion observes animation targets and smoothly changes visual values between them.

## The motion component

The core building block is a motion-enabled element. It resembles a familiar HTML element but accepts animation props:

    import { motion } from "motion/react";

    export function Welcome() {
      return <motion.h1 animate={{ opacity: 1 }}>Welcome</motion.h1>;
    }

`motion.h1` renders a heading. The `animate` prop says that the heading should reach an opacity of `1`. If its starting opacity is not set, it may already appear fully visible. Add an `initial` value to see a clear transition:

    <motion.h1
      initial={{ opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }}
    >
      Welcome
    </motion.h1>

Here the heading begins transparent and slightly lower, then moves to its visible position. The text content and semantic heading stay the same.

## Declarative animation

An animation target describes the result you want. You generally do not manually calculate every frame. For example:

    <motion.div
      initial={{ x: -20, opacity: 0 }}
      animate={{ x: 0, opacity: 1 }}
      transition={{ duration: 0.35 }}
    />

Read it as: start 20 pixels to the left and transparent, then animate to the natural position and full opacity over 0.35 seconds. Motion calculates the intermediate appearance.

You can also animate in response to a user interaction:

    <motion.button
      whileHover={{ y: -2 }}
      whileTap={{ scale: 0.96 }}
    >
      Open details
    </motion.button>

The `whileHover` and `whileTap` props describe temporary targets while the interaction is active. This keeps a small animation close to the element that owns it.

## Motion works with React state

Use React state when the animation represents an application state, such as whether a panel is open. Motion can animate between the corresponding visual states:

    import { useState } from "react";
    import { motion } from "motion/react";

    export function StatusCard() {
      const [saved, setSaved] = useState(false);

      return (
        <motion.button
          type="button"
          animate={{ scale: saved ? 1.03 : 1 }}
          onClick={() => setSaved((value) => !value)}
        >
          {saved ? "Saved" : "Save"}
        </motion.button>
      );
    }

React owns the `saved` value. Motion animates the scale when that value changes. Avoid using animation as the only source of truth for important application data.

## What kinds of motion are available?

The library supports several common jobs:

- Entering and leaving elements when React adds or removes them.
- Hover, tap, focus, pan, and drag interactions.
- Smooth layout changes when a card moves or resizes.
- Animations linked to scrolling.
- SVG and drawing effects.
- Reusable state sets called variants.
- Motion values and hooks for advanced, frequently changing values.

You do not need all of these for every interface. A simple opacity transition may be enough for a tooltip; a draggable dashboard card needs more.

## Older and newer package names

When you see `import { motion } from "framer-motion"`, the code is using the older package name. Current Motion for React examples use:

    import { motion } from "motion/react";

The names are related, but an import must match the package actually installed in your project. Do not mix import paths without checking your dependencies. This course uses `motion/react` for new examples and calls the library Motion or Framer Motion where discussing its history.

## Exercise 1: Read an animation

**Question:** What does this describe?

    <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} />

**Answer:** The element starts transparent and animates to fully visible when it enters the rendered interface.

## Exercise 2: Choose React state or a fixed target

**Question:** A decorative logo should fade in once when a page loads. A “like” button should show whether the current user has liked a post. Which should use React state?

**Answer:** The like value should use application state because it must represent whether the post is liked. The logo can use a fixed entrance animation without owning application state.

## Coding challenge: Build an animated notice

**Task:** Create a notice that enters from below and fades in. Give it a short duration and meaningful text.

**Solution:**

    import { motion } from "motion/react";

    export function Notice() {
      return (
        <motion.aside
          initial={{ opacity: 0, y: 16 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.3 }}
          role="status"
        >
          Your changes have been saved.
        </motion.aside>
      );
    }

The `role="status"` gives the notice an announced status purpose in assistive technology. Motion changes only its visual entrance.

## Chapter checklist

- [ ] I can explain how Motion adds animation props to React elements.
- [ ] I can read `initial`, `animate`, `whileHover`, and `transition` values.
- [ ] I know React state should represent application data.
- [ ] I know older projects may import from `framer-motion`, while current examples use `motion/react`.

## References

- [Motion for React](https://motion.dev/docs/react)
