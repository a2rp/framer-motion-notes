# Chapter 028: LayoutGroup Coordination

Components can change each other's layout even when they do not re-render at the same time. `LayoutGroup` coordinates layout measurements for related motion components. It can also give shared `layoutId` values a local namespace so separate groups do not accidentally animate together.

## Why sibling components may need a group

Imagine two independent accordion cards. Each card owns its own open state. When one opens, the other card moves down. The opened card knows it changed, but the second card may not re-render, so it might not notice that its layout position moved.

Wrap the related items in `LayoutGroup`:

    import { LayoutGroup, motion } from "motion/react";
    import { useState } from "react";

    function AccordionItem({ title, children }) {
      const [open, setOpen] = useState(false);

      return (
        <motion.section layout className="accordion-item">
          <button type="button" onClick={() => setOpen((value) => !value)}>
            {title}
          </button>
          {open && <motion.div layout>{children}</motion.div>}
        </motion.section>
      );
    }

    export function HelpAccordion() {
      return (
        <LayoutGroup>
          <AccordionItem title="How do I sign in?">Use your email and password.</AccordionItem>
          <AccordionItem title="Can I change my name?">Yes, update it in profile settings.</AccordionItem>
        </LayoutGroup>
      );
    }

When one item opens, the group can coordinate the layout animation of its siblings that move. The state remains local to each accordion item.

## Namespace shared IDs

`layoutId` values are shared within the page. If you render several independent tab rows and every row uses `layoutId="underline"`, the active marker might connect across rows. Give each group a unique `id`:

    <LayoutGroup id="account-tabs">
      <TabRow />
    </LayoutGroup>

    <LayoutGroup id="help-tabs">
      <TabRow />
    </LayoutGroup>

Inside each group, both rows can use the same local `layoutId="underline"` without linking their markers to each other. Choose IDs that remain stable for the mounted group.

## Use a group only where coordination helps

Not every motion component needs to be inside one global group. Group elements that affect each other's layout or should share a namespace. Keeping the scope small makes it easier to understand why a particular element animates.

If an accordion's items are all rendered from one parent that re-renders whenever its state changes, they may already detect the layout update. `LayoutGroup` is especially useful when independently rendered components influence one another.

## LayoutGroup and AnimatePresence

When elements both exit and change surrounding layout, wrapping the related pieces in a layout group can help them coordinate. Pair this with stable keys and appropriate presence mode. Do not add groups as a guess for every layout issue; first confirm which elements should be measured together.

## Exercise 1: Coordinate independent cards

**Question:** Several self-contained accordions push one another as they open. What wrapper can coordinate their layout animations?

**Answer:** Wrap them in `LayoutGroup` and give the changing items `layout` props.

## Exercise 2: Prevent unrelated underlines from linking

**Task:** Two separate navigation bars both animate a child with `layoutId="underline"`. How can you scope the IDs?

**Answer:** Put each navigation bar in a separate `LayoutGroup` with a unique `id`, such as `"primary-nav"` and `"settings-nav"`.

## Coding challenge: Build independent tab groups

**Task:** Create a reusable tab row whose active marker uses `layoutId="marker"`, then render it twice without linking markers across rows.

**Solution:**

    import { LayoutGroup, motion } from "motion/react";
    import { useState } from "react";

    function TabRow({ tabs }) {
      const [active, setActive] = useState(tabs[0]);

      return (
        <div style={{ display: "flex", gap: 12 }}>
          {tabs.map((tab) => (
            <button key={tab} type="button" onClick={() => setActive(tab)} style={{ position: "relative" }}>
              {active === tab && <motion.span layoutId="marker" className="marker" />}
              <span style={{ position: "relative" }}>{tab}</span>
            </button>
          ))}
        </div>
      );
    }

    export function TwoNavigationRows() {
      return (
        <>
          <LayoutGroup id="main-navigation">
            <TabRow tabs={["Home", "Library"]} />
          </LayoutGroup>
          <LayoutGroup id="account-navigation">
            <TabRow tabs={["Profile", "Security"]} />
          </LayoutGroup>
        </>
      );
    }

Each row scopes its marker with a different group ID. Add CSS for `.marker` to position the active background or underline inside each button.

## Chapter checklist

- [ ] I know when independent components need layout coordination.
- [ ] I can use `LayoutGroup` around related layout animations.
- [ ] I namespace repeated `layoutId` values with unique group IDs.
- [ ] I keep groups scoped to elements that actually interact visually.

## References

- [Motion layout animations](https://motion.dev/docs/react-layout-animations)
