---
name: sieve
description: Choose the CSS implementation for Astro projects — styling method (CSS Modules or Tailwind), design tokens, and CSS-layer independence from JavaScript. Use for styling tasks in Astro projects, alongside the crz skill.
---

# Sieve — Design Implementation Strategy for Astro

Filter design requirements into the right CSS implementation. Styling lives in the CSS layer — independent of JavaScript runtime.

Prerequisite: Astro 7+. Tailwind CSS 4+ when using Tailwind patterns.

Companion skill for [Crumple Zone Architecture](https://github.com/koji-1009/crumple-zone-architecture). CRZ decides component type, state, and security. Sieve decides styling method and tokens.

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

When using a Tailwind v4-compatible UI library (shadcn/ui, etc.), follow the Tailwind pattern with the library's theme mechanism.

### Method Characteristics

| Method                         | Token integration    | Scoping              | AI generation | When to choose                            |
| ------------------------------ | -------------------- | -------------------- | ------------- | ----------------------------------------- |
| CSS Modules + CSS Custom Props | Direct `var()` usage | File-scoped (module) | Moderate      | Design tokens provided by designer/system |
| Tailwind                       | `@theme` / CSS       | Utility classes      | High          | Default. No external token source         |

## CSS Modules Pattern

For projects with a design system or strict visual specifications.

```astro
---
// src/features/items/components/ItemCard.astro
import styles from './ItemCard.module.css';
const { item } = Astro.props;
---
<article class={styles.card}>
  <h3 class={styles.title}>{item.name}</h3>
  <p class={styles.description}>{item.description}</p>
</article>
```

```css
/* src/features/items/components/ItemCard.module.css */
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: var(--spacing-4);
}

.title {
  font-size: var(--text-lg);
  color: var(--color-foreground);
}

.description {
  font-size: var(--text-sm);
  color: var(--color-foreground-muted);
}
```

Islands use CSS Modules the same way:

```tsx
// src/features/items/components/EditForm.tsx
import styles from './EditForm.module.css';

export function EditForm({ initialData }: Props) {
  return (
    <form className={styles.form}>
      <input className={styles.input} defaultValue={initialData.name} />
      <button className={styles.button}>Save</button>
    </form>
  );
}
```

Rules:

* Every visual value references a CSS Custom Property from tokens. If the token is not yet defined, use the direct value — do not invent token names
* One `.module.css` file per component, co-located — works in both `.astro` and island files
* State-dependent styles (hover, focus, disabled) use CSS pseudo-classes, not JS

## Tailwind Pattern

For projects prioritizing development speed or where design emerges during implementation. Uses Tailwind v4 with `@tailwindcss/vite` plugin.

```astro
---
// src/features/items/components/ItemCard.astro
const { item } = Astro.props;
---
<article class="bg-surface border border-border rounded-md p-4">
  <h3 class="text-lg text-foreground">{item.name}</h3>
  <p class="text-sm text-foreground-muted">{item.description}</p>
</article>
```

Islands use Tailwind classes directly:

```tsx
// src/features/items/components/EditForm.tsx
export function EditForm({ initialData }: Props) {
  return (
    <form className="space-y-4">
      <input className="border border-border rounded-md p-2 w-full" defaultValue={initialData.name} />
      <button className="bg-primary text-white rounded-md px-4 py-2">Save</button>
    </form>
  );
}
```

Rules:

* Define design tokens in `@theme` — this is both the token definition and the Tailwind configuration
* Token names in `@theme` directly become utility class names (`--color-surface` → `bg-surface`)
* Tailwind classes work identically in `.astro` files and islands — no boundary issues
* Extract repeated class combinations into Astro components — not `@apply`
* Use `@tailwindcss/vite` plugin for Astro projects (Vite-native)

### With UI Libraries

When using a UI library (shadcn/ui, etc.) with Tailwind:

* Verify the library supports Tailwind v4. Libraries built for v3 use incompatible configuration (`tailwind.config.js`, `@apply`) — do not adopt them
* Customize through the library's theme mechanism (CSS variables for shadcn/ui)
* Do not override library component styles from outside — customize tokens instead
* Wrap library components in Astro components to add project-specific defaults
* Library components live in `components/ui/`. Project components use them as building blocks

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

Manual toggle (when required by application):

Use a cookie to store the preference. The server reads the cookie and renders the appropriate token set. No client-side JS needed for the initial render. The form carries no user-authored content, so it is CRZ's layer 1: a POST to its own on-demand page, which sets the cookie and redirects back.

```astro
---
// pages/theme.astro — on demand
const cookie = { path: "/", httpOnly: true, secure: true, sameSite: "lax" } as const;
const form =
  Astro.request.method === "POST" ? await Astro.request.formData().catch(() => null) : null;
if (!form) return Astro.redirect("/");

const theme = form.get("theme");
if (theme === "light" || theme === "dark") {
  Astro.cookies.set("theme", theme, { ...cookie, maxAge: 60 * 60 * 24 * 365 });
} else if (theme === "system") {
  Astro.cookies.delete("theme", cookie);
}

// Back to the page the toggle was on: same origin, and a path the browser cannot read
// as another host ("/.//evil.com" resolves to the pathname "//evil.com").
const back = form.get("back");
const target = typeof back === "string" ? URL.parse(back, Astro.url) : null;
const local = target?.origin === Astro.url.origin && !target.pathname.startsWith("//");
return Astro.redirect(local ? target.pathname + target.search : "/");
---
```

```astro
---
// Layout.astro — on-demand pages only
const saved = Astro.cookies.get("theme")?.value;
const theme = saved === "light" || saved === "dark" ? saved : undefined;
---
<html data-theme={theme}>
  <slot />
</html>
```

```astro
---
// ThemeToggle.astro — rendered by the on-demand Layout
const saved = Astro.cookies.get("theme")?.value;
const current = saved === "light" || saved === "dark" ? saved : "system";
---
<form method="POST" action="/theme">
  <input type="hidden" name="back" value={encodeURI(Astro.url.pathname) + Astro.url.search} />
  <button name="theme" value="light" aria-pressed={String(current === "light")}>Light</button>
  <button name="theme" value="dark" aria-pressed={String(current === "dark")}>Dark</button>
  <button name="theme" value="system" aria-pressed={String(current === "system")}>System</button>
</form>
```

This replaces the browser-native block. Without a saved choice there is no `data-theme`, and `prefers-color-scheme` still decides. `:root[data-theme]` outranks a plain `:root` wherever the base tokens load, and `color-scheme` keeps form controls and scrollbars in step:

```css
:root,
:root[data-theme="light"] {
  color-scheme: light;
  --color-surface: #ffffff;
  --color-foreground: #111827;
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --color-surface: #111827;
  --color-foreground: #f9fafb;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme]) {
    color-scheme: dark;
    --color-surface: #111827;
    --color-foreground: #f9fafb;
  }
}
```

Rules:

* Components reference tokens. They do not know whether dark mode is active
* Prefer `prefers-color-scheme` — browser-native, zero JS
* Manual toggle uses a cookie (server-readable) — not JS-managed component state
* A layout that reads the cookie makes every page using it request-dependent: those pages must render on demand and stay out of shared caches (crz: Rendering Mode). A prerendered page is built without cookies, so it uses a layout that does not read the cookie, follows `prefers-color-scheme` only, and carries no toggle — it could not show the saved choice
* The server cannot see the OS preference, so the toggle offers every choice — Light, Dark, and System, which deletes the cookie and returns to `prefers-color-scheme` — and marks the saved one with `aria-pressed`. A single button flipping the saved value would offer "Dark" on a page already dark by OS preference
* The toggle posts to its own page, never to the current one: a POST there would run that page's own POST branch, and the response would be the page itself, which a reload resubmits. The redirect back keeps the page's path and query, but it is a reload: anything typed and not submitted is lost, so the toggle does not sit beside a form in progress. With auth required, `/theme` is a public route if signed-out visitors can use the toggle
* `/theme` reads only form fields it validates, and a body that is not a form redirects home instead of throwing. `back` comes from the request, so it is resolved against the request URL and followed only when it stays on the same origin with a pathname not starting `//`; anything else — another host, `//host`, `/\host`, `/.//host` — falls back to `/`
* The cookie follows crz's cookie rule (`HttpOnly`, `Secure`, `SameSite=Lax`), and the deletion repeats the same `path` so the browser removes it. Safari may not keep a `Secure` cookie on `http://localhost`; serve dev over HTTPS to test the toggle there
* `/theme` and `/` are written from the site root, which holds while `base` is `/`; with a non-root `base`, build them from `import.meta.env.BASE_URL`
* Never toggle dark mode by setting CSS Custom Property values in JS. Exception: transient preview before server-side persistence (e.g., showing the user what dark mode looks like before saving the cookie) is acceptable

## Responsive Design

Responsive design is CSS-native. No JS breakpoint detection.

* Use CSS media queries or container queries
* Tailwind: use responsive prefixes (`md:`, `lg:`) and container query prefixes (`@sm:`, `@lg:`)
* CSS Modules: use `@media` and `@container` blocks within module files
* Do not use `window.matchMedia()` in islands to control layout
* Tailwind v4 supports container queries natively — no plugin needed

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
