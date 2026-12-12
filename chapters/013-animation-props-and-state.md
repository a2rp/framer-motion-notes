# Chapter 013: Animation Props and React State

Motion animation props describe visual targets. React props and state decide which targets should be active. Keeping those jobs separate makes an interface easier to reason about: React owns application truth, Motion handles the visual travel between states.

## Map a boolean to a target

    import { useState } from "react";
    import { motion } from "motion/react";

    export function ToggleCard() {
      const [selected, setSelected] = useState(false);

      return (
        <motion.button
          type="button"
          aria-pressed={selected}
          animate={{
            scale: selected ? 1.03 : 1,
            backgroundColor: selected ? "#dbeafe" : "#ffffff",
          }}
          onClick={() => setSelected((value) => !value)}
        >
          {selected ? "Selected" : "Select this card"}
        </motion.button>
      );
    }

Clicking changes React state. React then gives Motion a new target object. Motion transitions the values instead of abruptly switching between them. The `aria-pressed` attribute communicates the toggle state to assistive technology.

## Map a status string to visual states

Several state values can represent more than a simple yes/no toggle. For example:

    const appearance = {
      idle: { opacity: 1, scale: 1 },
      saving: { opacity: 0.65, scale: 0.98 },
      saved: { opacity: 1, scale: 1.03 },
      error: { opacity: 1, x: 0 },
    };

    <motion.button animate={appearance[status]}>
      {status === "saving" ? "Saving…" : "Save"}
    </motion.button>

Here, `status` should be a controlled value such as `"idle"`, `"saving"`, `"saved"`, or `"error"`. In production, define or validate those possible values so an unexpected string does not result in a missing target.

## Use a function when targets depend on a value

A component can receive a target through props:

    function ProgressBar({ progress }) {
      const safeProgress = Math.max(0, Math.min(100, progress));

      return (
        <motion.div
          role="progressbar"
          aria-valuemin={0}
          aria-valuemax={100}
          aria-valuenow={safeProgress}
          initial={{ width: 0 }}
          animate={{ width: `${safeProgress}%` }}
        />
      );
    }

Clamping limits the value between 0 and 100. The progress display and its accessible numeric value now agree. The parent component should still own the actual task progress.

## Do not store every animation frame in React state

React state is appropriate for meaningful changes such as selected, open, saving, or current progress. It is usually not appropriate to update React state every animation frame just to move an element a few pixels. Motion values are designed for frequently changing visual values; later chapters explain them.

## Start and target are not the same thing as app data

`initial={{ opacity: 0 }}` is a visual starting point. It does not mean that your business data is “not visible” or that a network request is pending. If data is loading, represent that in React state and then let the animation illustrate the transition. This distinction prevents visual details from becoming fragile application logic.

## Exercise 1: Choose the owner

**Question:** Where should the truth about whether a checkbox is checked live?

**Answer:** In React state or a controlled form value. Motion may animate a visual response, but should not be the only place that remembers the checked state.

## Exercise 2: Clamp progress

**Task:** If `progress` can accidentally be 140, what value should the visible progress bar show?

**Answer:** Clamp it to 100 using `Math.max(0, Math.min(100, progress))` and expose the same bounded value with `aria-valuenow`.

## Coding challenge: Animate a save button's states

**Task:** Build a button with idle and saving states. When pressed, update the label and dim the button. Use a separate state update to simulate saving completion after one second.

**Solution:**

    import { useEffect, useState } from "react";
    import { motion } from "motion/react";

    export function SaveDraftButton() {
      const [saving, setSaving] = useState(false);

      useEffect(() => {
        if (!saving) return;
        const timer = setTimeout(() => setSaving(false), 1000);
        return () => clearTimeout(timer);
      }, [saving]);

      return (
        <motion.button
          type="button"
          disabled={saving}
          animate={{ opacity: saving ? 0.6 : 1, scale: saving ? 0.98 : 1 }}
          onClick={() => setSaving(true)}
        >
          {saving ? "Saving…" : "Save draft"}
        </motion.button>
      );
    }

This is a UI demonstration; a real save should set the state from the actual request's start, success, or error result. The timer cleanup prevents an old timer from firing after the effect changes or component unmounts.

## Chapter checklist

- [ ] I use React state for application state and Motion for visual transitions.
- [ ] I can map booleans or status values to animation targets.
- [ ] I clamp values when the UI expects a bounded range.
- [ ] I avoid rerendering React on every animation frame unnecessarily.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation)
