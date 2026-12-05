# Site-Root Targets and `base`

Part of the crz skill. Section names in parentheses refer to SKILL.md.

## Why Root Targets Break

The examples in the skill write targets from the site root for brevity (`/login`, `action="/logout"`, `Astro.redirect("/items")`, `window.location.assign("/items/...")`) as shorthand for a `route()` call; written literally they also miss the trailing `/` that `"always"` requires. `Astro.redirect` and `context.redirect` send `Location` exactly as given, and the browser resolves a target that starts with `/` against the origin, so once `base` changes, a hard-coded target points outside `base`.

Whether that breaks depends on where it runs: the dev server answers a navigation outside `base` (a request accepting HTML) with a 404 page, a reverse proxy that forwards only `base` to the app answers it with a 404 or another site, and prerendered pages live only under `base`, but an on-demand route on an adapter that receives every path still matches it, because Astro also matches a path without `base`, and so does the dev server for a request that does not accept HTML (an in-page `fetch()`, a webhook sender). The bug can then pass in production and surface only behind a proxy or in dev. This is why every root target is built with `route()` whatever `base` is today.

## Building a Target

How `route()` is called, and from where, is in SKILL.md (Navigation). Astro's guidance is that every internal URL carries `base` as a prefix, read from `import.meta.env.BASE_URL`. Astro has no general route builder (`getRelativeLocaleUrl` needs `i18n` and adds a locale, `getActionPath()` covers only Actions), and does not prescribe how to join; using the URL API is this skill's rule.

```ts
// src/shared/lib/route.ts
import { trailingSlash } from "astro:config/client";

// SKILL.md (Navigation): "always" or "never", chosen by the project; Astro's default "ignore" is refused.
if (trailingSlash !== "always" && trailingSlash !== "never") {
  throw new Error('route() needs trailingSlash: "always" or "never" in astro.config');
}
// A placeholder origin: only the path, query, and fragment leave this module.
const ROOT = "http://base.invalid/";
// One path segment with no URL syntax: rules out "", ".", "..", "/", "\", "%", "?", "#", ":", and whitespace.
const SEGMENT = /^[A-Za-z0-9_-][A-Za-z0-9._-]*$/;

function assertSegment(segment: string): void {
  // typeof first: test() would read undefined as "undefined", while join() writes it as "".
  if (typeof segment !== "string" || !SEGMENT.test(segment)) {
    throw new TypeError(`Not a path segment: ${JSON.stringify(segment)}`);
  }
}

// base's own segments, read from the parsed URL: "/" gives [], "/docs" and "/docs/" give ["docs"].
const baseSegments = new URL(import.meta.env.BASE_URL, ROOT).pathname.split("/").filter((s) => s !== "");
baseSegments.forEach(assertSegment);

/** Builds a path under base: route(["items", id]), route([]) for the root, { file: true } for rss.xml, { hash: "install" } for an element id. */
export function route(
  segments: readonly string[],
  options: { search?: ConstructorParameters<typeof URLSearchParams>[0]; hash?: string; file?: boolean } = {},
): string {
  // Array check first: a string is iterable, so route("login") would pass each letter as a segment.
  if (!Array.isArray(segments)) throw new TypeError(`Not a segment array: ${JSON.stringify(segments)}`);
  // for...of, not forEach: forEach skips the holes of a sparse array, which join() writes as "".
  for (const segment of segments) assertSegment(segment);
  if (options.file && segments.length === 0) throw new TypeError("A file target needs a file name");
  const { hash } = options;
  let fragment: string | undefined;
  if (hash !== undefined) {
    const notId = new TypeError(`Not an element id: ${JSON.stringify(hash)}`);
    // An element id without "#". typeof first: an untyped caller's null or number would become "#null" or "#5"; "" would drop the fragment.
    if (typeof hash !== "string" || hash === "" || hash.startsWith("#")) throw notId;
    // The setter alone drops tabs and newlines and leaves ":~:" as is; escaped, the fragment is printable ASCII and decodes to the id.
    // A lone surrogate has no UTF-8 form: encodeURIComponent's URIError becomes the same TypeError as other bad input.
    try {
      fragment = encodeURIComponent(hash);
    } catch {
      throw notId;
    }
  }
  const parts = [...baseSegments, ...segments];
  // Under "always" a page and the root end in "/"; a file (rss.xml) never does.
  if (trailingSlash === "always" && !options.file && parts.length > 0) parts.push("");
  const url = new URL(parts.join("/"), ROOT);
  if (options.search !== undefined) url.search = new URLSearchParams(options.search).toString();
  if (fragment !== undefined) url.hash = fragment;
  return url.pathname + url.search + url.hash;
}

// The root target is base itself, in the form Astro gave it.
if (route([]) !== import.meta.env.BASE_URL) {
  throw new Error(`route() cannot reproduce base ${JSON.stringify(import.meta.env.BASE_URL)}`);
}
```

