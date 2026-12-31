# Crumple Zone Architecture

An architecture for building healthy web applications by trusting the browser. Design from failure modes — each layer is expected to fail independently; design works backwards from the blast radius.

Many capabilities that frameworks once reimplemented are now available as modern browser standards. Embrace this evolution of the browser. Minimize reimplementation by frameworks, build on MPA, and place client components only where interactive behavior is required.

## Background

The primary cause of unmaintainable frontends is the accumulation of client state complexity. In SPAs, the entire application becomes a risk zone holding client state, and over time dependencies and state become entangled. This architecture pushes state toward the server and canonical sources, structurally limiting what remains on the client.

Keep rewriting the frontend a realistic option. In systems where a backend API exists, the server can stay thin as a BFF — meaning frontend technology choices and replacements do not affect the backend. This structure is especially effective when serving web, mobile, and desktop applications from the same backend API.

## Priorities

When concerns conflict, choose in this order.

1. Correctness > Experience
   * Data integrity and security are not traded for smoother interactions
2. Recoverability > Continuity
   * The ability to reconstruct state from canonical sources is preferred over never losing state
3. Visibility > Abstraction
   * Layer boundaries visible in code structure are preferred over boundaries hidden by the framework
4. Simplicity > Richness
   * Fewer layers and less code are preferred over more features and interactivity

### Correctness and Experience Are Compatible

Correctness and experience were once a trade-off, but browser capabilities have closed much of that gap.

`<form>` + `FormData` provides form handling integrated with autofill and accessibility. `sessionStorage` enables UI state persistence across pages. `<dialog>` and the Popover API provide modality, focus management, and top-layer stacking, and `command` / `commandfor` connect a trigger to them in markup — the interaction pattern that most often justified a stateful component now needs no script at all.

Delegating to the browser rather than reproducing in a framework makes correctness and experience compatible.

## 1. Reliability Layers

| Layer                     | Impact on Failure                     | Design Stance                  |
| ------------------------- | ------------------------------------- | ------------------------------ |
| HTML / Browser APIs       | None. Behaves per spec                | Trust as foundation            |
| CSS                       | Layout breaks. Functionality intact   | Contain to visual impact       |
| Stateless UI (props only) | Display gaps if input is wrong        | Guarantee inputs on the server |
| Stateful UI (local state) | Feature outage. May become inoperable | Minimize this layer            |

The reliability of the HTML layer depends on semantic correctness. A `<button>` provides keyboard interaction, focus management, and screen reader support from the browser; a `<div onclick>` provides none of these. Using the appropriate HTML elements is the precondition for this layer to serve as a trustworthy foundation.

Browser-native APIs (Geolocation, Web Speech, etc.) also belong to this layer.

Declarative invocation extends how far this layer reaches. `command` / `commandfor` on a `<button>` and `popovertarget` bind a control to its target in markup, and `<form method="dialog">` closes the dialog that contains it, so opening and closing a modal or a popover requires no listener. What changes is not only where the code lives but when the behavior exists: markup-declared behavior is active the moment the element is parsed, a script listener only after the module executes, an island's handler only after hydration. Before that moment the control is present but inert, and a click on it is discarded — a gap that widens with page weight and network conditions.

A command also splits the interaction in two. The browser owns the invocation — which control acts on which element, and when — while JavaScript, where there is any, owns only what happens next. An interaction that needs nothing after the invocation — opening, closing, disclosing — leaves the script layer altogether and takes hydration with it. Interactions that genuinely need JavaScript keep it, minus the trigger wiring.

The test surface changes in the same shape. Whether the control responds at all stops being something a test has to establish: the binding exists as soon as the markup is parsed, so the assertion needs no readiness condition and no retry. What remains to wait for is the handler's own work, in the smaller set of places that still have one.

A binding by id has one weakness: it fails silently. A control that names a missing or wrong target does nothing, and a script whose element was renamed breaks only when it runs. Because the binding is written in the markup, a build step can check it. Where one does, the failure surfaces before the page is served, and this layer can be trusted with more.

Design criterion: ask "what happens when this element breaks?" and push implementation toward layers with smaller blast radius.

## 2. Declarative State

Do not manage screen state in framework memory. Reconstruct it from canonical sources that return the same value on every read.

Canonical sources (idempotent reads):

* URL (path and query parameters)
  * Browser-managed
* Cookies (HttpOnly)
  * Browser-managed. Also readable by the server
