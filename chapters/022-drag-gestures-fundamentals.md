# Chapter 022: Drag Gestures Fundamentals

The `drag` prop lets a user move a motion component with a pointer. It supports two-dimensional movement or a single axis, and can add visual feedback while the user is dragging.

## Make a card draggable

    import { motion } from "motion/react";

    export function DraggableCard() {
      return (
        <motion.article
          drag
          whileDrag={{ scale: 1.04, boxShadow: "0 12px 28px rgb(15 23 42 / 20%)" }}
          style={{ width: 180, padding: 20, background: "white", borderRadius: 12 }}
        >
          Drag this card
        </motion.article>
      );
    }

`drag` enables movement in both x and y directions. `whileDrag` describes a temporary visual state while the pointer is actively dragging. Motion restores the normal animation target when the drag ends.

## Limit the axis

Use `drag="x"` for horizontal movement or `drag="y"` for vertical movement:

    <motion.div drag="x" whileDrag={{ scale: 1.03 }}>
      Move horizontally
    </motion.div>

    <motion.div drag="y">
      Move vertically
    </motion.div>

An axis lock is useful for a slider thumb, a horizontal carousel, or a vertical drawer. If you need to choose the axis based on the first movement, Motion also has direction-lock options covered in the advanced drag lesson.

## Drag is different from native file drag-and-drop

Motion drag moves the element visually using transforms. It is good for movable interface objects such as cards, stickers, and sliders. It is not a complete system for moving files or data between drop zones. For file uploads, use an appropriate file input or a native drop zone workflow.

## Drag and touch input

On touch screens, dragging competes with page scrolling. Set `touch-action` deliberately. For a drag surface that should capture all finger movement, `touchAction: "none"` is a clear starting point, but it disables normal scroll gestures on that surface. Use a dedicated drag handle in a scrollable card when possible, so the rest of the card can still scroll naturally.

    <motion.div drag="x" style={{ touchAction: "pan-y" }}>
      Swipe horizontally; keep vertical page scrolling
    </motion.div>

Test the result on a touch device. Desktop pointer behavior alone does not prove touch behavior is comfortable.

## Make the draggable object understandable

A draggable `div` is not automatically a keyboard-movable object. If dragging is essential, provide buttons or keyboard controls to move it, and communicate the current position. If a drag is only decorative, avoid suggesting that the user must drag it to proceed. For an interactive card, keep its content readable and avoid putting unrelated buttons inside the drag surface unless you test their behavior.

## Exercise 1: Choose an axis

**Question:** Which `drag` value restricts a carousel card to horizontal motion?

**Answer:** `drag="x"`.

## Exercise 2: Add drag feedback

**Task:** Add a slight scale reduction while an item is dragged.

**Answer:** Use `whileDrag={{ scale: 0.97 }}` on the motion element.

## Coding challenge: Build a horizontal draggable tile

**Task:** Create a horizontally draggable tile with a small visual lift while dragging. Allow vertical page scrolling on touch.

**Solution:**

    import { motion } from "motion/react";

    export function DraggableTile() {
      return (
        <motion.div
          drag="x"
          whileDrag={{ scale: 1.04, boxShadow: "0 8px 20px rgb(0 0 0 / 18%)" }}
          style={{
            touchAction: "pan-y",
            width: 180,
            padding: 18,
            borderRadius: 10,
            background: "#eff6ff",
          }}
        >
          Move me left or right
        </motion.div>
      );
    }

In a real carousel, use this with boundaries and visible previous/next controls so users are not required to drag.

## Chapter checklist

- [ ] I can enable two-axis or one-axis dragging.
- [ ] I can add a `whileDrag` state for feedback.
- [ ] I know Motion drag moves interface elements and is not file drop handling.
- [ ] I consider touch scrolling and provide alternatives for essential drag actions.

## References

- [Motion for React drag](https://motion.dev/docs/react-drag)
