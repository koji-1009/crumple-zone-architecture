# Dark Mode — Manual Toggle

Part of the sieve skill. Section names in parentheses refer to SKILL.md.

The browser-native default is in SKILL.md (Dark Mode).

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

* Every token with a dark value is written three times: the light value in the first block, and the dark value in both the `[data-theme="dark"]` block and the `prefers-color-scheme` block
* A layout that reads the cookie makes every page using it request-dependent: those pages must render on demand and stay out of shared caches (crz: Rendering Mode). A prerendered page is built without cookies, so it uses a layout that does not read the cookie, follows `prefers-color-scheme` only, and carries no toggle — it could not show the saved choice
* The server cannot see the OS preference, so the toggle offers every choice — Light, Dark, and System, which deletes the cookie and returns to `prefers-color-scheme` — and marks the saved one with `aria-pressed`. A single button flipping the saved value would offer "Dark" on a page already dark by OS preference
* The toggle posts to its own page, never to the current one: a POST there would run that page's own POST branch, and the response would be the page itself, which a reload resubmits. The redirect back keeps the page's path and query, but it is a reload: anything typed and not submitted is lost, so the toggle does not sit beside a form in progress. With auth required, `/theme` is a public route if signed-out visitors can use the toggle
* `/theme` reads only form fields it validates, and a body that is not a form redirects home instead of throwing. `back` comes from the request, so it is resolved against the request URL and followed only when it stays on the same origin with a pathname not starting `//`; anything else — another host, `//host`, `/\host`, `/.//host` — falls back to `/`
* The cookie follows crz's cookie rule (`HttpOnly`, `Secure`, `SameSite=Lax`), and the deletion repeats the same `path` so the browser removes it. Safari may not keep a `Secure` cookie on `http://localhost`; serve dev over HTTPS to test the toggle there
* `/theme` and `/` are written from the site root, which holds while `base` is `/`; with a non-root `base`, build them with `withBase()` (crz: Navigation)
* Exception to the no-JS rule: transient preview before server-side persistence (e.g., showing the user what dark mode looks like before saving the cookie) may set CSS Custom Property values in JS
