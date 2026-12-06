# Site-Root Targets and `base`

Part of the crz skill. Section names in parentheses refer to SKILL.md.

## Why Root Targets Break

The examples in the skill write targets from the site root for brevity (`/login`, `action="/logout"`, `Astro.redirect("/items")`, `window.location.assign("/items/...")`) as shorthand for a `route()` call; written literally they also miss the trailing `/` that `"always"` requires. `Astro.redirect` and `context.redirect` send `Location` exactly as given, and the browser resolves a target that starts with `/` against the origin, so once `base` changes, a hard-coded target points outside `base`.

Whether that breaks depends on where it runs: the dev server answers a navigation outside `base` (a request accepting HTML) with a 404 page, a reverse proxy that forwards only `base` to the app answers it with a 404 or another site, and prerendered pages live only under `base`, but an on-demand route on an adapter that receives every path still matches it, because Astro also matches a path without `base`, and so does the dev server for a request that does not accept HTML (an in-page `fetch()`, a webhook sender). The bug can then pass in production and surface only behind a proxy or in dev. This is why every root target is built with `route()` whatever `base` is today.

## Building a Target

How `route()` is called, and from where, is in SKILL.md (Navigation). Astro's guidance is that every internal URL carries `base` as a prefix, read from `import.meta.env.BASE_URL`. Astro has no general route builder (`getRelativeLocaleUrl` needs `i18n` and adds a locale, `getActionPath()` covers only Actions), and does not prescribe how to join; using the URL API is this skill's rule. The project writes the version for its `trailingSlash`; this one is for `"always"`, and the lines that differ under `"never"` follow it.

```ts
// src/shared/lib/route.ts (trailingSlash: "always")

// Allowlists. A segment or query key is one path segment, never "." or "..": no "/", "\", "%", ":", or leading ".".
// An element id holds what github-slugger keeps in Astro's heading ids: alphabetic characters (Ⓐ included), marks, digits, connector punctuation ("_", "＿"), "-".
// It excludes ":" and "~", which the hash setter keeps, so no id forms a ":~:" text directive.
const SEGMENT = /^[A-Za-z0-9_-][A-Za-z0-9._-]*$/;
const ID = /^[\p{Alphabetic}\p{M}\p{N}\p{Pc}-]+$/u;

// Returns the string it tested: exec() reads null as "null", which join() would write as "".
function allow(pattern: RegExp, value: string): string {
  const match = pattern.exec(value);
  if (match === null) throw new TypeError(`Not allowed in a target: ${JSON.stringify(value)}`);
  return match[0];
}

// BASE_URL ends in "/" under "always" (/docs/), so segments resolve under it.
// The origin is a placeholder: only the path, query, and fragment are returned.
const BASE = new URL(import.meta.env.BASE_URL, "http://base.invalid");

/** route(["items", id]), route([]) for the root, { search: { q } }, { hash: "install" }. */
export function route(
  segments: readonly string[],
  options: { search?: Record<string, string>; hash?: string } = {},
): string {
  // Array.from, not map: map skips the holes of a sparse array, which join() would write as "".
  // The last "" ends every page in "/", and [] gives "", which resolves to the root.
  const path = [...Array.from(segments, (segment) => allow(SEGMENT, segment)), ""].join("/");
  const url = new URL(path, BASE);
  // A query value is any text: searchParams escapes it, so it cannot add a parameter or reach the path.
  for (const [key, value] of Object.entries(options.search ?? {})) url.searchParams.append(allow(SEGMENT, key), value);
  if (options.hash !== undefined) url.hash = allow(ID, options.hash);
  return url.pathname + url.search + url.hash;
}
```

A project under `"always"` that links a file endpoint (`rss.xml`, `blog/rss.xml`), which Astro matches only without `/`, adds a function for it beside `route()`:

```ts
/** file(["rss.xml"]), file(["blog", "rss.xml"]) */
export const file = (segments: readonly string[]): string =>
  new URL(Array.from(segments, (segment) => allow(SEGMENT, segment)).join("/"), BASE).pathname;
```

Under `"never"`, no target ends in `/`, so `route()` builds a file target too, and `BASE_URL` has no trailing `/` except at the root:

```ts
// BASE_URL has no trailing "/" under "never" (/docs) except at the root, and against /docs, "login" would replace "docs".
const BASE_URL = import.meta.env.BASE_URL;
const BASE = new URL(BASE_URL.endsWith("/") ? BASE_URL : `${BASE_URL}/`, "http://base.invalid");

/** route(["items", id]), route(["rss.xml"]), route([]) for the root, { search: { q } }, { hash: "install" }. */
export function route(
  segments: readonly string[],
  options: { search?: Record<string, string>; hash?: string } = {},
): string {
  const path = Array.from(segments, (segment) => allow(SEGMENT, segment)).join("/");
  // The root is BASE_URL itself.
  const url = new URL(path || BASE_URL, BASE);
  // ...search and hash as above
```

