# Site-Root Targets and `base`

Part of the crz skill. Section names in parentheses refer to SKILL.md.

## Why Root Targets Break

The examples in the skill write targets from the site root for brevity (`/login`, `action="/logout"`, `Astro.redirect("/items")`, `window.location.assign("/items/...")`), which holds only while `base` is `/`. `Astro.redirect` and `context.redirect` send `Location` exactly as given, and the browser resolves a target that starts with `/` against the origin, so once `base` changes, a hard-coded target points outside `base`.

Whether that breaks depends on where it runs: the dev server and a reverse proxy that forwards only `base` to the app answer it with a 404 or another site, and prerendered pages live only under `base`, but an on-demand route on an adapter that receives every path still matches it, because Astro also matches a path without `base`. The bug can then pass in production and surface only behind a proxy or in dev. This is why every root target is built with `withBase()` whatever `base` is today.

## Building a Target

`withBase()` and where it lives are in SKILL.md (Navigation). Astro's guidance is that every internal URL carries `base` as a prefix, read from `import.meta.env.BASE_URL`; Astro has no helper that joins the two, and its own URL examples build with `new URL(path, Astro.url)`. Why the parts of `withBase()` hold:

* A relative reference resolved against a URL whose path ends in `/` stays under that path: `new URL("login/", "http://x/docs/")` is `/docs/login/`. Against `/docs` the last segment is replaced and `base` is lost (`/login/`), so `withBase()` needs `BASE_URL` to end in `/`, and throws at import when it does not
* `BASE_URL` follows `trailingSlash`, whatever `base` was written as: under `"always"` it ends in `/`, under `"never"` it does not; under the default `"ignore"` it keeps `base` as written. So a project with a non-root `base` sets `trailingSlash: "always"` with the default `build.format: "directory"` — the pairing Astro recommends so dev and the build agree — and `withBase()` works under it. With `base: "/"` `BASE_URL` is `/` under every setting
* The path is written without a leading `/`: `/login` is resolved from the origin and drops `base`
* Only the path, query, and fragment are returned. `Astro.url` is a localhost URL in dev, and for a prerendered page without `site`, and a proxy can give the app an internal host; the origin only anchors the resolution
* The query goes through `searchParams`, and a dynamic segment through `encodeURIComponent()`, which escapes `/`, `?`, `#`, and `:` but leaves a value that is exactly `.` or `..` as is: resolution collapses it (`items/../` becomes the root), so the caller rejects such a value
* `action={actions.createItem}` renders as a query-only target (`?_action=...`), and an island's `actions.*()` call builds its URL from `BASE_URL`, so neither goes through `withBase()`

## Trailing `/` on Targets

Under `trailingSlash: "always"`, and under `"ignore"` with `build.format: "directory"`, a page target ends in `/` (`login/`, `items/`, the root `""`), and a target that names a file does not (`rss.xml`, `favicon.svg`): Astro matches an endpoint with an extension only without `/`. Under `"never"`, which keeps `BASE_URL` ending in `/` only with `base: "/"`, a page target has no `/` (`login`), since `"never"` matches only that form.

* `"always"` matches only the form with `/`. In production a GET to an on-demand page without it is redirected with a 301 (a 308 for other methods), so a form `action` or `fetch` target without `/` costs a redirect, and in dev it shows a warning page instead of the route
* A page whose last segment contains a dot (`releases/v1.2/`, a slug such as `john.doe`) still needs the `/`: Astro neither redirects nor shows the dev warning for a path with an extension, so the form without `/` is a 404
* Trailing slashes on prerendered pages are handled by the host and may not follow `trailingSlash`; `build.format: "directory"` writes them as `login/index.html`, the form the targets use

## The Incoming Side

The incoming side is the opposite: `context.url.pathname` keeps `base`, while route patterns never include it. The middleware therefore decides on `context.routePattern` (SKILL.md: Navigation; [middleware.md](middleware.md), Allowlists), and compares `context.url.pathname` only with a value that already carries `base` (`getActionPath()`). A check written against root paths on `context.url.pathname` would treat `/app/login` as gated, and once the redirect target carries `base`, redirect it to itself.
