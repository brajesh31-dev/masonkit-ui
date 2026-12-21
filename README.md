# 🧱 MasonKit UI

[Live catalogue](https://brajesh31-dev.github.io/masonkit-ui/) · [Brajesh Kumar](https://github.com/brajesh31-dev)

MasonKit UI is the shared Angular UI library of Brajesh Kumar’s projects (NERV, Grover, FPVBuddy, Hobo), packaged as `@brajesh31-dev/masonkit-ui`. It holds UI only: design tokens, themes, foundations, components, patterns and NERV's genUI surfaces, so every project looks consistent and restyles by theme instead of overriding components. No domain logic, maps or routing: shared domain logic lives in a separate monorepo, 🧊 blocks (`brajesh31-dev/blocks`, npm workspaces, one package per domain such as `@brajesh31-dev/geo` or `@brajesh31-dev/blackbox`), created only when its first package is really shared.

The release workflow targets `@brajesh31-dev/masonkit-ui` with trusted publishing (F-004); what each version changed is in the [changelog](CHANGELOG.md). The plan, in steps with estimates, is the [backlog](https://github.com/brajesh31-dev/masonkit-ui/blob/backlog-views/docs/BACKLOG.md).

## What is in it

| Entry point | Holds |
|---|---|
| `@brajesh31-dev/masonkit-ui/tokens` | the token names (`SEMANTIC_TOKENS`, `COMPONENT_TOKENS`, `cssVar`); CSS in `@brajesh31-dev/masonkit-ui/styles/tokens.css` |
| `@brajesh31-dev/masonkit-ui/themes` | `THEMES` (`base`, `plain`, `eva`, `simple`), `MODES`, `ACCENTS`, `applyTheme` and `applyThemeChoice`; CSS in `@brajesh31-dev/masonkit-ui/styles/themes/<name>.css` |
| `@brajesh31-dev/masonkit-ui/foundations` | type and spacing scales; focus and motion in `@brajesh31-dev/masonkit-ui/styles/foundations.css` |
| `@brajesh31-dev/masonkit-ui/live` | framework-free live-view helpers (`setText`, `setAttr`, `patchKeyedRows`, `createLiveView`) |
| `@brajesh31-dev/masonkit-ui/components` | the components (`bx-*`): form controls, buttons, lists and menus, charts, the batch river, calendar, gantt and work graph, chat and dialogs; the full list is the [style guide's Components table](docs/STYLE-GUIDE.md#components) and the catalogue (`npm start`) |
| `@brajesh31-dev/masonkit-ui/terminal` | the terminal view on xterm.js, apart from `components` so a project without xterm builds; it needs the optional peers `@xterm/xterm` and `@xterm/addon-fit` and `@brajesh31-dev/masonkit-ui/styles/terminal.css` |
| `@brajesh31-dev/masonkit-ui/code-view` | the code view and diff on Monaco, loaded lazily, apart from `components` so a project without Monaco builds; it needs the optional peer `monaco-editor` and Monaco's stylesheet served as `monaco-editor.css` |
| `@brajesh31-dev/masonkit-ui/model-viewer` | the 3D preview of STL, 3MF and GLB part files on three.js, loaded lazily, apart from `components` so a project without three.js builds; it needs the optional peer `three`, and `@types/three` (a dev dependency) for its types |
| `@brajesh31-dev/masonkit-ui/contract` | the genUI surface contract with no framework import, for a backend too: component ids, `SURFACE_SCHEMAS`, `validateSurfaceResult`, the surface and answer types, `validateSurfaceAnswer` |
| `@brajesh31-dev/masonkit-ui/surfaces` | the contract above, re-exported, and the genUI cards (one per contract component id) and `bx-surface`, which picks the card for a payload |
| `@brajesh31-dev/masonkit-ui/patterns` | the patterns built from components (rows, approval cards, empty states, data tables, filters), listed in `PATTERNS` and the style guide |

Using it in a project (once published on npm, F-004):

```css
/* global styles: everything, or tokens.css + one theme (+ accents.css for simple or eva) + foundations.css */
@import '@brajesh31-dev/masonkit-ui/styles/bricks.css';
```

The terminal only: it comes from `@brajesh31-dev/masonkit-ui/terminal`, and xterm.js is an optional peer, so an app using it installs xterm and imports its styles too.

```sh
npm install @xterm/xterm @xterm/addon-fit
```

```css
@import '@brajesh31-dev/masonkit-ui/styles/terminal.css';
```

The code view only: it comes from `@brajesh31-dev/masonkit-ui/code-view`, and `monaco-editor` is an optional peer. The app serves Monaco's stylesheet beside its pages, out of its first load (`angular.json`, the build's options); the view links it when it first renders. Monaco keeps one theme for the whole page and the view sets it, so another Monaco editor on the same page takes the view's theme; an app's own `MonacoEnvironment` (its editor worker) is kept.

```sh
npm install monaco-editor
```

```json
"styles": [{ "input": "node_modules/monaco-editor/min/vs/editor/editor.main.css", "bundleName": "monaco-editor", "inject": false }],
"loader": { ".ttf": "empty" }
```

```html
<body data-bx-theme="eva" data-bx-mode="light" data-bx-accent="blue">
  <bx-surface [surface]="payload" (rejected)="log($event)" (checklistToggle)="save($event)" />
</body>
```

A new Angular project starts from the [app shell](docs/adoption/app-shell.md): the version to install, the styles to load, the theme root, the layout parts and a start example to copy.

## Run it

```bash
npm ci
npm start              # the catalogue: every component in every theme, http://localhost:4200
npm test               # unit tests (library and catalogue)
npm run build          # dist/bricks (the package), then dist/catalogue
npm run test:browser   # axe and theme checks on the built catalogue (npx playwright install chromium once)
```

Node 24 or later.

## Where things are

```
projects/bricks/          the library: tokens/, themes/, foundations/, components/, contract/, surfaces/, styles/ (CSS)
projects/catalogue/       the catalogue app, a demo page for visual and accessibility checks
e2e/                      the browser suite (Playwright and axe on the built catalogue)
docs/                     backlog, rules, style guide, audits, archives
docs/work/                backlog record sources and steps (npm run work:build writes docs/BACKLOG.md)
tools/                    harness checks (backlog, freshness, conventions, coverage)
```

## Working on it

- [AGENTS.md](AGENTS.md): how to work in this repository (for people and coding agents), with per-area rules in [docs/agents/areas.md](docs/agents/areas.md).
- [Backlog](https://github.com/brajesh31-dev/masonkit-ui/blob/backlog-views/docs/BACKLOG.md): current bugs and features, with their status and next action ([rules](docs/BACKLOG-RULES.md)), published from `main` on the `backlog-views` branch (`npm run work:build` writes it locally).
- [docs/STYLE-GUIDE.md](docs/STYLE-GUIDE.md): tokens, themes, components and voice.

## Licence

[MIT](LICENSE).
