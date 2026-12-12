# Chapter 053 — Accordion, Tabs, and Modal Patterns

## What you will learn

This chapter applies Motion to three common interface patterns. Motion supplies visual feedback; React state and semantic HTML provide behavior and meaning. Build the interaction first, then add a brief animation.

## 1. Accordion with one open item

An accordion header should be a button. `aria-expanded` reports whether its panel is open, and `aria-controls` connects the button to the panel.

```jsx
import { useState } from "react";
import { AnimatePresence, motion } from "motion/react";

const questions = [
  { id: "start", title: "How do I get started?", answer: "Install the package and create one small Motion component." },
  { id: "reduce", title: "Can I reduce motion?", answer: "Yes. Follow the user's preference and simplify large movement." },
];

export function Accordion() {
  const [openId, setOpenId] = useState(null);

  return (
    <div>
      {questions.map((item) => {
        const open = openId === item.id;
        const panelId = `panel-${item.id}`;
        return (
          <section key={item.id}>
            <h3>
              <button
                type="button"
                aria-expanded={open}
                aria-controls={panelId}
                onClick={() => setOpenId(open ? null : item.id)}
              >
                {item.title}
              </button>
            </h3>
            <AnimatePresence initial={false}>
              {open && (
                <motion.div
                  id={panelId}
                  key={panelId}
                  initial={{ opacity: 0, height: 0 }}
                  animate={{ opacity: 1, height: "auto" }}
                  exit={{ opacity: 0, height: 0 }}
                  transition={{ duration: 0.2 }}
                  style={{ overflow: "hidden" }}
                >
                  <p>{item.answer}</p>
                </motion.div>
              )}
            </AnimatePresence>
          </section>
        );
      })}
    </div>
  );
}
```

The example allows only one open panel. To allow several, store a set of open IDs instead. For reduced motion, omit the height movement or show the panel immediately.

## 2. Tabs: switch content, do not just animate labels

Tabs represent layered content where only one panel is shown at a time. Use the tab roles and connect each tab to its panel. A full tabs pattern also needs keyboard arrow-key navigation; for a production component, use a well-tested accessible tabs primitive rather than implementing only the appearance.

```jsx
function SimpleTabs() {
  const [active, setActive] = useState("overview");
  const tabs = ["overview", "activity"];

  return (
    <section>
      <div role="tablist" aria-label="Project sections">
        {tabs.map((tab) => (
          <button
            key={tab}
            id={`tab-${tab}`}
            role="tab"
            type="button"
            aria-selected={active === tab}
            aria-controls={`panel-${tab}`}
            tabIndex={active === tab ? 0 : -1}
            onClick={() => setActive(tab)}
          >
            {tab}
          </button>
        ))}
      </div>
      <div role="tabpanel" id={`panel-${active}`} aria-labelledby={`tab-${active}`} tabIndex={0}>
        {active === "overview" ? <p>Project summary</p> : <p>Recent project activity</p>}
      </div>
    </section>
  );
}
```

This compact example demonstrates semantics and selection but leaves arrow-key navigation to the reader. For a complete tabs widget, implement the expected arrow, Home, End, and focus behavior, or use an accessible library primitive. Animate a small indicator or panel opacity, but do not animate in a way that hides the active relationship.

## 3. Modal dialogs

A modal needs more than an overlay. It should have an accessible name, move focus into the dialog, keep keyboard focus within it, support Escape where appropriate, and return focus to the opener when closed. A native `<dialog>` opened with `showModal()` provides useful browser behavior; animation can be added around its visual state.

```jsx
import { useRef } from "react";
import { motion } from "motion/react";

function HelpDialog() {
  const dialogRef = useRef(null);

  function openDialog() {
    dialogRef.current?.showModal();
  }

  return (
    <>
      <button type="button" onClick={openDialog}>Open help</button>
      <dialog ref={dialogRef} aria-labelledby="help-title">
        <motion.div initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}>
          <h2 id="help-title">Help</h2>
          <p>Choose a section to learn more.</p>
          <form method="dialog"><button type="submit">Close</button></form>
        </motion.div>
      </dialog>
    </>
  );
}
```

For a full enter/exit animation, control the dialog's open/close lifecycle carefully; closing a native dialog removes it from the top layer immediately. Do not delay restoring focus or leave an invisible dialog intercepting keyboard input just to complete an exit animation.

## 4. Choose a suitable transition

- Accordion: short height and opacity transition; content should remain readable.
- Tabs: small indicator movement or subtle panel fade; keep keyboard focus and selected state synchronized.
- Dialog: restrained scale/opacity; preserve focus management and immediate dismissal.

Use `AnimatePresence` when conditional content needs an exit animation. Use `layout` for a panel that causes surrounding items to reposition. Do not animate every nested element unless the hierarchy benefits from it.

## 5. Reduced motion

Use `useReducedMotion` or a shared configuration. For these patterns, a good reduced-motion experience can display the new state immediately or use a small opacity change. The control, label, and content must remain understandable.

## Exercises — with answers

### Exercise 1: Accordion state

Which attribute tells assistive technology whether an accordion button is open?

**Answer:** `aria-expanded`, kept in sync with React state.

### Exercise 2: Modal responsibilities

Name two dialog responsibilities animation does not provide.

**Answer:** Examples include focus management, accessible naming, focus trapping, Escape behavior, and returning focus to the opener.

### Exercise 3: Tabs keyboard support

Does assigning `role="tab"` alone make a complete keyboard-accessible tabs widget?

**Answer:** No. The expected keyboard focus and arrow-key navigation behavior must also be implemented or supplied by an accessible primitive.

## Coding challenge — solved: Accessible animated FAQ

Build an FAQ accordion with one item open at a time, correct button semantics, and a short height/opacity transition.

### Solution

```jsx
import { useState } from "react";
import { AnimatePresence, motion, useReducedMotion } from "motion/react";

const faq = [
  { id: "install", question: "Where do I install Motion?", answer: "Add the motion package to your React project." },
  { id: "state", question: "Should I animate with React state?", answer: "Use state for interface decisions and MotionValues for continuous visual values." },
];

export default function Faq() {
  const [open, setOpen] = useState(null);
  const reduceMotion = useReducedMotion();

  return (
    <div>
      {faq.map((item) => {
        const isOpen = open === item.id;
        const panelId = `faq-${item.id}`;
        return (
          <section key={item.id}>
            <h3>
              <button type="button" aria-expanded={isOpen} aria-controls={panelId} onClick={() => setOpen(isOpen ? null : item.id)}>
                {item.question}
              </button>
            </h3>
            <AnimatePresence initial={false}>
              {isOpen && (
                <motion.div
                  id={panelId}
                  key={panelId}
                  initial={reduceMotion ? { opacity: 0 } : { opacity: 0, height: 0 }}
                  animate={reduceMotion ? { opacity: 1 } : { opacity: 1, height: "auto" }}
                  exit={reduceMotion ? { opacity: 0 } : { opacity: 0, height: 0 }}
                  transition={{ duration: reduceMotion ? 0.1 : 0.22 }}
                  style={{ overflow: "hidden" }}
                >
                  <p>{item.answer}</p>
                </motion.div>
              )}
            </AnimatePresence>
          </section>
        );
      })}
    </div>
  );
}
```

## Chapter checklist

- [ ] I use buttons and ARIA states for accordion controls.
- [ ] I know tabs require keyboard navigation in addition to roles.
- [ ] I understand that dialog animation does not implement dialog behavior.
- [ ] I use short, reduced-motion-aware transitions.
- [ ] I can build and explain the solved FAQ.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation)
