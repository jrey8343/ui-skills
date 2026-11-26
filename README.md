# UI skills, for Svelte and SvelteKit

A fork of [`emilkowalski/skills`](https://github.com/emilkowalski/skills), Emil Kowalski's skills for designers and engineers ([aiforui.dev](https://aiforui.dev/)). It holds three of them, ported from React to Svelte 5 and SvelteKit. The ideas and most of the words are his, and his licence and copyright notice stay in `LICENSE`.

| Skill | What it does |
| --- | --- |
| `break-ui` | Feeds a screen its realistic worst-case data behind a dev-only toggle and reports what broke |
| `mobile-native` | The phone pass: the CSS and meta tags that stop a web app feeling like a website on a phone |
| `emil-design-eng` | Polish and motion: press and hover states, easing, timing, and when not to animate |

Every other upstream skill is deleted from `main`, so nothing unported can be picked. A skill is ported when something first needs it.

## What the port changed

- **Svelte and SvelteKit in place of React and Next.js.** Examples are Svelte 5 (runes, attachments) and SvelteKit.
- **Motion is what Svelte and the browser ship**, never a motion library: CSS transitions, `@starting-style`, view transitions, the Web Animations API, and `svelte/transition`, `svelte/animate` and `svelte/motion`.
- **No UI library is recommended.** Where upstream names Base UI, Radix, Sonner or Vaul as the thing to use, the port says the project's own component, or the native element.
- **Nobody has to answer.** Upstream's skills open with a greeting and wait, and `break-ui` stops after its report. Here a skill starts on what it was given, and a run with no person there writes down what it would have asked and carries on.
- **Each skill's `UPSTREAM.md`** records the upstream commit it was ported from and what was changed, so upstream can be diffed from that commit later.

## Under a Content-Security-Policy

Every motion technique the skills recommend was run in Chromium 156 with Svelte 5.57.2 under this policy, and none raised a violation:

```
default-src 'self'; script-src 'self' 'nonce-…'; style-src 'self'; style-src-attr 'unsafe-inline'
```

That covers `transition:` (`fade`, `fly`, `scale`, `slide`, a custom `css` and a custom `tick`), `crossfade`, `animate:flip`, `Spring` and `Tween` through a `style:` directive and a `style` attribute, `prefersReducedMotion`, a CSS transition, `@keyframes` and `@starting-style` in a component's `<style>` block, `document.startViewTransition()` and `element.animate()`.

One thing is blocked: a component compiled with `css: 'injected'`, which adds a `<style>` element at run time. `emil-design-eng` says so. Firefox, Safari and SvelteKit's server rendering were not part of that run.

## Use

The repo is a Skills source: `.claude-plugin/plugin.json` lists the three folders under `skills/`. Pin it by commit, or copy a skill's folder into `.claude/skills/`.
