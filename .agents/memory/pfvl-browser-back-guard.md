---
name: PFVL browser Back guard
description: Preserve unsaved edits when users use browser Back or Forward in the portal.
---

For same-document history traversal in Chromium, cancel the traversal through the Navigation API before it changes the active route. In browsers without the Navigation API, `popstate` arrives after the browser has already moved, so traverse forward to restore the exact current entry before prompting. For confirmed same-origin exits, route directly to the captured destination with Wouter's replace navigation rather than depending on Safari to replay a canceled traversal. Keep exact browser-entry replay for other destinations and synchronize the router if traversal events are missing.

**Why:** The portal's in-app links already showed the unsaved-changes prompt, but browser history could move the SPA before the guard ran. Rebuilding history entries with `pushState` or relying only on Safari's traversal events could leave the edited page visible after confirmation.

**How to apply:** When changing the shared unsaved-changes guard or router, preserve both navigation paths and verify cancellation keeps the current form values while confirmation reaches the original history destination without adding entries.
