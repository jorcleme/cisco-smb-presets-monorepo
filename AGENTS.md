# AGENTS.md — cisco-smb-tailwind-preset

Tailwind CSS v4 preset monorepo that ships Cisco SMB / One Cisco Design (1CD) tokens,
fonts, variants, and utilities so teams don't redefine the design system for every project.

---

## Repo Layout

```
/                                    ← monorepo root (npm workspaces + Turborepo)
  package.json                       ← root scripts, devDeps, lint-staged config
  turbo.json                         ← Turborepo pipeline
  .prettierrc                        ← Prettier config (tabs, single quotes)
  .editorconfig                      ← editor defaults (tabs, LF, UTF-8)
  .changeset/config.json             ← Changesets monorepo versioning
  .husky/pre-commit                  ← runs lint-staged (prettier on *.css)
  .github/workflows/ci.yml           ← PR gate: format:check + check
  packages/
    cisco-smb-tailwind-preset/       ← the only package today
      index.css                      ← barrel: imports all layers in order
      theme.css                      ← @theme { } — all design tokens
      semantic.css                   ← :root / .light / .dark variable aliases
      variants.css                   ← @custom-variant dark (…)
      base.css                       ← @layer base { } — element resets
      utilities.css                  ← @utility classes + a11y media queries
      fonts.css                      ← @font-face declarations
      fonts/                         ← .woff / .woff2 files (committed)
      package.json                   ← exports map, lint/check scripts
```

Future packages go under `packages/`.

---

## Commands

| Purpose | Command | Where |
|---|---|---|
| Install all deps | `npm install` | root |
| Build all packages | `npm run build` | root |
| Lint all packages (Prettier) | `npm run lint` | root |
| Validate CSS (Tailwind CLI) | `npm run check` | root |
| Format all CSS | `npm run format` | root |
| Check formatting (CI) | `npm run format:check` | root |
| Add a changeset | `npx changeset` | root |
| Version bump from changesets | `npx changeset version` | root |

### Per-package scripts (inside `packages/cisco-smb-tailwind-preset/`)
| Script | What it does |
|---|---|
| `npm run lint` | `prettier --check "*.css"` |
| `npm run build` | No-op (CSS-only, ships source) |
| `npm run check` | `tailwindcss -i index.css -o /dev/null` — validates all Tailwind v4 syntax |

### Pipeline
- `turbo check` depends on `build` completing first.
- Package manager is **npm 10.9.2**. Do not use pnpm or yarn.

---

## Tooling

| Tool | Purpose | Config |
|---|---|---|
| **Prettier** | Format CSS (tabs, single quotes) | `.prettierrc` |
| **@tailwindcss/cli** | Validate preset CSS compiles | preset `check` script |
| **Husky + lint-staged** | Pre-commit: prettier on staged `.css` | `.husky/pre-commit`, root `package.json` |
| **Changesets** | Per-package versioning & changelogs | `.changeset/config.json` |
| **Turborepo** | Monorepo task orchestration | `turbo.json` |
| **GitHub Actions** | PR gate: format check + CSS validation | `.github/workflows/ci.yml` |

**No Stylelint.** Tailwind v4 syntax (`@theme`, `@utility`, `@custom-variant`) is not
supported by Stylelint. Use Tailwind CSS IntelliSense in VS Code for in-editor linting.

---

## Architecture

### CSS preset, not a JS plugin
Ships only `.css` files. Consumers import into their Tailwind v4 entry point:
```css
@import 'cisco-smb-tailwind-preset';
/* or cherry-pick: */
@import 'cisco-smb-tailwind-preset/theme';
@import 'cisco-smb-tailwind-preset/variants';
```

### Layer import order (enforced in `index.css`)
```
variants → theme → fonts → semantic → base → utilities
```
This order is intentional. Never reorder it.

### Token system
- **`theme.css`** — Raw `@theme` tokens. Become Tailwind utilities automatically.
- **`semantic.css`** — Aliases on `:root` / `.light` / `.dark`. Default mode is **dark**.
- **`variants.css`** — `@custom-variant dark (&:where(.dark, .dark *));`

### Dark / light mode
- Default: dark (`:root` maps to `*-dark` tokens).
- Toggle: `.light` or `.dark` class on `<html>`.

---

## CSS Authoring Guidelines

### File responsibilities — keep them separate
| File | What goes here |
|---|---|
| `theme.css` | Raw token definitions inside `@theme { }` only |
| `semantic.css` | `:root` / `.light` / `.dark` semantic aliases only |
| `base.css` | `@layer base { }` element-level resets only |
| `utilities.css` | `@utility` classes, `@supports`, `@media` rules |
| `variants.css` | `@custom-variant` declarations only |
| `fonts.css` | `@font-face` declarations only |

### Formatting
- **Tabs** for indentation (enforced by Prettier + `.editorconfig`).
- **Single quotes** in CSS `url()` and selectors.
- Prettier runs automatically on pre-commit for `.css` files.

### Naming conventions

**Tokens (in `theme.css`)**
- 1CD tokens: `--color-1cd-<role>[-<shade>][-dark|-light]`
- Palette: `--color-<name>-<step>` (e.g. `--color-gray-850`)
- Shadow: `--shadow-1cd-<name>`
- Blur: `--blur-1cd-<name>`
- Radius: `--radius-1cd-<name>` (`panel` | `card` | `control` | `pill`)
- Typography: `--text-1cd-<role>`, `--tracking-1cd-<role>`
- Gradients: `--1cd-<name>-gradient` (no `color` prefix)

**Semantic aliases (in `semantic.css`)**
- Drop `color-` prefix: `--1cd-canvas`, `--1cd-surface`, `--1cd-glass-bg`
- Input tokens keep `input`: `--1cd-input-bg`, `--1cd-input-border`

**Utility classes** — kebab-case: `glass-panel`, `glass-panel-subtle`

### Token values
- Solid colors: hex (`#020b14`). Translucent: `rgba()`.
- Font stacks: always include `system-ui` fallbacks.
- Gradients: `linear-gradient(135deg, ...)` with `color-mix()` for ambient glow.
- `@font-face`: always include `font-display: swap`.

### Do not
- Add JavaScript to this package.
- Add build steps that compile CSS (ship source CSS directly).
- Introduce tokens without a semantic alias if intended for consumer use.
- Use `@apply` — use `@utility` (Tailwind v4).
- Hardcode opaque hex backgrounds for glass/surface utilities.

---

## Adding a New Package

1. Create `packages/<name>/` with its own `package.json`.
2. Add `"peerDependencies": { "tailwindcss": "^4.0" }`.
3. Set `"style"` and `"exports"` fields pointing to the CSS entry.
4. Mirror the `index.css → layer files` pattern.
5. Add `lint`, `build`, `check` scripts matching the preset convention.
6. Turborepo picks it up via the `packages/*` workspace glob.
7. Run `npx changeset` to create a versioning entry.

---

## Design Principles (1CD)

- **Signal with Intent** — every token communicates purpose, not just a shade.
- **Inspire Confidence** — glass = translucent `rgba` + `backdrop-filter`.
  Fallbacks for `forced-colors` and `prefers-reduced-motion` are required.
- **Design for Flex** — raw palette scales AND semantic aliases so consumers
  can override at either layer without specificity fights.
