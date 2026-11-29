---
name: PFVL browser Back guard
description: Preserve unsaved edits when users use browser Back or Forward in the portal.
---

For same-document history traversal in Chromium, cancel the traversal through the Navigation API before it changes the active route. In browsers without the Navigation API, `popstate` arrives after the browser has already moved; restore a stable entry for the page being edited before prompting instead of leaving a pending forward traversal. On confirmation, replay the captured browser traversal and reconcile Wouter if Safari changes the address bar without delivering the expected route event.

**Why:** Safari could retain a stale history position after “Continue editing,” making the next Back action skip a page or appear to go back twice. A stable current entry keeps cancellation separate from the next confirmed exit.

**How to apply:** When changing the shared unsaved-changes guard or router, preserve both Navigation API and `popstate` paths. Verify that cancelling Back keeps the form and the current history position, and that a subsequent confirmed Back reaches the original destination in one step.
