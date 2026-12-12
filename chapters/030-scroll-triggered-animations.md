# Chapter 030: Scroll-Triggered Animations

A scroll-triggered animation starts when an element enters or leaves the viewport. The trigger is an event-like change: outside versus inside view. This differs from a scroll-linked effect, which continuously tracks how far the user has scrolled.

## Reveal a section as it enters

    import { motion } from "motion/react";

    export function CourseFeature() {
      return (
        <motion.section
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true, amount: 0.25 }}
        >
          <h2>Practice with small examples</h2>
          <p>Each lesson includes a task and a worked answer.</p>
        </motion.section>
      );
    }

This is a one-time reveal. If you remove `once`, the in-view target can become active again when the element re-enters the viewport. Decide whether replaying helps or distracts; repeated motion on every scroll can become tiring.

## Use in-view variants

For a group, trigger named variants on the parent:

    const container = {
      offscreen: {},
      onscreen: { transition: { delayChildren: 0.12 } },
    };

    const heading = {
      offscreen: { opacity: 0, y: 12 },
      onscreen: { opacity: 1, y: 0 },
    };

    <motion.section
      variants={container}
      initial="offscreen"
      whileInView="onscreen"
      viewport={{ once: true }}
    >
      <motion.h2 variants={heading}>A section heading</motion.h2>
      <motion.p variants={heading}>A short supporting sentence.</motion.p>
    </motion.section>

The parent visibility triggers matching child variant labels. For several rows, use the `stagger()` helper as in Chapter 015.

## Use a hook when React needs to know

Sometimes entering view should change application behavior, not just animate a motion element. The `useInView` hook returns a boolean based on a ref:

    import { useRef } from "react";
    import { useInView } from "motion/react";

    export function VideoPreview() {
      const videoRef = useRef(null);
      const inView = useInView(videoRef, { once: true, amount: 0.5 });

      return (
        <section ref={videoRef}>
          <p>{inView ? "Preview is visible" : "Scroll to the preview"}</p>
        </section>
      );
    }

The ref points to the element being observed. You can use `inView` to control application behavior such as whether a preview should play. If you start media or a subscription, also stop it when no longer needed and respect user preferences.

## Choose a threshold

`amount` controls how much of the element needs to intersect before it counts as in view. Use `"some"`, `"all"`, or a fraction such as `0.5`. A tall section may never be fully visible on a small screen, so `amount: "all"` can prevent the trigger from firing. Test realistic content lengths and viewport sizes.

The viewport margin changes the observer region. A negative bottom margin can wait until the element is further inside the screen. A positive margin can start slightly early. These are tuning tools, not a substitute for testing.

## Keep the trigger honest

Do not hide essential text until an observer fires if the user still needs it when scripts are slow. Ensure content remains available to keyboard and assistive technology. Use scroll-triggered movement for emphasis, not to gate content or force the user to follow a prescribed scroll speed.

## Exercise 1: Trigger halfway in

**Task:** Configure a section to trigger once half of it is in view.

**Answer:** Use `viewport={{ once: true, amount: 0.5 }}`.

## Exercise 2: Trigger versus linked

**Question:** A card fades in when it enters the screen, then stays visible. Is that scroll-triggered or scroll-linked?

**Answer:** Scroll-triggered. It changes state at the visibility boundary instead of continuously mapping scroll distance to a value.

## Coding challenge: Start a preview only in view

**Task:** Make a message appear when a preview region enters view. Observe at least 40 percent and trigger only once.

**Solution:**

    import { useRef } from "react";
    import { useInView } from "motion/react";

    export function PreviewRegion() {
      const ref = useRef(null);
      const visible = useInView(ref, { once: true, amount: 0.4 });

      return (
        <section ref={ref}>
          <h2>Product preview</h2>
          {visible && <p role="status">Preview is ready.</p>}
        </section>
      );
    }

For video playback, use the same boolean to pause offscreen media and handle play failures. Do not autoplay audio without a user action.

## Chapter checklist

- [ ] I distinguish a scroll trigger from continuous scroll-linked motion.
- [ ] I can choose between `whileInView` and the `useInView` hook.
- [ ] I set a threshold appropriate for element size and screen size.
- [ ] I avoid using motion to delay access to essential content.

## References

- [Motion for React: useInView](https://motion.dev/docs/react-use-in-view)
