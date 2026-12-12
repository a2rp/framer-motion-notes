# Chapter 051 — Next.js and React Server Components

## What you will learn

Next.js App Router uses Server Components by default. Motion can be used in a Server Component for declarative animation with the `motion/react-client` entry point. Interactive features that use React state, event handlers, or Motion hooks belong in a Client Component.

The goal is to keep data loading on the server and move only the interaction boundary to the client when needed.

## 1. Declarative animation in a Server Component

```tsx
// app/components/AnimatedHeading.tsx
import * as motion from "motion/react-client";

export function AnimatedHeading() {
  return (
    <motion.h1
      initial={{ opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.3, ease: "easeOut" }}
    >
      Welcome to the dashboard
    </motion.h1>
  );
}
```

This component has no event handler or hook, so it can remain a Server Component. The special entry point is designed for rendering Motion components in React Server Component environments and can reduce client JavaScript for this kind of use.

## 2. Make an interactive component a Client Component

Add `"use client"` at the top of a module when it uses state, browser events, or client-only Motion hooks.

```tsx
"use client";

import { useState } from "react";
import { motion } from "motion/react";

export function FavoriteButton() {
  const [favorite, setFavorite] = useState(false);

  return (
    <motion.button
      type="button"
      aria-pressed={favorite}
      onClick={() => setFavorite((value) => !value)}
      whileTap={{ scale: 0.92 }}
    >
      {favorite ? "Saved" : "Save"}
    </motion.button>
  );
}
```

`"use client"` defines a client module boundary. It does not mean every component below it must independently repeat the directive. Keep the client boundary as small as practical.

## 3. Keep data fetching on the server

Fetch data in a Server Component, then pass serializable data to a Client Component for interaction.

```tsx
// app/products/page.tsx — Server Component
import { ProductCarousel } from "./ProductCarousel";

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <main>
      <h1>Products</h1>
      <ProductCarousel products={products} />
    </main>
  );
}
```

```tsx
// app/products/ProductCarousel.tsx — Client Component
"use client";

import { motion } from "motion/react";

type Product = { id: string; name: string };

export function ProductCarousel({ products }: { products: Product[] }) {
  return (
    <div className="product-list">
      {products.map((product) => (
        <motion.article key={product.id} whileHover={{ y: -4 }}>
          <h2>{product.name}</h2>
        </motion.article>
      ))}
    </div>
  );
}
```

`getProducts` is a placeholder for your server-side data function. Pass plain serializable product data across the boundary; do not pass a server function as a browser event handler.

## 4. Server and client entry points

- Use `motion/react-client` for declarative Motion components in a Server Component.
- Use `motion/react` in a Client Component that needs hooks, gestures, or event handlers.
- A component that uses `useMotionValue`, `useAnimate`, or `useReducedMotion` needs to execute in the client environment.
- Do not import a client-only hook into a Server Component and expect it to run on the server.

When unsure, put a small component behind a client boundary and keep its parent responsible for server data loading.

## 5. Avoid hydration mismatches

Server-rendered output must match the first client render. Avoid choosing initial animation values from `Math.random()`, the current time, `window`, or viewport measurements during render. Those values can differ between server and browser.

```tsx
// Stable initial markup:
<motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} />
```

Read browser-only values in an effect or use Motion's viewport/gesture APIs rather than accessing `window` at module scope. When implementing responsive behavior, prefer CSS or a client-side measurement after hydration.

## 6. Use `initial={false}` deliberately

For content that should appear in its final state on first render, `initial={false}` can prevent an entrance animation from running on mount.

```tsx
<motion.nav initial={false} animate={{ opacity: 1 }}>
  Navigation
</motion.nav>
```

This can make server-rendered content feel stable. It does not replace a reduced-motion strategy or fix unstable render data.

## Exercises — with answers

### Exercise 1: Client boundary

Which directive enables a component to use React state and click handlers in the App Router?

**Answer:** Put `"use client";` at the top of the module, before imports.

### Exercise 2: Declarative server animation

Which entry point can render declarative Motion components in a Server Component?

**Answer:** `motion/react-client`, imported as a namespace, for example `import * as motion from "motion/react-client";`.

### Exercise 3: Data loading

Where should server-only data fetching generally happen in this pattern?

**Answer:** In a Server Component, which then passes serializable data to a smaller Client Component for interaction.

## Coding challenge — solved: Server-loaded animated list

Create a Server Component page that loads a list of lessons and hands it to a client component. Each client-side row animates on hover and includes a button that toggles completion.

### Solution

```tsx
// app/lessons/page.tsx
import { LessonList } from "./LessonList";

type Lesson = { id: string; title: string };

async function loadLessons(): Promise<Lesson[]> {
  // Replace this sample with a real server-side database or API call.
  return [
    { id: "intro", title: "Motion foundations" },
    { id: "gestures", title: "Gestures and feedback" },
  ];
}

export default async function LessonsPage() {
  const lessons = await loadLessons();
  return <LessonList lessons={lessons} />;
}
```

```tsx
// app/lessons/LessonList.tsx
"use client";

import { useState } from "react";
import { motion } from "motion/react";

type Lesson = { id: string; title: string };

export function LessonList({ lessons }: { lessons: Lesson[] }) {
  const [completeIds, setCompleteIds] = useState<string[]>([]);

  function toggle(id: string) {
    setCompleteIds((current) =>
      current.includes(id) ? current.filter((item) => item !== id) : [...current, id]
    );
  }

  return (
    <ul>
      {lessons.map((lesson) => {
        const complete = completeIds.includes(lesson.id);
        return (
          <motion.li key={lesson.id} whileHover={{ x: 4 }}>
            <span>{lesson.title}</span>
            <button type="button" aria-pressed={complete} onClick={() => toggle(lesson.id)}>
              {complete ? "Completed" : "Mark complete"}
            </button>
          </motion.li>
        );
      })}
    </ul>
  );
}
```

The server page owns loading; the client list owns the interactive completion state. In a real course app, persist completion rather than keeping it only in component state.

## Chapter checklist

- [ ] I know when to use `motion/react-client` and when to use `motion/react`.
- [ ] I keep hooks and browser events inside client modules.
- [ ] I load server data on the server and pass serializable props.
- [ ] I avoid unstable values in server-rendered initial markup.
- [ ] I can build and explain the solved lesson list.

## References

- [Motion for React: Next.js](https://motion.dev/docs/react-quick-start#nextjs)
