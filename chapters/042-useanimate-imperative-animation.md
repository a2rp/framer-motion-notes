# Chapter 042 — Imperative Animations with `useAnimate`

## What you will learn

Most Motion animations are declarative: you describe states in JSX and Motion handles when they change. `useAnimate` is useful when an interaction needs a sequence of steps, such as shaking a form field and then focusing it, or animating several elements in order.

It returns a scope ref and an `animate` function. Attach the scope ref to a container, then use selectors that are limited to that container. This keeps a component's animation from accidentally targeting similar elements elsewhere on the page.

## 1. Animate a scoped element

```jsx
import { useAnimate } from "motion/react";

function RevealPanel() {
  const [scope, animate] = useAnimate();

  async function reveal() {
    await animate(".panel", { opacity: 1, y: 0 }, { duration: 0.35 });
  }

  return (
    <section ref={scope}>
      <button onClick={reveal}>Reveal</button>
      <div className="panel" style={{ opacity: 0, transform: "translateY(12px)" }}>
        Scoped content
      </div>
    </section>
  );
}
```

The selector `.panel` is resolved within the attached scope. In a real project, use Motion styles or initial CSS that agrees with your animation's starting values, and ensure the content remains available when motion is reduced.

## 2. Animate the scope itself

The scope can also be passed directly to `animate`, which is convenient when the container itself is the target.

```jsx
const [scope, animate] = useAnimate();

function pulse() {
  animate(scope.current, { scale: [1, 1.06, 1] }, { duration: 0.45 });
}
```

`animate` returns a control object with a `then`-compatible completion, so you can `await` it before starting the next action.

## 3. Build a sequence

Because each call can be awaited, sequential animation code reads from top to bottom:

```jsx
async function playIntro() {
  await animate(".heading", { opacity: 1, y: 0 }, { duration: 0.3 });
  await animate(".description", { opacity: 1, y: 0 }, { duration: 0.3 });
  await animate(".action", { opacity: 1, scale: 1 }, { duration: 0.2 });
}
```

Call this from a user action or a deliberate effect. Do not start a new sequence on every render. If you need coordinated timing, timelines and variants can be easier to maintain; the next chapter explores scoped sequences and orchestration.

## 4. Cancel or stop work

Imperative animations should have a clear lifecycle. `useAnimate` automatically cleans up animations when its component unmounts. If you need to interrupt an animation in response to another action, use the returned controls from the call.

```jsx
let controls;

function start() {
  controls = animate(".box", { x: 160 }, { duration: 2 });
}

function stop() {
  controls?.stop();
}
```

In a React component, a value like `controls` that must survive renders should be kept in a ref rather than a local variable. This simple snippet illustrates the control API; the complete example below uses a ref.

## 5. A working cancelable example

```jsx
import { useRef } from "react";
import { useAnimate } from "motion/react";

function CancelableBox() {
  const [scope, animate] = useAnimate();
  const controls = useRef(null);

  function start() {
    controls.current = animate(".box", { x: 180 }, { duration: 2 });
  }

  function stop() {
    controls.current?.stop();
  }

  return (
    <section ref={scope}>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
      <div className="box">Scoped box</div>
    </section>
  );
}
```

For repeatable starts, first stop the previous control before starting a new one. That prevents multiple competing animations from writing to the same property.

## 6. Stagger several scoped items

`animate` can target multiple matching descendants. An options object can provide a stagger delay to create a cascade.

```jsx
async function showItems() {
  await animate(
    ".item",
    { opacity: 1, y: 0 },
    { duration: 0.25, delay: 0.08 }
  );
}
```

For an explicit stagger, use the `stagger` helper from Motion where supported by the installed Motion version, or orchestrate the child animations with variants. Do not assume a plain numeric `delay` automatically staggers each matching item; it delays the animation as a whole. A version-independent manual sequence is:

```jsx
async function showItemsOneByOne() {
  const items = scope.current.querySelectorAll(".item");
  for (const item of items) {
    await animate(item, { opacity: 1, y: 0 }, { duration: 0.2 });
  }
}
```

For larger lists, prefer variants and stagger orchestration, which are designed to coordinate groups declaratively.

## 7. Good use cases and cautions

Good cases include a user-triggered multi-step sequence, a temporary confirmation animation, or coordinating a few descendants within a component. Prefer declarative `animate`, variants, or `whileHover` for ordinary state-driven transitions.

Keep selectors scoped. Respect reduced-motion preferences. Do not animate essential text into a permanently hidden state if the animation never runs. Keep focus and keyboard behavior independent of visual effects.

## Exercises — with answers

### Exercise 1: Hook return value

What are the two values returned by `useAnimate()`?

**Answer:** A scope ref and an `animate` function: `const [scope, animate] = useAnimate();`.

### Exercise 2: Sequence order

How do you ensure a second imperative animation starts only after the first finishes?

**Answer:** Make the function `async` and `await` the first `animate(...)` call before starting the second.

### Exercise 3: Scope selectors

Why should `.panel` be scoped to a component ref?

**Answer:** It limits the target to that component and avoids animating unrelated elements elsewhere with the same class.

## Coding challenge — solved: Form error shake

Create a form with a required name. If empty on submit, shake the error box, show a message, and focus the input. If filled, show a success message. Keep the animation scoped.

### Solution

```jsx
import { useRef, useState } from "react";
import { useAnimate } from "motion/react";

export default function NameForm() {
  const [scope, animate] = useAnimate();
  const input = useRef(null);
  const [message, setMessage] = useState("");

  async function handleSubmit(event) {
    event.preventDefault();
    const name = input.current.value.trim();

    if (!name) {
      setMessage("Enter your name to continue.");
      await animate(
        ".error",
        { x: [0, -8, 8, -6, 6, 0], opacity: 1 },
        { duration: 0.35 }
      );
      input.current.focus();
      return;
    }

    setMessage(`Thanks, ${name}!`);
  }

  return (
    <form ref={scope} onSubmit={handleSubmit} noValidate>
      <label htmlFor="name">Name</label>
      <input ref={input} id="name" name="name" />
      <p className="error" role="status">{message}</p>
      <button type="submit">Continue</button>
    </form>
  );
}
```

The message is exposed with `role="status"` so assistive technology can announce it. The shake is brief and decorative; the text and focus provide the actual error information.

## Chapter checklist

- [ ] I know when imperative animation is useful.
- [ ] I can scope selectors to a component.
- [ ] I can sequence work with `async` and `await`.
- [ ] I can stop an animation using its returned controls.
- [ ] I can build and explain the solved accessible form feedback.

## References

- [useAnimate](https://motion.dev/docs/react-use-animate)