* sessionStorage
  * Browser-managed. Scoped per tab. Holds the UI state that SPA frameworks would keep in component memory
* localStorage
  * Browser-managed. Shared across all tabs, persistent. For user preferences (theme, etc.)
  * The `storage` event provides automatic cross-tab synchronization
* Server-side DB
  * Authoritative store for user preferences and settings when a backend exists. Cookie or localStorage are alternatives when no backend DB is available
* Server data
  * Derived by the server using the above as keys

Transient state (not a canonical source):

* UI framework local state. Lost on reload

Minimize what enters local state. For form input, there is a choice of which layer holds the state:

| Requirement                          | Implementation             | Where state lives                                                             |
| ------------------------------------ | -------------------------- | ----------------------------------------------------------------------------- |
| Submit values only                   | `<form>` + `FormData`      | HTML layer. The `<input>` element holds the value itself. No framework needed |
| Validation or dynamic display needed | Controlled component       | Framework layer. Value managed in local state                                 |
| Preserve input across navigation     | Evacuate to sessionStorage | Browser-managed canonical source                                              |

A controlled component moves value from the HTML layer to the framework layer — from higher to lower reliability. Do this only when there is a clear reason such as validation or dynamic display.

That reason narrows where the build checks a script's element references against the markup (section 1). A display derived only from the controls' current values — a live total, a check across fields — can then stay a script: the controls keep the values, and the script keeps none. A value that no control holds, or fields added and removed on the client, still need the controlled component.

Consequences:

* Screens are deterministically constructed from canonical sources
* State changes update a canonical source and trigger a reload. A reload is not a failure; it is the reconstruction mechanism

## 3. Security Boundary

Treat application code running on the client as an untrusted zone. The server produces the HTML — per request, or ahead of time for pages that do not depend on the request — and functions as a BFF.

Baseline for all applications:

* HTTPS in production
* All cookies: `HttpOnly` + `SameSite=Lax` + `Secure`
* Secrets and external API calls stay on the server

```
Browser (untrusted)
  Application code holds no auth credentials
  Does not call external service APIs
  Can only call the server's declared entry points
──── HTTPS + HttpOnly + SameSite Cookie ────
Server (trust boundary / BFF)
  Cookie → session or preferences
  Backend API calls
  Secrets live here only
────────────────────────────────
Backend APIs / DB
```

Under this structure, even if XSS occurs:

* HttpOnly cookies cannot be read by JS
* `SameSite=Lax` cookies are not attached to requests another site initiates, except top-level GET navigations
* API keys reside on the server and do not leak
* UI components never received auth credentials in the first place

The controls above limit what an XSS can reach. Two further controls limit whether injected code runs at all, and both sit on the same boundary as the cookie attributes — set by the server, enforced by the browser, expressed as a response header or meta element rather than application code. Content Security Policy governs what may load and execute; Trusted Types governs what may be passed to DOM sinks. One is the entrance, the other the exit, and neither contains the other. Their contents are project data — which origins are permitted, which policies may be created — so this document prescribes no directives.

What is architectural is the precondition. Both are enforced page-wide, and third-party script is what erodes them. A tag manager can be admitted to a strict CSP through a nonce and `strict-dynamic`, but everything it loads thereafter inherits that trust, so the policy stops describing what may execute. Trusted Types is harder: enforcement reaches every script on the page, so a third-party script writing to a DOM sink throws unless it creates a policy of its own. Keeping external calls on the server and placing client components only where interaction requires them is what leaves both options open. Every third-party script added to the page narrows them, and that decision is frequently not an engineering one.

When authentication is required, middleware checks auth on every page request and every request that invokes a declared server function (such as Astro Actions), whichever route the request arrives on, and turns away unauthenticated users unless the page or server function is public; deferred components, API routes, and server function handlers — a server function can also be called from server code, past the middleware — check it themselves. A page behind auth is therefore always rendered per request.

## 4. Experience Layer

Interaction feedback is designed as a crumple zone. If it breaks, the operation still completes; the impact is contained to experience degradation:

| Moment           | Feedback                            | If it breaks                                     |
| ---------------- | ----------------------------------- | ------------------------------------------------ |
| Submitting       | Button disabled, progress indicator | Risk of double submission, but data is sent      |
| After success    | Message displayed after reload      | No message, but data is saved                    |
| After failure    | Error message displayed             | User unaware of failure, but data is unchanged   |
| Input validation | Pre-submission validation display   | Server-side validation acts as the final defense |

