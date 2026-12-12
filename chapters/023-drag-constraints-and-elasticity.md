# Chapter 023: Drag Constraints and Elasticity

Unrestricted dragging can move an element off screen or out of its useful area. Drag constraints define its permitted movement. Elasticity determines how the element behaves when the pointer tries to pull it beyond those limits.

## Set pixel-based limits

    import { motion } from "motion/react";

    export function LimitedSticker() {
      return (
        <motion.div
          drag
          dragConstraints={{ top: -60, right: 80, bottom: 60, left: -80 }}
          style={{ width: 120, padding: 16, background: "#fef3c7" }}
        >
          Move me a little
        </motion.div>
      );
    }

The pixel values describe how far the element can move from its starting position in each direction. Positive `right` allows movement to the right; negative `left` allows movement to the left.

## Constrain a child to a container

For a responsive or differently sized region, pass a ref to the container:

    import { useRef } from "react";
    import { motion } from "motion/react";

    export function BoundedPlayArea() {
      const boundsRef = useRef(null);

      return (
        <motion.div
          ref={boundsRef}
          style={{
            position: "relative",
            width: "100%",
            maxWidth: 420,
            height: 240,
            overflow: "hidden",
            border: "2px dashed #94a3b8",
          }}
        >
          <motion.div
            drag
            dragConstraints={boundsRef}
            style={{ width: 80, height: 80, background: "#bfdbfe", touchAction: "none" }}
          >
            Drag
          </motion.div>
        </motion.div>
      );
    }

The outer element is the boundary; the inner element is the draggable item. A `relative` positioned container makes it easier to reason about positioned children if you add any. Make sure the container has dimensions and that the ref is attached to the actual boundary element.

## Tune elasticity

`dragElastic` controls how much movement is allowed beyond the constraints before the object springs back. Values range from `0` to `1`:

- `0`: no elastic over-drag.
- `0.2`: a small amount of stretch beyond the boundary.
- `1`: the pointer can pull the object freely beyond the boundary.

    <motion.div
      drag="x"
      dragConstraints={{ left: -120, right: 120 }}
      dragElastic={0.15}
    />

A small value gives a firm boundary with a hint of elasticity. For a panel that should never move beyond its area, use `dragElastic={0}`. For a playful card, a little elasticity can feel natural.

## Constraints and layout changes

The draggable item and its boundary have measured dimensions. If either changes size, the available range may change too. Use a stable, measurable container and check behavior after responsive layout changes. Test with content at the longest expected size; an oversized draggable item can make the perceived boundary confusing.

## Exercise 1: Stop elastic overshoot

**Task:** Set a card to stop precisely at its constraints without elastic over-drag.

**Answer:** Add `dragElastic={0}` to the draggable motion component.

## Exercise 2: Choose a constraint type

**Question:** A board resizes on different screens. Which constraint style can follow its measured bounds?

**Answer:** Attach a React ref to the board and pass that ref as `dragConstraints` to the draggable child.

## Coding challenge: Confine a draggable token

**Task:** Create a token that can move within a 320 by 180 pixel board, with no elastic overshoot.

**Solution:**

    import { useRef } from "react";
    import { motion } from "motion/react";

    export function TokenBoard() {
      const boardRef = useRef(null);

      return (
        <motion.div
          ref={boardRef}
          style={{ width: 320, height: 180, position: "relative", border: "1px solid #64748b" }}
        >
          <motion.div
            drag
            dragConstraints={boardRef}
            dragElastic={0}
            style={{ width: 44, height: 44, borderRadius: "50%", background: "#f97316" }}
          />
        </motion.div>
      );
    }

The ref-based boundary accounts for the board's measured size. Try resizing the board and moving the token to each edge.

## Chapter checklist

- [ ] I can use pixel-based and ref-based drag constraints.
- [ ] I understand elasticity values from 0 to 1.
- [ ] I attach the ref to a measurable, sized container.
- [ ] I test boundaries after responsive size changes.

## References

- [Motion for React drag](https://motion.dev/docs/react-drag)
