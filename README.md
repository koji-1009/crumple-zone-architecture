# Crumple Zone Architecture

An architecture for building healthy web applications by trusting the browser. Design from failure modes.

For web applications where correctness and maintainability matter. Built on MPA + Islands.

What it provides:

* Fewer bugs — client state is structurally minimized. Less state means fewer things to break
* Secure by default — following the rules produces secure implementations without extra effort
* Maintainable — the frontend stays thin enough to rewrite when needed
* AI-agent compatible — the skills give AI consistent implementation criteria

Principles:

A reload reconstructs the correct state. Build the user experience together with the browser.
See [architecture.md](architecture.md) for full design principles.

Japanese: [ja/](ja/)

## Documents

[skill/crz/skills/crz/](skill/crz/skills/crz/SKILL.md) — Astro implementation skill. `SKILL.md` holds the rules every task needs, and `references/` holds the details for specific features (caching, middleware, post-navigation messages, and others), each read when `SKILL.md` names its trigger. Pass the whole directory to an AI agent during development.

[skill/crz/skills/sieve/](skill/crz/skills/sieve/SKILL.md) — CSS implementation skill. Companion to crz. Same layout: `SKILL.md` plus `references/` for each styling method and the manual dark-mode toggle. Pass alongside crz when the task involves styling.

[architecture.md](architecture.md) — Design principles behind the skill's rules. Add as context when reviewing AI-generated code or resolving edge cases.

[extensions.md](extensions.md) — Patterns beyond MPA + Islands: real-time updates, cache layers, optimistic updates, and their security considerations.

[references/api-maturity.md](references/api-maturity.md) — Browser APIs where the Baseline adoption rule gives the wrong answer, and what to use instead. Referenced from architecture.md section 5.4.

[operations.md](operations.md) — How to deploy CRZ in AI-driven development: document roles, two-agent separation, and skill prompt authoring.

## Setup

### Claude Code (plugin)

This repository is a Claude Code plugin marketplace. Add it, then install the crz plugin, which contains both skills, crz and sieve:

```bash
claude plugin marketplace add koji-1009/crumple-zone-architecture
claude plugin install crz@crumple-zone-architecture
```

Plugins install at user scope by default; pass `--scope project` or `--scope local` to change it. The skills are invoked as `/crz:crz` and `/crz:sieve`.

Auto-update is off by default for third-party marketplaces. Enable it under `/plugin` → Marketplaces, or update manually:

```bash
claude plugin marketplace update crumple-zone-architecture
claude plugin update crz@crumple-zone-architecture
```

### Codex (plugin)

Codex reads the same marketplace. Add it, then install the crz plugin:

```bash
codex plugin marketplace add koji-1009/crumple-zone-architecture
codex plugin add crz@crumple-zone-architecture
```

For Claude Code and Codex, the skills load automatically when the task matches their frontmatter description — crz for Astro implementation, sieve for styling. In Claude Code, `/crz:crz` and `/crz:sieve` invoke them explicitly, which remains the deterministic path. Forgetting to invoke a command is a silent failure; automatic loading turns it into recovery. Each skill is one directory, `skill/crz/skills/<name>/`, packaged in the crz plugin that Claude Code and Codex both read: `SKILL.md` loads when the skill is used, and the files under `references/` load only when a task meets the trigger `SKILL.md` gives for them.

## Recommended Integration

[starbind](https://github.com/koji-1009/starbind) — An Astro integration that gives a component's `<script>` typed references to the elements that have an `id`, generated from the template. When the markup changes, TypeScript reports the script that no longer fits. Its `starbindpage()` reports `commandfor` and `popovertarget` buttons that cannot work, which the browser leaves silent, and its `starbinddata()` reports JSON that a script reads as another type than the template writes. Failures that crz could only warn about surface at the build instead of in the browser, and a display derived from form controls can stay a `<script>` instead of becoming an island. The crz skill works without it; in a project that has it, the skill follows [references/starbind.md](skill/crz/skills/crz/references/starbind.md).

## License

MIT
