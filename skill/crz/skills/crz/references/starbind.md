# Typed Element References with starbind

Part of the crz skill. Section names in parentheses refer to SKILL.md.

[starbind](https://github.com/koji-1009/starbind) is an Astro integration that reads each `.astro` template under `srcDir` and generates a module whose `bind()` returns the template's elements that have an `id`, each typed from the markup. The rules below presuppose it.

## Static Ids

```astro
---
// src/features/items/components/ItemFilter.astro
interface Props {
  sort: "newest" | "price";
}
const { sort } = Astro.props;
---
<form id="item-filter" autocomplete="off">
  <label for="item-sort">Sort</label>
  <select id="item-sort" name="sort">
    <option value="newest" selected={sort === "newest"}>Newest</option>
    <option value="price" selected={sort === "price"}>Price</option>
  </select>
  <button>Apply</button>
</form>

<script>
  import { bind } from "starbind:features/items/components/ItemFilter";

  const ui = bind(document);
  ui.itemSort.addEventListener("change", () => ui.itemFilter.requestSubmit());
  addEventListener("pagehide", () => ui.itemFilter.reset()); // Back shows the URL's sort again
</script>
```

`ui.itemSort` is an `HTMLSelectElement` and `ui.itemFilter` an `HTMLFormElement`, neither nullable. Rename an `id`, change the tag, or wrap the element in `{cond && …}`, and `astro check` reports each line of the script that no longer fits.

* A script reads its own component's single elements through `bind(document)`: a static `id` in the markup, and no `querySelector`, `getElementById`, `as` cast, or `!` in the script. The module name is the component's path under `srcDir`, without `.astro`. The `getElementById` examples elsewhere in this skill are written for a project without starbind
* A static `id` means the component renders at most once per page. `astro build` fails on an id that certainly renders twice, but does not check one repeated by `.map` or under a run-time condition, nor one on a `<form>`, a `<select>`, or a part of a table, which the browser may drop or merge
* `T | null` means the element may be absent. Handle it with `?.` or a guard, never with `!`
* An `SVGElement | MathMLElement` in the type of an HTML element means that markup the build cannot know, such as `{title}` from a prop, comes before it. A null guard does not remove these: change the markup. Write a text that is always present as `{String(title)}`, or give the script and its elements a component of their own
* A script that depends on a form control's value also handles Back: the browser restores form values, in Chromium after the script has run, and fires no `input` or `change` for it. Where the display derives from the controls, recompute it on `pageshow`. Where the URL holds the value, keep the old one from coming back, as above: `autocomplete="off"` on the form for a page loaded again, and a reset on `pagehide` for one kept in the back/forward cache. Do not reset on `pageshow`: it also fires on the first load, and wipes what the user has typed by then
* A frontmatter `return`, such as an auth redirect, makes every element of that template nullable. Keep the guard in the page, and the script with its markup in a section component (Page Structure)

## Components Rendered N Times

starbind does not find the instances: keep the `querySelectorAll` / `data-*` wiring (Script Behavior). An id made from a prop (Declarative Invocation) is bound as a function that returns `T | null`. Use it to reach a further element of the same instance: with ``id={`row-${item.id}`}`` in the markup, `ui.row(el.dataset.itemId ?? "")`.

In a component whose script uses such references, write every id made from a prop as a template literal in the `id` attribute itself, also one the script does not read, such as a dialog's. Through a `const` (`id={rowId}`), the reference becomes `ui.rowId(rowId)` and takes the whole id, and its element joins the type of every other such reference, because that id could be any.

## Script Instead of an Island

A display derived from form controls while the user edits them (a live total, a preview, a check across fields) is a `<script>` here, not an island. The controls already hold the values, so an island would only keep a second copy, and `bind` has the script's lookups type-checked as a framework's markup is. This narrows two rules of SKILL.md: the island list in Component Decisions (validation, real-time calculations) and the transient state rule in State Placement. It applies while the script:

* takes its elements from `bind`, with a selector only to find the instances of a component rendered N times. Lookups into child components are not type-checked, so a display that needs them stays under the rules of SKILL.md
* computes the display anew from the controls' current values and server data: at start, on each event, and on `pageshow`
* only sets properties of elements the template renders, such as `value`, `textContent`, `hidden`, or `setCustomValidity()`

It is an island as soon as it keeps a value between events (a step, a pending Action call and its result) or adds, removes, or reorders elements (dynamic fields). The example in Data for a Script is such a script.

## Outside the Component's Own Markup

* `bind` does not return the elements a child component renders. A page-level script that spans sections binds the page's own elements, and reaches those of child components with `querySelector`
* Islands do not import `starbind:` modules. A framework component uses its framework's refs

## Ids Named in Markup

The attributes that name an id in markup are checked by `starbindpage()`, a second integration in the same package, across the components a page renders:

* Errors, which fail `astro build`, `astro sync`, and `astro check`: a `commandfor` or `popovertarget` button in a `<form>` without `type="button"`, a dialog command aimed at something that is not a `<dialog>`, a popover command or `popovertarget` aimed at something without `popover`, and a command that is neither built-in nor `--`-prefixed. Also a `<label for>`, `form`, or `list` that names an element of the wrong kind, and an element the browser does not leave where it is written, such as a `<div>` in a `<p>` (Reliability Layers)
* A warning, which fails nothing: an id that no element of the page has. Read it in the log and fix it

A clean log does not prove a target exists. The warning is given only on a page whose every id the build knows: a list from run-time data, a `{title}` it cannot know, an island, an imported SVG, or a `server:defer` component anywhere on the page turns it off, for static ids too. An id made from run-time data is not checked at all. The rules in Declarative Invocation still apply.

## Data for a Script

A string or number stays in a `data-*` attribute (Script Behavior). A list or object is written as JSON in an element of its own, and read through its reference as the type it has:

```astro
---
// src/features/items/components/PriceTotal.astro
import type { PriceTier } from "../types"; // { from: number; price: number }
interface Props {
  tiers: PriceTier[]; // ascending by from
}
const { tiers } = Astro.props;
---
<script type="application/json" id="price-tiers" set:html={JSON.stringify(tiers).replaceAll("<", "\\u003c")} />
<label for="price-quantity">Quantity</label>
<input id="price-quantity" name="quantity" type="number" min="1" value="1" />
<output id="price-total" for="price-quantity"></output>

<script>
  import { bind } from "starbind:features/items/components/PriceTotal";
  import type { PriceTier } from "../types";

  const ui = bind(document);
  const tiers: PriceTier[] = JSON.parse(ui.priceTiers.text);
  const update = () => {
    const quantity = ui.priceQuantity.valueAsNumber;
    const tier = tiers.findLast(({ from }) => quantity >= from);
    ui.priceTotal.value = tier ? String(tier.price * quantity) : "";
  };
  ui.priceQuantity.addEventListener("input", update);
  addEventListener("pageshow", update); // values restored on Back
  update();
</script>
```

* Keep the `.replaceAll`: without it, a `</script>` in the data ends the element, and the elements after it become nullable
* Give the result of `JSON.parse` its type: it is `any` otherwise

TypeScript alone never compares that type with what the template writes. `starbinddata()`, a third integration in the same package, does. Its errors are a missing `.replaceAll`, data read as `any` or as another type than the template writes, and values JSON does not carry, such as a `Date` or a `Map`. It warns on JSON in a `data-*` attribute and on `define:vars`, which is an error where `security.csp` is on.

## Adding It to a Project

It requires Astro 7.5.0 and Node 24, or later. Install `starbind` and add `starbind()` and `starbindpage()` to `integrations` in `astro.config` (`import starbind, { starbindpage } from "starbind"`). Run `astro sync` once, and again after a checkout, so that the editor has the types; `astro check` runs it itself. Run both `astro check` and `astro build` in CI: `astro check` reports the type errors in scripts, and only `astro build` fails on starbind's own diagnostics, such as an id rendered twice.

`starbinddata()` compares types only with TypeScript 7.1 or later and `@astrojs/ts-content-mapper`, on which `astro check` does not run: `astro sync && tsc --noEmit --runExternalCode` takes its place. Moving to that TypeScript is the project's decision. On an older one, `starbinddata({ types: false })` still gives the two warnings. The `tsconfig.json` entry is in [its setup](https://github.com/koji-1009/starbind/blob/main/docs/starbinddata.md#setup).
