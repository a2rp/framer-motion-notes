# Chapter 060 — Capstone Project and Course Review

## Project goal

Build a small learning dashboard that combines the ideas from this course: reusable transitions, variants, hover and tap feedback, a disclosure panel, state-driven content, reduced-motion handling, and accessible controls.

The project is intentionally small enough to understand. Start with the working behavior, add motion, then review accessibility and performance.

## 1. Plan the dashboard

The page will include:

- a page heading and short introduction;
- three lesson cards;
- a button to mark a lesson complete;
- a filter that shows all or incomplete lessons;
- a detail disclosure;
- a shared entrance pattern and small interaction feedback.

Suggested file structure:

```text
src/
  App.jsx
  styles.css
```

Install Motion in a React project and import its APIs from `motion/react`.

## 2. Define variants and sample data

Variants keep the list entrance consistent. The parent controls the sequence; each child uses the `item` variant.

```jsx
import { useState } from "react";
import {
  AnimatePresence,
  motion,
  MotionConfig,
  useReducedMotion,
} from "motion/react";

const lessons = [
  { id: "basics", title: "Motion foundations", description: "Build your first animated component." },
  { id: "gestures", title: "Gestures and feedback", description: "Respond to hover, tap, drag, and focus." },
  { id: "layout", title: "Layout transitions", description: "Help users follow changing layouts." },
];

const listVariants = {
  hidden: {},
  visible: { transition: { staggerChildren: 0.08 } },
};

const cardVariants = {
  hidden: { opacity: 0, y: 12 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.24, ease: "easeOut" } },
  exit: { opacity: 0, y: -6, transition: { duration: 0.14 } },
};
```

## 3. Build the interactive page

```jsx
export default function App() {
  const [completed, setCompleted] = useState([]);
  const [filter, setFilter] = useState("all");
  const [detailsOpen, setDetailsOpen] = useState(false);
  const reduceMotion = useReducedMotion();

  const visibleLessons = lessons.filter((lesson) =>
    filter === "incomplete" ? !completed.includes(lesson.id) : true
  );

  function toggleComplete(id) {
    setCompleted((current) =>
      current.includes(id)
        ? current.filter((item) => item !== id)
        : [...current, id]
    );
  }

  return (
    <MotionConfig transition={{ duration: 0.2, ease: "easeOut" }} reducedMotion="user">
      <main className="dashboard">
        <header className="page-header">
          <p className="eyebrow">Learning path</p>
          <h1>Motion Lab</h1>
          <p>Practice one useful animation pattern at a time.</p>
        </header>

        <section aria-labelledby="lessons-heading">
          <div className="section-heading">
            <h2 id="lessons-heading">Lessons</h2>
            <label>
              Show
              <select value={filter} onChange={(event) => setFilter(event.target.value)}>
                <option value="all">All lessons</option>
                <option value="incomplete">Not completed</option>
              </select>
            </label>
          </div>

          <motion.ul
            className="lesson-list"
            variants={listVariants}
            initial={reduceMotion ? false : "hidden"}
            animate="visible"
          >
            <AnimatePresence initial={false}>
              {visibleLessons.map((lesson) => {
                const isComplete = completed.includes(lesson.id);
                return (
                  <motion.li
                    key={lesson.id}
                    variants={cardVariants}
                    exit="exit"
                    whileHover={reduceMotion ? undefined : { y: -3 }}
                    className="lesson-card"
                  >
                    <div>
                      <h3>{lesson.title}</h3>
                      <p>{lesson.description}</p>
                    </div>
                    <motion.button
                      type="button"
                      aria-pressed={isComplete}
                      onClick={() => toggleComplete(lesson.id)}
                      whileTap={reduceMotion ? undefined : { scale: 0.97 }}
                    >
                      {isComplete ? "Completed" : "Mark complete"}
                    </motion.button>
                  </motion.li>
                );
              })}
            </AnimatePresence>
          </motion.ul>
          {visibleLessons.length === 0 && <p>No lessons match this filter.</p>}
        </section>

        <section className="details-section">
          <button
            type="button"
            aria-expanded={detailsOpen}
            aria-controls="study-tip"
            onClick={() => setDetailsOpen((open) => !open)}
          >
            {detailsOpen ? "Hide study tip" : "Show study tip"}
          </button>
          <AnimatePresence initial={false}>
            {detailsOpen && (
              <motion.div
                id="study-tip"
                key="study-tip"
                initial={reduceMotion ? { opacity: 0 } : { opacity: 0, height: 0 }}
                animate={reduceMotion ? { opacity: 1 } : { opacity: 1, height: "auto" }}
                exit={reduceMotion ? { opacity: 0 } : { opacity: 0, height: 0 }}
                style={{ overflow: "hidden" }}
              >
                <p>Change one value at a time, test the interaction, then keep the motion that makes the state clearer.</p>
              </motion.div>
            )}
          </AnimatePresence>
        </section>
      </main>
    </MotionConfig>
  );
}
```