Feedback has a dual structure — client for experience, server for correctness. If the client side breaks, the server side guarantees functional integrity.

A message that has to survive a navigation — "Saved." shown once on the page the user lands on after saving — travels in a one-shot cookie. The server side of the mutation sets it with the outcome; the next page request consumes it, and the server renders the message into the page. Both ends are on the server, so the message needs no client state and no island, and the cookie is HttpOnly like every other. If the cookie is lost, only the message is missing: the outcome was decided before the navigation.

## 5. Decision Flows

### 5.1 Choosing the Implementation Layer

```
Does user interaction change the display?
├─ No → Server-rendered (HTML)
└─ Yes → Can a page navigation solve it?
          ├─ Yes → Navigate via link (<a>)
          └─ No → Does a declarative invoker cover it?
                   (command / commandfor, popovertarget,
                    <details>, <form method="dialog">)
                   ├─ Yes → Markup only. No script, no island
                   └─ No → Does it need local state?
                            ├─ No → <script> (DOM manipulation only: scroll, clipboard)
                            └─ Yes → Client component
                                      Minimize local state;
                                      extract stateless children
```

### 5.2 Where to Place State

Decide by state type, not by authentication status:

```
What type of state is it?
├─ View state (filters, pagination, sort, search, active tab)
│                                 → URL query params (always, even in authenticated apps)
├─ Identity state (auth, session) → Cookie (HttpOnly)
├─ Preference state (theme, defaults, settings)
│   ├─ Backend DB exists          → Server-side DB
│   ├─ Server needs to read it    → Cookie (HttpOnly)
│   └─ Client-only                → localStorage
├─ Per-tab in-progress data       → sessionStorage
└─ None of the above (temporary until submission)
                                  → Component local state (transient)
```

When URL params and cookie defaults overlap (e.g., a search target preference in a cookie, but `?target=x` in the URL), URL params take precedence.

### 5.3 Server Rendering: Synchronous vs Deferred

Server-rendered components can be delivered synchronously (blocking page load) or deferred (loaded asynchronously with fallback content).

Synchronous (default):

* Page's main content — guarantee delivery before the page reaches the user
* Content whose absence would mislead the user
* Use partial failure pattern when fetching from multiple sources, on pages rendered per request

Deferred:

* Expensive computation where the user naturally expects loading time
* Personalized content on an otherwise cacheable page

Deferred rendering is a crumple zone: if it fails, the fallback remains and the page continues to function. Design fallback content to be meaningful on its own, not merely a loading indicator.

Per-user parts of a layout — an app bar showing the signed-in user — are one component, and the caller decides how it is delivered. A page behind auth is rendered per request and is private, so it renders the component synchronously. A page meant for a shared cache defers it, so the page itself depends on no user; only the deferred response is per-user, and it is never shared.

Rendering time is decided per page by one question: does the output depend on the request? A page that reads cookies, the session, headers, a POST body, or query parameters, is gated by auth, or shows data that must be current is rendered per request. A page that does not may be rendered once, ahead of time, and served as a file; it reads its canonical sources at build. The reverse is ruled out: a request-dependent page is never built ahead of time and patched on the client.

Failure handling follows from this. Per request, a failed source is transient: the page shows what succeeded and a warning, and a reload reads the source again. Ahead of time, the build is the only read: a warning written into the output is served to every visitor until the next build, remains after the source has recovered, and no reload removes it. A source's failure is therefore never written into prerendered output; a source whose failure must be visible when the page is viewed is read per request. What the build does when a source fails is a deployment decision.

### 5.4 Evaluating Browser API Maturity

"Trust the browser" is not unconditional. Before delegating to a browser API, evaluate it on four axes:

| Axis | Trustworthy | Immature |
| --- | --- | --- |
| Cross-Platform Parity | Consistent behavior across desktop, mobile, and assistive technologies. Minor visual differences acceptable; behavioral differences are not | Behavioral divergence across browsers, or missing entirely on a major platform |
| Composability | Works with standard CSS, HTML, and JS patterns without fighting the platform | Requires non-obvious workarounds to function. Cannot be styled. Ignores standard event models |
| Failure Mode Transparency | Graceful degradation to a working experience. Feature detection is straightforward | Silent failure — appears to work but produces incorrect or inconsistent results |
| Specification Stability | On a standards track — WHATWG Living Standard or a W3C track document — with no redesign in flight | Behind flags, under active redesign, or removed from spec after initial shipping |

