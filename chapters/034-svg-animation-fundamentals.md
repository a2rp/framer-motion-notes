# Chapter 034: SVG Animation Fundamentals

SVG (Scalable Vector Graphics) describes shapes with elements such as circles, rectangles, and paths. Motion provides corresponding motion components such as `motion.circle` and `motion.path`, so their attributes can animate like other visual values.

## Animate a circle

    import { motion } from "motion/react";

    export function BouncingDot() {
      return (
        <svg viewBox="0 0 120 60" role="img" aria-label="A dot moving across a track">
          <motion.circle
            cx={20}
            cy={30}
            r={10}
            fill="#2563eb"
            animate={{ cx: 100 }}
            transition={{ type: "spring", stiffness: 120, damping: 14 }}
          />
        </svg>
      );
    }

The `viewBox` sets the SVG's internal coordinate system. The circle starts at x 20 and animates its center to x 100. Its y-coordinate and radius stay fixed.

## Animate shapes and attributes

You can animate position, size, fill, stroke, opacity, and many other supported SVG attributes:

    <motion.rect
      x={10}
      y={10}
      width={30}
      height={30}
      fill="#f97316"
      animate={{ x: 60, width: 45, fill: "#7c3aed" }}
    />

    <motion.circle
      cx={20}
      cy={20}
      r={8}
      stroke="#111827"
      strokeWidth={2}
      animate={{ r: 12, strokeWidth: 4 }}
    />

React uses camelCase names for many SVG attributes. For example, use `strokeWidth` rather than `stroke-width` in JSX.

## Animate a group

SVG `<g>` groups related shapes. Animate the group to move them together:

    <motion.g animate={{ rotate: 12, x: 10 }}>
      <circle cx={20} cy={20} r={8} fill="#2563eb" />
      <rect x={35} y={12} width={16} height={16} fill="#f97316" />
    </motion.g>

The circle and rectangle move and rotate together. If each shape needs its own behavior, use motion elements on those shapes too.

## SVG sizing and responsive graphics

An SVG's `viewBox` defines the coordinate space, while CSS defines its displayed size. For example, `viewBox="0 0 100 100"` can scale to a 40-pixel icon or a large illustration. Motion works with the SVG's visual attributes across those display sizes. Set a meaningful viewBox and avoid fixed pixel assumptions when the icon must be responsive.

## Give SVG meaning or mark it decorative

If the SVG communicates something, label it with `role="img"` and `aria-label`, or provide an equivalent text alternative. If it only decorates a nearby text label, set `aria-hidden="true"`. Animation itself does not tell a screen reader what the graphic means.

An animated icon inside a button usually should be hidden from the accessibility tree while the button supplies the action's accessible name:

    <button type="button" aria-label="Mark complete">
      <svg aria-hidden="true" viewBox="0 0 24 24">
        <motion.circle cx={12} cy={12} r={8} animate={{ scale: 1.1 }} />
      </svg>
    </button>

## Exercise 1: Convert an attribute name

**Question:** What JSX attribute should you use for an SVG stroke width of 3?

**Answer:** `strokeWidth={3}`.

## Exercise 2: Choose the shape

**Question:** Which SVG element is a good fit for a simple animated dot?

**Answer:** `motion.circle`.

## Coding challenge: Animate a status indicator

**Task:** Create an SVG with a circle that changes from gray to green and grows slightly when marked complete. Expose the status in text too.

**Solution:**

    import { motion } from "motion/react";

    export function StatusIndicator({ complete }) {
      return (
        <div>
          <svg aria-hidden="true" viewBox="0 0 32 32" width="32" height="32">
            <motion.circle
              cx={16}
              cy={16}
              r={8}
              initial={false}
              animate={{ fill: complete ? "#16a34a" : "#94a3b8", scale: complete ? 1.15 : 1 }}
            />
          </svg>
          <span>{complete ? "Complete" : "In progress"}</span>
        </div>
      );
    }

The text communicates state even if the animation is not perceived. `initial={false}` avoids an entrance flash when the component first renders.

## Chapter checklist

- [ ] I understand SVG coordinates and the purpose of `viewBox`.
- [ ] I can animate SVG attributes through `motion.*` elements.
- [ ] I use React's camelCase names for SVG attributes.
- [ ] I provide accessible text or hide decorative SVGs.

## References

- [Motion for React: SVG animations](https://motion.dev/docs/react-svg-animation)
