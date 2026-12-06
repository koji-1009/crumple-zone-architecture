# Test Strategy

Part of the crz skill. Section names in parentheses refer to SKILL.md.

Test effort follows the reliability layers (SKILL.md: Reliability Layers):

1. Layer 1-2 (HTML/CSS, rendered output)
   * E2E tests (Playwright). Verify that pages return correct content and structure
2. Server (Actions / data access)
   * Unit tests. Guarantee server-side correctness — validation, authorization, data mutations
3. Islands (layers 3-4)
   * Storybook for human visual/interaction review. Whether feedback is appropriate is a human judgment
   * Automated tests (Playwright, component tests) raise confidence but do not determine correctness — they verify mechanics (button disables, error shows), not UX quality

The implementation layer determines test stability. A control the browser drives (`command` / `commandfor`, `<form>`, `<a>`) is active as soon as the markup is parsed, so an E2E click on it needs no wait condition. A control a listener drives is inert until its script executes — an island's until hydration completes — so the test must wait for evidence that the listener exists, or it is flaky. A click that needs a retry or an arbitrary wait is a finding about the implementation layer, not about the test.

Tests live in a top-level `tests/` directory, never under `src/`, even with an `_` prefix.

E2E tests cannot import `route.ts` ([base-path.md](base-path.md)). `use.baseURL` is the server's origin followed by `base`, ending in `/` (`http://localhost:4321/docs/`), and a `page.goto()` or `request` target for any page but the root is relative, without a leading `/`, in the project's `trailingSlash` form (`"login/"` or `"login"`). Playwright resolves it with the URL constructor, so `"/login"` drops `base`: `page.goto()` then gets a 404 page in dev, while a `request` call, which does not accept HTML, is still answered on the base-less path in the project's slash form (`"/login"` under `"never"`, `"/login/"` under `"always"`) and passes on the wrong URL. A relative reference that does not name `base` reaches the root only as `base` with its `/` (`""` gives `/docs/`), a 404 in dev under `"never"`, so the root target is the absolute path `route([])` returns (`/docs/` under `"always"`, `/docs` under `"never"`, `/` when `base` is `/`), written once as a constant beside `baseURL`, the one other place a test names `base`.

Test directory mirrors source structure:

```
tests/
  fixtures/                     — real API response samples
  features/
    {feature}/
      data/
        {module}.test.ts
  shared/
```

Test shared infrastructure (fetch wrappers, caching, rate limiting) in shared test files. Consumer tests should not re-test shared behavior — they test their own logic assuming the shared layer works.

The server is the source of correctness. Test the server thoroughly; verify islands with human eyes.
