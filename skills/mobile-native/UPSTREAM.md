# Ported from

[`emilkowalski/skills`](https://github.com/emilkowalski/skills), `skills/mobile-native`, at `64eb3deb9a5fbfa041faf783e0bc3fd635872e9c`, on 2026-11-27.

To see what upstream has changed since: `git diff 64eb3deb9a5fbfa041faf783e0bc3fd635872e9c upstream/main -- skills/mobile-native`.

## What the port changed

- **No greeting.** "Initial Response" is gone: the skill starts on what it was given.
- **Nobody has to be at a phone.** Output says what an unattended run does with "What needs a phone": steps for a person to follow later, and nothing called fixed that only hardware can show.
- **SvelteKit in place of Next.js**: the viewport and `theme-color` tags go in `src/app.html`, and the dev server is opened to a phone with `vite dev --host`.
- **Svelte's words**: a touch-detecting store for the `useIsTouchDevice()` hook, `onpointerdown` for a `pointerdown` listener.
- **Sibling skills**: `animate`, `review-animations` and `animate-expo` aren't in this fork, so motion points at `emil-design-eng`, and React Native is dropped.
