# Chapter 054 — Reorderable Lists

## What you will learn

Motion's `Reorder` components help build a list whose items can be dragged into a new order. The React state array is the source of truth; when an item moves, `onReorder` provides the updated order.

For real products, dragging should not be the only way to reorder. Add keyboard-accessible move controls or another accessible alternative.

## 1. Create a vertical reorder group

```jsx
import { useState } from "react";
import { Reorder } from "motion/react";

function ReorderList() {
  const [items, setItems] = useState(["Plan", "Design", "Build"]);

  return (
    <Reorder.Group axis="y" values={items} onReorder={setItems}>
      {items.map((item) => (
        <Reorder.Item key={item} value={item}>
          {item}
        </Reorder.Item>
      ))}
    </Reorder.Group>
  );
}
```

Important details:

- The group receives the current `values` array and its state setter as `onReorder`.
- Each item has a stable React `key` and a `value` that appears in the group array.
- `axis="y"` defines a vertical list; use `"x"` for a horizontal row.

## 2. Use objects with stable IDs

For real data, use stable IDs rather than object position or array index.

```jsx
const [tasks, setTasks] = useState([
  { id: "draft", title: "Draft outline" },
  { id: "review", title: "Review examples" },
]);

<Reorder.Group axis="y" values={tasks} onReorder={setTasks}>
  {tasks.map((task) => (
    <Reorder.Item key={task.id} value={task}>
      {task.title}
    </Reorder.Item>
  ))}
</Reorder.Group>
```

Motion compares values to determine order. Keep the objects stable enough for the library to identify them; if needed, use a simpler array of IDs and render data from a lookup table.

## 3. Make a clear drag handle

By default, the item is draggable. A visible handle tells users where to grab it. If the handle is an interactive control, use drag controls so pressing the handle starts the drag without making every control in the row draggable.

```jsx
import { Reorder, useDragControls } from "motion/react";

function SortableRow({ item }) {
  const controls = useDragControls();

  return (
    <Reorder.Item value={item} dragListener={false} dragControls={controls}>
      <button
        type="button"
        aria-label={`Drag ${item.title} to reorder`}
        onPointerDown={(event) => controls.start(event)}
      >
        ⠿
      </button>
      <span>{item.title}</span>
    </Reorder.Item>
  );
}
```

Test the event behavior with pointer and touch input. Keep the handle's button semantics and accessible name.

## 4. Add keyboard alternatives

Dragging alone is not accessible to every user. Provide Move up and Move down buttons that update the same array. Disable a button when the item is already at that boundary.

```jsx
function moveItem(list, index, offset) {
  const nextIndex = index + offset;
  if (nextIndex < 0 || nextIndex >= list.length) return list;
  const next = [...list];
  [next[index], next[nextIndex]] = [next[nextIndex], next[index]];
  return next;
}
```

Call it from a button:

```jsx
<button disabled={index === 0} onClick={() => setItems((items) => moveItem(items, index, -1))}>
  Move up
</button>
```

Announce meaningful reorder results when needed, but avoid announcing every pointer movement. A concise status message after drop or button activation can help.

## 5. Persisting order

If the order must survive reloads, save the resulting stable IDs to application storage or a server after the user finishes reordering. Debounce or save on drag end rather than sending a network request for every intermediate pointer move.

## Exercises — with answers

### Exercise 1: Axis

Which axis should a top-to-bottom list use?

**Answer:** `axis="y"`.

### Exercise 2: Identity

Why should a list item have a stable key and value?

**Answer:** Stable identity lets React and the reorder group track which logical item moved, even when its position changes.

### Exercise 3: Accessibility

What alternative should accompany drag-to-reorder?

**Answer:** Keyboard-operable controls such as Move up and Move down, with clear status feedback where useful.

## Coding challenge — solved: Reorderable task list

Create a task list with draggable items and keyboard-accessible Move up/Move down buttons. Use stable IDs and display the current order.

### Solution

```jsx
import { useState } from "react";
import { Reorder } from "motion/react";

const initialTasks = [
  { id: "plan", title: "Plan the page" },
  { id: "build", title: "Build the layout" },
  { id: "review", title: "Review the result" },
];

function moveItem(list, index, offset) {
  const nextIndex = index + offset;
  if (nextIndex < 0 || nextIndex >= list.length) return list;
  const next = [...list];
  [next[index], next[nextIndex]] = [next[nextIndex], next[index]];
  return next;
}

export default function TaskOrder() {
  const [tasks, setTasks] = useState(initialTasks);

  return (
    <section>
      <h2>Task order</h2>
      <Reorder.Group axis="y" values={tasks} onReorder={setTasks}>
        {tasks.map((task, index) => (
          <Reorder.Item key={task.id} value={task} className="task-row">
            <span>{task.title}</span>
            <button type="button" disabled={index === 0} onClick={() => setTasks((current) => moveItem(current, index, -1))}>
              Move up
            </button>
            <button type="button" disabled={index === tasks.length - 1} onClick={() => setTasks((current) => moveItem(current, index, 1))}>
              Move down
            </button>
          </Reorder.Item>
        ))}
      </Reorder.Group>
      <p aria-live="polite">Current order: {tasks.map((task) => task.title).join(", ")}</p>
    </section>
  );
}
```

The buttons and drag gestures update the same state list. For a long production list, avoid continuously announcing every intermediate reorder to screen readers; consider announcing only after keyboard movement or drag completion.

## Chapter checklist

- [ ] I can connect `Reorder.Group` to an array and state setter.
- [ ] I use stable item identities.
- [ ] I can create a visible drag handle.
- [ ] I provide keyboard alternatives to dragging.
- [ ] I can build and explain the solved task list.

## References

- [Motion for React: Reorder](https://motion.dev/docs/react-reorder)