Why the parts of `route()` hold:

* `BASE_URL` follows `trailingSlash`, whatever `base` was written as: `"always"` adds the trailing `/` (`/docs/`), `"never"` removes it (`/docs`, which is also the root target), and `"ignore"` keeps `base` as typed. Resolving a relative reference against `/docs` would replace its last segment and lose `base` (`new URL("login", "http://x/docs")` is `/login`), so `route()` does not resolve against `BASE_URL`: it reads `base`'s own segments from the parsed URL (`/docs` and `/docs/` both give `docs`), puts them before the caller's, and resolves the whole path against the placeholder origin's root. The result is the same under both settings except for the trailing `/`
* `base`'s segments pass the same allowlist as the caller's, so none can parse as a scheme or host when joined, and `route([])` must reproduce `BASE_URL` exactly; a `base` outside the allowlist (`/~user`) throws at import, and widening `SEGMENT` for it widens call-site segments too. A non-ASCII `base` is not supported: `route.ts` reads `base` from the parsed URL, which percent-encodes it (`/日本/` gives `%E6%97%A5%E6%9C%AC`), so widening `SEGMENT` does not pass it, and admitting `%` (which also readmits `%2e%2e`) still fails the check that `route([])` reproduces `BASE_URL`
* The origin is a placeholder and only the path, query, and fragment are returned: the origin never changes the path, and the localhost origin `Astro.url` has in dev, or an internal host behind a proxy, cannot reach a `Location`. With no current URL to pass, an island calls `route()` during its server render as well as in the browser
* `route.ts` imports `astro:config/client`, which only Astro's Vite setup resolves: a module that also runs outside it, such as a pure React view rendered by Storybook or by a Vitest config not built with Astro's `getViteConfig()`, cannot import `route.ts` and receives its targets as props
* Segments, not a path string: resolution interprets `..`, `%2e%2e`, `\`, a leading `/`, `//host`, and `scheme:`, so a value spliced into a path string can move the target off its route (an id of `..` turns `items/${id}/` into the root) or, as `..//evil.com` with `base: "/"`, return `//evil.com/`, which a browser follows as a redirect to another host. `route()` accepts only segments matching an allowlist of letters, digits, `-`, `_`, and `.` not in first position, so none of these can be formed, and the check runs in the helper instead of depending on each call site. A denylist of bad values is not enough: the URL parser also treats percent-encoded dots as dot segments and strips tabs and newlines
* Validate at the entry as well: Astro decodes the incoming path with `decodeURI` repeatedly, so `Astro.params` can hold `..` (from `%252e%252e`), and a value with `%` does not round-trip through a path. Checking the value's format where it enters answers "is this a valid id" with a 400 or 404; `route()` throwing marks a programmer error. A value with no fixed format, such as a search term, goes in the query through the `search` option (`URLSearchParams`), where no value can change the path. A project with non-ASCII slugs or a segment such as `.well-known` widens `SEGMENT` deliberately, and the widened pattern still rejects `""`, `.`, `..`, `/`, `\`, `%`, and `:`
* The fragment takes an element id, not an encoded fragment, and has no allowlist: the URL parser reads everything after `#` as fragment, so no value can change the path, query, or host. The setter alone does not keep every id: it drops tabs and newlines and a leading `#`, and leaves `:~:` as is, so a value could turn into a text directive. `route()` therefore escapes the id with `encodeURIComponent`, as `URLSearchParams` escapes a query value: the fragment is printable ASCII, so none can split the `Location` header, and it decodes to the id. The browser looks for an element whose id is the fragment as written and then for the decoded one (HTML: "select the indicated part"), so the id is found, a non-ASCII heading id included, unless another element on the page has the escaped form itself as its id (`100%25` beside `100%`). `""` (no fragment), a leading `#` (an id named `#install`), and a lone surrogate (no UTF-8 form) are caller mistakes and throw a `TypeError`, like a bad segment. A media fragment such as a PDF's `page=2` is not an element id: `=` would be escaped
* A redirect whose `Location` carries a fragment lands on it; one without a fragment keeps the fragment of the URL the browser requested (RFC 9110, 10.2.2). The server never sees a fragment, so middleware cannot read one or carry it through a login redirect
* `action={actions.createItem}` renders as a query-only target (`?_action=...`), and an island's `actions.*()` call builds its URL from `BASE_URL`, so neither goes through `route()`

## `trailingSlash`: `"always"` or `"never"`

SKILL.md (Navigation) requires one of the two and leaves the choice to the project; `route()` throws at import under the default `"ignore"`. Astro's config schema checks nothing about it.

