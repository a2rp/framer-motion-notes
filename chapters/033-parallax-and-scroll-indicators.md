# Chapter 033: Parallax and Scroll Indicators

Parallax creates a sense of depth by moving layers at different speeds while the page scrolls. A scroll indicator shows how much of a page or section has been traversed. Both can use `useScroll` and `useTransform`.

## Create a subtle parallax layer

    import { useRef } from "react";
    import { motion, useScroll, useTransform } from "motion/react";

    export function ParallaxPanel() {
      const ref = useRef(null);
      const { scrollYProgress } = useScroll({
        target: ref,
        offset: ["start end", "end start"],
      });
      const imageY = useTransform(scrollYProgress, [0, 1], ["-8%", "8%"]);

      return (
        <section ref={ref} className="parallax-panel">
          <motion.img
            src="/images/mountains.jpg"
            alt="Mountain landscape"
            style={{ y: imageY, width: "100%", height: "120%", objectFit: "cover" }}
          />
          <div className="parallax-caption">
            <h2>Explore the outdoors</h2>
          </div>
        </section>
      );
    }

    .parallax-panel {
      position: relative;
      height: 60vh;
      overflow: hidden;
    }

    .parallax-panel img {
      position: absolute;
      inset: -10% 0 auto;
    }

    .parallax-caption {
      position: absolute;
      left: 1.5rem;
      bottom: 1.5rem;
      color: white;
    }

The image is taller than the clipped panel so it can move without exposing empty edges. Keep movement modest. Large parallax can feel like content is slipping away from the user and may cause discomfort.

## Build a page-level reading indicator

    import { motion, useScroll } from "motion/react";

    export function ReadingBar() {
      const { scrollYProgress } = useScroll();

      return (
        <motion.div
          aria-hidden="true"
          style={{
            position: "fixed",
            inset: "0 auto auto 0",
            height: 3,
            width: "100%",
            background: "#ea580c",
            scaleX: scrollYProgress,
            transformOrigin: "left",
          }}
        />
      );
    }

This is a decorative indicator, so `aria-hidden` is appropriate. If the reading position is important information, expose it in text or another accessible control as well.

## Use a local section indicator

For a long article, pass a section ref to `useScroll` and map its progress to a compact indicator. A sticky side marker can help readers understand where they are, but it should not cover headings or controls. Use CSS `position: sticky` for the pinned layout and Motion values for the animated part.

## Layer depth carefully

If multiple layers move, use different but small ranges:

    const farLayerY = useTransform(progress, [0, 1], ["-4%", "4%"]);
    const nearLayerY = useTransform(progress, [0, 1], ["-10%", "10%"]);

The near layer moves more than the far layer, creating a depth cue. Keep text on a stable layer so it remains easy to read. Check that decorative layers do not cover interactive content.

## Performance and boundaries

Prefer transforms and opacity for scroll-linked effects. Large blurred layers, huge shadows, or animated dimensions can be expensive. Ensure the animated image has enough overscan to avoid blank edges. Test on lower-powered mobile devices and with browser zoom enabled.

## Exercise 1: Identify the faster layer

**Question:** In a parallax scene, which layer generally moves farther: the foreground or background?

**Answer:** The foreground layer usually moves farther than the background layer to create an impression of depth.

## Exercise 2: Prevent empty edges

**Task:** What visual setup helps a moving background image cover a clipped panel?

**Answer:** Make the image larger/taller than the panel and clip the panel with `overflow: hidden`, leaving enough overscan for the full movement range.

## Coding challenge: Add a gentle progress bar

**Task:** Build a fixed bar at the top of the page that grows as the user scrolls.

**Solution:**

    import { motion, useScroll } from "motion/react";

    export function TopProgressBar() {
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
            background: "#7c3aed",
            scaleX: scrollYProgress,
            transformOrigin: "left center",
            zIndex: 100,
          }}
        />
      );
    }

Check that the bar does not cover a fixed header and does not intercept clicks. The bar's width tracks the whole page's scroll progress.

## Chapter checklist

- [ ] I can create parallax from a target's scroll progress.
- [ ] I leave enough overscan for moving clipped imagery.
- [ ] I use transforms for smooth progress and depth effects.
- [ ] I keep indicators accessible and parallax motion restrained.

## References

- [Motion for React: useScroll](https://motion.dev/docs/react-use-scroll)
