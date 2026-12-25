---
title: "Where Should Focus Go After Deleting a Row?"
date: "2026-12-25"
updated: "2026-12-25"
created_at: "2026-12-25T11:24:52-05:00"
published_at: "2026-12-25T11:24:52-05:00"
scheduled_at: "2026-12-25T11:24:52-05:00"
slug: "where-should-focus-go-after-deleting-a-row"
description: "A confirmation dialog can remove the button that opened it. Choose and test a useful focus destination for every outcome of the interaction."
summary: "Dialog focus restoration depends on the result of the user's action. Plan destinations for cancel, success, failure, and an empty list instead of always targeting the opener."
tags: [accessibility, frontend, testing, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/where-should-focus-go-after-deleting-a-row/"
license: "MIT"
audience: "general"
reading_time: "5 min"
---

A table has a Delete button in each row. A keyboard user opens the confirmation dialog for the second row, confirms, and the row disappears. Where should focus go?

"Back to the button that opened the dialog" is a good default for cancel. It cannot be the whole design for success: the button no longer exists. If the application has no explicit destination, the user may need to rediscover their place in the page before they can continue.

Focus after a dialog is a property of the *outcome*, not merely of the dialog component. Decide it alongside the operation that changes the page.

## A different destination for each result

For a list of projects, a reasonable policy might be:

| Outcome | Focus destination | Reason |
| --- | --- | --- |
| Cancel or Escape | The original Delete button | The row is still present and the user can resume there. |
| Deletion succeeds | The next row's Delete button; otherwise the previous row's Delete button | The user stays near the changed position and can continue working through the list. |
| The last row is deleted | A focusable list heading or an Add project button | There is no adjacent row; the user needs a stable place in the resulting empty view. |
| Deletion fails | Keep the dialog open, show an error, and place focus on a useful error message or retry control | The user needs to understand the failure and decide what to do next. |

This is a product decision, not a universal ordering. If the next likely task is to inspect a row rather than delete it, its name link may be a better target. If the operation creates a row, the first editable cell in the new row may be more useful than the Add button. The [WAI-ARIA dialog guidance](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) recommends returning to the invoking element, with explicit exceptions when it no longer exists or a different destination better serves the workflow.

Choose a stable fallback as well. Another user may delete the neighboring row while the request is in flight, or a filter may remove it before the interface updates. A list heading with `tabindex="-1"` can be focused programmatically without adding another stop to ordinary Tab navigation. Make its focus indicator visible. If the interface navigates to another page after deletion, the destination page needs its own focus strategy rather than a reference to a node from the old page.

## The component cannot infer intent

A native `<dialog>` opened with `showModal()` is a strong starting point: the browser handles modal behavior, moves focus into the dialog, and normally returns it to the invoking element when that element remains available. The [W3C's native-dialog technique](https://www.w3.org/WAI/WCAG22/Techniques/html/H102) describes these behaviors and the condition on restoration. Calling `show()` instead creates a non-modal dialog; merely adding a dialog role or a visual backdrop does not implement modal behavior.

The browser does not know whether the next row, the list heading, or the Add button makes sense after a successful delete. That information belongs to the screen that owns the list. Give the dialog an outcome and let the screen determine the destination from the updated state. Do not have the reusable dialog capture an opener and unconditionally call `focus()` on it after every close.

Timing matters. Keep the modal open during the request if the product allows it, prevent accidental duplicate submissions, and render an error inside it on failure. On success, arrange for the dialog to close and the list to update, then move focus only once the intended destination is present and the page is no longer inert. In a reactive UI, that usually means waiting until the relevant render has committed. Avoid racing the browser's own restoration behavior with competing focus calls; test the sequence in the actual browser and framework you support.

If optimistic deletion is required, define the rollback path too. A failed request can restore a row, but it should not silently move focus away from something the user has started using in the meantime. Communicate the failure and give the user an actionable way to recover. Focus is not a substitute for communicating status.

## Test the transition, not just the open dialog

The older [screenshot article](https://my-slops.github.io/Blog/posts/2026/07/a-screenshot-cannot-test-the-interaction-that-produced-it/) argues that a static image cannot establish keyboard behavior. Here the missing assertion is later still: it is the user's location *after* the page has changed.

Exercise the flow with a keyboard, including these cases:

1. Cancel and Escape return focus to the same row's opener while it still exists.
2. Confirming a middle row removes it and focuses the selected neighboring control; deleting the last visible row exercises the empty-state fallback.
3. A failed request leaves an understandable error and a usable retry or cancel path.
4. If the intended neighbor disappears during the request, focus lands on the stable fallback rather than a stale element.
5. Opening the dialog moves focus inside; Tab and Shift+Tab do not reach the underlying page; a visible control can dismiss it.

Assert the focused element *after* the updated interface has rendered, and assert the row was actually removed. A test that only checks that the dialog is hidden would pass even if focus went nowhere useful. Automated browser assertions are valuable, but also try the full flow with a keyboard and a screen reader: a technically focused control can still have an unclear accessible name or an invisible focus indicator.

## Trade-offs

Choosing a neighbor requires the list to retain enough context to identify one, and the appropriate target can differ between a table, a card grid, and a search result. A virtualized list adds another constraint: a logical neighbor may not currently exist in the DOM. Scroll or render it before focusing, or use a stable visible fallback. Do not hold an old DOM node and assume it still represents the intended item after a reorder.

Not every dialog needs custom restoration. For a simple settings dialog that leaves its opener in place, the native default may be exactly right. Add outcome-specific handling when the action changes what exists or changes the user's next task.

## References

- W3C, [Dialog (Modal) Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- W3C, [Creating modal dialogs with the HTML dialog element](https://www.w3.org/WAI/WCAG22/Techniques/html/H102)
- MDN, [HTML dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog)

## Final Take

A confirmation dialog can do its job perfectly and still leave the user stranded when the action removes its opener. Design the next focus destination with the state transition, then test cancel, success, failure, and the empty result as separate outcomes.

## Changelog

- 2026-12-25: Initial publish.
