# A Layer-1 POST Branch and a Form Action on One Page

Part of the crz skill. Section names in parentheses refer to SKILL.md.

A page that hosts a layer-1 POST branch (SKILL.md: Mutation Pattern, PRG pattern) and a form Action (an inline rename form on the item page, say) receives both as POSTs to its own path: the form Action adds `?_action=`, and Astro runs the Action and then renders that page with the same POST request. So the branch tests for a POST that names no Action, not for `POST` alone, which would run the delete as well:

```astro
---
import { ACTION_QUERY_PARAMS } from "astro:actions";
const actionName = Astro.url.searchParams.get(ACTION_QUERY_PARAMS.actionName);
if (Astro.request.method === "POST" && !actionName) {
  // layer-1 branch
}
---
```

On such a page the layer-1 form posts to `action="?"`: the page's own path exactly as the browser has it, with an empty query. A form without `action` posts to the document URL, query included, and after a form Action renders in place that URL still carries `?_action=` — the delete would re-run that Action and be skipped. `Astro.url.pathname` is no substitute: it is Astro's decoded copy (a literal `%` or `\` in an id does not survive as a target), and after a rewrite it names the rewrite target rather than the page the user is on.

A rewrite of a form-Action POST never targets a page with a layer-1 POST branch unless the target keeps `?_action=`: the rewritten request keeps the POST and body but takes the target's URL, so the branch would run.
