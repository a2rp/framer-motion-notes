# Chapter 046 — Accessible Motion and Reduced Motion

## What you will learn

Animation should help people understand changes, feedback, and relationships. It must not block keyboard access, hide important information, or cause discomfort. This chapter combines accessible React patterns with Motion's reduced-motion support.

Accessibility is part of the component design, not a final decorative pass.

## 1. Start with semantic controls

Use a real button for an action and a real link for navigation. A clickable `div` does not automatically support keyboard activation, focus, or button semantics.

```jsx
import { motion } from "motion/react";

<motion.button type="button" whileHover={{ scale: 1.03 }} whileTap={{ scale: 0.98 }}>
  Add to cart
</motion.button>
```

Motion adds animation behavior while the element remains a native button. Keep a visible focus style:

```css
button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}
```

Do not use hover as the only way to reveal an action; touch screens and keyboard users may not have hover.

## 2. Respect reduced motion

Some people ask their operating system to reduce motion. Motion can respond through `MotionConfig` or `useReducedMotion`.

```jsx
import { MotionConfig } from "motion/react";

function App() {
  return (
    <MotionConfig reducedMotion="user">
      <ApplicationContent />
    </MotionConfig>
  );
}
```

For a component-specific alternative, use the hook:

```jsx
import { motion, useReducedMotion } from "motion/react";

function Notice() {
  const reduceMotion = useReducedMotion();
  const initial = reduceMotion ? { opacity: 0 } : { opacity: 0, y: 16 };

  return (
    <motion.aside initial={initial} animate={{ opacity: 1, y: 0 }}>
      Your draft is saved.
    </motion.aside>
  );
}
```

Here the reduced-motion path removes the vertical movement but keeps a short opacity change. Another valid choice is to render the final state immediately. Select a behavior that still communicates the state clearly.

## 3. Avoid risky motion patterns

Be especially careful with:

- repeated flashing or rapid changes;
- large zooms, spinning, or parallax that covers much of the screen;
- continuous movement that cannot be paused;
- motion that starts unexpectedly and distracts from reading;
- using movement as the only way to show success, failure, or progress.

Prefer small, brief transitions that clarify cause and effect. If an animation runs for a long time or repeats, provide a way to pause it where appropriate.

## 4. Keep content available without animation

Do not make essential content permanently invisible in CSS and expect an animation to reveal it. The page should remain understandable if JavaScript is delayed, the animation is skipped, or reduced motion is active.

```jsx
// Better: content exists and the final state is readable.
<motion.p initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
  Profile updated.
</motion.p>
```

For important status, expose text with appropriate semantics such as `role="status"` or `role="alert"` according to urgency. Do not use `aria-live` for every animated visual update; frequent announcements can overwhelm screen-reader users.

## 5. Use focus and keyboard behavior correctly

Dialogs must manage focus, be dismissible by keyboard, and expose an accessible name. Animation does not replace dialog behavior. For an element that is visually animated into view, make sure its focus order and `tabIndex` behavior match when it is hidden or shown.

```jsx
<motion.button
  type="button"
  aria-expanded={open}
  aria-controls="details-panel"
  onClick={() => setOpen((value) => !value)}
>
  {open ? "Hide details" : "Show details"}
</motion.button>
```

The `aria-expanded` state communicates whether the controlled content is open. Keep it synchronized with the actual React state.

## 6. Decorative motion and pointer tracking

If an animated element is purely decorative, remove it from the accessibility tree and ensure it does not block interactions:

```jsx
<motion.span aria-hidden="true" className="sparkle" style={{ pointerEvents: "none" }} />
```

Do not hide meaningful content with `aria-hidden`. The attribute is only for content that conveys no information or interaction.

## Exercises — with answers

### Exercise 1: Native semantics

What should you use for an action that saves a form: a clickable `div` or a `button`?

**Answer:** Use a native `<button type="submit">` or `<button type="button">` appropriate to the form. It has built-in keyboard and focus behavior.

### Exercise 2: Reduced motion

What is a reasonable response when a user requests reduced motion?

**Answer:** Remove or simplify large/continuous movement, or show the final state directly, while keeping the information and interaction available.

### Exercise 3: Decorative star

How should a non-informational animated star be exposed to assistive technology?

**Answer:** Mark it `aria-hidden="true"` and ensure it does not intercept pointer input.

## Coding challenge — solved: Reduced-motion expandable details

Create an accessible disclosure button that reveals details. It should animate height/opacity for users who allow motion and reveal without vertical movement when reduced motion is requested.

### Solution

```jsx
import { AnimatePresence, motion, useReducedMotion } from "motion/react";
import { useState } from "react";

export default function DetailsDisclosure() {
  const [open, setOpen] = useState(false);
  const reduceMotion = useReducedMotion();

  return (
    <section>
      <button
        type="button"
        aria-expanded={open}
        aria-controls="account-details"
        onClick={() => setOpen((value) => !value)}
      >
        {open ? "Hide account details" : "Show account details"}
      </button>
      <AnimatePresence initial={false}>
        {open && (
          <motion.div
            id="account-details"
            key="account-details"
            initial={reduceMotion ? { opacity: 0 } : { opacity: 0, height: 0 }}
            animate={reduceMotion ? { opacity: 1 } : { opacity: 1, height: "auto" }}
            exit={reduceMotion ? { opacity: 0 } : { opacity: 0, height: 0 }}
            style={{ overflow: "hidden" }}
          >
            <p>Your account is active. Your details are available here.</p>
          </motion.div>
        )}
      </AnimatePresence>
    </section>
  );
}
```

For production, check the exact behavior of conditional content during exit: if it contains focusable controls, manage focus before hiding it and ensure a disappearing child cannot keep focus. Also verify keyboard operation and screen-reader announcements in the actual app.

## Chapter checklist

- [ ] I use native buttons and links for their intended purposes.
- [ ] I keep visible keyboard focus styles.
- [ ] I provide a reduced-motion alternative.
- [ ] I keep status information available without animation.
- [ ] I can build and explain the solved disclosure.

## References

- [useReducedMotion](https://motion.dev/docs/react-use-reduced-motion)
