# Site-Root Targets and `base`

Part of the crz skill. Section names in parentheses refer to SKILL.md.

## Why Root Targets Break

The examples in the skill write targets from the site root for brevity (`/login`, `action="/logout"`, `Astro.redirect("/items")`, `window.location.assign("/items/...")`), which holds only while `base` is `/`. `Astro.redirect` and `context.redirect` send `Location` exactly as given, and the browser resolves a target that starts with `/` against the origin, so once `base` changes, a hard-coded target points outside `base`.

Whether that breaks depends on where it runs: the dev server and a reverse proxy that forwards only `base` to the app answer it with a 404 or another site, and prerendered pages live only under `base`, but an on-demand route on an adapter that receives every path still matches it, because Astro also matches a path without `base`. The bug can then pass in production and surface only behind a proxy or in dev. This is why every root target is built with `route()` whatever `base` is today.

## Building a Target

`route()` and where it lives are in SKILL.md (Navigation). Astro's guidance is that every internal URL carries `base` as a prefix, read from `import.meta.env.BASE_URL`. Astro has no general route builder (`getRelativeLocaleUrl` needs `i18n` and adds a locale, `getActionPath()` covers only Actions), and does not prescribe how to join; using the URL API is this skill's rule. Why the parts of `route()` hold:

* A relative reference resolved against a URL whose path ends in `/` stays under that path: `new URL("login/", "http://x/docs/")` is `/docs/login/`. Against `/docs` the last segment is replaced and `base` is lost (`/login/`), so `route()` needs `BASE_URL` to end in `/`, and throws at import when it does not
* `BASE_URL` follows `trailingSlash`, whatever `base` was written as: under `"always"` it ends in `/`, under `"never"` it does not; under the default `"ignore"` it keeps `base` as written. So a project with a non-root `base` sets `trailingSlash: "always"` with the default `build.format: "directory"` — the pairing Astro recommends so dev and the build agree. With `base: "/"` `BASE_URL` is `/` under every setting
* The origin is a placeholder and only the path and query are returned: `BASE_URL` is an absolute path, so the origin never changes the result, and the localhost origin `Astro.url` has in dev, or an internal host behind a proxy, cannot reach a `Location`. With no current URL to pass, an island calls `route()` during its server render as well as in the browser
* Segments, not a path string: resolution interprets `..`, `%2e%2e`, `\`, a leading `/`, `//host`, and `scheme:`, so a value spliced into a path string can move the target off its route (an id of `..` turns `items/${id}/` into the root) or, as `..//evil.com` with `base: "/"`, return `//evil.com/`, which a browser follows as a redirect to another host. `route()` accepts only segments matching an allowlist of letters, digits, `-`, `_`, and `.` not in first position, so none of these can be formed, and the check runs in the helper instead of depending on each call site. A denylist of bad values is not enough: the URL parser also treats percent-encoded dots as dot segments and strips tabs and newlines
* Validate at the entry as well: Astro decodes the incoming path with `decodeURI` repeatedly, so `Astro.params` can hold `..` (from `%252e%252e`), and a value with `%` does not round-trip through a path. Checking the value's format where it enters answers "is this a valid id" with a 400 or 404; `route()` throwing marks a programmer error. A value with no fixed format, such as a search term, goes in the query through `searchParams`, where no value can change the path. A project with non-ASCII slugs or a segment such as `.well-known` widens `SEGMENT` deliberately
* `action={actions.createItem}` renders as a query-only target (`?_action=...`), and an island's `actions.*()` call builds its URL from `BASE_URL`, so neither goes through `route()`

## Trailing `/` on Targets

`route()` adds the trailing `/` by Astro's own rule (`shouldAppendForwardSlash`): under `trailingSlash: "always"`, and under `"ignore"` with `build.format: "directory"`, a page target ends in `/` (`/docs/login/`); under `"never"`, possible only with `base: "/"`, it does not. The root is `base` itself. A target that names a file passes `{ file: true }` and gets no `/` (`rss.xml`): Astro matches an endpoint with an extension only without `/`. The caller says which kind a target is, because a page can have a dot in its last segment.

* `"always"` matches only the form with `/`. In production a GET to an on-demand page without it is redirected with a 301 (a 308 for other methods), so a form `action` or `fetch` target without `/` costs a redirect, and in dev it shows a warning page instead of the route
* A page whose last segment contains a dot (`releases/v1.2`, a slug such as `john.doe`) still needs the `/`: Astro neither redirects nor shows the dev warning for a path with an extension, so the form without `/` is a 404. This is why `{ file: true }` is stated by the caller, not guessed from the extension
* Trailing slashes on prerendered pages are handled by the host and may not follow `trailingSlash`; `build.format: "directory"` writes them as `login/index.html`, the form the targets use

## The Incoming Side

The incoming side is the opposite: `context.url.pathname` keeps `base`, while route patterns never include it. The middleware therefore decides on `context.routePattern` (SKILL.md: Navigation; [middleware.md](middleware.md), Allowlists), and compares `context.url.pathname` only with a value that already carries `base` (`getActionPath()`). A check written against root paths on `context.url.pathname` would treat `/app/login` as gated, and once the redirect target carries `base`, redirect it to itself.
