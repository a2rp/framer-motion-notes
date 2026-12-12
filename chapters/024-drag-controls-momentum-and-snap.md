# Chapter 024: Drag Controls, Momentum, and Snap

After a drag ends, Motion can carry the element forward using the pointer's velocity. You can disable that momentum, tune its release physics, make the element return to its origin, or start dragging from a separate handle.

## Control momentum

By default, a released item can continue moving briefly based on its release velocity. This feels natural for a free-moving card. For a precise slider or control, disable it:

    <motion.div drag="x" dragMomentum={false} />

You can customize the inertia and bounce behavior with `dragTransition`:

    <motion.div
      drag="x"
      dragTransition={{ bounceStiffness: 500, bounceDamping: 24 }}
    />

Tune the values in the context of real interactions. If a control moves too far after release, reduce the momentum or provide constraints. If the item is meant to stay exactly under direct manipulation, turn momentum off.

## Snap back to the starting position

`dragSnapToOrigin` animates an element back to where it began after release:

    <motion.div drag dragSnapToOrigin>
      Drag and release to reset
    </motion.div>

This is useful for a temporary interaction or a teaching example. It is not appropriate for moving a task card to a new column, because the application should remember the new destination instead of snapping back. For a slider, use application state to store the selected value and animate the thumb to that value.

## Start dragging from a handle

Sometimes only a small handle should start the drag, while the rest of a card remains selectable or clickable. Use `useDragControls`:

    import { motion, useDragControls } from "motion/react";

    export function MovablePanel() {
      const controls = useDragControls();

      function startDrag(event) {
        controls.start(event);
      }

      return (
        <motion.section drag dragControls={controls} dragListener={false}>
          <div
            onPointerDown={startDrag}
            style={{ cursor: "grab", touchAction: "none", padding: 8 }}
          >
            Move panel
          </div>
          <p>This text can be selected without starting a drag.</p>
        </motion.section>
      );
    }

`dragListener={false}` disables the draggable element's automatic start listener, so only the handle starts it. The handle uses the pointer event to call `controls.start`. `touchAction: "none"` gives touch movement to the drag gesture on that handle.

## Snap a scrubber to the pointer

A progress scrubber may need to begin at the exact point where the user presses the track:

    controls.start(event, { snapToCursor: true });

This makes the drag begin at the cursor position. A complete scrubber also needs to map its position to a value between 0 and 100, store that value, and expose keyboard controls. The chapter's snippet demonstrates only how to start the gesture.

## Observe drag events

The drag callbacks receive pointer information:

    <motion.div
      drag
      onDragStart={() => setDragging(true)}
      onDragEnd={(event, info) => {
        setDragging(false);
        console.log("Released at", info.point, "with velocity", info.velocity);
      }}
    />

Use the end callback to decide whether the object was dropped inside a valid area or to update a small UI status. Avoid performing a network request on every `onDrag` movement.

## Exercise 1: Choose momentum behavior

**Question:** A slider thumb should stay where the user releases it. Should momentum be on or off?

**Answer:** Disable it with `dragMomentum={false}`, then store the selected value in application state.

## Exercise 2: Limit the drag start area

**Question:** Which hook can start dragging from a handle separate from the draggable panel?

**Answer:** `useDragControls`, combined with `dragControls` and a pointer handler on the handle.

## Coding challenge: Build a resettable draggable token

**Task:** Create a draggable token that is restricted to 120 pixels horizontally, does not keep momentum, and returns to its starting point when released.

**Solution:**

    import { motion } from "motion/react";

    export function ResettableToken() {
      return (
        <motion.div
          drag="x"
          dragConstraints={{ left: -120, right: 120 }}
          dragMomentum={false}
          dragSnapToOrigin
          style={{ width: 56, height: 56, borderRadius: "50%", background: "#38bdf8" }}
          aria-label="Draggable token"
        />
      );
    }

This visual demonstration returns the token after release. For a production feature, explain why the token is draggable and offer another way to perform the same action.

## Chapter checklist

- [ ] I can disable or tune drag momentum.
- [ ] I know when snapping to the origin is appropriate.
- [ ] I can initiate a drag from a separate handle with `useDragControls`.
- [ ] I avoid expensive side effects on every pointer movement.

## References

- [Motion for React drag](https://motion.dev/docs/react-drag)
