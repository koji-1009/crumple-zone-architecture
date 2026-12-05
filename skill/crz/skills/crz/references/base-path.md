# Site-Root Targets and `base`

Part of the crz skill. Section names in parentheses refer to SKILL.md.

## Why Root Targets Break

The examples in the skill write targets from the site root for brevity (`/login`, `action="/logout"`, `Astro.redirect("/items")`, `window.location.assign("/items/...")`) as shorthand for a `route()` call; written literally they also miss the trailing `/` that `"always"` requires. `Astro.redirect` and `context.redirect` send `Location` exactly as given, and the browser resolves a target that starts with `/` against the origin, so once `base` changes, a hard-coded target points outside `base`.

Whether that breaks depends on where it runs: the dev server and a reverse proxy that forwards only `base` to the app answer it with a 404 or another site, and prerendered pages live only under `base`, but an on-demand route on an adapter that receives every path still matches it, because Astro also matches a path without `base`. The bug can then pass in production and surface only behind a proxy or in dev. This is why every root target is built with `route()` whatever `base` is today.

## Building a Target

`route()` and where it lives are in SKILL.md (Navigation). Astro's guidance is that every internal URL carries `base` as a prefix, read from `import.meta.env.BASE_URL`. Astro has no general route builder (`getRelativeLocaleUrl` needs `i18n` and adds a locale, `getActionPath()` covers only Actions), and does not prescribe how to join; using the URL API is this skill's rule. Why the parts of `route()` hold:

* `BASE_URL` follows `trailingSlash`, whatever `base` was written as: `"always"` adds the trailing `/` (`/docs/`), `"never"` removes it (`/docs`, which is also the root target), and `"ignore"` keeps `base` as typed. Resolving a relative reference against `/docs` would replace its last segment and lose `base` (`new URL("login", "http://x/docs")` is `/login`), so `route()` does not resolve against `BASE_URL`: it reads `base`'s own segments from the parsed URL (`/docs` and `/docs/` both give `docs`), puts them before the caller's, and resolves the whole path against the placeholder origin's root. The result is the same under both settings except for the trailing `/`
* `base`'s segments pass the same allowlist as the caller's, so none can parse as a scheme or host when joined, and `route([])` must reproduce `BASE_URL` exactly; a `base` outside the allowlist (`/~user`, non-ASCII) throws at import, and widening `SEGMENT` for it widens call-site segments too
* The origin is a placeholder and only the path and query are returned: the origin never changes the path, and the localhost origin `Astro.url` has in dev, or an internal host behind a proxy, cannot reach a `Location`. With no current URL to pass, an island calls `route()` during its server render as well as in the browser
* Segments, not a path string: resolution interprets `..`, `%2e%2e`, `\`, a leading `/`, `//host`, and `scheme:`, so a value spliced into a path string can move the target off its route (an id of `..` turns `items/${id}/` into the root) or, as `..//evil.com` with `base: "/"`, return `//evil.com/`, which a browser follows as a redirect to another host. `route()` accepts only segments matching an allowlist of letters, digits, `-`, `_`, and `.` not in first position, so none of these can be formed, and the check runs in the helper instead of depending on each call site. A denylist of bad values is not enough: the URL parser also treats percent-encoded dots as dot segments and strips tabs and newlines
* Validate at the entry as well: Astro decodes the incoming path with `decodeURI` repeatedly, so `Astro.params` can hold `..` (from `%252e%252e`), and a value with `%` does not round-trip through a path. Checking the value's format where it enters answers "is this a valid id" with a 400 or 404; `route()` throwing marks a programmer error. A value with no fixed format, such as a search term, goes in the query through `searchParams`, where no value can change the path. A project with non-ASCII slugs or a segment such as `.well-known` widens `SEGMENT` deliberately
* `action={actions.createItem}` renders as a query-only target (`?_action=...`), and an island's `actions.*()` call builds its URL from `BASE_URL`, so neither goes through `route()`

## `trailingSlash`: `"always"` or `"never"`

SKILL.md (Navigation) requires one of the two and leaves the choice to the project; `route()` throws at import under the default `"ignore"`. Astro's config schema checks nothing about it.

* Why not `"ignore"`: every page matches with and without `/`, with no redirect, and `context.url.pathname` differs between the two; Astro's own links disagree (with `build.format: "directory"` the route generator for paginate and config redirects adds no `/` while `getActionPath()` does); and `BASE_URL` keeps `base` as typed. Under `"always"` all of Astro's links end in `/`, under `"never"` none do
* Astro pairs `"always"` with `build.format: "directory"` and `"never"` with `"file"` so dev and the build agree. Under `"file"`, `Astro.url.pathname` of a prerendered page carries `.html` at build (`/docs/login.html`, the root `/docs/index.html`) while dev shows `/docs/login`, so on a prerendered page a target is built with `route()`, not from `Astro.url.pathname`. The Vercel adapter forces `"directory"`, so a Vercel project on `"never"` uses `"never"` with `"directory"`, which needs a host that serves a directory index without the `/`; default Netlify (Pretty URLs) and default Cloudflare (`auto-trailing-slash`) redirect to the `/` form instead
* Framework routes (`/_actions/`, `/_server-islands/`, `/_image`) follow the setting on their own, and `context.routePattern` never carries a trailing `/`, so middleware allowlists do not change

## Trailing `/` on Targets

Under `"always"` every page target ends in `/` (`/docs/login/`); under `"never"` none does (`/docs/login`). The root is `base` itself. A target that names a file passes `{ file: true }` and gets no `/` under either setting (`rss.xml`): Astro matches an endpoint with an extension only without `/`. The caller says which kind a target is, because a page can have a dot in its last segment, and the call sites stay the same if the project switches settings.

* Each setting matches only its own form. In production a GET to an on-demand page in the other form is redirected with a 301 (a 308 for other methods), so a form `action` or `fetch` target in the wrong form costs a redirect, and in dev it is a 404 page instead of the route
* An endpoint without an extension (`pages/api/webhook.ts`) follows the setting too: register it with an external sender in that form (`/api/webhook/` under `"always"`), since a POST in the other form gets a 308 in production and a 404 page in dev
* Under `"always"`, a page whose last segment contains a dot (`releases/v1.2`, a slug such as `john.doe`) still needs the `/`: Astro neither redirects nor shows the dev warning for a path with an extension, so the form without `/` is a 404. This is why `{ file: true }` is stated by the caller, not guessed from the extension
* Trailing slashes on prerendered pages are handled by the host and may not follow `trailingSlash`

## The Incoming Side

The incoming side is the opposite: `context.url.pathname` keeps `base`, while route patterns never include it. The middleware therefore decides on `context.routePattern` (SKILL.md: Navigation; [middleware.md](middleware.md), Allowlists), and compares `context.url.pathname` only with a value that already carries `base` (`getActionPath()`). A check written against root paths on `context.url.pathname` would treat `/app/login` as gated, and once the redirect target carries `base`, redirect it to itself.
