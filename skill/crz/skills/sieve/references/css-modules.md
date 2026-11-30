# CSS Modules Pattern

Part of the sieve skill.

For projects with a design system or strict visual specifications.

Tokens are plain CSS Custom Properties. Each size is defined explicitly (`--spacing-4: 1rem`), unlike Tailwind v4's single `--spacing` base value:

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
* Responsive rules use `@media` and `@container` blocks within the module file
