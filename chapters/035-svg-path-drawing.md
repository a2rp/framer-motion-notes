# Chapter 035: SVG Path Drawing

SVG paths can describe lines, curves, and complex outlines. Motion's path values let you reveal a path progressively, creating a drawing effect. The usual values are `pathLength`, `pathOffset`, and `pathSpacing`.

## Draw a checkmark

    import { motion } from "motion/react";

    export function AnimatedCheck() {
      return (
        <svg viewBox="0 0 40 40" role="img" aria-label="Completed">
          <motion.path
            d="M 7 21 L 16 30 L 34 9"
            fill="none"
            stroke="currentColor"
            strokeWidth={3}
            strokeLinecap="round"
            strokeLinejoin="round"
            initial={{ pathLength: 0 }}
            animate={{ pathLength: 1 }}
            transition={{ duration: 0.45, ease: "easeOut" }}
          />
        </svg>
      );
    }

`d` describes the shape: move to one coordinate, draw to another, then draw to a third. `pathLength: 0` hides the stroke; `pathLength: 1` reveals the full path. Rounded line caps and joins make the check feel softer.

## Draw a circle outline

A circle can be used to show a timer or completion ring:

    <motion.circle
      cx={20}
      cy={20}
      r={15}
      fill="none"
      stroke="#2563eb"
      strokeWidth={3}
      initial={{ pathLength: 0 }}
      animate={{ pathLength: 1 }}
      transition={{ duration: 1 }}
    />

If the visible segment starts at the top, rotate the circle or use `pathOffset` to adjust where the drawing begins. For a progress ring, bind `pathLength` to a progress value between 0 and 1.

## Control path offset and spacing

`pathOffset` shifts where the visible path begins. `pathSpacing` controls spacing for dashed or repeated path appearances. They are less common than `pathLength`, so first learn the simple reveal and inspect the result before adding them.

    <motion.path
      d="M 5 20 C 10 5, 30 5, 35 20"
      fill="none"
      stroke="#16a34a"
      strokeWidth={3}
      initial={{ pathLength: 0, pathOffset: 0 }}
      animate={{ pathLength: 0.75, pathOffset: 0.1 }}
    />

This reveals part of a curved path and adjusts the starting point. The final visual depends on the SVG geometry and stroke style.

## Use an SVG path for a progress ring

    import { motion } from "motion/react";

    export function ProgressRing({ progress }) {
      const value = Math.max(0, Math.min(100, progress));

      return (
        <div role="progressbar" aria-label="Upload progress" aria-valuenow={value} aria-valuemin={0} aria-valuemax={100}>
          <svg viewBox="0 0 48 48" width="48" height="48" aria-hidden="true">
            <circle cx={24} cy={24} r={18} fill="none" stroke="#e2e8f0" strokeWidth={4} />
            <motion.circle
              cx={24}
              cy={24}
              r={18}
              fill="none"
              stroke="#2563eb"
              strokeWidth={4}
              strokeLinecap="round"
              transform="rotate(-90 24 24)"
              initial={{ pathLength: 0 }}
              animate={{ pathLength: value / 100 }}
            />
          </svg>
        </div>
      );
    }

The background circle is the track; the motion circle shows progress. Rotating by -90 degrees starts the arc at the top. The ARIA value matches the visible progress.

## Exercise 1: Complete the drawing

**Task:** What target reveals the entire path?

**Answer:** `animate={{ pathLength: 1 }}`.

## Exercise 2: Normalize a percent

**Question:** What `pathLength` value corresponds to 40 percent?

**Answer:** `0.4`, since the value ranges from 0 to 1.

## Coding challenge: Animate a logo stroke

**Task:** Draw a simple wave from start to finish over 0.8 seconds.

**Solution:**

    import { motion } from "motion/react";

    export function WaveMark() {
      return (
        <svg viewBox="0 0 100 40" role="img" aria-label="Wave">
          <motion.path
            d="M 5 20 C 20 0, 30 40, 50 20 S 80 0, 95 20"
            fill="none"
            stroke="#0f766e"
            strokeWidth={4}
            strokeLinecap="round"
            initial={{ pathLength: 0 }}
            animate={{ pathLength: 1 }}
            transition={{ duration: 0.8, ease: "easeInOut" }}
          />
        </svg>
      );
    }

The SVG path uses cubic curves. Motion animates only the visible length of the existing shape.

## Chapter checklist

- [ ] I can animate a path from zero to full `pathLength`.
- [ ] I understand a progress percentage must be converted to 0–1.
- [ ] I can combine a track and a progress stroke in one SVG.
- [ ] I label informative graphics and expose progress values accessibly.

## References

- [Motion for React: SVG animations](https://motion.dev/docs/react-svg-animation)
