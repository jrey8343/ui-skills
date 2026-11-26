# Ported from

[`emilkowalski/skills`](https://github.com/emilkowalski/skills), `skills/break-ui`, at `64eb3deb9a5fbfa041faf783e0bc3fd635872e9c`, on 2026-11-27.

To see what upstream has changed since: `git diff 64eb3deb9a5fbfa041faf783e0bc3fd635872e9c upstream/main -- skills/break-ui`.

## What the port changed

- **No greeting.** "Initial Response" is gone: the skill starts on what it was given.
- **Nobody has to answer.** Phase 5 says what an unattended run does with the report and with "Decisions for you".
- **The toggle is SvelteKit's**: a `?data=` parameter read in the route's `load`, behind `dev` from `$app/environment`, switched by links.
- **Svelte's words**: `onerror` for `onError`, `{@html}` for `dangerouslySetInnerHTML`, `maxlength`, and the form action or remote function as where a limit is checked.
- **Sibling skills**: `prototype` and `review-animations` aren't in this fork, so taste and motion both point at `emil-design-eng`.
- `CATALOG.md` is unchanged.
