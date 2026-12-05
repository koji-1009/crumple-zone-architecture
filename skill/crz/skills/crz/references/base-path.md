# Site-Root Targets and `base`

Part of the crz skill. Section names in parentheses refer to SKILL.md.

## Why Root Targets Break

The examples in the skill write targets from the site root for brevity (`/login`, `action="/logout"`, `Astro.redirect("/items")`, `window.location.assign("/items/...")`), which holds only while `base` is `/`. `Astro.redirect` and `context.redirect` send `Location` exactly as given, and the browser resolves a target that starts with `/` against the origin, so once `base` changes, a hard-coded target points outside `base`.

Whether that breaks depends on where it runs: the dev server and a reverse proxy that forwards only `base` to the app answer it with a 404 or another site, and prerendered pages live only under `base`, but an on-demand route on an adapter that receives every path still matches it, because Astro also matches a path without `base`. The bug can then pass in production and surface only behind a proxy or in dev. This is why every root target is built with `withBase()` whatever `base` is today.

## Building a Target

`withBase()` and where it lives are in SKILL.md (Navigation). Why its parts hold:

* `base` (the same value as `import.meta.env.BASE_URL`) ends in `/` under `trailingSlash: "always"` and does not under `"never"`, whatever `base` was written as; under `"ignore"` it can be either. `withBase()` strips it once and adds the trailing `/` itself, so no caller joins `base` and a path or decides the trailing `/`. The root is `base` as is: with `base: "/docs/"` the dev server answers `/docs` with a 404, while production on-demand routes accept it, so a stripped root would break only in dev
* The trailing `/` goes on the pathname, before `?` or `#`, so a query or fragment is kept as given
* A last segment with an extension (`/rss.xml`, `/favicon.svg`) names a file and never gets a trailing `/`. A page whose last segment contains a dot (`/releases/v1.2`, a slug such as `john.doe`) keeps `trailingSlash`, but Astro neither redirects nor shows the dev warning for a path with an extension: under `"always"` the form without `/` is a 404. Write such a target with the trailing `/` (`withBase("/releases/v1.2/")`), which `withBase()` keeps wherever the target ends in `/`
* `action={actions.createItem}` renders as a query-only target (`?_action=...`), and an island's `actions.*()` call builds its URL from `BASE_URL`, so neither goes through `withBase()`

## Combinations with `trailingSlash` and `build.format`

`trailingSlash` decides which form of a URL Astro's router matches, and `build.format` decides which form a prerendered page is written as. `withBase()` follows the form Astro's own paths take:

| `trailingSlash` | `build.format`          | `base` (`/docs` or `/docs/` written) | `withBase("/login")` | `withBase("/items?page=2")` | `withBase("/rss.xml")` | `withBase("/")` |
| --------------- | ----------------------- | ------------------------------------ | -------------------- | --------------------------- | ---------------------- | --------------- |
| `"always"`      | any                     | `/docs/`                             | `/docs/login/`       | `/docs/items/?page=2`       | `/docs/rss.xml`        | `/docs/`        |
| `"never"`       | any                     | `/docs`                              | `/docs/login`        | `/docs/items?page=2`        | `/docs/rss.xml`        | `/docs`         |
| `"ignore"`      | `"directory"` (default) | as written                           | `/docs/login/`       | `/docs/items/?page=2`       | `/docs/rss.xml`        | as written      |
| `"ignore"`      | `"file"`, `"preserve"`  | as written                           | `/docs/login`        | `/docs/items?page=2`        | `/docs/rss.xml`        | as written      |

With `base: "/"` the prefix is empty: `withBase("/login")` is `/login/` or `/login` by the same rows, and `withBase("/")` is `/` in every row.

Why the trailing `/` must match:

* `"always"` and `"never"` match only their own form. In production a GET to an on-demand page in the other form is redirected with a 301 (a 308 for other methods), so a form `action` or `fetch` target in the wrong form costs a redirect, and in dev it shows a warning page instead of the route
* `"ignore"` matches both forms, but a prerendered page exists only in the form `build.format` writes (`login/index.html` under `"directory"`, `login.html` under `"file"`), and the host decides how the other form is answered. Under `"preserve"` the form follows the source file — `login.astro` becomes `login.html`, `login/index.astro` becomes `login/index.html` — and `withBase()` uses the form without `/`, so a prerendered page from an `index.astro` other than the root is the exception that depends on the host
* Trailing slashes on prerendered pages are handled by the host under every setting and may not follow `trailingSlash`. Set `trailingSlash: "always"` with `build.format: "directory"` and `"never"` with `"file"`, so that dev, the build, and the host agree on one form

Changing `trailingSlash` or `build.format` changes every target at once through `withBase()`; a target written by hand instead keeps the old form.

## The Incoming Side

The incoming side is the opposite: `context.url.pathname` keeps `base`, while route patterns never include it. The middleware therefore decides on `context.routePattern` (SKILL.md: Navigation; [middleware.md](middleware.md), Allowlists), and compares `context.url.pathname` only with a value that already carries `base` (`getActionPath()`). A check written against root paths on `context.url.pathname` would treat `/app/login` as gated, and once the redirect target carries `base`, redirect it to itself.
