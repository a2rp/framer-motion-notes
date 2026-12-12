# Chapter 017: AnimatePresence and Exit Animation

React removes a conditional element as soon as its condition becomes false. If you put an `exit` target on that element, it needs time to animate before its DOM node is removed. `AnimatePresence` makes that possible.

## Wrap conditional children

    import { useState } from "react";
    import { AnimatePresence, motion } from "motion/react";

    export function Notice() {
      const [visible, setVisible] = useState(true);

      return (
        <div>
          <button type="button" onClick={() => setVisible((value) => !value)}>
            Toggle notice
          </button>

          <AnimatePresence>
            {visible && (
              <motion.p
                key="notice"
                initial={{ opacity: 0, y: 8 }}
                animate={{ opacity: 1, y: 0 }}
                exit={{ opacity: 0, y: -8 }}
              >
                The document was saved.
              </motion.p>
            )}
          </AnimatePresence>
        </div>
      );
    }

When `visible` becomes false, Motion sees that the child is leaving and keeps it long enough to animate toward `exit`. The key identifies this child. This example intentionally uses a stable constant key because there is one notice.

## Use stable keys for changing items

In a list, every child that can leave should have a key based on its stable identity:

    <AnimatePresence>
      {messages.map((message) => (
        <motion.li
          key={message.id}
          initial={{ opacity: 0, x: 12 }}
          animate={{ opacity: 1, x: 0 }}
          exit={{ opacity: 0, x: -12 }}
        >
          {message.text}
        </motion.li>
      ))}
    </AnimatePresence>

If you use an array index as the key, React can confuse one message with another after removing or reordering items. A stable database ID or generated item ID is usually better.

## Animate removal of a dialog

    function Dialog({ open, onClose }) {
      return (
        <AnimatePresence>
          {open && (
            <motion.div
              key="dialog-backdrop"
              className="backdrop"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              onClick={onClose}
            >
              <motion.section
                role="dialog"
                aria-modal="true"
                aria-labelledby="dialog-heading"
                initial={{ opacity: 0, scale: 0.96, y: 8 }}
                animate={{ opacity: 1, scale: 1, y: 0 }}
                exit={{ opacity: 0, scale: 0.96, y: 8 }}
                onClick={(event) => event.stopPropagation()}
              >
                <h2 id="dialog-heading">Confirm action</h2>
                <button type="button" onClick={onClose}>Close</button>
              </motion.section>
            </motion.div>
          )}
        </AnimatePresence>
      );
    }

This demonstrates an exiting backdrop and dialog. A production dialog also needs focus management, Escape handling, and a way to return focus to the opener. The `exit` animation alone does not implement complete dialog behavior.

## Initial animation control

`AnimatePresence` can also coordinate entrance behavior. If a page's server-rendered or first visible content should not animate on load, an option such as `initial={false}` on `AnimatePresence` can disable the initial animation for its children while preserving later enter/exit behavior. This is useful in some route or hydration situations; test your chosen behavior in the actual app.

## Frequent mistakes

- Putting `AnimatePresence` somewhere that is itself removed at the same time as its children.
- Forgetting a key on a changing child.
- Writing `exit` but not wrapping the conditional child.
- Changing keys on every render, which makes an element appear to be removed and recreated every time.
- Expecting React state to remain unchanged after an exit; the element is leaving because the state changed.
- Assuming the exit duration should block the user from interacting with the rest of the page.

## Exercise 1: Find the missing wrapper

**Question:** A component has `exit={{ opacity: 0 }}` but disappears instantly after `open` becomes false. What should you check?

**Answer:** Ensure the conditional motion child is a direct child of a still-mounted `AnimatePresence` and that it has a stable `key`.

## Exercise 2: Pick a key

**Question:** A message has a stable `message.id`. Which should be used as its key: `message.id` or its current array index?

**Answer:** Use `message.id`, so React can track the same message when the list changes.

## Coding challenge: Dismiss an alert with an exit

**Task:** Create an alert with a close button. It should enter from the top, then fade and move upward when dismissed.

**Solution:**

    import { useState } from "react";
    import { AnimatePresence, motion } from "motion/react";

    export function AlertBanner() {
      const [show, setShow] = useState(true);

      return (
        <AnimatePresence>
          {show && (
            <motion.aside
              key="alert"
              role="status"
              initial={{ opacity: 0, y: -12 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
            >
              <span>Profile updated.</span>
              <button type="button" onClick={() => setShow(false)} aria-label="Dismiss notice">
                Close
              </button>
            </motion.aside>
          )}
        </AnimatePresence>
      );
    }

The close button changes React state. `AnimatePresence` lets the banner run its exit before it disappears.

## Chapter checklist

- [ ] I know why a removed React element needs presence handling for an exit.
- [ ] I use stable keys on children that may enter or leave.
- [ ] I understand an exit animation does not replace focus or dialog behavior.
- [ ] I keep `AnimatePresence` mounted while its child exits.

## References

- [AnimatePresence](https://motion.dev/docs/react-animate-presence)
