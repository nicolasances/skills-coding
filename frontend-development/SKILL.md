---
name: frontend-development
description: Builds production-quality UIs on the toto-design design system. Use when building or modifying user-facing interfaces in a Toto app (or any of my frontends). Use when creating components, implementing layouts, managing state, or when the output needs to look and feel like a Toto app rather than AI-generated.
model: sonnet
---

# Frontend Development

## Overview

All my frontends follow one design system: **`toto-design`** (source: `nicolasances/toto-ui`, package `packages/toto-design`). It is the source of truth for how a Toto app looks: tokens (colors, sizes, spacing, radii, shadows), React components, and the layout of every screen.

This skill holds the **workflow**. The **facts** (which components exist, their props, the token names) ship inside the installed package and are always read from there:

| File (in `node_modules/toto-design/`) | What it gives you |
|---|---|
| `AGENTS.md` | The rules, the component index, and the migration tables from older components and token names. |
| `manifests/<Component>.json` | Purpose, when to use and not to use, props, variants, do's and don'ts, which examples to read. |
| `examples/*.tsx` | Real, compiling usage of the components. |
| `dist/tokens/catalog.json`, `dist/tokens/semantic.json` | The tokens apps may use, with their CSS variable and Tailwind class names. |

Reading from `node_modules` means you always follow the version the app actually has installed. **Never** rely on memory or on this skill for component names, props or token names.

## When to Use

- Building new UI components or pages
- Modifying existing user-facing interfaces
- Implementing responsive layouts
- Adding interactivity or state management
- Fixing visual or UX issues

---

## The Workflow

You **must** follow these steps in order.

### 1. Check the app is on toto-design

- [ ] Check that the app's `package.json` depends on `toto-design`, and that `node_modules/toto-design/AGENTS.md` exists (run `npm install` if the dependency is there but `node_modules` is missing).
- [ ] If the app does **not** depend on `toto-design`, **stop and tell the user**. Adopting toto-design in an app is a change of its own (stylesheet, Tailwind preset, `AppShell`). Do not build the UI without it, and do not adopt it without the user's go-ahead.
- [ ] Read the app's `CLAUDE.md`. Where it says how screens are structured (for example: the layout already renders `AppShell`, every page starts with `<Screen>`), follow it.

### 2. Read the facts

- [ ] **Always** read `node_modules/toto-design/AGENTS.md` in full.
- [ ] Read the manifest of every component you might use, and the examples it points to.
- [ ] When you need a token, look it up in `dist/tokens/catalog.json`. Do not guess class names.
- [ ] Read the frontend coding standards in the repo `nicolasances/sdlc-agent-specs`, at `coding-standards/frontend-coding-standards.md`, and follow them. **Where they conflict with toto-design, toto-design wins.** For example, use toto-design's `Icon`, not toto-react's `MaskedSvgIcon`. And use token classes, not raw Tailwind palette classes such as `text-black/50`.

### 3. Reuse before you write