Why the parts of `route()` hold:

* `BASE_URL` is used as Astro gives it, in the form `trailingSlash` sets: `/docs/` under `"always"`, `/docs` under `"never"`, `/` at the root under both. The URL API joins paths only by resolving a relative reference, which replaces a last segment without a trailing `/` (`new URL("login", "http://x/docs")` is `/login`), so under `"never"` the segments resolve against `BASE_URL` with a `/` added. A non-ASCII `base` comes back percent-encoded
* The origin is a placeholder and only the path, query, and fragment are returned: the origin never changes the path, and the localhost origin `Astro.url` has in dev, or an internal host behind a proxy, cannot reach a `Location`. With no current URL to pass, an island calls `route()` during its server render as well as in the browser
* `route.ts` reads `import.meta.env.BASE_URL`, which carries Astro's `base` only under Astro's Vite setup; elsewhere Vite sets it to its own `base` (`/` by default). A module that also runs outside that setup, such as a pure React view rendered by Storybook or by a Vitest config not built with Astro's `getViteConfig()`, does not import `route.ts` and receives its targets as props
* Segments, not a path string: resolution interprets `..`, `%2e%2e`, `\`, a leading `/`, `//host`, and `scheme:`, so a value spliced into a path string can move the target off its route (an id of `..` turns `items/${id}/` into the root) or, as `..//evil.com` with `base: "/"`, return `//evil.com/`, which a browser follows as a redirect to another host. `route()` accepts only segments matching an allowlist of letters, digits, `-`, `_`, and `.` not in first position, so none of these can be formed, and the check runs in the helper instead of depending on each call site. A denylist of bad values is not enough: the URL parser also treats percent-encoded dots as dot segments and strips tabs and newlines
* Validate at the entry as well: Astro decodes the incoming path with `decodeURI` repeatedly, so `Astro.params` can hold `..` (from `%252e%252e`), and a value with `%` does not round-trip through a path. Checking the value's format where it enters answers "is this a valid id" with a 400 or 404; `route()` throwing marks a programmer error. A project with non-ASCII slugs or a segment such as `.well-known` widens `SEGMENT` deliberately, and the widened pattern still rejects `""`, `.`, `..`, `/`, `\`, `%`, and `:`
* A query value is any text, a search term included: `searchParams` escapes it, so it cannot add a parameter or reach the path. Query keys pass `SEGMENT`; a project whose filters repeat a key (`tag=a&tag=b`) lets `search` take an array for it. The element id passes `ID`, the characters of Astro's heading ids (github-slugger keeps alphabetic characters, marks, digits, and connector punctuation of any script, so `## インストール手順` gets the id `インストール手順`; every id it produces passes `ID`): the `hash` setter does not escape like `searchParams` and keeps `:~:`, which starts a text directive, so the allowlist leaves out `:` and `~`. A non-ASCII id is percent-encoded by the setter, and the browser looks for an element whose id is the fragment as written and then for the decoded one (HTML: "select the indicated part"), so the heading is found
* `allow()` returns the string it tested, and `Array.from` visits the holes of a sparse array. `astro build` does not type-check, so a `null`, an `undefined`, or a hole can arrive through an untyped value. `exec()` reads it as `"null"` or `"undefined"` while `join()` writes it as `""`, which would drop a segment or lead the path with `/` and leave `base`; returned as tested, it stays a segment named `null` or `undefined` under `base`
* A redirect whose `Location` carries a fragment lands on it; one without a fragment keeps the fragment of the URL the browser requested (RFC 9110, 10.2.2). The server never sees a fragment, so middleware cannot read one or carry it through a login redirect
* `action={actions.createItem}` renders as a query-only target (`?_action=...`), and an island's `actions.*()` call builds its URL from `BASE_URL`, so neither goes through `route()`

## `trailingSlash`: `"always"` or `"never"`

SKILL.md (Navigation) requires one of the two and leaves the choice to the project. This is a convention: Astro accepts its default `"ignore"`, and `route.ts` is written for the chosen setting without checking it. Switching settings means rewriting `route.ts`, besides changing every public URL.