* Why not `"ignore"`: every page matches with and without `/`, with no redirect, and `context.url.pathname` differs between the two; Astro's own links disagree (with `build.format: "directory"` the route generator for paginate and config redirects adds no `/` while `getActionPath()` does); and `BASE_URL` keeps `base` as typed. Under `"always"` all of Astro's links end in `/`, under `"never"` none do
* Astro's docs suggest, without requiring it, `"always"` with `build.format: "directory"` and `"never"` with `"file"`, so dev and the build agree; a new project follows that, and an existing project on another combination keeps it, since `build.format` decides the output files (`login/index.html` or `login.html`). Under `"file"`, `Astro.url.pathname` of a prerendered page carries `.html` at build (`/docs/login.html`, the root `/docs/index.html`) while dev shows `/docs/login`, so on a prerendered page a target is built with `route()`, not from `Astro.url.pathname`. When the adapter sets `"directory"`, `"never"` pairs with `"directory"`, which needs a host that answers `/login` with `login/index.html` instead of redirecting to `/login/`; whether the host does is checked in its settings by the project.
* Framework routes (`/_actions/`, `/_server-islands/`, `/_image`) follow the setting on their own, and `context.routePattern` never carries a trailing `/`, so middleware allowlists do not change

## Trailing `/` on Targets

Under `"always"` every page target ends in `/` (`/docs/login/`); under `"never"` none does (`/docs/login`). The root is `base` itself. A target that names a file passes `{ file: true }` and gets no `/` under either setting (`rss.xml`): Astro matches an endpoint with an extension only without `/`. The caller says which kind a target is, because a page can have a dot in its last segment, and the call sites stay the same if the project switches settings.

* Each setting matches only its own form. In production a GET to an on-demand page in the other form is redirected with a 301 (a 308 for other methods), so a form `action` or `fetch` target in the wrong form costs a redirect, and in dev it is a 404 page instead of the route
* An endpoint without an extension (`pages/api/webhook.ts`) follows the setting too: register it with an external sender in that form (`/api/webhook/` under `"always"`), since a POST in the other form gets a 308 in production and a 404 page in dev
* Under `"always"`, a page whose last segment contains a dot (`releases/v1.2`, a slug such as `john.doe`) still needs the `/`: Astro neither redirects nor shows the dev warning for a path with an extension, so the form without `/` is a 404. This is why `{ file: true }` is stated by the caller, not guessed from the extension
* Trailing slashes on prerendered pages are handled by the host and may not follow `trailingSlash`

## Where `route()` Cannot Run

* `redirects` in `astro.config`: Astro matches the key under `base`, so it is written without it (`"/old"` answers `/docs/old/`; `"/docs/old"` answers `/docs/docs/old/`), but never adds `base` to the destination, in dev, in the build, on demand, or in the redirect file an adapter writes. A destination that names a page of this site would hold `base` written by hand, and one with a parameter (`"/old/[id]"` to `"/docs/items/[id]/"`) fails the build under static output because it matches no route. A page at the old path that returns `Astro.redirect(route(["items", id]), status)` follows `base`, prerendered (with `getStaticPaths` when dynamic) or on demand, with `id` checked where it enters like any `Astro.params` value
* What reaches the browser: a redirect page on demand answers with an HTTP redirect and the status it is given; prerendered, it is a meta-refresh HTML file served with 200, so a redirect page whose status matters sets `prerender = false`, an exception to Rendering Mode's default. An adapter that writes `redirects` entries to the host's redirect file (Netlify's and Cloudflare's write `_redirects`) makes every entry a host rule answered without the server. On such a host the choice is the project's: a host rule (no server request, but a destination Astro writes without `base`; check the generated file for a parameterised one, whose target is the destination's output file) or a redirect page (follows `base` and the middleware). Ask when it is not settled
* Unlike a `redirects` entry, which runs no middleware, a redirect page passes the auth gate like any route: with authentication, its pattern goes into `isPublicRoute` when it is prerendered (the build fails otherwise) and when it is on demand with a public destination (otherwise a signed-out visitor is sent to the login page instead) ([middleware.md](middleware.md))
* E2E tests run outside Astro's Vite setup and address pages relative to Playwright's `baseURL`, which carries `base` and changes with it: see [testing.md](testing.md)
* Astro adds `base` to nothing in a Markdown page's links or in a `public/` file: both are emitted as written (`[Login](/login)` renders `href="/login"`, a web manifest keeps `"start_url": "/"`). This skill sets no rule for them; when `base` is not `/` and such a file names a page of this site, raise it with the user

## The Incoming Side

The incoming side is the opposite: `context.url.pathname` keeps `base`, while route patterns never include it. The middleware therefore decides on `context.routePattern` (SKILL.md: Navigation; [middleware.md](middleware.md), Allowlists), and compares `context.url.pathname` only with a value that already carries `base` (`getActionPath()`). A check written against root paths on `context.url.pathname` would treat `/app/login` as gated, and once the redirect target carries `base`, redirect it to itself.
