---
name: webawesome
description: >-
  Web Awesome UI components (wa-* custom elements): buttons, inputs, dialogs,
  forms, tabs, theming, CSS utilities. Use when building or styling with Web
  Awesome, migrating from Shoelace, or referencing https://webawesome.com/docs.
---

# Web Awesome

[Web Awesome](https://webawesome.com/docs) is a framework-agnostic web component library (successor to Shoelace). Components use the `wa-` prefix, native form association, cascade layers, and OKLCH theming.

## In this repo

Peaky loads Web Awesome **3.8.0 from the jsDelivr CDN** in `assets/templates/project_body.html` (styles + `webawesome.loader.js` autoloader). There is no `package.json`; do not add npm. Keep the CDN version pinned and bump all three tags together. Pro is not installed.

## API reference (do not guess)

Each release ships machine-readable docs. Read them for the pinned version instead of guessing APIs:

- Bundled agent skill: `https://cdn.jsdelivr.net/npm/@awesome.me/webawesome@3.8.0/dist/skills/webawesome/SKILL.md`, then only the task-relevant files under `.../references/` (e.g. `references/components/dialog.md`, `references/form-controls.md`).
- Single file: `https://cdn.jsdelivr.net/npm/@awesome.me/webawesome@3.8.0/dist/llms.txt`
- Live docs: [webawesome.com/docs](https://webawesome.com/docs) · [Using with AI](https://webawesome.com/docs/ai)

## Conventions (do not invent APIs)

| Topic | Rule |
|-------|------|
| Elements | `wa-*` tags; **always use closing tags** (no self-closing custom elements) |
| Events | Prefixed `wa-*` (e.g. `wa-change`, `wa-after-show`) |
| CSS vars | `--wa-*` custom properties |
| Brand color | `variant="brand"` (not `primary`) |
| Button look | `appearance="filled" \| "outlined" \| "plain"` (not `outline` / `circle` / `text`) |
| Input slots | `start` / `end` (not `prefix` / `suffix`); hint slot (not `help-text`) |
| Forms | Native `FormData` / `checkValidity()` via `ElementInternals` |
| Theming | Classes on `<html>`: `wa-theme-*`, `wa-palette-*`, `wa-light` / `wa-dark` |
| Layers | Component styles in `@layer wa-component`; unlayered app CSS wins ties |
| JS readiness | `await customElements.whenDefined('wa-button')` or `allDefined()` from `webawesome.js` |
| Lit updates | After property changes, `await element.updateComplete` before reading reflected attrs |
| Error callouts | `wa-callout[hidden]` does not suppress layout/paint — pair with `display: none !important` in app CSS |

## Shoelace migration (2.x → Web Awesome 3)

Package: `@shoelace-style/shoelace` → `@awesome.me/webawesome`. Prefixes: `sl-` → `wa-`, `--sl-*` → `--wa-*`, events `sl-*` → `wa-*`. Soft landing: `class="wa-theme-shoelace wa-palette-shoelace"` on `<html>`. Some components moved to **Pro** (toast, combobox, file input, charts). Full guide: [Migrating from Shoelace](https://webawesome.com/docs/resources/migrating-from-shoelace).

## Workflow

1. Identify components needed; read matching `references/components/<name>.md` from the bundled skill.
2. For forms, read bundled `references/form-controls.md` ([form controls](https://webawesome.com/docs/form-controls)).
3. For layout/theming, read `references/customizing.md`, `references/themes.md`, or utility docs under `references/utilities/`.
4. Verify properties, slots, events, and parts against the reference — **do not assume native HTML parity** (e.g. `wa-button` defaults `type` to `button`, not `submit`).

## Pro vs Free

Free: 50+ components. Pro (`@awesome.me/webawesome-pro`): extra layout/pattern components, premium themes, combobox, file input, toast, charts, etc. Do not use Pro APIs unless the project has Pro installed.

## Additional resources

- Live docs index: [webawesome.com/docs](https://webawesome.com/docs)
- Usage patterns: [Usage](https://webawesome.com/docs/usage)
- CSS utilities: [Utilities](https://webawesome.com/docs/utilities)
