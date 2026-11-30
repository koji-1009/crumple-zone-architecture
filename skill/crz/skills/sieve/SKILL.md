---
name: sieve
description: Choose the CSS implementation for Astro projects — styling method (CSS Modules or Tailwind), design tokens, and CSS-layer independence from JavaScript. Use for styling tasks in Astro projects, alongside the crz skill.
---

# Sieve — Design Implementation Strategy for Astro

Filter design requirements into the right CSS implementation. Styling lives in the CSS layer — independent of JavaScript runtime.

Prerequisite: Astro 7+. Tailwind CSS 4+ when using Tailwind patterns.

Companion skill for [Crumple Zone Architecture](https://github.com/koji-1009/crumple-zone-architecture). CRZ decides component type, state, and security. Sieve decides styling method and tokens.

## References

This file holds the rules every styling task needs. Each file below holds the details for one styling method or feature: before doing what a row names, read that row's file in full and follow it as part of this skill. This table is the complete list of triggers; pointers inside the sections repeat the common ones. A row also applies to reviewing or debugging the code it names, not only to writing it. If a listed file cannot be read, say so instead of proceeding without it.

| File                                                       | Read before                                                                               |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| [references/css-modules.md](references/css-modules.md)     | Writing styles in a CSS Modules project                                                   |
| [references/tailwind.md](references/tailwind.md)           | Setting up Tailwind or writing styles in a Tailwind project; adopting a UI library        |
| [references/dark-mode-toggle.md](references/dark-mode-toggle.md) | Adding a manual theme toggle; changing the theme cookie, the layout that reads it, `pages/theme.astro`, `ThemeToggle.astro`, or where the toggle is placed; in a project with a toggle, adding a layout, adding a form page under a layout that carries the toggle, or adding or changing a token that has a dark value; setting CSS Custom Property values from JS for a theme preview |

## Principle

Styling belongs to the CSS layer. CSS must exist as a static asset, independent of JS execution.

| Approach                               | CSS exists without JS?           | Verdict            |
| -------------------------------------- | -------------------------------- | ------------------ |
| CSS Modules                            | Yes. Static `.css` file          | Allowed            |
| Tailwind                               | Yes. Static `.css` file at build | Allowed            |
| CSS Custom Properties                  | Yes. Native browser feature      | Foundation         |
| CSS-in-JS (styled-components, Emotion) | No. JS generates CSS at runtime  | Boundary violation |

If JS breaks, styling must survive. This is the only rule.

## Prohibited

* CSS-in-JS (styled-components, Emotion, etc.) — JS runtime failure removes all styles. Styling must not depend on JS execution
* Astro scoped `<style>` — only applies to `.astro` templates. Styles do not penetrate into islands (React, Vue, Svelte). Projects with islands cannot use scoped styles as their sole styling method, and mixing with another method violates the single-method rule. Use CSS Modules or Tailwind instead
* `@apply` — extracts utility classes back into CSS, a round trip that solves nothing. In Tailwind v4, `@theme` values are CSS Custom Properties; use `var()` directly in custom CSS, or extract repeated patterns into Astro components. `@apply` is an unnecessary indirection layer that creates shared style definitions — changing one definition affects all referencing components
* Mixing methods — use one styling method per project. CSS Modules and Tailwind in the same project creates ambiguity for both humans and AI agents. Choose one and commit

## Design Tokens

All design tokens are expressed as CSS Custom Properties. This is the universal foundation regardless of implementation method.

Semantic tokens are recommended. They carry design intent (`--color-primary`, `--color-foreground-muted`) and make components self-documenting. Primitive tokens (`--blue-600`, `--gray-200`) are permitted when a design system provides only primitives, or when project scale does not justify the semantic layer.

For Tailwind v4 projects, tokens are defined via `@theme` in the CSS entry point. Values declared in `@theme` are compiled to `:root` CSS Custom Properties and simultaneously generate utility classes. The entry point serves as both the Tailwind import and the token definition:

```css
/* src/styles/app.css — Tailwind entry point + token definition */
@import "tailwindcss";

@theme {
  /* Color — semantic */
  --color-primary: #2563eb;
  --color-primary-hover: #1d4ed8;
  --color-surface: #ffffff;
  --color-foreground: #111827;
  --color-foreground-muted: #6b7280;
  --color-border: #e5e7eb;
  --color-error: #dc2626;

  /* Typography */
  --font-sans: system-ui, sans-serif;
  --font-mono: ui-monospace, monospace;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;

  /* Spacing */
  --spacing: 0.25rem;

  /* Shape */
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;

  /* Shadow */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
}
```

For non-Tailwind projects, define tokens as plain CSS Custom Properties. Note: Tailwind v4 uses a single `--spacing` base value and calculates sizes (`p-4` = `calc(var(--spacing) * 4)`). Non-Tailwind projects define each size explicitly (`--spacing-4: 1rem`):

```css
/* src/styles/tokens.css */
:root {
  --color-primary: #2563eb;
  --color-surface: #ffffff;
  --color-foreground: #111827;
  --color-foreground-muted: #6b7280;
  --color-border: #e5e7eb;
  --font-sans: system-ui, sans-serif;
  --text-sm: 0.875rem;
  --text-lg: 1.125rem;
  --spacing-4: 1rem;
  --radius-md: 0.375rem;
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
}
```

Token source is outside this skill's scope. Whether tokens come from Figma MCP, Style Dictionary, Tokens Studio, or manual definition is a toolchain decision.

## Decision Flow

### Choose Implementation Method

```
Are design tokens provided as CSS files, JSON/YAML, or Figma tokens?
├─ Yes → CSS Modules + CSS Custom Properties
└─ No → Tailwind
```

When using a Tailwind v4-compatible UI library (shadcn/ui, etc.), follow the Tailwind pattern ([references/tailwind.md](references/tailwind.md)) with the library's theme mechanism.

### Method Characteristics

| Method                         | Token integration    | Scoping              | AI generation | When to choose                            |
| ------------------------------ | -------------------- | -------------------- | ------------- | ----------------------------------------- |
| CSS Modules + CSS Custom Props | Direct `var()` usage | File-scoped (module) | Moderate      | Design tokens provided by designer/system |
| Tailwind                       | `@theme` / CSS       | Utility classes      | High          | Default. No external token source         |

### Apply the Method

Before writing styles, read the chosen method's file: [references/css-modules.md](references/css-modules.md) or [references/tailwind.md](references/tailwind.md). These rules apply:

* `.astro` files and islands use the same method the same way — a component's styles never depend on which kind it is
* State-dependent styles (hover, focus, disabled) use CSS pseudo-classes, not JS
* CSS Modules: every visual value references a token, and a token not yet defined is written as the direct value — never an invented token name
* Tailwind: tokens live in `@theme`, and repeated class combinations become Astro components — not `@apply`

## Dark Mode

Dark mode is a token-level concern, not a component-level concern.

Browser-native (default):

```css
:root {
  --color-surface: #ffffff;
  --color-foreground: #111827;
}

@media (prefers-color-scheme: dark) {
  :root {
    --color-surface: #111827;
    --color-foreground: #f9fafb;
  }
}
```

Manual toggle (when required by application): the preference is a cookie, the server reads it and renders the matching token set, and the toggle is a form that posts to its own on-demand page — no client-side JS. A layout that reads the cookie makes every page using it request-dependent: those pages render on demand and stay out of shared caches (crz: Rendering Mode), even when their own code reads no cookie. A prerendered page uses a layout that does not read the cookie, follows `prefers-color-scheme` only, and carries no toggle. A toggle replaces the browser-native block above with three blocks: the light value goes in the first, and the dark value in both the `[data-theme="dark"]` block and the `prefers-color-scheme` block. Read [references/dark-mode-toggle.md](references/dark-mode-toggle.md) before adding a toggle, and, in a project that has one, before adding a layout, a form page under a layout that carries the toggle, or a token with a dark value.

Rules:

* Components reference tokens. They do not know whether dark mode is active
* Prefer `prefers-color-scheme` — browser-native, zero JS
* Manual toggle uses a cookie (server-readable) — not JS-managed component state
* Never toggle dark mode by setting CSS Custom Property values in JS. The one exception, a transient preview before the choice is saved, is in the toggle reference

## Responsive Design

Responsive design is CSS-native. No JS breakpoint detection.

* Use CSS media queries or container queries — the method's syntax for each is in its reference file
* Do not use `window.matchMedia()` in islands to control layout

## Directory Structure

Aligned with CRZ's project structure:

```
src/
  styles/
    app.css                 — Tailwind entry point + @theme tokens (Tailwind projects)
    tokens.css              — Design tokens as CSS Custom Properties (non-Tailwind projects)
    global.css              — Reset, base typography, global styles
  features/
    {feature}/
      components/
        Component.module.css  — Co-located (CSS Modules projects only)
  components/ui/             — UI library components (UI library projects only)
```

## Relationship to CRZ

| Concern           | CRZ decides                       | Sieve decides                     |
| ----------------- | --------------------------------- | --------------------------------- |
| Component type    | .astro or island                  | —                                 |
| State placement   | URL, Cookie, sessionStorage, etc. | —                                 |
| Security boundary | Server vs. client                 | —                                 |
| Token definition  | —                                 | CSS Custom Properties / @theme    |
| Styling method    | —                                 | CSS Modules / Tailwind            |
| Visual theming    | —                                 | Token switching (dark mode, etc.) |
| Responsive        | —                                 | CSS media/container queries       |

CSS is CRZ layer 2 (visual-only failure). Styling must not depend on layer 3-4 (JS).
