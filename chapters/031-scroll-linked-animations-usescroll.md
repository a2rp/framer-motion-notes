# Chapter 031: Scroll-Linked Animations with useScroll

Use the `useScroll` hook when a visual value should change continuously with scrolling. It returns motion values for horizontal and vertical scroll position and progress. You can connect those values directly to motion styles or transform them into other ranges.

## Build a page progress bar

    import { motion, useScroll } from "motion/react";

    export function ReadingProgress() {
      const { scrollYProgress } = useScroll();

      return (
        <motion.div
          aria-hidden="true"
          style={{
            position: "fixed",
            top: 0,
            left: 0,
            right: 0,
            height: 4,
            background: "#2563eb",
            scaleX: scrollYProgress,
            transformOrigin: "0% 50%",
          }}
        />
      );
    }

`scrollYProgress` ranges from 0 at the start to 1 at the end of the tracked scroll. `scaleX` converts that progress into the bar's visible width. `transformOrigin` makes it grow from the left edge.

## Know the returned values

- `scrollX` and `scrollY` are scroll positions in pixels.
- `scrollXProgress` and `scrollYProgress` are normalized progress values from 0 to 1.
- `scrollXLength` and `scrollYLength` report the maximum scroll distance of the container.

These are Motion values, not ordinary React state. Reading and composing them does not require a React render on every scroll update.

## Track a particular element

To track how a section moves through the viewport, pass a ref as `target`:

    import { useRef } from "react";
    import { motion, useScroll } from "motion/react";

    export function SectionProgress() {
      const sectionRef = useRef(null);
      const { scrollYProgress } = useScroll({
        target: sectionRef,
        offset: ["start end", "end start"],
      });

      return (
        <section ref={sectionRef}>
          <motion.div style={{ scaleX: scrollYProgress, transformOrigin: "left" }} />
          <h2>This section is being read</h2>
        </section>
      );
    }

The target ref must point to a real rendered DOM element. With the given offsets, progress starts when the section's start meets the viewport's end and completes when the section's end meets the viewport's start.

## Track an element's own scroll container

By default, `useScroll()` tracks the browser viewport. To track a nested scroll area, pass its ref as `container`:

    const containerRef = useRef(null);
    const { scrollYProgress } = useScroll({ container: containerRef });

    return (
      <div ref={containerRef} style={{ height: 240, overflowY: "auto" }}>
        <motion.div style={{ opacity: scrollYProgress }}>Scroll inside</motion.div>
        <div style={{ height: 800 }}>Long content</div>
      </div>
    );

If `target` or `container` is supplied, attach that ref to the actual element. Passing a ref to a component that does not forward it to a DOM node can leave Motion with nothing to measure.

## Understand offsets

An offset describes when points on the target meet points on the container. Names such as `"start"`, `"center"`, and `"end"` are easy to read. For example, `"start end"` means the target's start meets the container's end. Offsets can also use numbers, percentages, pixels, or viewport units. Start with two named intersections before trying custom coordinates.

## Exercise 1: Read a progress value

**Question:** What does `scrollYProgress` equal around the middle of its configured range?

**Answer:** Approximately `0.5`.

## Exercise 2: Choose container or target

**Question:** You want progress for one article as it moves through the page. Which option receives the article ref?

**Answer:** Pass the article ref as `target`. Use `container` for a specific scrollable region whose overall scrolling you want to track.

## Coding challenge: Create a section indicator

**Task:** Track an article with `useScroll` and show a bar that grows from left to right as the article crosses the viewport.

**Solution:**

    import { useRef } from "react";
    import { motion, useScroll } from "motion/react";

    export function ArticleWithProgress() {
      const articleRef = useRef(null);
      const { scrollYProgress } = useScroll({
        target: articleRef,
        offset: ["start end", "end start"],
      });

      return (
        <article ref={articleRef}>
          <motion.div
            aria-hidden="true"
            style={{ height: 3, background: "#16a34a", scaleX: scrollYProgress, transformOrigin: "left" }}
          />
          <h2>Motion notes</h2>
          <p>Read this section while watching its progress bar.</p>
        </article>
      );
    }

The progress bar is decorative; the article remains readable whether or not the user perceives the indicator.

## Chapter checklist

- [ ] I know the difference between raw scroll position and normalized progress.
- [ ] I can track the viewport or a ref-based element/container.
- [ ] I understand the basic meaning of target/container offsets.
- [ ] I attach refs to real DOM elements and use Motion values directly.

## References

- [Motion for React: useScroll](https://motion.dev/docs/react-use-scroll)
