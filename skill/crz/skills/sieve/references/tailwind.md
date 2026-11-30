# Tailwind Pattern

Part of the sieve skill.

For projects prioritizing development speed or where design emerges during implementation. Uses Tailwind v4 with `@tailwindcss/vite` plugin.

Tokens are defined via `@theme` in the CSS entry point. Values declared in `@theme` are compiled to `:root` CSS Custom Properties and simultaneously generate utility classes. The entry point serves as both the Tailwind import and the token definition:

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

  /* Spacing — one base value; sizes are calculated (`p-4` = `calc(var(--spacing) * 4)`) */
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
* Extract repeated class combinations into Astro components — not `@apply`. `@apply` extracts utility classes back into CSS, a round trip that solves nothing, and creates shared style definitions where changing one affects every component that references it. `@theme` values are CSS Custom Properties: custom CSS uses `var()` directly
* Use `@tailwindcss/vite` plugin for Astro projects (Vite-native)
* Responsive rules use responsive prefixes (`md:`, `lg:`) and container query prefixes (`@sm:`, `@lg:`). Tailwind v4 supports container queries natively — no plugin needed

## With UI Libraries

When using a UI library (shadcn/ui, etc.) with Tailwind:

* Verify the library supports Tailwind v4. Libraries built for v3 use incompatible configuration (`tailwind.config.js`, `@apply`) — do not adopt them
* Customize through the library's theme mechanism (CSS variables for shadcn/ui)
* Do not override library component styles from outside — customize tokens instead
* Wrap library components in Astro components to add project-specific defaults
* Library components live in `components/ui/`. Project components use them as building blocks
