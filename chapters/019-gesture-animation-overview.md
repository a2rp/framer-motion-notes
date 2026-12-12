# Chapter 019: Gesture Animation Overview

A gesture is an interaction recognized from pointer, keyboard, or viewport behavior. Motion provides gesture props so an element can react visually while a user hovers, presses, focuses, pans, drags, or scrolls it into view. Gesture animation should reinforce the control's behavior, not replace it.

## A simple hover and press response

    import { motion } from "motion/react";

    export function ActionButton() {
      return (
        <motion.button
          type="button"
          whileHover={{ y: -2 }}
          whileTap={{ scale: 0.97 }}
        >
          Continue
        </motion.button>
      );
    }

`whileHover` applies while the pointer is hovering. `whileTap` applies while the user presses. The element remains a real button and continues to work with keyboard input.

## Gesture props and event callbacks

Many gesture props have matching event callbacks. A visual target can be combined with a callback that updates the app:

    <motion.button
      whileHover={{ scale: 1.04 }}
      onHoverStart={() => console.log("Pointer entered")}
      onHoverEnd={() => console.log("Pointer left")}
    >
      Details
    </motion.button>

Use callbacks for application behavior such as starting a preview, and animation targets for visual feedback. Avoid using hover alone for essential actions because touch users may not have a hover pointer.

## Focus is a gesture too

Keyboard users need clear focus feedback. You can add a Motion target for focus:

    <motion.button
      whileFocus={{ outlineColor: "#2563eb", scale: 1.02 }}
      style={{ outline: "2px solid transparent", outlineOffset: 3 }}
    >
      Open settings
    </motion.button>

Do not remove the browser's focus outline without providing an equally visible replacement. A focus style must remain visible against the surrounding background.

## Viewport and drag interactions

`whileInView` can animate a component when it enters the viewport. `drag` makes an element track a pointer. These are useful but have more layout and accessibility considerations than a simple button hover; the dedicated chapters explain them carefully. A drag handle should provide an alternate keyboard or button-based way to perform the same operation when the action is essential.

## Think about each input type

- **Mouse or trackpad:** hover and press feedback can be useful.
- **Touch:** there may be no hover state; tap should provide feedback.
- **Keyboard:** focus must be obvious, and actions must be reachable with keys.
- **Assistive technology:** semantic elements, labels, and state attributes still matter.
- **Reduced-motion preference:** avoid unnecessary movement and offer a calmer experience.

Motion's gesture recognition helps unify interactions, but it does not automatically make an interaction accessible. A clickable `div` is still a poor substitute for a button, even if it animates beautifully.

## Avoid competing gesture targets

Nested elements can both respond to a gesture. For instance, a clickable card containing a button may cause both to respond when the user presses the inner button. Structure interaction intentionally, stop propagation only when necessary, and test the real click behavior. A card can be a link with non-interactive text content, while a separate button handles an independent action.

## Exercise 1: Match a gesture

**Question:** Which prop provides a temporary target while a button is pressed?

**Answer:** `whileTap`.

## Exercise 2: Make focus visible

**Question:** Why should you not remove focus styles just because a button has a hover animation?

**Answer:** Keyboard users do not hover with a pointer. They need a visible focus state to know which control is active.

## Coding challenge: Build a responsive action control

**Task:** Create a button with hover, press, and keyboard-focus feedback. Keep it semantic and include a focus outline.

**Solution:**

    import { motion } from "motion/react";

    export function JoinButton() {
      return (
        <motion.button
          type="button"
          whileHover={{ scale: 1.03 }}
          whileTap={{ scale: 0.97 }}
          whileFocus={{ outlineColor: "#1d4ed8" }}
          style={{ outline: "3px solid transparent", outlineOffset: 3 }}
        >
          Join course
        </motion.button>
      );
    }

Test with a mouse, touch device, and keyboard Tab key. The button should remain understandable and operable in all three cases.

## Chapter checklist

- [ ] I know the difference between a gesture animation target and a callback.
- [ ] I provide feedback for keyboard focus as well as pointer interaction.
- [ ] I do not make hover the only way to discover an essential action.
- [ ] I test nested controls and reduced-motion behavior.

## References

- [Motion for React gestures](https://motion.dev/docs/react-gestures)
