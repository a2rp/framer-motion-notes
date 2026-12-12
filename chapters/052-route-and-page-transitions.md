# Chapter 052 — Route and Page Transitions

## What you will learn

Page transitions can help users understand that navigation occurred, but they must not delay access to content or interfere with Next.js routing. In the App Router, place client-side transition behavior in a small component that observes the current route and animates page content.

Keep transitions short, respect reduced motion, and ensure every page is usable even if an exit animation is skipped.

## 1. Route-aware transition wrapper

The App Router's `usePathname` hook is a client hook. Combine it with `AnimatePresence` and give the page content a key that changes when the pathname changes.

```tsx
// app/AnimatedPage.tsx
"use client";

import { AnimatePresence, motion, useReducedMotion } from "motion/react";
import { usePathname } from "next/navigation";

export function AnimatedPage({ children }: { children: React.ReactNode }) {
  const pathname = usePathname();
  const reduceMotion = useReducedMotion();

  return (
    <AnimatePresence mode="wait" initial={false}>
      <motion.main
        key={pathname}
        initial={reduceMotion ? { opacity: 0 } : { opacity: 0, y: 8 }}
        animate={{ opacity: 1, y: 0 }}
        exit={reduceMotion ? { opacity: 0 } : { opacity: 0, y: -8 }}
        transition={{ duration: reduceMotion ? 0.12 : 0.2, ease: "easeOut" }}
      >
        {children}
      </motion.main>
    </AnimatePresence>
  );
}
```

Use it inside a layout that remains mounted across navigation:

```tsx
// app/layout.tsx — Server Component
import { AnimatedPage } from "./AnimatedPage";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <header>{/* Shared navigation */}</header>
        <AnimatedPage>{children}</AnimatedPage>
      </body>
    </html>
  );
}
```

The client component owns route animation; the root layout can remain a Server Component.

## 2. Why the key matters

`AnimatePresence` detects when keyed children are removed. If the key stays the same when the route changes, it may treat the page as the same child and skip the expected exit/enter lifecycle. A pathname key creates a distinct page instance for each path.

If query parameters should also trigger a transition, read the relevant search parameters in a client component and include them in the key only when that behavior is desired. Avoid changing the key for unrelated state, which would remount the page too often.

## 3. `mode="wait"` tradeoff

`mode="wait"` runs the exiting child before the entering child. This can create a clear transition but leaves a brief gap. For page navigation, a short exit is usually enough; long transitions make navigation feel slow. Use the default sync behavior or another supported mode when overlapping is more suitable.

Never use an exit animation as a requirement for the next route to become accessible. Keep durations short and reduced-motion alternatives immediate or subtle.

## 4. Avoid relying on a full-page transition for feedback

Navigation already has meaningful feedback from the new heading, URL, and focus. Avoid elaborate zooms, flips, or long moving panels on every route. If the application needs route loading feedback, connect it to the actual loading state rather than showing a decorative delay after every click.

## 5. Focus and scroll behavior

Page transitions do not replace focus management. After navigation, ensure keyboard and screen-reader users can identify the new page. Use meaningful headings, preserve Next.js link behavior, and consider focusing the main heading only when your navigation model requires it.

Do not intercept native links just to run an animation. Let the router navigate normally and let the transition wrapper respond to the pathname change.

## Exercises — with answers

### Exercise 1: Hook boundary

Can `usePathname` be called directly in a Server Component?

**Answer:** No. It is a client hook, so use it inside a Client Component.

### Exercise 2: Presence key

Why does the animated page need a changing key?

**Answer:** `AnimatePresence` uses child identity to detect removal and run the exit animation. A route-derived key distinguishes pages.

### Exercise 3: Motion preference

What should happen to a large page slide for someone who prefers reduced motion?

**Answer:** Remove or greatly simplify the slide, while keeping navigation and page content available immediately.

## Coding challenge — solved: Short route fade

Build a small client wrapper that fades between route paths, uses a subtle vertical shift only when motion is allowed, and keeps the root layout server-rendered.

### Solution

```tsx
// app/RouteMotion.tsx
"use client";

import type { ReactNode } from "react";
import { AnimatePresence, motion, useReducedMotion } from "motion/react";
import { usePathname } from "next/navigation";

export function RouteMotion({ children }: { children: ReactNode }) {
  const pathname = usePathname();
  const reduceMotion = useReducedMotion();

  return (
    <AnimatePresence mode="wait" initial={false}>
      <motion.div
        key={pathname}
        initial={{ opacity: 0, y: reduceMotion ? 0 : 6 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: reduceMotion ? 0 : -6 }}
        transition={{ duration: reduceMotion ? 0.1 : 0.18, ease: "easeOut" }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```

```tsx
// app/layout.tsx
import { RouteMotion } from "./RouteMotion";

export default function Layout({ children }: { children: React.ReactNode }) {
  return <html lang="en"><body><RouteMotion>{children}</RouteMotion></body></html>;
}
```

If your application has nested layouts, test navigation across each boundary. A layout that remounts may change how exit animations are observed. Verify that browser back/forward navigation, direct URL loads, and reduced motion all behave correctly.

## Chapter checklist

- [ ] I use route state from a Client Component.
- [ ] I key page content so presence can detect route changes.
- [ ] I keep transitions brief and respect reduced motion.
- [ ] I preserve native router links and focus behavior.
- [ ] I can build and explain the solved route fade.

## References

- [AnimatePresence](https://motion.dev/docs/react-animate-presence)
