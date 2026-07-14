# ThingsBoard navigation prototype

A working prototype for testing the new main-navigation pattern for ThingsBoard —
sidebar structure, theming, and menu behaviour. It mimics the app shell closely
enough to judge navigation decisions, but it is a **design prototype, not
production code**.

**Live:** https://olapenko.github.io/tb-nav/

## The stack (deliberately none)

The whole prototype is one file: `index.html`. Plain HTML, CSS, and JavaScript —
no framework, no build step, nothing to install.

- No React, Vue, Tailwind, or npm.
- Nothing to compile. Open the file and it runs.
- The only external loads are the Roboto font and the Material icon sets, from a
  CDN — so it needs an internet connection to look right. Offline, text and icons
  fall back to system defaults.

That is the point: it stays easy to edit and quick to change. If you can read HTML
and CSS, you can change it. Judge the fidelity accordingly — it is close to the
real app visually, but it is a testbed for navigation ideas, not a component
library or a spec.

## Running it locally

- **Simplest:** download `index.html` and double-click it. It opens in your
  browser and works — no server needed.
- **Or serve it** (nicer, auto-reloads on change) from the repo folder:

  ```
  python3 -m http.server
  ```

  then open `http://localhost:8000`.

## What you can try

Everything lives in the right-hand control panel:

- **Menu tree** — switch between the navigation structures under review
- **Theme** — the default dark green, a white variant, or any white-label colour
  (text and icons invert automatically)
- **Sidebar** — white sidebar, hide sub-item icons, show sections as headings,
  toggle the search field
- **Icons** — classic Material Icons or the rounded Symbols set
- Plus a keyboard-driven menu search, expand / collapse all, and a hideable
  control panel

## Editing

It is one file, so changes are direct: edit `index.html`, refresh the browser. To
propose changes for review, work on a branch and open a pull request.
