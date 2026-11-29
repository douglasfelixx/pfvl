---
name: PFVL browser Back guard
description: Preserve unsaved edits when users use browser Back or Forward in the portal.
---

For same-document history traversal in Chromium, cancel the traversal through the Navigation API before it changes the active route. If the user confirms leaving, replay the exact destination entry with `navigation.traverseTo(destination.key)`; invoking `history.back()` immediately after a canceled traversal may not replay it reliably. In browsers without the Navigation API, `popstate` arrives after the browser has already moved, so traverse forward to restore the exact current entry before prompting. On confirmation, go back once and explicitly synchronize the SPA router to the captured destination; if no `popstate` arrives, replace the current route as a fallback. Avoid adding history entries with `pushState`.

**Why:** The portal's in-app links already showed the unsaved-changes prompt, but browser history could move the SPA before the guard ran. Rebuilding history entries with `pushState` or relying only on `popstate` could leave Safari on the edited page after the user confirmed leaving.

**How to apply:** When changing the shared unsaved-changes guard or router, preserve both navigation paths and verify cancellation keeps the current form values while confirmation reaches the original history destination without adding entries.
