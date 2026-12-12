# Chapter 048 — Lazy Motion and Feature Loading

## What you will learn

Motion offers `LazyMotion` so an application can load only the animation features it needs instead of including the full feature set up front. This can reduce JavaScript sent to a browser, especially when a project uses a small part of Motion.

Bundle size is one part of performance. Measure the real production build and keep the setup understandable for the team.

## 1. Start with the smaller DOM feature bundle

For common HTML and SVG animation, `domAnimation` includes features such as animation, exit, and gestures, while omitting some heavier features such as drag and layout animation.

```jsx
import { LazyMotion, domAnimation, m } from "motion/react";

function App() {
  return (
    <LazyMotion features={domAnimation}>
      <m.div initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
        Loaded with the selected feature set
      </m.div>
    </LazyMotion>
  );
}
```

Inside the provider, use `m` components rather than importing and rendering `motion` components if you want to benefit from lazy feature loading.

## 2. Use a larger feature set when needed

If your interface needs drag, layout animation, or other features not included in the smaller set, choose the appropriate feature bundle such as `domMax` for the installed Motion version.

```jsx
import { LazyMotion, domMax, m } from "motion/react";

<LazyMotion features={domMax}>
  <m.div drag layout whileHover={{ scale: 1.02 }} />
</LazyMotion>
```

The larger feature set can increase the loaded code. Choose based on features the app actually uses, and verify availability in your package's type definitions.

## 3. Load features asynchronously

For an even more deferred setup, pass a loader function that imports the feature bundle when required. A separate module can export the chosen features:

```js
// motion-features.js
import { domAnimation } from "motion/react";

export default domAnimation;
```

```jsx
import { LazyMotion, m } from "motion/react";

const loadFeatures = () => import("./motion-features.js").then((module) => module.default);

function App() {
  return (
    <LazyMotion features={loadFeatures}>
      <m.div initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
        Feature code is loaded on demand
      </m.div>
    </LazyMotion>
  );
}
```

The exact bundling behavior depends on the build tool and installed Motion version. Confirm the generated chunks rather than assuming a dynamic import automatically makes the bundle smaller.

## 4. Do not mix component modes by accident

The primary component with lazy loading is `m`. If you use `motion` everywhere, you may eagerly import features and lose the purpose of the setup. Keep one provider near the relevant application boundary and avoid nesting multiple copies without a reason.

```jsx
// Lazy setup: use m inside LazyMotion.
<LazyMotion features={domAnimation}>
  <m.button whileTap={{ scale: 0.98 }}>Continue</m.button>
</LazyMotion>
```

## 5. Measure the result

Compare the production bundle before and after the change. Check the JavaScript chunk size, parse and execution time, and whether the desired features still work. Lazy loading adds configuration and possibly an extra chunk; it is valuable when the tradeoff improves the app's actual delivery.

## Exercises — with answers

### Exercise 1: Component name

Which component should you generally use inside `LazyMotion`: `motion.div` or `m.div`?

**Answer:** Use `m.div` for the lazy feature-loading pattern.

### Exercise 2: Feature set

What should you do if the small feature bundle does not include a feature your screen uses?

**Answer:** Select a feature set that includes it, such as the appropriate larger bundle for the installed version, then measure the bundle impact.

### Exercise 3: Verify size

How do you know lazy loading actually improved delivery?

**Answer:** Compare the production build's chunks and loading/execution behavior before and after; do not rely on source code appearance alone.

## Coding challenge — solved: Lazy-loaded hover and exit card

Set up `LazyMotion` with `domAnimation`. Render a card using `m` that fades in, responds to hover, and exits when removed.

### Solution

```jsx
import { useState } from "react";
import { AnimatePresence, LazyMotion, domAnimation, m } from "motion/react";

export default function LazyCardDemo() {
  const [visible, setVisible] = useState(true);

  return (
    <LazyMotion features={domAnimation}>
      <button type="button" onClick={() => setVisible((value) => !value)}>
        Toggle card
      </button>
      <AnimatePresence>
        {visible && (
          <m.article
            key="feature-card"
            initial={{ opacity: 0, y: 12 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -8 }}
            whileHover={{ scale: 1.02 }}
            transition={{ duration: 0.22 }}
          >
            <h2>Feature-loaded card</h2>
            <p>This example uses only features in the selected bundle.</p>
          </m.article>
        )}
      </AnimatePresence>
    </LazyMotion>
  );
}
```

Check that the selected features include the behaviors you use in your installed release. If the component later needs drag or layout animation, update the feature set and repeat the bundle measurement.

## Chapter checklist

- [ ] I can explain why `LazyMotion` exists.
- [ ] I use `m` components inside the lazy provider.
- [ ] I select a feature bundle that contains the required behavior.
- [ ] I inspect the real production bundle after changing loading strategy.
- [ ] I can build and explain the solved lazy card.

## References

- [LazyMotion](https://motion.dev/docs/react-lazy-motion)
