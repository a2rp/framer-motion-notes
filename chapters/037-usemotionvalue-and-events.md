# Chapter 037 — Reading and Responding to MotionValue Events

## What you will learn

In the previous chapter, you met a `MotionValue`: a value that Motion can update without asking React to render the component again for every frame. In this chapter, you will learn how to observe a MotionValue, react to its changes, and clean up event subscriptions safely.

By the end, you can:

- read the current value with `.get()`;
- update it with `.set()`;
- listen to changes with `on("change", callback)`;
- use `useMotionValueEvent` inside a React component;
- avoid turning every animation frame into a React state update.

## 1. Read a value when you need it

`get()` returns the value at this moment. It does not subscribe your component to future updates.

```jsx
import { motion, useMotionValue } from "motion/react";

function ReadCurrentPosition() {
  const x = useMotionValue(0);

  function showPosition() {
    // The value is read only after the button is clicked.
    alert(`Current x position: ${x.get()}px`);
  }

  return (
    <>
      <motion.div drag="x" style={{ x }} className="dot" />
      <button onClick={showPosition}>Read position</button>
    </>
  );
}
```

The button handler sees the latest value because it calls `x.get()` when the click happens. If you instead copy `x.get()` into a normal variable during rendering, that variable is just a snapshot from that render.

## 2. Listen with `useMotionValueEvent`

Use the hook when a React component needs to respond to a MotionValue event. The hook manages the subscription lifecycle for you.

```jsx
import { useState } from "react";
import { motion, useMotionValue, useMotionValueEvent } from "motion/react";

function PositionReadout() {
  const x = useMotionValue(0);
  const [label, setLabel] = useState("Drag the square");

  useMotionValueEvent(x, "change", (latest) => {
    // Keep the displayed text readable by rounding the raw pixel value.
    setLabel(`Horizontal position: ${Math.round(latest)}px`);
  });

  return (
    <>
      <motion.div drag="x" style={{ x }} className="square" />
      <p aria-live="polite">{label}</p>
    </>
  );
}
```

### Important performance choice

The example updates React state for every drag change, which is useful for a small readout but creates a React render each time. Do not use this pattern to animate the square itself. The square is animated directly by `style={{ x }}`. For a large, rapidly changing value, prefer a MotionValue-driven visual or update the React label less often.

For example, a changing progress bar should usually use a MotionValue directly:

```jsx
import { motion, useMotionValue } from "motion/react";

function FillBar() {
  const progress = useMotionValue("20%");

  return (
    <>
      <motion.div
        className="fill"
        style={{ width: progress }}
        aria-hidden="true"
      />
      <button onClick={() => progress.set("80%")}>Set to 80%</button>
    </>
  );
}
```

Use React state when the value changes application meaning or text. Use a MotionValue when the value primarily drives a smooth visual.

## 3. Subscribe manually when needed

MotionValues also offer `.on("change", callback)`. It returns an unsubscribe function. If you subscribe inside an effect, return that function from the effect so React can clean up when the component unmounts or the value changes.

```jsx
import { useEffect } from "react";
import { useMotionValue } from "motion/react";

function ConsoleLogger() {
  const x = useMotionValue(0);

  useEffect(() => {
    const stopListening = x.on("change", (latest) => {
      console.log("x changed to", latest);
    });

    return stopListening;
  }, [x]);

  return <div onPointerMove={(event) => x.set(event.clientX)}>Move pointer here</div>;
}
```

For ordinary component event handling, prefer `useMotionValueEvent`; manual `.on()` is useful in effects or non-React integration code where you need direct control of the subscription.

## 4. Common event names and values

The event you most often need is `"change"`. Its callback receives the latest value. A numeric MotionValue reports a number; a MotionValue for a string such as `"50%"` reports a string.

```jsx
const opacity = useMotionValue(1);

useMotionValueEvent(opacity, "change", (latestOpacity) => {
  console.log(latestOpacity); // for example: 0.72
});
```

