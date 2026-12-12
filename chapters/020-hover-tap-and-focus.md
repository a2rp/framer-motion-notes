# Chapter 020: Hover, Tap, and Focus

Hover, tap, and focus are common interface gestures. Use them to give quick feedback that an element is interactive. Keep the response subtle, consistent, and available to different input methods.

## Hover feedback

`whileHover` defines a target while a pointer is over an element:

    import { motion } from "motion/react";

    export function CourseLink() {
      return (
        <motion.a
          href="/courses"
          whileHover={{ x: 3, color: "#1d4ed8" }}
          transition={{ duration: 0.15 }}
        >
          Browse courses
        </motion.a>
      );
    }

The link moves right slightly and changes color while hovered. Since touch screens may not have hover, the link must remain useful without it.

You can respond to hover with callbacks too:

    <motion.div
      onHoverStart={() => setPreviewOpen(true)}
      onHoverEnd={() => setPreviewOpen(false)}
    />

Use a callback for an application change, such as opening a preview. Consider whether the same action should be available through focus or click.

## Tap feedback

`whileTap` applies during a press:

    <motion.button
      type="button"
      whileTap={{ scale: 0.96 }}
      transition={{ type: "spring", stiffness: 400, damping: 22 }}
    >
      Add item
    </motion.button>

A button press often feels clear with a small scale reduction. Do not use motion to imply that an action succeeded before the application confirms success.

## Keyboard focus

`whileFocus` can respond when the element receives focus:

    <motion.input
      type="email"
      aria-label="Email address"
      whileFocus={{ scale: 1.01, borderColor: "#2563eb" }}
      style={{ border: "2px solid #94a3b8" }}
    />

Keep a visible focus indication. A common reliable approach is CSS `:focus-visible` for the outline and Motion for a small supplemental effect:

    <motion.button className="action" whileTap={{ scale: 0.98 }}>
      Save
    </motion.button>

    .action:focus-visible {
      outline: 3px solid #2563eb;
      outline-offset: 3px;
    }

This avoids depending on animation alone to show focus. If you style focus, ensure it contrasts against the page and is not clipped.

## Use variants for consistent gesture states

When a control has several named states, variants can reduce clutter:

    const button = {
      idle: { scale: 1 },
      hover: { scale: 1.04 },
      press: { scale: 0.97 },
    };

    <motion.button
      variants={button}
      initial="idle"
      whileHover="hover"
      whileTap="press"
    >
      Add to library
    </motion.button>

For simple feedback, inline targets are perfectly fine. Use variants when labels make the component easier to understand or share.

## Exercise 1: Add a press response

**Task:** What prop would make an icon button reduce to 90 percent while it is pressed?

**Answer:** `whileTap={{ scale: 0.9 }}`.

## Exercise 2: Keep keyboard focus visible

**Question:** Should a hover effect be the only visual feedback for an interactive link?

**Answer:** No. Provide a visible keyboard focus indicator and a usable behavior for touch input as well.

## Coding challenge: Build an accessible icon button

**Task:** Create an animated close button with a clear accessible name, hover/tap responses, and keyboard focus outline styling.

**Solution:**

    import { motion } from "motion/react";

    export function CloseButton({ onClose }) {
      return (
        <motion.button
          type="button"
          className="close-button"
          aria-label="Close panel"
          whileHover={{ rotate: 4, scale: 1.05 }}
          whileTap={{ scale: 0.92 }}
          onClick={onClose}
        >
          <span aria-hidden="true">×</span>
        </motion.button>
      );
    }

    .close-button:focus-visible {
      outline: 3px solid #2563eb;
      outline-offset: 3px;
    }

The visible multiplication sign is decorative because the button has an accessible name. The actual `onClose` action is still handled by the supplied callback.

## Chapter checklist

- [ ] I can use `whileHover`, `whileTap`, and `whileFocus` appropriately.
- [ ] I keep actions operable without hover.
- [ ] I preserve clear focus-visible styling.
- [ ] I provide meaningful accessible names for icon-only controls.

## References

- [Motion for React gestures](https://motion.dev/docs/react-gestures)
