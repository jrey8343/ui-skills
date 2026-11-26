# Ported from

[`emilkowalski/skills`](https://github.com/emilkowalski/skills), `skills/emil-design-eng`, at `64eb3deb9a5fbfa041faf783e0bc3fd635872e9c`, on 2026-11-27.

To see what upstream has changed since: `git diff 64eb3deb9a5fbfa041faf783e0bc3fd635872e9c upstream/main -- skills/emil-design-eng`.

## What the port changed

- **No greeting.** "Initial Response" is gone: the skill starts on what it was given, and writes down what only a person can judge.
- **New: Which Tool Moves It.** A table from what moves to the tool for it, three things about Svelte's own tools, and what a Content-Security-Policy allows. Upstream has no such section.
- **Springs** are `Spring` from `svelte/motion` in place of Motion's `useSpring`. Svelte's spring has `stiffness` and `damping` between 0 and 1 and no duration or bounce setting, so the two configuration examples are rewritten.
- **Popovers and tooltips**: Base UI's `--transform-origin`, `data-starting-style` and `data-ending-style` become a fixed `transform-origin` and `@starting-style`. `data-instant` is something the project's own tooltip sets.
- **`@starting-style`**: the React `useEffect` fallback is replaced by when to use `transition:` or `out:` instead, and how a `popover` or `<dialog>` leaves.
- **Performance**: "Motion hardware acceleration caveat" becomes "Which of Svelte's tools leave the main thread". The Vercel story stays, without Motion's name for the feature.
- **Reduced motion**: `prefersReducedMotion` from `svelte/motion` in place of `useReducedMotion()`, with the warning that it only reports.
- **Smaller swaps**: an `IntersectionObserver` in an attachment for `useInView`, a plain variable for a React ref in the drag example.
- **Libraries**: Sonner and Vaul are still named where upstream tells how they were built. Nothing recommends installing them, and The Sonner Principles says so.
- **Sibling skills**: `choreograph` isn't in this fork, so its two rules for a group entrance are written inline.
- **Review Checklist**: the Motion row is replaced by four rows for Svelte.

## Checked

- The four Svelte examples compile with Svelte 5.57.2.
- Every technique in Which Tool Moves It ran in Chromium 156 under `style-src 'self'; style-src-attr 'unsafe-inline'` with no violation, and `css: 'injected'` was blocked. The repo's README has the list.
- `Spring` (5.8), `prefersReducedMotion` (5.7) and attachments (5.29) were read from Svelte 5.57.2's source.
