# Chapter 055 — Cards, Menus, and Tooltip Interactions

## What you will learn

Cards, menus, and tooltips often use small motion to show interactivity. The effect should support the action, while the markup and state still work for keyboard, touch, and assistive technology users.

## 1. A card with hover and tap feedback

```jsx
import { motion } from "motion/react";

function ArticleCard() {
  return (
    <motion.article
      whileHover={{ y: -4 }}
      whileTap={{ scale: 0.99 }}
      transition={{ duration: 0.18, ease: "easeOut" }}
      className="article-card"
    >
      <h2>Motion basics</h2>
      <p>Small movement gives feedback that this card can be opened.</p>
      <a href="/lessons/motion-basics">Read lesson</a>
    </motion.article>
  );
}
```

If the whole card is clickable, prefer a link or button that contains its content and has one clear accessible name. Do not nest a link inside a button or make a static `article` pretend to be a button without adding keyboard semantics.

## 2. A dropdown menu with state

The button should report its expanded state and connect to the menu. A complete menu pattern may need arrow-key navigation, Escape handling, and focus management; use an accessible menu primitive when those behaviors are required.

```jsx
import { useState } from "react";
import { AnimatePresence, motion } from "motion/react";

function ActionsMenu() {
  const [open, setOpen] = useState(false);

  return (
    <div className="menu-wrap">
      <button
        type="button"
        aria-expanded={open}
        aria-controls="actions-menu"
        onClick={() => setOpen((value) => !value)}
      >
        Actions
      </button>
      <AnimatePresence>
        {open && (
          <motion.div
            id="actions-menu"
            key="actions-menu"
            initial={{ opacity: 0, y: -4 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -4 }}
            role="group"
            aria-label="Actions"
          >
            <button type="button" onClick={() => setOpen(false)}>Edit</button>
            <button type="button" onClick={() => setOpen(false)}>Duplicate</button>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
}
```

This uses a labeled group of buttons rather than claiming a full ARIA menu pattern. If you use `role="menu"` and `role="menuitem"`, implement their keyboard interaction expectations. For many small action popovers, normal buttons in a labeled region are simpler and more reliable.

## 3. A tooltip that appears on hover and focus

Tooltips are short descriptions, not containers for interactive controls. They should be available on hover and keyboard focus and should not be the only place where essential instructions appear.

```jsx
import { useState } from "react";
import { AnimatePresence, motion } from "motion/react";

function HelpTip() {
  const [visible, setVisible] = useState(false);

  return (
    <span
      className="tip-wrap"
      onMouseEnter={() => setVisible(true)}
      onMouseLeave={() => setVisible(false)}
      onFocus={() => setVisible(true)}
      onBlur={(event) => {
        if (!event.currentTarget.contains(event.relatedTarget)) setVisible(false);
      }}
    >
      <button type="button" aria-describedby="save-tip">
        <span aria-hidden="true">?</span>
        <span className="sr-only">Help for saving</span>
      </button>
      <AnimatePresence>
        {visible && (
          <motion.span
            id="save-tip"
            role="tooltip"
            className="tooltip"
            initial={{ opacity: 0, y: 4 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: 4 }}
          >
            Saves your current changes.
          </motion.span>
        )}
      </AnimatePresence>
    </span>
  );
}
```

This compact example illustrates states but a production tooltip needs a reliable visibility model, positioning, and dismissal behavior. CSS `:hover` and `:focus-within` or an accessible tooltip primitive may be clearer. Ensure the tooltip stays visible while the pointer moves from the trigger toward the tooltip.

## 4. Use presence for enter and exit

`AnimatePresence` enables an exiting element to animate after React removes it. Give conditional content a stable key and define `exit`.

```jsx
<AnimatePresence>
  {open && (
    <motion.div key="popover" initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}>
      Popover content
    </motion.div>
  )}
</AnimatePresence>
```

Before removing a popup that contains focus, move focus to a sensible target. An exiting visual should not leave hidden interactive elements available to keyboard navigation.

## 5. Keep motion restrained and clear

- Cards: a few pixels of lift or slight scale is usually enough.
- Menus: use a short fade and small offset; keep dismissal immediate.
- Tooltips: use a quick opacity change; do not make users wait for the explanation.
- Touch devices: do not depend on hover to reveal required actions.

## Exercises — with answers

### Exercise 1: Expanded state

Which attribute should an action button update when it opens a menu or popover?

**Answer:** `aria-expanded`, synchronized with the open state.

### Exercise 2: Tooltip content

Should a tooltip contain buttons or other interactive controls?

**Answer:** No. A tooltip is a brief description. Interactive content belongs in a dialog, popover, or menu pattern.

### Exercise 3: Hover-only action

Why is a hover-only action risky?

**Answer:** Touch users may not have hover, and keyboard users need focus-accessible behavior.

## Coding challenge — solved: Accessible animated action popover

Build an action trigger that toggles a small popover, reports expanded state, closes when an action is chosen, and animates its appearance and exit.

### Solution

```jsx
import { useState } from "react";
import { AnimatePresence, motion } from "motion/react";

export default function ActionPopover() {
  const [open, setOpen] = useState(false);

  function choose(action) {
    console.log(`Selected: ${action}`);
    setOpen(false);
  }

  return (
    <div className="popover-root">
      <button
        type="button"
        aria-expanded={open}
        aria-controls="project-actions"
        onClick={() => setOpen((value) => !value)}
      >
        Project actions
      </button>
      <AnimatePresence>
        {open && (
          <motion.div
            id="project-actions"
            key="project-actions"
            role="group"
            aria-label="Project actions"
            initial={{ opacity: 0, y: -5 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -5 }}
            transition={{ duration: 0.14 }}
          >
            <button type="button" onClick={() => choose("edit")}>Edit</button>
            <button type="button" onClick={() => choose("archive")}>Archive</button>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
}
```

This uses regular buttons in a group, so native Tab navigation works. A production popover should also close on Escape and outside interaction, and return focus to the trigger when closing if focus was inside the popover.

## Chapter checklist

- [ ] I use native links and buttons for card actions.
- [ ] I synchronize menu open state with `aria-expanded`.
- [ ] I do not claim menu semantics without implementing their keyboard behavior.
- [ ] I make tooltips available on focus as well as hover.
- [ ] I can build and explain the solved action popover.

## References

- [Motion for React gestures](https://motion.dev/docs/react-gestures)
