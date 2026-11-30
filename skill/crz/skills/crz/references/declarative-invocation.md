# Declarative Invocation — Events, Guards, Custom Commands, Fallback

Part of the crz skill. Section names in parentheses refer to SKILL.md.

The basic rules and the dialog example are in SKILL.md (Declarative Invocation).

## Command Events and Guards

* The command event is cancelable and does not bubble. `preventDefault()` on it cancels the built-in action, and `preventDefault()` on the button's `click` stops the command event from firing at all. Not bubbling means document-level delegation receives nothing — wire each target
* That cancelation covers command buttons only. Esc, `<form method="dialog">`, and `close()` fire no command event, so a guard built on it lets those paths through. To hold every dismissal, close with `command="request-close"` and listen for the dialog's own `cancel` event, which Esc raises too — and keep `command="close"` and `<form method="dialog">` out of a dialog that needs guarding, since both close without raising it
* `closedby="any"` (light dismiss) is not Baseline. Add it as an enhancement and always keep an explicit close control

## Custom Commands

Behavior with no built-in command is a custom command, not a click listener on the button. The name starts with `--`, and the browser dispatches a `CommandEvent` on the target.

```astro
---
const { token } = Astro.props;
const fieldId = `token-${token.id}`;
---
<button type="button" command="--copy" commandfor={fieldId}>Copy</button>
<output id={fieldId} data-token-field>{token.value}</output>

<script>
  document.querySelectorAll("[data-token-field]").forEach((field) => {
    field.addEventListener("command", (event) => {
      if (event.command === "--copy") {
        navigator.clipboard.writeText(field.textContent ?? "");
      }
    });
  });
</script>
```

* The listener goes on the target, so the script belongs to the target's component — not the button's. This is the same rule as behavior living with the markup it drives
* `event.command` distinguishes several commands on one target, replacing a set of separate click listeners. `event.source` identifies which button was pressed, so multiple triggers for one target need no extra wiring
* The listener is still ordinary JS, so this variant carries the same "inert until the script runs" gap as any listener. The gain is the binding and the wiring, not the removal of the gap

## Support Floor

The support floor decides the fallback, not the calendar. `command` / `commandfor` shipped in every engine in 2025-12, so a project serving current browsers takes it as-is. Where the floor reaches older versions, add one feature-detected fallback script at the layout level (`'command' in HTMLButtonElement.prototype`) — one project-wide crumple zone, never per-component wiring, deleted when the floor clears. The script form of a user-triggered opening — `showModal()`, `close()`, or a popover call behind a click listener on a command button — belongs in that fallback. The fact that such a fallback is possible is not a reason to write `showModal()` behind a click listener by hand in a component.
