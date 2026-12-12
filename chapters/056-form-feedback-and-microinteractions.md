# Chapter 056 — Form Feedback and Microinteractions

## What you will learn

Forms need clear feedback when a field is focused, invalid, submitting, or complete. Motion can reinforce those states with small transitions, but text, labels, and validation remain the source of meaning.

## 1. Animate focus without removing the focus ring

```jsx
import { motion } from "motion/react";

function EmailField() {
  return (
    <label className="field">
      Email address
      <motion.input
        type="email"
        name="email"
        required
        whileFocus={{ scale: 1.01 }}
      />
    </label>
  );
}
```

```css
.field input:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 2px;
}
```

The scale is a slight visual cue, not a substitute for the visible focus indicator.

## 2. Show validation as text

Use native input constraints where possible. Associate an error message with its field and set `aria-invalid` when invalid.

```jsx
<label htmlFor="email">Email</label>
<input
  id="email"
  type="email"
  aria-invalid={hasError}
  aria-describedby={hasError ? "email-error" : undefined}
/>
{hasError && <p id="email-error">Enter a valid email address.</p>}
```

If you animate the error, use a short opacity or height transition. Do not rely on red color or shaking alone to explain what needs correction.

## 3. Animate validation feedback

```jsx
import { AnimatePresence, motion } from "motion/react";

<AnimatePresence initial={false}>
  {hasError && (
    <motion.p
      id="email-error"
      key="email-error"
      role="alert"
      initial={{ opacity: 0, y: -4 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -4 }}
    >
      Enter a valid email address.
    </motion.p>
  )}
</AnimatePresence>
```

Use `role="alert"` only for important errors that need immediate announcement. A changing helper or non-urgent confirmation may be better as a status message. Avoid repeatedly announcing the same error on every keystroke.

## 4. Submit, loading, and success states

Disable duplicate submission when appropriate, expose the busy state, and keep the button label clear. Animate a small icon or opacity, but keep the text that explains the state.

```jsx
<motion.button type="submit" disabled={status === "saving"} aria-busy={status === "saving"}>
  {status === "saving" ? "Saving…" : status === "saved" ? "Saved" : "Save changes"}
</motion.button>
```

Use `aria-busy` on the relevant region when an area is being updated. Do not remove the only explanation of progress.

## 5. Resetting a success indicator

A success animation can make a state change noticeable, but the saved state should also persist in text or iconography. Avoid a success state that flashes too quickly to perceive.

```jsx
<motion.span
  initial={{ scale: 0.8, opacity: 0 }}
  animate={{ scale: 1, opacity: 1 }}
  role="status"
>
  Saved successfully
</motion.span>
```

## 6. Prevent motion from interrupting form use

Do not move a field while the user is typing. Avoid layout changes that cause the focused control to jump under the pointer. Keep error messages near the field and reserve enough space when possible to avoid content shifts.

## Exercises — with answers

### Exercise 1: Error communication

Is a red border alone enough to explain a validation problem?

**Answer:** No. Provide clear text associated with the field and indicate invalid state with `aria-invalid`.

### Exercise 2: Focus

Should a focus scale effect replace the CSS outline?

**Answer:** No. Keep a visible `:focus-visible` indicator; animation is supplementary.

### Exercise 3: Loading

What should a submit button do while a request is in progress?

**Answer:** Show a clear loading label/state and prevent duplicate submission when appropriate; expose busy status accessibly.

## Coding challenge — solved: Validated signup form

Build a form that validates a required email, focuses the field on error, and shows a saved status after submit. Animate the error and status briefly; use accessible text and state.

### Solution

```jsx
import { useRef, useState } from "react";
import { AnimatePresence, motion } from "motion/react";

export default function SignupForm() {
  const emailRef = useRef(null);
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");
  const [saved, setSaved] = useState(false);

  function handleSubmit(event) {
    event.preventDefault();
    setSaved(false);
    const value = email.trim();

    if (!value || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) {
      setError("Enter a valid email address.");
      emailRef.current?.focus();
      return;
    }

    setError("");
    setSaved(true);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="signup-email">Email address</label>
      <motion.input
        ref={emailRef}
        id="signup-email"
        type="email"
        value={email}
        onChange={(event) => { setEmail(event.target.value); setError(""); setSaved(false); }}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? "signup-error" : undefined}
        whileFocus={{ scale: 1.01 }}
      />
      <AnimatePresence initial={false}>
        {error && (
          <motion.p id="signup-error" key="error" role="alert" initial={{ opacity: 0, y: -4 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0 }}>
            {error}
          </motion.p>
        )}
        {saved && (
          <motion.p key="saved" role="status" initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}>
            Signup complete.
          </motion.p>
        )}
      </AnimatePresence>
      <button type="submit">Sign up</button>
    </form>
  );
}
```

The example uses a basic email check for learning; production validation should also be performed by the server. A real request should have an explicit saving state and handle network failures.

## Chapter checklist

- [ ] I communicate validation with text and semantic attributes.
- [ ] I preserve visible keyboard focus.
- [ ] I expose saving and success states with text.
- [ ] I keep field movement subtle and predictable.
- [ ] I can build and explain the solved signup form.

## References

- [Motion for React gestures](https://motion.dev/docs/react-gestures)
