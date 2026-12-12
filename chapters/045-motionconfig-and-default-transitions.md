# Chapter 045 — Shared Defaults with `MotionConfig`

## What you will learn

When many components share the same transition, repeating the same duration and easing everywhere becomes hard to maintain. `MotionConfig` provides defaults to Motion components below it in the React tree.

Use shared defaults to make a product feel consistent, then override individual transitions when an interaction needs different timing.

## 1. Set a shared transition

```jsx
import { MotionConfig, motion } from "motion/react";

function App() {
  return (
    <MotionConfig transition={{ duration: 0.25, ease: "easeOut" }}>
      <main>
        <motion.button whileHover={{ scale: 1.04 }}>Save</motion.button>
        <motion.button whileTap={{ scale: 0.97 }}>Cancel</motion.button>
      </main>
    </MotionConfig>
  );
}
```

The default applies to Motion components inside the provider. It gives the interface one baseline timing without duplicating the same object on every control.

## 2. Override one transition

An individual animation can use its own transition when it needs a different feel.

```jsx
<MotionConfig transition={{ duration: 0.25, ease: "easeOut" }}>
  <motion.div
    initial={{ opacity: 0 }}
    animate={{ opacity: 1 }}
    transition={{ duration: 0.6, ease: "easeInOut" }}
  />
</MotionConfig>
```

The local transition is explicit and close to the animation it controls. Avoid making global defaults so unusual that every component needs an override.

## 3. Reduced-motion configuration

`MotionConfig` can configure how Motion handles reduced-motion preferences. A common choice is `reducedMotion="user"`, which follows the user's operating-system preference.

```jsx
<MotionConfig reducedMotion="user">
  <AppContent />
</MotionConfig>
```

When reduced motion is enabled, Motion can disable transform and layout animations while allowing effects such as opacity. It is still your responsibility to design an appropriate reduced-motion experience: avoid continuous movement, large zooms, and essential information that is only revealed by movement.

The options are version-dependent; use the current type definitions from the package installed in your project. Do not silently assume a preference is supported if your Motion version is older.

## 4. Organize providers

Put the provider around the part of the application that should share a policy. For example, you can configure app-wide transitions at the root and use a nested configuration for a slower editorial section.

```jsx
function App() {
  return (
    <MotionConfig transition={{ duration: 0.22, ease: "easeOut" }} reducedMotion="user">
      <Header />
      <MainContent />
      <MotionConfig transition={{ duration: 0.45, ease: "easeInOut" }}>
        <LongFormStory />
      </MotionConfig>
    </MotionConfig>
  );
}
```

Keep nested configuration limited and documented. Too many different defaults make the interface feel inconsistent and make timing bugs harder to trace.

## 5. Choose defaults from interaction purpose

A shared duration is a starting point, not a rule for every situation. A small button feedback should be quick. A large layout rearrangement may need a little more time. A reduced-motion setting should simplify movement rather than merely make every movement slightly faster.

```jsx
<MotionConfig transition={{ duration: 0.2, ease: "easeOut" }}>
  <motion.button whileHover={{ scale: 1.03 }}>Quick feedback</motion.button>
  <motion.div layout transition={{ duration: 0.35 }}>Layout change</motion.div>
</MotionConfig>
```

If a specific component needs a distinct spring, define it locally rather than forcing the global default to serve every kind of animation.

## Exercises — with answers

### Exercise 1: Provider

How do you apply one default transition to Motion components inside an application section?

**Answer:** Wrap the section in `<MotionConfig transition={{ ... }}>` and place the Motion components inside it.

### Exercise 2: Local override

Can an individual Motion component use a different transition from its provider?

**Answer:** Yes. Pass a local `transition` prop to the animation that needs different settings.

### Exercise 3: Preference

What does `reducedMotion="user"` mean at a high level?

**Answer:** Follow the user's reduced-motion system preference when applying Motion's reduced-motion behavior.

## Coding challenge — solved: Consistent control group

Create a small control panel whose buttons share one global transition, while an alert panel has a slower local transition. Enable the user's reduced-motion preference.

### Solution

```jsx
import { MotionConfig, motion } from "motion/react";

export default function ControlPanel() {
  return (
    <MotionConfig transition={{ duration: 0.2, ease: "easeOut" }} reducedMotion="user">
      <section className="controls">
        <motion.button whileHover={{ scale: 1.04 }} whileTap={{ scale: 0.97 }}>
          Save
        </motion.button>
        <motion.button whileHover={{ scale: 1.04 }} whileTap={{ scale: 0.97 }}>
          Cancel
        </motion.button>
        <motion.aside
          initial={{ opacity: 0, y: 8 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.45, ease: "easeInOut" }}
          role="status"
        >
          Changes are saved.
        </motion.aside>
      </section>
    </MotionConfig>
  );
}
```

The alert overrides the default duration because it serves a different purpose. A real save confirmation should also reflect actual save state, rather than appearing on mount regardless of what happened.

## Chapter checklist

- [ ] I can set a shared transition with `MotionConfig`.
- [ ] I can override a default locally.
- [ ] I understand the purpose of reduced-motion configuration.
- [ ] I keep global defaults simple and purposeful.
- [ ] I can build and explain the solved control panel.

## References

- [MotionConfig](https://motion.dev/docs/react-motion-config)
