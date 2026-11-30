# Middleware and the Request Pipeline

Part of the crz skill.

## Middleware

```typescript
import { defineMiddleware, sequence } from "astro:middleware";
import { actions, getActionContext, getActionPath } from "astro:actions";

// On-demand responses are private unless the page or island opted into sharing.
const cachePolicy = defineMiddleware(async (context, next) => {
  const response = await next();
  if (!context.isPrerendered && !response.headers.has("Cache-Control")) {
    response.headers.set("Cache-Control", "private, no-store");
  }
  // Astro's route cache writes the provider's CDN cache header after this returns. Whatever
  // cache.set() or routeRules asked for, it never stores a signed-in response or anything
  // but a 200 (redirects, errors): those depend on more than the URL. `cache` is absent
  // when a src/fetch.ts pipeline leaves out cache().
  if (context.cache?.enabled && (context.locals.user || response.status !== 200)) {
    context.cache.set(false);
  }
  return response;
});

// Actions callable without a session.
const PUBLIC_ACTIONS = [actions.auth.login];

// A call is public only when it addresses a public Action exactly as Astro's own client
// does: the RPC path from getActionPath(), the form name from the Action's query string.
// Only the client's exact spelling is public. Astro's own lookup accepts more (it trims a
// trailing slash and decodes each key), and every such spelling is gated here.
function isPublicAction(calledFrom: "rpc" | "form", name: string, pathname: string): boolean {
  return PUBLIC_ACTIONS.some((publicAction) =>
    calledFrom === "rpc"
      ? pathname === getActionPath(publicAction)
      : name === new URLSearchParams(String(publicAction)).get("_action"),
  );
}

const auth = defineMiddleware(async (context, next) => {
  // Prerendered pages are built without a request: no cookies, no headers, no auth.
  // An auth-gated page marked prerendered fails the build instead of shipping its content.
  if (context.isPrerendered) {
    if (!isPublicRoute(context.routePattern)) {
      throw new Error(`Auth-gated page is prerendered: ${context.routePattern}`);
    }
    return next();
  }

  const session = context.cookies.get("session")?.value;
  context.locals.user = session ? await resolveUser(session) : null;

  // Astro runs an Action on any on-demand route (never a prerendered one, which returned
  // above): an RPC call on "/_actions/[...path]", a form Action as a POST with "?_action="
  // to any page or endpoint. Gate the Action itself, before the early returns below.
  // An RPC call gets a 401 the client reads as an ActionError; a redirect would hand it
  // the login page's HTML.
  const { action } = getActionContext(context);
  if (
    action &&
    !context.locals.user &&
    !isPublicAction(action.calledFrom, action.name, context.url.pathname)
  ) {
    return action.calledFrom === "rpc"
      ? Response.json({ type: "AstroActionError", code: "UNAUTHORIZED" }, { status: 401 })
      : context.redirect("/login");
  }
  if (context.routePattern === "/_actions/[...path]") return next();

  // API routes and Server Islands are entry points that check context.locals.user
  // themselves. No redirect: an API route returns an HTTP status; the browser follows a
  // redirect from an island request and swaps the login page into the island.
  // ("/_server-islands/[name]" is Astro's internal route for island requests.)
  if (context.routePattern.startsWith("/api/")) return next();
  if (context.routePattern === "/_server-islands/[name]") return next();

  if (!context.locals.user && !isPublicRoute(context.routePattern)) {
    return context.redirect("/login");
  }

  return next();
});

export const onRequest = sequence(cachePolicy, auth);
```

`cachePolicy` belongs in every on-demand project. `auth` exists only when authentication is required. A project without authentication has no session cookie, `resolveUser`, or `/login` redirect: it drops the `context.locals.user ||` test from `cachePolicy` and exports `onRequest = cachePolicy`.

In a project with post-navigation messages, the final `return next()` of `auth` is replaced by the flash block in [post-navigation-messages.md](post-navigation-messages.md) (in this directory). Without authentication, the flash block becomes the body of its own middleware, `onRequest = sequence(cachePolicy, flash)`, which starts with `if (context.isPrerendered) return next();` as `auth` does. When rewriting `auth` in such a project, keep the flash block in that place, not a bare `return next()`.

Keep each early return only when the project has that kind of route: the `isPrerendered` guard with prerendered pages, the Action gate, the `/_actions/` branch, `PUBLIC_ACTIONS`, `isPublicAction`, and the `astro:actions` import with Actions, the `/api/` branch with API routes, the island branch with Server Islands.

## Allowlists

`isPublicRoute` is an allowlist of route patterns, compared exactly with `context.routePattern` — the pattern of the route Astro serves (`/blog/[slug]`), not the request URL. It covers every prerendered route — including feeds — the error pages `/404` and `/500` (an on-demand error page passes through middleware under its own pattern, whichever route failed), public on-demand pages such as `/login`, and the framework routes a signed-out visitor uses, such as `/_image`.

`PUBLIC_ACTIONS` is the allowlist of Actions callable without a session, as `actions.*` references, so a misspelled entry is a type error; their keys are plain identifiers. `isPublicAction` compares the call with the address Astro's own client generates for each of them — `getActionPath()` carries `base` and the trailing slash Astro's config adds — and accepts only an exact match. Astro normalizes the request before middleware sees it — `context.url.pathname` has had `decodeURI` applied until stable and duplicate slashes collapsed, and the form name comes from `searchParams` — so a spelling that normalizes to the client's address is the same public Action. Astro's Action lookup then accepts still more spellings (it trims a trailing slash and decodes each key); those are gated, which is the intended fail-closed side.

Never decode, trim, or prefix-match these values further to decide auth: `context.url.pathname` still carries `base` and the trailing slash as sent and says nothing about which route matched, and a rewritten copy reimplements Astro's own resolution and can drift from the route or Action that actually runs. Any other route or Action is gated, so a forgotten one fails closed.

## Advanced Routing (`src/fetch.ts`)

* `src/fetch.ts` is a reserved filename. Creating it replaces Astro's default request pipeline entirely — its default export, a `{ fetch }` object, must call the `astro()` handler (or compose `astro/fetch` handlers), otherwise middleware, Actions, and page rendering never run and every route breaks
* Do not create this file by default. Use it only for cross-cutting infrastructure that middleware cannot express (structured logging around pipeline phases, tracing, Hono interop), and always delegate to `astro()`
* Auth and authorization stay in middleware. Do not move them into `fetch.ts` — one visible security boundary, not two
* A composed pipeline calls `actions()` only inside the `next` callback of `middleware()`, as `astro()` does; with `astro/hono`, `actions()` is registered after `middleware()`. Run before `middleware()`, it executes RPC and form Actions ahead of the auth gate
