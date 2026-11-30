# Shared Caches and Astro's Route Cache

Part of the crz skill. Section names in parentheses refer to SKILL.md.

## The Test

A shared cache (CDN) may hold a response only when its output depends on nothing in the request but the URL: a prerendered page, or an on-demand page that reads no cookie, session, or header. Per-user parts of the page move into a Server Island (SKILL.md: Component Decisions, Server Islands). Every on-demand response is `Cache-Control: private, no-store` by default (the middleware's cache policy, [middleware.md](middleware.md) in this directory — confirm the project's middleware has it before relying on it here or on the backstop below); a page that passes this test opts into sharing with `Astro.response.headers.set("Cache-Control", ...)`. Astro's route cache is a second opt-in that this default does not override (below).

## The CDN

This is the origin's half of the contract. It holds only when the CDN honors the origin's `Cache-Control` (no TTL rule that caches past `private` or `no-store`), keys on the full URL including the query string, and forwards to on-demand routes the cookies they read. Configuring the CDN to meet that is infrastructure, outside this skill.

## Astro's Route Cache

The same test governs Astro's route cache: `Astro.cache.set()` in code, and `routeRules` in the config, which applies `maxAge`, `swr`, and `tags` with no call. A cache hit is served before middleware runs, so neither ever covers an auth-gated route or a per-user island. A `routeRules` key is matched against the path Astro routes on (decoded, duplicate slashes collapsed, `base` removed, and locale-prefixed under domain-based i18n), not against the route that serves it, so write each key to match only paths whose routes pass the test: a dynamic segment at the root (`/[slug]`) matches every top-level route such as `/login` and `/account`, and a rest segment (`/[...path]`) also matches `/_server-islands/[name]` requests. As a backstop, the middleware's cache policy opts every signed-in response and every response other than 200 out of the route cache; that stops a miss from being stored, never a hit already stored from being served. A signed-out 200 that still depends on the visitor — an anonymous cart in `Astro.session`, a preference cookie — passes the backstop, so only the rule itself keeps it out.

## The Memory Provider's Cache Key

The built-in memory provider keys on origin, path, and query string, with tracking parameters removed (`utm_*`, `fbclid`, `gclid`, `ref`, and the rest of its default `query.exclude`) and the remaining ones sorted, plus the values of the request headers a response names in `Vary` (a response with `Vary: Cookie` or `Vary: *` is never stored). Its `query` option (`memoryCache({ query })` from `astro/config`) is one setting for the whole app. When any route-cached page reads one of the removed parameters, set `exclude` to the default list minus the parameters pages read — `exclude` replaces the default rather than adding to it. `query: { exclude: [] }` is the simple fallback, at a cost: per-click ids such as `fbclid` and `gclid` then make every ad click a miss and a new entry that pushes real ones out of the bounded cache. An `include` list drops every parameter it does not name for every cached route, so it must name every query parameter any of them reads.

## Server Islands

Island responses fall under the same private default as every on-demand response: the island URL carries encrypted props, not the cookie, so a shared cache would serve one user's island to another. An island whose output depends on nothing but its props opts into sharing by setting its own `Cache-Control`.
