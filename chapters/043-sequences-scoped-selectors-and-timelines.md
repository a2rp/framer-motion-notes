# Chapter 043 — Sequences, Scoped Selectors, and Timelines

## What you will learn

A sequence is a set of animation steps coordinated on one timeline. Motion's `useAnimate` can target elements inside a scope, and its `animate` function can accept a sequence of animation definitions. This is useful for a short intro, a menu reveal, or a guided product highlight.

Use a timeline for a deliberate sequence of related steps. Use variants for reusable parent-and-child state changes. Use ordinary declarative animation for a single element reacting to state.

## 1. A two-step sequence

Each tuple in the sequence contains a target, keyframes, and optional transition settings.

```jsx
import { useAnimate } from "motion/react";

function Intro() {
  const [scope, animate] = useAnimate();

  function play() {
    animate([
      [".title", { opacity: [0, 1], y: [16, 0] }, { duration: 0.35 }],
      [".copy", { opacity: [0, 1], y: [12, 0] }, { duration: 0.3 }],
    ]);
  }

  return (
    <section ref={scope}>
      <button onClick={play}>Play intro</button>
      <h1 className="title">A clear introduction</h1>
      <p className="copy">The next line follows the heading.</p>
    </section>
  );
}
```

Without timing offsets, sequence items play one after another. The selectors are resolved within the component's scope.

## 2. Coordinate timing with labels

Motion sequences support timeline positions. The `"<"` position starts an item at the beginning of the previous item; a numeric offset can place an item a number of seconds from the timeline start; and a relative position such as `"-0.1"` shifts relative to the previous item's end. Use timeline offsets when overlap is intentional.

```jsx
animate([
  [".image", { opacity: [0, 1], scale: [0.92, 1] }, { duration: 0.5 }],
  [".caption", { opacity: [0, 1], y: [10, 0] }, { at: "<", duration: 0.35 }],
  [".button", { opacity: [0, 1], y: [8, 0] }, { at: "-0.1", duration: 0.3 }],
]);
```

The image and caption start together because the caption uses `"<"`. The button begins shortly before the caption finishes. Read the sequence from top to bottom and adjust overlap only when it improves the hierarchy.

## 3. Stagger a list

Stagger means each item starts a little after the previous one. Motion provides a `stagger` helper for child delays in compatible versions of Motion.

```jsx
import { stagger, useAnimate } from "motion/react";

function FeatureList() {
  const [scope, animate] = useAnimate();

  function reveal() {
    animate(
      ".feature",
      { opacity: [0, 1], y: [12, 0] },
      { duration: 0.25, delay: stagger(0.08) }
    );
  }

  return (
    <section ref={scope}>
      <button onClick={reveal}>Show features</button>
      <ul>
        <li className="feature">Simple setup</li>
        <li className="feature">Reusable patterns</li>
        <li className="feature">Clear feedback</li>
      </ul>
    </section>
  );
}
```

If your installed Motion version does not export `stagger` from `motion/react`, check the installed package's documented API or use variants with a parent `staggerChildren` transition. Do not replace the helper with a plain fixed `delay`: that delays the group together rather than creating a stagger.

## 4. Reusable sequence function

Put the sequence in a named function so event handlers stay readable. The function can be `async` if later steps depend on completion.

```jsx
async function playConfirmation() {
  await animate(".check", { opacity: 1, scale: [0.5, 1] }, { duration: 0.25 });
  await animate(".message", { opacity: 1, y: 0 }, { duration: 0.3 });
}
```

For a sequence with many targets, prefer the timeline array form so the timing is visible in one place. Avoid sprinkling unrelated `setTimeout` calls through a component; they are harder to cancel and maintain.

## 5. Restarting and preventing overlap

If a user can start the same sequence repeatedly, stop the previous controls before starting a new one. Keep controls in a ref if they must survive renders. Also decide whether a second click should restart, ignore, or reverse the current sequence; make that behavior intentional.

```jsx
const controls = useRef(null);

function play() {
  controls.current?.stop();
  controls.current = animate([
    [".panel", { opacity: [0, 1], y: [14, 0] }, { duration: 0.35 }],
  ]);
}
```

Stopping does not automatically reset all styles to their starting values. If the animation must restart from a known state, define the initial style declaratively or explicitly set the starting values before playing.

## Exercises — with answers

### Exercise 1: Tuple shape

What does one sequence tuple contain?

**Answer:** A target, the animation keyframes, and optional transition settings, in that order.

### Exercise 2: Simultaneous start

How can a second step start at the same time as the previous timeline item?

**Answer:** Use the timeline position `"<"` in that item's transition options.

### Exercise 3: Stagger

What does `delay: stagger(0.08)` do for a group of matching items?

**Answer:** It offsets each item's start by about 0.08 seconds after the prior item, creating a cascade.

## Coding challenge — solved: Onboarding card timeline

Build a card with an image, heading, paragraph, and button. Clicking Play runs a scoped sequence: image first, heading overlapping it, then paragraph and button in a short stagger. Clicking Play again stops the previous sequence.

### Solution

```jsx
import { useRef } from "react";
import { stagger, useAnimate } from "motion/react";

export default function OnboardingCard() {
  const [scope, animate] = useAnimate();
  const controls = useRef(null);

  function play() {
    controls.current?.stop();
    controls.current = animate([
      [".art", { opacity: [0, 1], scale: [0.92, 1] }, { duration: 0.4 }],
      [".title", { opacity: [0, 1], y: [12, 0] }, { at: "<", duration: 0.3 }],
      [".detail", { opacity: [0, 1], y: [10, 0] }, { at: "-0.08", duration: 0.25, delay: stagger(0.08) }],
    ]);
  }

  return (
    <article ref={scope} className="onboarding-card">
      <div className="art" aria-hidden="true">✦</div>
      <h2 className="title">Your workspace is ready</h2>
      <p className="detail">Pick a project and start with one small step.</p>
      <button className="detail" onClick={play}>Play intro</button>
    </article>
  );
}
```

For clarity, apply initial opacity and transform states with CSS or Motion initial styles. Ensure all content is still visible if the sequence never runs, especially when reduced motion is enabled. In a real app, the decorative star could be replaced by an illustration with appropriate alt handling.

## Chapter checklist

- [ ] I can define a timeline sequence with target/keyframe/transition tuples.
- [ ] I understand how `"<"` overlaps a previous item.
- [ ] I can stagger a group using a stagger helper or variants.
- [ ] I prevent repeated sequence starts from fighting each other.
- [ ] I can build and explain the solved onboarding timeline.

## References

- [useAnimate](https://motion.dev/docs/react-use-animate)