An API must score Trustworthy on all four axes to be a candidate for direct delegation. Failure on any single axis triggers containment.

Most APIs never need this table. The adoption rule is Baseline status, in two steps:

* Newly Available — consider adoption, judged against the project's support floor. The floor is a project fact, not a property of the API: which browsers and device generations are actually served, the gap between development and release, how quickly that population updates. A project serving current desktop browsers clears the floor on day one and adopts as it stands; a project supporting device generations that no longer receive OS updates does not, and adds one fallback or waits
* Widely Available — adopt. Reach stops being a question

The four axes are for the exceptions: APIs where that rule produces the wrong answer. Drag and Drop has been Widely Available for years and must still be avoided; `<datalist>` passes feature detection and then behaves differently per engine. These are worth writing down precisely because the rule does not catch them — see `references/api-maturity.md`.

Containment strategies (in order of preference):

1. Avoid — Use an alternative interaction pattern that does not require the API
2. Isolate — Wrap in a single component with a defined contract. The component handles its own fallback. The rest of the application never touches the API directly
3. Delegate to a library — Use a purpose-built library, but wrap it behind a project-owned interface. No feature code imports the library directly

Three failure patterns determine the appropriate response and revisit timeline:

| Pattern | Cause | Example | Strategy | Revisit |
| --- | --- | --- | --- | --- |
| Structural design flaw | The spec itself is wrong | Drag and Drop API (mouse-only design) | Permanent Avoid | Only if a new spec replaces it |
| Implementation lag | Spec is sound, engines haven't shipped | `appearance: base-select` | Temporary Isolate | When a second/third engine ships |
| Underspecification | Spec deliberately leaves behavior undefined | `<datalist>` filtering algorithm | Avoid for non-trivial use | When spec defines the behavior |

### 5.5 Component Granularity and Behavior Locality

The cost of component decomposition depends on who edits the code. For a human reader, fine-grained components add navigation and indirection cost — the classic argument against premature extraction. For an AI agent, a component is a write-unit: a small component is a small edit target that needs little context, and what an edit can unintentionally change is bounded by the component's contract. Blast radius applies to the development process, not only to runtime. The two are distinct: extraction bounds edits, while runtime containment still comes from the partial-failure pattern — an uncaught error in any component's server-side code (frontmatter, in Astro) fails the whole render regardless of file boundaries.

A template component that renders to HTML on the server, carries no client-side lifecycle, and exposes props and slots as its only interface (`.astro` components, for example) makes decomposition free at runtime. With near-zero decomposition cost and a positive payoff for the editing process, extraction is the default, not the exception: within a page, any section that can be named is a component, and no reuse justification is required. Reuse across pages is a separate concern — the design-component context (`shared/components/`) — while per-page extraction is about discovering the boundaries a page already contains. Repeated script wiring is the strongest such signal: the same behavior appearing twice marks a component boundary. Two guards keep this from tipping into fragmentation: split wide rather than deep (one level of composition per page by default; a deeper level needs its own nameable concern, never a pass-through component that only forwards props), and never extract what cannot be named.

Behavior belongs with the markup it drives. When a page-level `<script>` accumulates unrelated behaviors, split each widget's markup and its script into one component — one component, one concern, one `<script>`. The goal is locality of source, not DOM sandboxing: document-wide queries are acceptable, and wrapper elements or scoping attributes added only to narrow queries are noise. Where component scripts are module-scoped (Astro's `<script>`, for example), their variables stay local as well. Two boundaries hold the pattern in place: behavior that reads across sections is the parent's concern and stays at the parent; behavior that needs local state is an island (5.1), not a grown script. A component's script runs once per page regardless of instance count — wire all instances via `querySelectorAll`, never assume one.

## 6. Premises

1. Trust the browser — calibrated to maturity (5.4). Contain immature APIs behind crumple zones; fix defects upstream to thin the zone. The scope of MPA continues to expand as browsers gain native capabilities
2. Design for failure modes. Begin with fault containment, not feature addition
3. The server is the authority on state. The client is a display layer; a reload is the reconstruction mechanism from canonical sources
4. Make security boundaries visible. Every server entry point the client reaches — a page, a form POST, a server function, an API route, a deferred component's request — is declared in code and validates its own input. An RPC is acceptable when it is declared this way; what is ruled out is a call path hidden by the framework
5. Leave navigation to the browser. A client-side router that intercepts navigation is not used: it converts the MPA into an SPA at runtime, reintroducing the client-side routing layer this architecture minimizes
