# Chapter 032: Scroll Progress and useTransform

`useScroll` provides progress, and `useTransform` maps one Motion value range to another. For example, page progress from `0` to `1` can become opacity from `0` to `1`, horizontal movement from `-40` to `40`, or a color range.

## Map scroll to opacity

    import { motion, useScroll, useTransform } from "motion/react";

    export function FadeOnScroll() {
      const { scrollYProgress } = useScroll();
      const opacity = useTransform(scrollYProgress, [0, 0.5, 1], [0.2, 1, 0.2]);

      return <motion.div style={{ opacity }}>Scroll to fade this panel</motion.div>;
    }

The input range has three points. At the start progress 0, opacity is 0.2. Around the midpoint, it reaches 1. At the end it returns to 0.2. Motion updates the derived value as the scroll Motion value changes.

## Map progress to position

    const x = useTransform(scrollYProgress, [0, 1], [-60, 60]);
    return <motion.div style={{ x }}>Moves across the page</motion.div>;

The element begins 60 pixels left and ends 60 pixels right. For a more natural effect, track a particular section rather than the whole page. Otherwise unrelated page length changes also affect the movement.

## Map to colors or CSS values

    const color = useTransform(scrollYProgress, [0, 1], ["#1d4ed8", "#16a34a"]);
    return <motion.h2 style={{ color }}>Color follows progress</motion.h2>;

Input and output arrays must align by index. The first input maps to the first output, the next to the next, and so on. Use compatible input ranges and output values. You can also map a value into strings such as color or filter values where supported.

## Use a section as the progress source

    import { useRef } from "react";
    import { motion, useScroll, useTransform } from "motion/react";

    export function MovingCaption() {
      const sectionRef = useRef(null);
      const { scrollYProgress } = useScroll({
        target: sectionRef,
        offset: ["start end", "end start"],
      });
      const y = useTransform(scrollYProgress, [0, 1], [30, -30]);

      return (
        <section ref={sectionRef} style={{ minHeight: "120vh" }}>
          <motion.p style={{ y }}>This caption drifts through its section.</motion.p>
        </section>
      );
    }

The section ref determines the observed progress. `y` is a derived motion value; no React state update is required for each scroll event.

## Clamp or allow extrapolation

By default, a transformed value is clamped to the output range. If the scroll progresses beyond your specified input range, the result stays at the closest output endpoint. An option can allow values to continue beyond the range, but this can send an element far off screen. Use extrapolation only when intended and set sensible bounds.

For many interface effects, a two-point mapping is enough. Add extra input points only to define a meaningful middle state, such as fade-in, peak visibility, then fade-out.

## Exercise 1: Map to percent

**Task:** Map scroll progress from 0–1 to a number from 0–100.

**Answer:** `const percent = useTransform(scrollYProgress, [0, 1], [0, 100]);`.

## Exercise 2: Add a midpoint

**Question:** Which input value maps to the middle value in `useTransform(progress, [0, 0.5, 1], [0, 50, 100])`?

**Answer:** Input progress `0.5` maps to output `50`.

## Coding challenge: Build a scroll-reactive heading

**Task:** Track a section through the viewport. Fade the heading in by halfway through and move it up from 24 pixels to zero.

**Solution:**

    import { useRef } from "react";
    import { motion, useScroll, useTransform } from "motion/react";

    export function ScrollHeading() {
      const ref = useRef(null);
      const { scrollYProgress } = useScroll({
        target: ref,
        offset: ["start end", "end start"],
      });
      const opacity = useTransform(scrollYProgress, [0, 0.5], [0, 1]);
      const y = useTransform(scrollYProgress, [0, 0.5], [24, 0]);

      return (
        <section ref={ref} style={{ minHeight: "100vh" }}>
          <motion.h2 style={{ opacity, y }}>A heading that follows scroll progress</motion.h2>
        </section>
      );
    }

The output stays at its final endpoint after the input range ends. Try scrolling slowly to see the interpolation.

## Chapter checklist

- [ ] I can map a Motion value from one range to another.
- [ ] I keep each input range aligned with its corresponding output values.
- [ ] I use section refs when local progress is more meaningful than page progress.
- [ ] I avoid unbounded motion that could carry content off screen.

## References

- [Motion for React: useTransform](https://motion.dev/docs/react-use-transform)
