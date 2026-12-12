# Chapter 025: In-View Gestures

The `whileInView` prop activates a visual target while an element is inside the viewport. It is commonly used for revealing content as someone scrolls down a page. Use it sparingly so important information does not remain hidden or become difficult to find.

## Reveal a section when it enters view

    import { motion } from "motion/react";

    export function FeatureSection() {
      return (
        <motion.section
          initial={{ opacity: 0, y: 18 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true, amount: 0.25 }}
        >
          <h2>Learn at your own pace</h2>
          <p>Return to a lesson whenever you need a refresher.</p>
        </motion.section>
      );
    }

`whileInView` describes the target while visible. `viewport={{ once: true }}` means the element should not replay after it leaves and re-enters. `amount` specifies how much of the element must enter view before it is considered visible. `0.25` means about a quarter of it.

## Set viewport options

Useful viewport settings include:

- `once`: start once, then stop observing for repeated entries.
- `amount`: accept `"some"`, `"all"`, or a fraction between 0 and 1.
- `margin`: adjust the detection area around the viewport.
- `root`: use a scrollable ancestor instead of the browser window.

For example, to wait until most of a card is visible:

    viewport={{ amount: 0.7, once: true }}

To trigger slightly before the element reaches the visible edge, use a positive margin:

    viewport={{ margin: "0px 0px -80px 0px" }}

Margins can be useful for early reveals, but they can also make elements animate when the user does not expect them to. Test at different screen sizes.

## Use variants for related content

    import { motion, stagger } from "motion/react";

    const group = {
      hidden: {},
      visible: { transition: { delayChildren: stagger(0.08) } },
    };
    const card = {
      hidden: { opacity: 0, y: 12 },
      visible: { opacity: 1, y: 0 },
    };

    function FeatureGrid({ features }) {
      return (
        <motion.ul
          variants={group}
          initial="hidden"
          whileInView="visible"
          viewport={{ once: true, amount: 0.2 }}
        >
          {features.map((feature) => (
            <motion.li key={feature.id} variants={card}>
              {feature.title}
            </motion.li>
          ))}
        </motion.ul>
      );
    }

The parent enters view and its children animate using matching variant labels. Keep the stagger brief so a large list does not take a long time to become readable.

## In-view animation versus scroll-linked animation

`whileInView` switches between states when an element enters and leaves view. It is a good fit for a reveal or one-time entrance. A scroll-linked animation changes continuously with scroll progress, for example a progress bar that fills as a page scrolls. That is a separate feature covered in the next scroll chapters.

If your goal is to change React behavior when an element enters view, such as starting a media preview, a `useInView` hook can expose a boolean. Keep side effects and cleanup in React effects rather than inside an animation target.

## Accessibility and content visibility

Do not make core content permanently inaccessible if JavaScript or an observer fails. For a section of important text, use modest entrances and preserve a usable default rendering. Prefer opacity or very short movement to dramatic effects. Consider reduced-motion settings for large or repeated movement.

## Exercise 1: One-time reveal

**Task:** Configure a section to animate the first time it is at least half visible and not replay later.

**Answer:** `viewport={{ once: true, amount: 0.5 }}`.

## Exercise 2: Pick the feature

**Question:** A page progress indicator should track every scroll position, not just enter the screen once. Is `whileInView` enough?

**Answer:** No. Use a scroll-linked value such as `useScroll` and map it to the progress indicator.

## Coding challenge: Reveal a lesson summary

**Task:** Fade and slide a lesson summary into view when 30 percent is visible. Animate it only once.

**Solution:**

    import { motion } from "motion/react";

    export function LessonSummary() {
      return (
        <motion.article
          initial={{ opacity: 0, y: 14 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true, amount: 0.3 }}
        >
          <h2>What you will learn</h2>
          <p>Build one small interface, then refine its motion.</p>
        </motion.article>
      );
    }

Scroll the summary into and out of view to verify it enters only once. Test with keyboard scrolling and a short viewport too.

## Chapter checklist

- [ ] I can trigger a target with `whileInView`.
- [ ] I can use `once`, `amount`, `margin`, and a custom scroll root.
- [ ] I know when to use a continuous scroll-linked animation instead.
- [ ] I preserve readable content and test different viewport sizes.

## References

- [Motion for React: useInView](https://motion.dev/docs/react-use-in-view)
