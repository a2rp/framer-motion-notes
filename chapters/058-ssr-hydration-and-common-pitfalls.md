# Chapter 058 — SSR, Hydration, and Common Pitfalls

## What you will learn

Server-side rendering (SSR) creates HTML before browser JavaScript runs. Hydration attaches React behavior to that HTML. Motion supports server-rendered output, but unstable values and browser-only code can still create mismatches or flicker.

This chapter gives you a checklist for diagnosing the most common problems.

## 1. Keep initial output deterministic

The server render and first client render should agree. Avoid calling `Math.random()`, reading `window.innerWidth`, or using the current time to choose initial animation values during render.

```jsx
// Stable initial values:
<motion.div initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }} />
```

If an animation depends on viewport size, use CSS responsive styles or measure after the component mounts in a Client Component. Do not access browser globals at module scope.

## 2. Server Components and client hooks

Declarative Motion components can be rendered from a Server Component with the `motion/react-client` entry. Hooks such as `useMotionValue`, `useScroll`, and `useReducedMotion` need a Client Component boundary with `"use client"`.

```tsx
// Server-compatible declarative component
import * as motion from "motion/react-client";

export function StaticEntrance() {
  return <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }}>Hello</motion.div>;
}
```

```tsx
// Client component for hooks and events
"use client";
import { useMotionValue } from "motion/react";
```

Keep the client boundary as small as possible, and do not pass non-serializable event handlers from a Server Component into a Client Component.

## 3. Prevent entrance flicker when appropriate

If content should be visible immediately without an entrance animation, use `initial={false}`. This is useful for navigation or important content where a flash of hidden content would be confusing.

```jsx
<motion.nav initial={false} animate={{ opacity: 1 }}>
  Main navigation
</motion.nav>
```

For content that intentionally enters, make sure the initial styles are stable and that the transition is short. Users should not see essential content remain hidden if the animation is skipped.

## 4. Common causes and fixes

### Hydration warning

**Cause:** Server and client produce different initial markup because of random or browser-dependent values.

**Fix:** Make initial values deterministic; move browser measurements to an effect or use CSS.

### Animation does not run

**Cause:** Initial and animate values are the same, the component was not mounted as expected, or the wrong prop/API was used.

**Fix:** Temporarily animate one obvious property such as opacity and inspect the actual component state.

### Exit does not run

**Cause:** Missing `AnimatePresence`, unstable or duplicate keys, or content is hidden with CSS rather than removed from React.

**Fix:** Wrap the conditional child in `AnimatePresence`, use a stable unique key, and change the rendered child based on state.

### Layout jumps

**Cause:** Content changes size after fonts, images, or data load; CSS and Motion both modify geometry; or a component key causes a remount.

**Fix:** Reserve image dimensions, keep keys stable, inspect layout before/after, and apply `layout` only where appropriate.

### Motion appears doubled or delayed

**Cause:** A CSS transition and Motion are both animating the same property.

**Fix:** Assign one animation owner to each property or separate static and dynamic transforms with wrapper elements.

## 5. Images and layout stability

Reserve space for images and media so the page does not shift when they load. Set width and height or use a stable aspect ratio. Motion can animate the resulting layout change, but it cannot prevent a poorly reserved image from causing an unexpected jump.

## 6. Debug in a minimal component

When behavior is confusing, remove other animations and reduce the case to one Motion element, one target value, and one state change. Confirm the import, package version, keys, and console output. Then add complexity back one piece at a time.

## Exercises — with answers

### Exercise 1: Random initial value

Why can `initial={{ x: Math.random() * 100 }}` cause an SSR problem?

**Answer:** The server and browser can generate different numbers, so their initial markup may not match.

### Exercise 2: Immediate content

Which prop can skip the initial animation state and render the final state on first appearance?

**Answer:** `initial={false}`.

### Exercise 3: Exit checklist

Name three things to verify when an exit animation fails.

**Answer:** `AnimatePresence` wraps the conditional child, the child has a stable unique key, and React actually removes the child based on state.

## Coding challenge — solved: Stable responsive entrance

Create a server-compatible heading that fades in without a hydration mismatch and a separate client-only button that responds to clicks. Keep initial values deterministic.

### Solution

```tsx
// components/Heading.tsx — server-compatible
import * as motion from "motion/react-client";

export function Heading() {
  return (
    <motion.h1 initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.24 }}>
      A stable first render
    </motion.h1>
  );
}
```

```tsx
// components/ClickFeedback.tsx — Client Component
"use client";

import { useState } from "react";
import { motion } from "motion/react";

export function ClickFeedback() {
  const [selected, setSelected] = useState(false);
  return (
    <motion.button
      type="button"
      aria-pressed={selected}
      onClick={() => setSelected((value) => !value)}
      whileTap={{ scale: 0.97 }}
    >
      {selected ? "Selected" : "Select"}
    </motion.button>
  );
}
```

The heading uses deterministic values and no browser APIs. The button is a Client Component because it uses state and an event handler. Test the initial server-rendered markup and then verify the interaction after hydration.

## Chapter checklist

- [ ] I keep initial server and client values deterministic.
- [ ] I know which Motion patterns need a Client Component.
- [ ] I can use `initial={false}` when entrance motion is not appropriate.
- [ ] I can troubleshoot exit, layout, and CSS transition conflicts.
- [ ] I can build and explain the solved stable components.

## References

- [React motion component](https://motion.dev/docs/react-motion-component)