`AnimatePresence` is inside the list so it can detect removed cards. The completion filter removes cards from the rendered list; completed data remains in state, so changing the filter back restores them with the same completion state.

## 4. Add readable styling

```css
* { box-sizing: border-box; }
body { margin: 0; background: #f3f6fb; color: #172033; font-family: system-ui, sans-serif; }
.dashboard { width: min(54rem, calc(100% - 2rem)); margin: 3rem auto; }
.page-header { margin-bottom: 2rem; }
.eyebrow { color: #2563eb; font-weight: 700; text-transform: uppercase; letter-spacing: .08em; }
.section-heading, .lesson-card { display: flex; justify-content: space-between; align-items: center; gap: 1rem; }
.lesson-list { display: grid; gap: 1rem; padding: 0; list-style: none; }
.lesson-card { padding: 1.25rem; border: 1px solid #dbe3ef; border-radius: 1rem; background: white; box-shadow: 0 8px 24px #1720330d; }
.lesson-card h3, .lesson-card p { margin: 0 0 .5rem; }
button, select { min-height: 2.75rem; padding: .5rem .8rem; border: 1px solid #9aaac0; border-radius: .5rem; background: white; color: inherit; font: inherit; }
button { cursor: pointer; }
button:focus-visible, select:focus-visible { outline: 3px solid #2563eb; outline-offset: 2px; }
.details-section { margin-top: 2rem; }
@media (max-width: 38rem) { .section-heading, .lesson-card { align-items: flex-start; flex-direction: column; } }
```

The layout changes with CSS at a narrow width, while Motion handles interaction and state changes. This avoids using animation for responsive layout that CSS can express directly.

## 5. Test and improve the project

Before calling it complete:

1. Mark a lesson complete and confirm `aria-pressed` changes.
2. Filter incomplete lessons and confirm completed cards disappear.
3. Change the filter back and confirm state is preserved.
4. Open and close the study tip with mouse and keyboard.
5. Enable reduced motion and verify content remains available.
6. Test a narrow viewport and keyboard focus visibility.
7. Check for console warnings and test rapid repeated clicks.

## Exercises — with answers

### Exercise 1: State source

Why is completion stored by lesson ID rather than by the card's array position?

**Answer:** The order and visible subset can change. A stable ID continues to identify the same lesson after filtering or reordering.

### Exercise 2: Presence

Why is the conditional card list wrapped by `AnimatePresence`?

**Answer:** It lets removed cards finish their `exit` animation before they leave the DOM.

### Exercise 3: Reduced motion

What should still work when reduced motion is active?

**Answer:** Filtering, completion toggles, disclosure controls, readable content, and all keyboard interactions. Only the movement should be simplified.

## Coding challenge — solved: Add progress summary

Extend the dashboard with a textual progress summary that reports completed lessons. Keep it correct when the list is filtered.

### Solution

```jsx
const completedCount = completed.length;
const totalCount = lessons.length;

<p role="status" aria-live="polite">
  {completedCount} of {totalCount} lessons completed.
</p>
```

Place the summary near the section heading. It uses the original `lessons` array for the total, not `visibleLessons`, so filtering does not change what “total” means. If the summary updates very frequently in a larger app, choose announcement behavior carefully to avoid excessive live-region speech.

## Course review

You have practiced declarative animation, MotionValues, transitions, gestures, layout, scroll, SVG, sequences, reusable components, Next.js boundaries, testing, accessibility, and performance. For a new project:

1. Build the state and semantic HTML first.
2. Choose one animation that clarifies the interaction.
3. Add reduced-motion behavior.
4. Test keyboard, pointer, touch, and responsive layouts.
5. Measure performance and remove motion that does not help.

## Final checklist

- [ ] I can build a Motion component with a clear purpose.
- [ ] I can choose between React state, variants, and MotionValues.
- [ ] I can animate enter, exit, gestures, layout, and scroll.
- [ ] I can build reusable accessible patterns.
- [ ] I can test behavior and debug common issues.
- [ ] I can review the interface for reduced motion and performance.

## References

- [Motion for React documentation](https://motion.dev/docs/react)