- [ ] For every piece of UI, look for a toto-design component in the `AGENTS.md` index first: buttons, icons, cards, lists, inputs, loading states, progress, side menu, layout.
- [ ] When you change code that uses an older component (toto-react's `RoundButton`, `TotoList`, `SideMenu`, `MaskedSvgIcon`, local or shadcn primitives), rewrite it with the toto-design component, following the migration tables in `AGENTS.md`. Only do this in the code you are asked to change.
- [ ] Use `toto-react` only for what is not visual: API clients (`TotoAPI`), voice and audio, chat. Never for UI primitives.

### 4. Lay out the screen with the layout components

- [ ] Every screen sits inside `AppShell`. If the app's layout already renders it (as in apps created from the `next-app` template), **do not add a second one**.
- [ ] Structure the page with `Screen`, `Section`, `Stack` and `Row`. Do not hand-write flex containers with gaps and paddings where these fit.

### 5. Style only with semantic tokens

- [ ] Style app code with the Tailwind classes of the toto-design preset, or with the `--tds-*` CSS variables when a class cannot do it.
- [ ] **Never** write a raw value: no hex or `rgb()` colors, no arbitrary values (`text-[11px]`, `mt-[12px]`, `rounded-[18px]`), no inline `style` with sizes or colors.
- [ ] Never use Tailwind's default palette (`bg-cyan-800`, `text-lime-200`, `text-black/50`). The preset replaces Tailwind's palette and scales, so these classes either generate nothing or bypass the system.
- [ ] Never use primitive tokens (the ones in `primitives.json`) directly. Only semantic ones.
- [ ] Don't restyle toto-design components from the outside (overriding colors, radii or paddings with `className`). If a component doesn't look right for the case, either another variant fits (check the manifest), or that's a gap in toto-design (see step 6).

### 6. When toto-design has no fitting component

- [ ] Do not write a generic one-off in the app (another button, card or input).
- [ ] If the component is domain-specific (for example a flashcard, a score card), write it in the app, composed of toto-design components and styled only with tokens.
- [ ] If it is generic (another app could use it), write it as a local component and mark it clearly with a comment at the top: `// toto-design candidate: <why it is generic>`. Tell the user it should be proposed for `toto-design`.

### 7. Check for drift before finishing

This is the done condition: the changed files must have no drift.

- [ ] If the installed `toto-design-audit` supports drift mode (`npx toto-design-audit --help` lists `--against`), run it on the changed files, fix the findings, and repeat until clean.
- [ ] Until drift mode exists, check the changed files yourself. Search them for:
  - hex / `rgb(` / `hsl(` colors
  - arbitrary Tailwind values (`-[`)
  - Tailwind palette classes (`-cyan-`, `-lime-`, `-black/`, `-white/`, `-gray-`…)
  - `style={{` with colors or sizes
  - raw `<button>`, `<input>`, `<textarea>`, or hand-made cards and lists where a toto-design component exists
  - imports of UI components from `toto-react`

  Fix every hit, or justify it to the user.
- [ ] Run the app's typecheck and tests.

### 8. Report

End with a short report to the user:
- the toto-design components you used
- the components you created, and which of them are toto-design candidates
- the drift check result (tool or manual), and anything you left as is, with the reason

---

## Quality Rules

These apply on top of toto-design.

### Avoid the AI aesthetic

toto-design already decides colors, radii, shadows and spacing. Do not add your own on top:

| AI default | Instead |
|---|---|
| Purple/indigo, gradients, extra shadows | Only the token colors and shadows. The components already carry the look. |
| Rounding everything to the maximum | The radius the component has. For your own elements, the radius of the closest toto-design component. |
| Generic hero sections, stock card grids | Content-first layouts, built from `Section`, `Stack`, `Row`. |
| Oversized padding everywhere | The spacing scale, and `Screen`'s page padding. |
| Lorem ipsum | Realistic content, so wrapping and overflow show up. |

### Loading, empty and error states

- [ ] Every view that loads data has a loading state, an empty state and an error state.
- [ ] Use toto-design's loading components as their manifests say (`Skeleton` when the shape of the content is known, `Loader` when it is not, `List`'s and `Button`'s built-in loading). Never copy a shimmer or write a spinner of your own.
- [ ] Put `aria-busy="true"` and a descriptive `aria-label` on the container of the skeletons.

### Accessibility

- [ ] Icon-only buttons have an `aria-label`.
- [ ] Color is never the only signal of a state (add text or an icon).
- [ ] Everything clickable is reachable and usable with the keyboard.

### Testing

- [ ] Do **not** write tests for UI components (rendering). 
- [ ] Keep logic out of components: put it in plain functions or classes, and test those with the `test-driven-development` skill.

## Red Flags

- Any raw color, arbitrary value or inline style (see step 5)
- A UI primitive written in the app, or imported from `toto-react`, when toto-design has one
- A second `AppShell`, or a screen not inside one
- Component names, props or token names used without reading the manifest or catalog
- A generic new component not marked as a toto-design candidate
- Components with more than 200 lines (split them)
- Missing error, loading or empty states
- Tests that render a component and assert on its output
- Finishing without the drift check
