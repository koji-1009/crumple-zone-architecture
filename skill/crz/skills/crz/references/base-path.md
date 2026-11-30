# Site-Root Targets and `base`

Part of the crz skill. Section names in parentheses refer to SKILL.md.

## Why Root Targets Break

The examples in the skill write targets from the site root for brevity (`/login`, `action="/logout"`, `Astro.redirect("/items")`, `window.location.assign("/items/...")`), which holds only while `base` is `/`. `Astro.redirect` and `context.redirect` send `Location` exactly as given, and the browser resolves a target that starts with `/` against the origin, so once `base` changes, a hard-coded target points outside `base`.

Whether that breaks depends on where it runs: the dev server and a reverse proxy that forwards only `base` to the app answer it with a 404 or another site, and prerendered pages live only under `base`, but an on-demand route on an adapter that receives every path still matches it, because Astro also matches a path without `base`. The bug can then pass in production and surface only behind a proxy or in dev. This is why every root target is built from `import.meta.env.BASE_URL` whatever `base` is today.

## Building a Target

How to build a target is in SKILL.md (Navigation). Why its parts hold: the form strips a trailing slash because `BASE_URL` may or may not end in one, depending on `base` and `trailingSlash`. `action={actions.createItem}` renders as a query-only target (`?_action=...`), and an island's `actions.*()` call builds its URL from `BASE_URL`, so neither needs `base` added.

## The Incoming Side

The incoming side is the opposite: `context.url.pathname` keeps `base`, while route patterns never include it. The middleware therefore decides on `context.routePattern` (SKILL.md: Navigation; [middleware.md](middleware.md), Allowlists), and compares `context.url.pathname` only with a value that already carries `base` (`getActionPath()`). A check written against root paths on `context.url.pathname` would treat `/app/login` as gated, and once the redirect target carries `base`, redirect it to itself.
