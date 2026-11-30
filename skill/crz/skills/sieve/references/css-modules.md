# CSS Modules Pattern

Part of the sieve skill.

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
* Responsive rules use `@media` and `@container` blocks within the module file
