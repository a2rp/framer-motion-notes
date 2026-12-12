# Chapter 057 — Testing and Debugging Animations

## What you will learn

Animation bugs can come from invalid props, state timing, layout measurement, conflicting CSS, hydration differences, or a visual transition that is simply too subtle. Test the interaction and state change first; test exact pixels and frame timing only when there is a strong reason.

## 1. Test behavior, not animation internals

A component test should verify that the user can activate a control and that the resulting state is correct. Do not make a unit test depend on a specific animation frame duration unless that timing is itself a product requirement.

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, test } from "vitest";
import { FavoriteButton } from "./FavoriteButton";

test("toggles the saved state", async () => {
  const user = userEvent.setup();
  render(<FavoriteButton />);

  const button = screen.getByRole("button", { name: "Save" });
  await user.click(button);

  expect(screen.getByRole("button", { name: "Saved" })).toHaveAttribute("aria-pressed", "true");
});
```

This checks the accessible behavior rather than asserting how many milliseconds the scale animation lasts.

## 2. Check states and semantics

For an animated disclosure, test that clicking updates `aria-expanded` and reveals the content. This remains valuable even if the user prefers reduced motion or the animation is skipped.

```jsx
test("opens the details panel", async () => {
  const user = userEvent.setup();
  render(<DetailsDisclosure />);
  const button = screen.getByRole("button", { name: "Show account details" });

  await user.click(button);

  expect(screen.getByRole("button", { name: "Hide account details" })).toHaveAttribute("aria-expanded", "true");
  expect(screen.getByText(/account is active/i)).toBeInTheDocument();
});
```

Some test environments do not implement browser layout or animation APIs. Keep tests focused on component behavior and use a browser-level test for actual layout, gestures, and visual timing.

## 3. Respect reduced motion in tests

Test that the component still communicates the same state when reduced motion is requested. If your app uses a shared provider or hook, create a test setup that represents each preference.

```jsx
// Conceptual expectation:
// With reduced motion enabled, details still open and aria-expanded becomes true.
// The transition may be absent or simplified; the content remains available.
```

Avoid brittle tests that assert the DOM has exactly one inline transform string. Motion may serialize styles differently across versions and environments.

## 4. Debug common issues systematically

1. Confirm the component is a Motion component and the correct API is imported.
2. Check that the target property is animatable and values use compatible types and units.
3. Confirm React state actually changes and keys are stable.
4. Check whether CSS transitions or utility classes are competing with Motion.
5. For layout animation, check that the component has `layout` and that the layout really changes.
6. For exit animation, verify the child is inside `AnimatePresence` and has a stable key.
7. Inspect browser console warnings and the computed style.
8. Reduce the example to one element and one animated property.

## 5. Use the browser for gesture and visual checks

Test hover, tap, drag, scroll, focus, and page transitions in a real browser. Check keyboard access and touch input separately. A screenshot comparison can catch visual regressions, but it should not replace behavioral assertions.

When a layout animation looks wrong, inspect the element before and after the state change. Check for changing keys, nested scroll containers, transforms on ancestors, and CSS layout shifts that happen outside Motion.

## 6. Keep tests stable

- Prefer role and accessible-name queries over implementation-specific class selectors.
- Disable or simplify animation in a dedicated visual test only if timing makes screenshots nondeterministic; keep at least one test for the actual reduced-motion or default behavior.
- Avoid arbitrary sleeps. Wait for a meaningful state or element condition.
- Reset shared state between tests.
- Keep sample data and animation duration deterministic in tests.

## Exercises — with answers

### Exercise 1: Assertion choice

What is more robust for a favorite button: checking `aria-pressed` after click or checking a computed matrix string for scale?

**Answer:** Checking `aria-pressed`. It verifies user-visible behavior without relying on browser transform serialization.

### Exercise 2: Exit animation

Name two things to check when an exit animation does not run.

**Answer:** Ensure the child is inside `AnimatePresence` and has a stable unique key; also verify it is conditionally removed rather than merely hidden.

### Exercise 3: Gesture testing

Is a DOM-only unit test sufficient to verify real drag behavior and layout measurement?

**Answer:** Usually no. Use browser-level testing for pointer gestures and actual layout.

## Coding challenge — solved: Test an animated disclosure

Write a React Testing Library test that opens a disclosure and verifies expanded state and visible content without asserting the exact animation timing.

### Solution

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, test } from "vitest";
import { DetailsDisclosure } from "./DetailsDisclosure";

test("opens details and exposes the new state", async () => {
  const user = userEvent.setup();
  render(<DetailsDisclosure />);

  const trigger = screen.getByRole("button", { name: "Show account details" });
  expect(trigger).toHaveAttribute("aria-expanded", "false");

  await user.click(trigger);

  expect(screen.getByRole("button", { name: "Hide account details" })).toHaveAttribute("aria-expanded", "true");
  expect(screen.getByText(/account is active/i)).toBeInTheDocument();
});
```

This assumes the component exports `DetailsDisclosure` and uses the accessible labels from the earlier pattern. If your test setup does not include jest-dom matchers, use equivalent attribute and text assertions or add the matcher setup to the project.

## Chapter checklist

- [ ] I test state changes and accessible behavior.
- [ ] I avoid brittle assertions on generated transform strings.
- [ ] I test gestures and layout in a real browser.
- [ ] I can debug imports, values, keys, presence, and CSS conflicts.
- [ ] I can write and explain the solved disclosure test.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation)
