# Chapter 050 — Reusable Motion Components with TypeScript

## What you will learn

Reusable components prevent every page from inventing its own animation style. TypeScript can help define which props a component accepts and catch mistakes when composing Motion behavior.

Start with a clear component API. Do not expose every Motion option if callers only need a small, stable set of choices.

## 1. A reusable animated button

```tsx
import type { ReactNode } from "react";
import { motion } from "motion/react";

type AnimatedButtonProps = {
  children: ReactNode;
  onClick?: () => void;
  disabled?: boolean;
};

export function AnimatedButton({ children, onClick, disabled = false }: AnimatedButtonProps) {
  return (
    <motion.button
      type="button"
      onClick={onClick}
      disabled={disabled}
      whileHover={disabled ? undefined : { scale: 1.03 }}
      whileTap={disabled ? undefined : { scale: 0.97 }}
      className="animated-button"
    >
      {children}
    </motion.button>
  );
}
```

The component accepts the props this project needs. Native button behavior remains in place. The disabled state suppresses hover and tap effects.

## 2. Extend native element props

If consumers need standard button attributes such as `aria-label`, `name`, and `type`, extend the native props rather than recreating them one by one.

```tsx
import type { ComponentPropsWithoutRef, ReactNode } from "react";
import { motion } from "motion/react";

type AnimatedButtonProps = ComponentPropsWithoutRef<"button"> & {
  children: ReactNode;
};

export function AnimatedButton({ children, disabled, ...buttonProps }: AnimatedButtonProps) {
  return (
    <motion.button
      {...buttonProps}
      disabled={disabled}
      whileHover={disabled ? undefined : { scale: 1.03 }}
      whileTap={disabled ? undefined : { scale: 0.97 }}
    >
      {children}
    </motion.button>
  );
}
```

The spread passes native button attributes through. If the component needs to override a prop, place the override after the spread. Be deliberate about which props are public so callers cannot create unsupported behavior.

## 3. Define variants with type checking

Motion variant objects can be shared and typed. This keeps animation states consistent across components.

```tsx
import type { Variants } from "motion/react";

export const fadeUp: Variants = {
  hidden: { opacity: 0, y: 12 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.25, ease: "easeOut" },
  },
};
```

Use them in a component:

```tsx
import { motion } from "motion/react";
import { fadeUp } from "./motion-variants";

function SummaryCard() {
  return (
    <motion.article variants={fadeUp} initial="hidden" animate="visible">
      Summary content
    </motion.article>
  );
}
```

## 4. Type custom variant data

Variants can receive custom data for dynamic values. Give the data a clear type and keep the variant function predictable.

```tsx
import type { Variants } from "motion/react";

type SlideDirection = 1 | -1;

const slideVariants: Variants = {
  enter: (direction: SlideDirection) => ({
    opacity: 0,
    x: direction > 0 ? 24 : -24,
  }),
  center: { opacity: 1, x: 0 },
  exit: (direction: SlideDirection) => ({
    opacity: 0,
    x: direction > 0 ? -24 : 24,
  }),
};
```

Pass custom data to the Motion component with the appropriate `custom` prop. Confirm the expected type behavior with your installed Motion version because generic inference can differ by component and version.

## 5. Avoid over-generalized wrappers

A wrapper that accepts every animation prop, arbitrary HTML attributes, custom transitions, variants, refs, and polymorphic tags can become harder to use than Motion itself. Start with the simplest public API. Add options only when real callers need them.

Prefer named choices such as `size="small"` or `tone="success"` when those choices are part of the design system. Keep the motion behavior consistent for that component.

## 6. Check the installed types

Motion's TypeScript types describe valid component props and variants. If an example does not type-check, inspect the package version in the project and its exported types; do not suppress the error with `any` until you understand the mismatch.

## Exercises — with answers

### Exercise 1: Children type

What type represents arbitrary renderable React children?

**Answer:** `ReactNode`, imported as a type from `react`.

### Exercise 2: Native attributes

How can a button wrapper accept native button attributes without redeclaring each one?

**Answer:** Extend `ComponentPropsWithoutRef<"button">` and add only the component-specific props.

### Exercise 3: Shared variants

What type can describe a reusable Motion variants object?

**Answer:** `Variants`, imported as a type from `motion/react`.

## Coding challenge — solved: Typed notice component

Create a reusable notice that supports `tone` (`info`, `success`, or `warning`), accepts regular div attributes, and uses one shared fade-up animation.

### Solution

```tsx
import type { ComponentPropsWithoutRef, ReactNode } from "react";
import { motion, type Variants } from "motion/react";

type Tone = "info" | "success" | "warning";

type NoticeProps = ComponentPropsWithoutRef<"div"> & {
  tone?: Tone;
  children: ReactNode;
};

const noticeVariants: Variants = {
  hidden: { opacity: 0, y: 8 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.22, ease: "easeOut" } },
};

const toneClass: Record<Tone, string> = {
  info: "notice--info",
  success: "notice--success",
  warning: "notice--warning",
};

export function Notice({ tone = "info", children, className = "", ...props }: NoticeProps) {
  return (
    <motion.div
      {...props}
      variants={noticeVariants}
      initial="hidden"
      animate="visible"
      className={`${toneClass[tone]} ${className}`.trim()}
      role="status"
    >
      {children}
    </motion.div>
  );
}
```

If a caller needs a warning that requires immediate attention, choose the appropriate live-region semantics instead of always using `role="status"`. A design-system component should let callers choose semantics when use cases vary.

## Chapter checklist

- [ ] I can define props for a reusable Motion component.
- [ ] I can extend native element props safely.
- [ ] I can type and share variants.
- [ ] I avoid `any` and over-generalized wrappers.
- [ ] I can build and explain the solved typed notice.

## References

- [React motion component](https://motion.dev/docs/react-motion-component)
