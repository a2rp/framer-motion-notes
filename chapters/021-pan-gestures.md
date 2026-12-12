# Chapter 021: Pan Gestures

A pan gesture starts when a pointer presses on an element and moves beyond a small threshold. Motion provides callbacks for the start, movement, and end of a pan. Pan reports pointer movement; it does not automatically move the element itself. If the element should follow the pointer, use the `drag` feature covered in the next chapters.

## Listen for pan events

    import { motion } from "motion/react";

    export function PanSurface() {
      return (
        <motion.div
          onPanStart={(event, info) => console.log("Pan began", info.point)}
          onPan={(event, info) => console.log("Moved by", info.delta)}
          onPanEnd={(event, info) => console.log("Total offset", info.offset)}
          style={{ touchAction: "none", padding: 24, background: "#e0f2fe" }}
        >
          Press here and move the pointer
        </motion.div>
      );
    }

Motion passes the original pointer event and an information object. Common fields include:

- `point`: the current pointer position.
- `delta`: movement since the previous event.
- `offset`: movement since the gesture began.
- `velocity`: current pointer velocity.

The event callbacks let you react to those measurements. For example, you could update a canvas drawing as a pointer moves or inspect how far someone swiped.

## Show the final pan distance

Avoid putting every pointer movement in React state unless the UI needs those values. For a simple summary, store the final offset on pan end:

    import { useState } from "react";
    import { motion } from "motion/react";

    export function PanDistanceDemo() {
      const [distance, setDistance] = useState(0);

      return (
        <section>
          <motion.div
            onPanEnd={(event, info) => setDistance(Math.round(info.offset.x))}
            style={{ touchAction: "none", padding: 24, background: "#fef3c7" }}
          >
            Pan this area
          </motion.div>
          <p>Horizontal distance: {distance}px</p>
        </section>
      );
    }

The measurement is a demonstration. A real feature should state what the gesture does and provide another way to perform an important action.

## Touch scrolling and touch-action

On a touch device, the browser may interpret a finger movement as page scrolling. For pan recognition to work predictably, configure the CSS `touch-action` property on the gesture surface. `touchAction: "none"` reserves touch movement for the gesture but prevents normal scrolling on that surface. That may be correct for a drawing canvas, but can be frustrating on a regular page. Set the narrowest behavior that matches the interaction and test on an actual touch device.

For a horizontal gesture that should coexist with vertical page scrolling, `touchAction: "pan-y"` is often a more suitable starting point: the browser retains vertical scrolling while the application can handle horizontal movement. Confirm the behavior on the target browsers and devices.

## Pan versus drag

Pan is an event stream: it tells you where the pointer moves. Drag attaches the element's position to pointer movement and adds constraints, momentum, and drag-specific animation. Use pan for interpreting a swipe or drawing gesture. Use drag for a card, slider thumb, or movable canvas object.

## Exercise 1: Read an event field

**Question:** Which field gives the total distance from the point where the pan began?

**Answer:** `info.offset`.

## Exercise 2: Select touch behavior

**Question:** A drawing canvas should capture finger movement instead of scrolling. Which `touchAction` is a clear starting point?

**Answer:** `touchAction: "none"`, while remembering it disables native scrolling on that element.

## Coding challenge: Detect a horizontal swipe

**Task:** When a pan ends, report “next” if the pointer moved more than 80 pixels to the left, “previous” if it moved more than 80 pixels right, or “no change” otherwise.

**Solution:**

    import { useState } from "react";
    import { motion } from "motion/react";

    export function SwipeDetector() {
      const [result, setResult] = useState("Swipe the area");

      function handlePanEnd(event, info) {
        if (info.offset.x < -80) setResult("Next");
        else if (info.offset.x > 80) setResult("Previous");
        else setResult("No change");
      }

      return (
        <section>
          <motion.div
            onPanEnd={handlePanEnd}
            style={{ touchAction: "pan-y", padding: 24, border: "1px solid #94a3b8" }}
          >
            Pan left or right
          </motion.div>
          <p aria-live="polite">{result}</p>
        </section>
      );
    }

The thresholds are illustrative. Tune them for the content and test with mouse and touch. A swipeable carousel should also provide visible previous/next buttons.

## Chapter checklist

- [ ] I can distinguish pan callbacks from a drag interaction.
- [ ] I know `point`, `delta`, `offset`, and `velocity` are available in gesture info.
- [ ] I configure `touch-action` so touch gestures behave intentionally.
- [ ] I provide an alternate control for important swipe actions.

## References

- [Motion for React gestures](https://motion.dev/docs/react-gestures)
