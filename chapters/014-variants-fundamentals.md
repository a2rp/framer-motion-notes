# Chapter 014: Variants Fundamentals

Variants are named animation targets. Instead of repeating an object of values on several elements, define states such as `hidden`, `visible`, or `active`, then refer to the state by name. Variants help keep related animations organized.

## Define and apply variants

    import { motion } from "motion/react";

    const cardVariants = {
      hidden: { opacity: 0, y: 16 },
      visible: { opacity: 1, y: 0 },
    };

    export function LessonCard() {
      return (
        <motion.article
          variants={cardVariants}
          initial="hidden"
          animate="visible"
        >
          <h2>First lesson</h2>
          <p>Learn how animation states work.</p>
        </motion.article>
      );
    }

The variant keys are labels. `initial="hidden"` selects the hidden target, and `animate="visible"` selects the visible one. The values inside each variant use the same animation target format as the `animate` prop.

## Reuse the same states

Pass one variants object to several components to keep behavior consistent:

    const fadeVariants = {
      hidden: { opacity: 0 },
      visible: { opacity: 1 },
    };

    <motion.h2 variants={fadeVariants} initial="hidden" animate="visible">
      Library
    </motion.h2>
    <motion.p variants={fadeVariants} initial="hidden" animate="visible">
      Browse saved items.
    </motion.p>

If different elements need different targets, define separate variant objects or use the `custom` mechanism introduced later. Avoid making one giant variants object with unrelated UI states.

## Parent variants can flow to children

When a parent motion component uses a variant label, children that define matching variants can respond to that same label:

    const container = {
      hidden: { opacity: 0 },
      visible: { opacity: 1 },
    };

    const item = {
      hidden: { y: 12, opacity: 0 },
      visible: { y: 0, opacity: 1 },
    };

    function LessonList() {
      return (
        <motion.ul variants={container} initial="hidden" animate="visible">
          <motion.li variants={item}>Install the package</motion.li>
          <motion.li variants={item}>Create a motion element</motion.li>
        </motion.ul>
      );
    }

The parent starts at `hidden`, and the matching child variants inherit that label. This is useful for coordinating a group. The next chapter adds deliberate ordering and stagger timing.

## Variants with interactions

Variant labels can also be used for interaction targets:

    const buttonStates = {
      idle: { scale: 1 },
      hover: { scale: 1.05 },
      press: { scale: 0.97 },
    };

    <motion.button
      variants={buttonStates}
      initial="idle"
      whileHover="hover"
      whileTap="press"
    >
      Continue
    </motion.button>

This names each state once and makes the JSX easy to scan. Use labels that communicate the purpose of the state.

## Exercise 1: Find the active variant

**Question:** In `<motion.div variants={states} initial="closed" animate="open" />`, which two variant keys must exist?

**Answer:** `states` must have `closed` and `open` keys.

## Exercise 2: Reuse a target

**Task:** Define `hidden` and `visible` variants for an element that moves upward 10 pixels while fading in.

**Answer:**

    const variants = {
      hidden: { opacity: 0, y: 10 },
      visible: { opacity: 1, y: 0 },
    };

## Coding challenge: Animate a card and its description

**Task:** Create a parent card and child paragraph that both start hidden and become visible using matching variant names.

**Solution:**

    import { motion } from "motion/react";

    const card = {
      hidden: { opacity: 0, y: 12 },
      visible: { opacity: 1, y: 0 },
    };

    const description = {
      hidden: { opacity: 0 },
      visible: { opacity: 1 },
    };

    export function CourseSummary() {
      return (
        <motion.article variants={card} initial="hidden" animate="visible">
          <h2>Motion basics</h2>
          <motion.p variants={description}>
            Animate elements between meaningful states.
          </motion.p>
        </motion.article>
      );
    }

The child receives the active variant label from the parent because its own `variants` object defines the matching labels.

## Chapter checklist

- [ ] I can create named variant states and select them by label.
- [ ] I can reuse variants across elements with the same behavior.
- [ ] I understand matching parent and child variant labels.
- [ ] I name states by their purpose rather than by arbitrary numbers.

## References

- [Motion for React: Animation](https://motion.dev/docs/react-animation#variants)
