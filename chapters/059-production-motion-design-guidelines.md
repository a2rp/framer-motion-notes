# Chapter 059 — Production Motion Design Guidelines

## What you will learn

Production motion should be consistent, useful, accessible, and easy to maintain. A polished interface does not need movement everywhere. Each animation should clarify a state change, give feedback, or guide attention.

## 1. Start with purpose

Before adding an animation, ask:

- What changed in the interface?
- What does movement help the user understand?
- Is there a simpler opacity or color response?
- What happens when motion is reduced?
- Can this animation delay an important action?

If the motion does not improve understanding or feedback, remove it.

## 2. Establish a small motion system

Define a small set of durations and easing choices so related components feel like one product. Keep the system understandable and allow purposeful local overrides.

```js
export const motionTokens = {
  duration: {
    quick: 0.14,
    standard: 0.22,
    emphasis: 0.36,
  },
  ease: {
    enter: "easeOut",
    exit: "easeIn",
    standard: "easeInOut",
  },
};
```

These values are examples, not universal rules. Test them with your interface and users. Keep interaction feedback faster than a large decorative scene transition.

## 3. Use motion to explain relationships

Good movement helps answer questions: Which item moved? Where did this panel come from? Did my click work? Is the content connected to the control I used?

For example, a small layout transition can help users follow a reordered item. A giant spinning panel on every route may add spectacle but obscure the relationship.

## 4. Respect accessibility and preferences

- Keep controls semantic and keyboard-operable.
- Preserve visible focus.
- Follow reduced-motion preferences.
- Avoid rapid flashing and large continuous movement.
- Keep status messages available as text.
- Let users pause long-running decorative movement where appropriate.

Reduced motion does not mean all interface feedback must disappear. Replace large movement with a small opacity change, instant state, or another clear signal.

## 5. Protect performance

Prefer transform and opacity for many common transitions, avoid unnecessary React state changes per frame, keep simultaneous motion limited, and measure on lower-powered devices. Use lazy feature loading only when its measured benefit is worth the complexity.

## 6. Make animation robust

- Keep initial values stable for server rendering.
- Use stable React keys for lists and presence animations.
- Avoid CSS and Motion animating the same property.
- Define behavior when an animation is interrupted or restarted.
- Ensure content remains useful if an animation is skipped.
- Use durations that do not block navigation or form submission.

## 7. Create reusable design patterns

Build a small set of reusable patterns such as button press feedback, disclosure reveal, card hover, status confirmation, and route fade. Reuse them consistently instead of inventing a different effect for every component.

Keep accessibility in the component API. A motion button should still accept native button attributes; a dialog pattern should handle focus; a tooltip should work on focus as well as hover.

## 8. Production review checklist

Before shipping an animation, test:

1. Mouse and touch interaction.
2. Keyboard navigation and focus visibility.
3. Reduced-motion preference.
4. Slow devices and busy pages.
5. Initial server output and hydration if SSR is used.
6. Rapid repeated interaction and interrupted animations.
7. Mobile viewport and zoomed text.
8. The same state with motion disabled.

## Exercises — with answers

### Exercise 1: Purpose

What should an animation communicate?

**Answer:** A meaningful state change, relationship, feedback, or attention cue. If it communicates nothing useful, remove it.

### Exercise 2: Design tokens

Why use a small shared set of durations and easing choices?

**Answer:** It creates consistency and makes motion easier to maintain, while still allowing a deliberate local override.

### Exercise 3: Interrupted animation

What should you decide before shipping an animation that can be triggered repeatedly?

**Answer:** Whether a new trigger restarts, reverses, ignores, or replaces the current animation, and how the component returns to a valid state.

## Coding challenge — solved: Review a production motion component

Build a reusable notice that uses shared timing tokens, keeps the content readable if the entrance is skipped, and respects reduced motion.

### Solution

```jsx
import { motion, useReducedMotion } from "motion/react";

const motionTokens = {
  standard: 0.22,
  ease: "easeOut",
};

export function SavedNotice() {
  const reduceMotion = useReducedMotion();

  return (
    <motion.p
      role="status"
      initial={reduceMotion ? false : { opacity: 0, y: 8 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: reduceMotion ? 0.1 : motionTokens.standard, ease: motionTokens.ease }}
    >
      Your changes are saved.
    </motion.p>
  );
}
```

Review the component with the checklist: status text exists, reduced motion is considered, the duration is short, and the content is still understandable without the entrance. If this notice appears conditionally, add an appropriate presence lifecycle and stable key.

## Chapter checklist

- [ ] Every animation in my interface has a clear purpose.
- [ ] Related components use a small, consistent motion system.
- [ ] Reduced motion, keyboard, touch, and interruption are tested.
- [ ] Animations do not delay essential content or actions.
- [ ] I can build and review the solved production notice.

## References

- [Motion accessibility and reduced motion](https://motion.dev/docs/react-use-reduced-motion)
