# Chapter 003: Installation and Project Setup

This chapter prepares a React project for Motion. Motion is published as the `motion` package. In a React component, import its React tools from `motion/react`.

## Check the project first

Open a terminal in the folder that contains your React app's `package.json`. Check that Node and npm are available:

    node --version
    npm --version

If the project does not exist yet, create a small React app with your preferred React starter. For a Vite app, the basic flow is:

    npm create vite@latest motion-playground -- --template react
    cd motion-playground
    npm install
    npm run dev

The starter runs before Motion is installed. This is useful: when something later fails, you can tell whether the base React project was already working.

## Install Motion

From the project directory, install the package:

    npm install motion

If the project uses Yarn or pnpm, use the matching package manager instead:

    yarn add motion

    pnpm add motion

Use one package manager consistently in a project. It maintains a lockfile that records the resolved dependency versions, which helps teammates install the same dependency tree.

## Use Motion in a component

Create a file such as `src/Welcome.jsx`:

    import { motion } from "motion/react";

    export function Welcome() {
      return (
        <main>
          <motion.h1
            initial={{ opacity: 0, y: 14 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.4 }}
          >
            Motion is ready
          </motion.h1>
        </main>
      );
    }

Then render `<Welcome />` from your app's existing entry component. No special global stylesheet or provider is required for this simple animation.

## Keep your package files in sync

Installing a dependency updates `package.json` and the package manager's lockfile. Commit both with the source code. Do not hand-edit the lockfile to add Motion. When another developer checks out the project, they can install the recorded dependencies with a clean-install command such as:

    npm ci

The exact command depends on the package manager and lockfile. Do not keep multiple conflicting lockfiles unless your team has an intentional reason.

## Existing projects using the older package

Some existing apps have `framer-motion` installed. Those projects may contain imports such as:

    import { motion } from "framer-motion";

Do not install both packages just to make imports work. Choose a migration deliberately. For a project moving to the current package, install `motion`, change the relevant imports to `motion/react`, run the project tests, and inspect the animations. Keep the dependency and imports aligned. If the existing app must remain unchanged, continue using the package version already declared in that app.

## Common setup errors

- **Cannot find module `motion/react`:** install the package in the app folder, check the spelling, and restart the development server after installation.
- **The import works in one folder but not another:** you may have installed the dependency in a parent or sibling project. Check the current working directory before running npm.
- **A JSX file fails to parse:** confirm it is handled by the project's React build setup and has the expected file extension.
- **The page loads but no animation is visible:** check whether `initial` and `animate` differ, and look for CSS that overrides the animated style.
- **Teammate gets different dependency behavior:** make sure the correct lockfile is committed and teammates use the matching package manager.

## Exercise 1: Pick the install command

**Question:** Your app uses npm and its `package.json` is in the current directory. Which command adds Motion?

**Answer:** `npm install motion`. Run it in the app directory so its package manifest and lockfile are updated.

## Exercise 2: Diagnose a package error

**Question:** The component imports from `motion/react`, but the terminal says that module cannot be found. Name two checks.

**Answer:** Confirm `motion` is listed in the app's installed dependencies and that the terminal is in the directory containing the correct `package.json`. Restarting the dev server can also help after installing a new dependency.

## Coding challenge: Verify the setup

**Task:** Add a small animated success message and state how you can confirm setup is working.

**Solution:**

    import { motion } from "motion/react";

    export function SetupCheck() {
      return (
        <motion.p
          initial={{ opacity: 0, y: 8 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.25 }}
          role="status"
        >
          Setup complete.
        </motion.p>
      );
    }

Render `SetupCheck` in the app. The browser should display the message, and it should fade in while moving upward slightly. If the app compiles and the visible change occurs, installation and import are working.

## Chapter checklist

- [ ] I installed `motion` in the correct React project.
- [ ] I imported the React API from `motion/react`.
- [ ] I understand that package manager and lockfile should stay consistent.
- [ ] I can identify the older `framer-motion` import in an existing project.

## References

- [Motion for React: Quick start](https://motion.dev/docs/react)
