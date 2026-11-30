# Post-Navigation Messages (Toast, Snackbar)

Part of the crz skill.

The typical case: the user saves, lands on the saved item's page, and sees "Saved." once. The server side of the mutation writes a message key into a one-shot cookie, the navigation carries it, middleware reads it on the next page request and deletes it once a page has rendered, and the layout renders the message. One module owns the keys and the cookie:

```typescript
// src/flash.ts
import type { AstroCookies } from "astro";

const FLASH_MESSAGES = {
  "item-saved": "Saved.",
  "item-deleted": "Deleted.",
} as const;

export type FlashKey = keyof typeof FLASH_MESSAGES;

// __Host-: the browser accepts the cookie only with Secure, Path=/ and no Domain
const COOKIE = "__Host-flash";
const SCOPE = { path: "/", secure: true } as const;

export function setFlash(cookies: AstroCookies, key: FlashKey) {
  cookies.set(COOKIE, key, { ...SCOPE, httpOnly: true, sameSite: "lax", maxAge: 60 });
}

export function readFlash(cookies: AstroCookies) {
  return cookies.get(COOKIE)?.value;
}

export function clearFlash(cookies: AstroCookies) {
  cookies.delete(COOKIE, SCOPE);
}

export function flashMessage(key: string | undefined) {
  return key && Object.hasOwn(FLASH_MESSAGES, key)
    ? FLASH_MESSAGES[key as FlashKey]
    : undefined;
}
```

The Action handler sets the key once the outcome is decided, and returns what the caller needs to navigate:

```typescript
// src/actions/index.ts — createItem, with `import { setFlash } from "../flash"`
handler: async (input, context) => {
  const user = context.locals.user;
  if (!user) throw new ActionError({ code: "UNAUTHORIZED" });
  const item = await saveItem(input, user);
  setFlash(context.cookies, "item-saved");
  return { id: item.id };
},
```

The caller navigates on success, as in the layer-2 and layer-3 examples in SKILL.md (Mutation Pattern): the form Action's page redirects, and an island assigns.

The middleware reads and clears the cookie. This replaces the final `return next()` of the `auth` middleware in [middleware.md](middleware.md) (in this directory), after the auth redirect; a project without authentication runs it as its own middleware after `cachePolicy`, as middleware.md describes:

```typescript
// middleware.ts — in `auth`, after the auth redirect, replacing the final `return next()`
// (imports readFlash and clearFlash from "./flash")
const headers = context.request.headers;
const dest = headers.get("sec-fetch-dest");
const isPageRequest =
  context.request.method === "GET" &&
  (dest === null || dest === "document") &&
  !headers.has("sec-purpose");
const flash = isPageRequest ? readFlash(context.cookies) : undefined;
context.locals.flash = flash;

const response = await next();
const redirected = response.status >= 300 && response.status < 400;
if (flash && !redirected) {
  clearFlash(context.cookies);
  // This response carries one user's message: keep it out of shared caches.
  response.headers.set("Cache-Control", "private, no-store");
  if (context.cache?.enabled) context.cache.set(false);
}
return response;
```

```astro
---
// shared/layout/Layout.astro
import { flashMessage } from "../../flash";
const message = flashMessage(Astro.locals.flash);
---
{message && <p role="status" class="flash">{message}</p>}
```

Every layout renders the message: middleware clears the cookie after any page renders.

A message the user must acknowledge — a failure reported after a redirect, a warning — takes the dismissible variant. The popover renders in the top layer, above every stacking context, and its close button is declarative:

```astro
{message && (
  <div id="flash" popover="manual" role="status">
    <p>{message}</p>
    <button type="button" popovertarget="flash" popovertargetaction="hide">Close</button>
  </div>
)}

<script>
  document.getElementById("flash")?.showPopover();
</script>
```

* A popover stays hidden until shown, and no attribute opens one on load, so the variant costs one line of layout script — the same exception as other openings no user action triggers. If the script does not run, only the message is lost
* `popover="manual"`, not `auto`: an auto popover closes when the user opens a menu or any other auto popover, and on any outside click

Rules:

* An Action that calls `setFlash` is a navigate-on-success Action, the same way an endpoint that redirects is. Its callers follow the navigation it implies — a redirect (layer 2) or `assign()` / `reload()` (layer 3). A caller that stays on the page shows the outcome in place and calls an Action that sets no flash; calling a navigate-on-success Action without navigating breaks its contract, and the message surfaces on a later, unrelated page
* The page a navigate-on-success Action lands on is on-demand and never served from a shared cache. A prerendered or cached response (a CDN or Astro's route cache) never reaches the middleware, so the cookie waits and surfaces on the next page that does. The response that renders the message is forced to `private, no-store` and opted out of Astro's route cache, even on a page that opted into sharing, so no shared cache stores one user's message. Both are needed: `Astro.cache.set()` and `routeRules` write the provider's CDN cache header after the middleware returns — `CDN-Cache-Control` for the memory provider, which reads and strips it, or a platform header such as `Netlify-CDN-Cache-Control` for a CDN provider — and `Cache-Control` does not override it
* The cookie carries a key, never the message text. `FlashKey` makes a setter naming a missing key a type error. The reader checks with `Object.hasOwn`, so a tampered cookie can only pick a message the app already has (a plain lookup would also match inherited keys such as `constructor`), and the rendered text is never user-controlled
* The `__Host-` prefix keeps a sibling subdomain from planting the cookie. The browser also rejects a deletion that lacks `Secure` or `Path=/`, so set and clear share one scope inside `flash.ts` — a mismatched clear leaves the message showing on every page until it expires. WebKit does not accept a `__Host-` cookie on `http://localhost`, so a dev server on plain HTTP loses the message in Safari; serve dev over HTTPS when testing it there
* Delete in middleware, after `next()`, and only when the response is not a redirect. A redirect — the auth redirect, or `Astro.redirect` in a page — passes the cookie on to the page that finally renders. Cookies set after `next()` still reach the response headers. Declare `flash` on `App.Locals`
* Read on page requests only. An island's Action call, a Server Island fetch, or a speculative prefetch (`Sec-Purpose`) would otherwise take the message before the page that should show it. A missing `Sec-Fetch-Dest` header counts as a page request; in browsers below the floor that omit it, a prefetch can take the message
* The default message is server HTML. Placement and fade-out are CSS. No island, no client state, no script — a `role="status"` paragraph is visible as parsed, which a popover is not
* `Astro.session` carries result data across a PRG redirect; the flash cookie carries only the outcome message, and needs no session driver
* If the cookie is lost, only the message is missing — the outcome was decided before the navigation. The cookie belongs to the browser, not the tab, so the message can also appear in another tab's next page, and a back navigation can show it again from cache
* An outcome shown without a navigation (a form Action's validation error, an island's Action returning an error) is displayed in place, not through the cookie. A failure that still ends in a navigation (a layer-1 POST that redirects either way) sets its own key the same way