* Why not `"ignore"`: every page matches with and without `/`, with no redirect, and `context.url.pathname` differs between the two; Astro's own links disagree (with `build.format: "directory"` the route generator for paginate and config redirects adds no `/` while `getActionPath()` does); and `BASE_URL` keeps `base` as typed. Under `"always"` all of Astro's links end in `/`, under `"never"` none do, with one exception: with a `base` other than `/`, `paginate()` writes the first page of a route at the site root as `base` with `/` (`/docs/`, which dev answers with a 404 page and production redirects), so that link uses `route([])`
* Astro's docs suggest, without requiring it, `"always"` with `build.format: "directory"` and `"never"` with `"file"`, so dev and the build agree; a new project follows that, and an existing project on another combination keeps it, since `build.format` decides the output files (`login/index.html` or `login.html`). Under `"file"`, `Astro.url.pathname` of a prerendered page carries `.html` at build (`/docs/login.html`, the root `/docs/index.html`) while dev shows `/docs/login`, so on a prerendered page a target is built with `route()`, not from `Astro.url.pathname`. When the adapter sets `"directory"`, `"never"` pairs with `"directory"`, which needs a host that answers `/login` with `login/index.html` instead of redirecting to `/login/`; whether the host does is checked in its settings by the project.
* Framework routes (`/_actions/`, `/_server-islands/`, `/_image`) follow the setting on their own, and `context.routePattern` never carries a trailing `/`, so middleware allowlists do not change

## Trailing `/` on Targets

Under `"always"` every page target ends in `/` (`/docs/login/`); under `"never"` none does (`/docs/login`). The root is `base` itself. Under `"always"`, a file endpoint (`rss.xml`) gets no `/`, since Astro matches an endpoint with an extension only without `/`, so it is built with `file()`, not `route()`. The caller says which kind a target is, because a page can have a dot in its last segment.

* Each setting matches only its own form. In production a GET to an on-demand page in the other form is redirected with a 301 (a 308 for other methods), so a form `action` or `fetch` target in the wrong form costs a redirect, and in dev it is a 404 page instead of the route
* An endpoint without an extension (`pages/api/webhook.ts`) follows the setting too: register it with an external sender in that form (`/api/webhook/` under `"always"`), since a POST in the other form gets a 308 in production and a 404 page in dev
* Under `"always"`, a page whose last segment contains a dot (`releases/v1.2`, a slug such as `john.doe`) still needs the `/`: Astro neither redirects nor shows the dev warning for a path with an extension, so the form without `/` is a 404. This is why the caller chooses `file()`, not a guess from the extension
* Trailing slashes on prerendered pages are handled by the host and may not follow `trailingSlash`

## Where `route()` Cannot Run

* `redirects` in `astro.config`: Astro matches the key under `base`, so it is written without it (`"/old"` answers `/docs/old/`; `"/docs/old"` answers `/docs/docs/old/`), but never adds `base` to the destination, in dev, in the build, on demand, or in the redirect file an adapter writes. A destination that names a page of this site would hold `base` written by hand, and one with a parameter (`"/old/[id]"` to `"/docs/items/[id]/"`) fails the build under static output because it matches no route. A page at the old path that returns `Astro.redirect(route(["items", id]), status)` follows `base`, prerendered (with `getStaticPaths` when dynamic) or on demand, with `id` checked where it enters like any `Astro.params` value
* What reaches the browser: a redirect page on demand answers with an HTTP redirect and the status it is given; prerendered, it is a meta-refresh HTML file served with 200, so a redirect page whose status matters sets `prerender = false`, an exception to Rendering Mode's default. An adapter that writes `redirects` entries to the host's redirect file (Netlify's and Cloudflare's write `_redirects`) makes every entry a host rule answered without the server. On such a host the choice is the project's: a host rule (no server request, but a destination Astro writes without `base`; check the generated file for a parameterised one, whose target is the destination's output file) or a redirect page (follows `base` and the middleware). Ask when it is not settled
* Unlike a `redirects` entry, which runs no middleware, a redirect page passes the auth gate like any route: with authentication, its pattern goes into `isPublicRoute` when it is prerendered (the build fails otherwise) and when it is on demand with a public destination (otherwise a signed-out visitor is sent to the login page instead) ([middleware.md](middleware.md))
* E2E tests run outside Astro's Vite setup and address pages relative to Playwright's `baseURL`, which carries `base` and changes with it: see [testing.md](testing.md)
* Astro adds `base` to nothing in a Markdown page's links or in a `public/` file: both are emitted as written (`[Login](/login)` renders `href="/login"`, a web manifest keeps `"start_url": "/"`). This skill sets no rule for them; when `base` is not `/` and such a file names a page of this site, raise it with the user

## The Incoming Side

The incoming side is the opposite: `context.url.pathname` keeps `base`, while route patterns never include it. The middleware therefore decides on `context.routePattern` (SKILL.md: Navigation; [middleware.md](middleware.md), Allowlists), and compares `context.url.pathname` only with a value that already carries `base` (`getActionPath()`). A check written against root paths on `context.url.pathname` would treat `/app/login` as gated, and once the redirect target carries `base`, redirect it to itself.
