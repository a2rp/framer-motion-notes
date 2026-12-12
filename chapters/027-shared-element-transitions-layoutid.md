# Chapter 027: Shared Element Transitions with layoutId

The `layoutId` prop connects elements that represent the same visual item in different parts of the React tree. When one element is removed and another with the same layout ID appears, Motion can animate between their measured positions and sizes. This is useful for active-tab markers, selected cards, and image-to-detail transitions.

## Animate an active tab marker

    import { motion } from "motion/react";
    import { useState } from "react";

    const tabs = ["Overview", "Lessons", "Reviews"];

    export function CourseTabs() {
      const [active, setActive] = useState("Overview");

      return (
        <nav aria-label="Course sections" style={{ display: "flex", gap: 20 }}>
          {tabs.map((tab) => (
            <button
              type="button"
              key={tab}
              aria-current={active === tab ? "page" : undefined}
              onClick={() => setActive(tab)}
              style={{ position: "relative", padding: 12 }}
            >
              {tab}
              {active === tab && (
                <motion.span
                  layoutId="active-tab-marker"
                  style={{ position: "absolute", left: 0, right: 0, bottom: 0, height: 3, background: "#2563eb" }}
                />
              )}
            </button>
          ))}
        </nav>
      );
    }

Only the active tab renders the underline. As the active tab changes, the shared `layoutId` lets Motion animate the underline to the new element's position. The buttons still need to control the content panel and expose the correct selected state in a complete tab implementation.

## Animate a selected card into detail

The same idea can connect an image or card in a grid with a larger detail view. The selected item should keep a consistent identity:

    <motion.img
      layoutId={`cover-${book.id}`}
      src={book.cover}
      alt={book.title}
    />

The detail view can render another image using the same ID:

    <motion.img
      layoutId={`cover-${selectedBook.id}`}
      src={selectedBook.cover}
      alt={selectedBook.title}
    />

When the selected detail appears, the image can expand from the card's location. If the two images use different `layoutId` values, Motion treats them as unrelated and does not create the shared transition.

## Coordinate presence

For a view that mounts and unmounts during selection, wrap conditional content with `AnimatePresence`. That allows exiting content to remain long enough to animate. Shared element transitions can also crossfade when the source and destination have different surrounding layouts or clipping.

Use unique IDs when multiple groups may contain the same kind of item. A broad ID such as `"image"` could accidentally connect unrelated elements. Build IDs from a stable type and item ID, such as `cover-${book.id}`.

## Keep the animation understandable

Shared transitions work best when both elements clearly represent the same object. If unrelated text or controls share an ID, the visual movement can confuse users. For cards that change size, consider using `layout` on surrounding elements so the rest of the interface also responds smoothly.

## Exercise 1: Connect two elements

**Question:** What must be shared by a source and destination element for Motion to recognize a shared transition?

**Answer:** Both must use the same `layoutId` value while representing the same visual item.

## Exercise 2: Make IDs unique

**Task:** A gallery can select many product images. Suggest a stable ID pattern for the shared image.

**Answer:** Use a value such as ``product-image-${product.id}``, which uniquely connects the small and large version of the same product image.

## Coding challenge: Animate a selected product marker

**Task:** Render three product choices. Show a shared animated background behind the selected product.

**Solution:**

    import { useState } from "react";
    import { motion } from "motion/react";

    const products = ["Notebook", "Pencil", "Folder"];

    export function ProductPicker() {
      const [selected, setSelected] = useState("Notebook");

      return (
        <div style={{ display: "flex", gap: 8 }}>
          {products.map((product) => (
            <button
              type="button"
              key={product}
              onClick={() => setSelected(product)}
              style={{ position: "relative", border: 0, padding: "10px 14px", background: "transparent" }}
            >
              {selected === product && (
                <motion.span
                  layoutId="selected-product-background"
                  style={{ position: "absolute", inset: 0, borderRadius: 8, background: "#dbeafe", zIndex: 0 }}
                />
              )}
              <span style={{ position: "relative", zIndex: 1 }}>{product}</span>
            </button>
          ))}
        </div>
      );
    }

The selected background disappears from one button and appears in another with the same ID. In production, ensure the selected state is also exposed semantically, for example with `aria-pressed` on each toggle button.

## Chapter checklist

- [ ] I can describe how `layoutId` connects related elements.
- [ ] I use the same stable ID only for visual representations of the same item.
- [ ] I understand shared transitions do not replace React selection state.
- [ ] I preserve keyboard and accessible selected-state feedback.

## References

- [Motion layout animations](https://motion.dev/docs/react-layout-animations)