Do not assume a MotionValue will change only once. A drag, spring, or animation can produce many change notifications.

## 5. Build a threshold indicator

Here, the visual square moves with a MotionValue. A small status message changes when the square crosses a threshold. The state update happens only when the side changes, so we avoid needlessly setting the same state for every pixel.

```jsx
import { useState } from "react";
import { motion, useMotionValue, useMotionValueEvent } from "motion/react";

function ThresholdDemo() {
  const x = useMotionValue(0);
  const [farRight, setFarRight] = useState(false);

  useMotionValueEvent(x, "change", (latest) => {
    const next = latest > 150;
    setFarRight((current) => (current === next ? current : next));
  });

  return (
    <section>
      <motion.div drag="x" style={{ x }} className="square" />
      <p>{farRight ? "Past 150 pixels" : "Before 150 pixels"}</p>
    </section>
  );
}
```

In a more complex app, use the same principle for warnings, labels, or triggering a one-time action. If the action has side effects, ensure it cannot accidentally run repeatedly as the value jitters around a boundary.

## 6. Avoid stale values and subscription mistakes

- Call `.get()` inside the event handler when you need the latest value.
- Use the event callback argument; it is already the latest value.
- Put manual subscriptions in an effect and unsubscribe during cleanup.
- Do not call a React state setter for every frame unless the UI truly needs those renders.
- Avoid creating a new MotionValue on every render. `useMotionValue` returns a stable value for the component.
- Do not mutate the DOM from a callback unless you have a clear reason and a safe cleanup plan.

## Exercises — with answers

### Exercise 1: Current value

You have `const scale = useMotionValue(1)`. How do you read its current value in a button click handler?

**Answer:** Call `scale.get()` inside the handler, for example `onClick={() => alert(scale.get())}`.

### Exercise 2: Latest value in a subscription

Complete this hook so the callback receives every new `y` value:

```jsx
useMotionValueEvent(y, "change", (latest) => {
  console.log(latest);
});
```

**Answer:** The code above is complete. `latest` is the new value supplied by the change event.

### Exercise 3: Cleanup

Why should an effect that calls `value.on("change", callback)` return the unsubscribe function?

**Answer:** It removes the listener when the component unmounts or the effect is replaced, preventing callbacks from a no-longer-needed subscription.

## Coding challenge — solved: Drag counter with a useful readout

Create a draggable handle that moves horizontally, displays its rounded position, and labels itself “Near start” when it is within 40 pixels of zero. Keep the motion smooth and do not update React state when the label has not changed.

### Solution

```jsx
import { useState } from "react";
import { motion, useMotionValue, useMotionValueEvent } from "motion/react";

export default function DragReadout() {
  const x = useMotionValue(0);
  const [position, setPosition] = useState(0);
  const [nearStart, setNearStart] = useState(true);

  useMotionValueEvent(x, "change", (latest) => {
    setPosition(Math.round(latest));
    const nextNearStart = Math.abs(latest) < 40;
    setNearStart((current) => current === nextNearStart ? current : nextNearStart);
  });

  return (
    <section>
      <motion.button
        type="button"
        drag="x"
        dragConstraints={{ left: -180, right: 180 }}
        style={{ x, touchAction: "none" }}
        aria-label="Drag horizontally"
      >
        Drag me
      </motion.button>
      <p aria-live="polite">
        {position}px — {nearStart ? "Near start" : "Moved away"}
      </p>
    </section>
  );
}
```

The button is positioned by the MotionValue. React state is used only for the text readout and the threshold label. Add visible focus styling and a keyboard alternative in a real interface so this interaction is not limited to pointer users.

## Chapter checklist

- [ ] I can explain the difference between `.get()` and a change subscription.
- [ ] I can use `useMotionValueEvent` to observe a value.
- [ ] I clean up manual subscriptions created in effects.
- [ ] I keep frame-by-frame visual updates in MotionValues where possible.
- [ ] I can build and explain the solved drag readout.

## References

- [Motion values](https://motion.dev/docs/react-motion-value)
