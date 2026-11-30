# Site-Root Targets and `base`

Part of the crz skill. Section names in parentheses refer to SKILL.md.

The rule itself is in SKILL.md (Navigation).

## Why Root Targets Break

The examples in the skill write targets from the site root for brevity (`/login`, `action="/logout"`, `Astro.redirect("/items")`, `window.location.assign("/items/...")`), which holds only while `base` is `/`. `Astro.redirect` and `context.redirect` send `Location` exactly as given, and the browser resolves a target that starts with `/` against the origin, so once `base` changes, a hard-coded target points outside `base`.

Whether that breaks depends on where it runs: the dev server and a reverse proxy that forwards only `base` to the app answer it with a 404 or another site, and prerendered pages live only under `base`, but an on-demand route on an adapter that receives every path still matches it, because Astro also matches a path without `base`. The bug can then pass in production and surface only behind a proxy or in dev. This is why every root target is built from `import.meta.env.BASE_URL` whatever `base` is today.

## Building a Target

* The form is `` `${import.meta.env.BASE_URL.replace(/\/$/, "")}/login` ``, and the root target is `import.meta.env.BASE_URL` itself. `BASE_URL` may or may not end in a slash, depending on `base` and `trailingSlash`
* The target ends in `/` where Astro's own paths do — under `trailingSlash: "always"`, or `"ignore"` with `build.format: "directory"` — except one that names a file (`/rss.xml`), which never takes the slash
* A path taken from `Astro.url`, `context.url`, or `getActionPath()` already carries `base` and is used as is
* Targets that keep the current page's path stay as they are: a form without `action`, a form posting to `action="?"`, a query-only target (`action={actions.createItem}`, which renders as `?_action=...`), and an island's `actions.*()` call, whose URL Astro builds from `BASE_URL`

## The Incoming Side

The incoming side is the opposite: `context.url.pathname` keeps `base`, while route patterns never include it. The middleware therefore decides on `context.routePattern` (SKILL.md: Security Boundary), and compares `context.url.pathname` only with a value that already carries `base` (`getActionPath()`). A check written against root paths on `context.url.pathname` would treat `/app/login` as gated, and once the redirect target carries `base`, redirect it to itself.
