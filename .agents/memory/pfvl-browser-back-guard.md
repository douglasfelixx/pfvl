---
name: PFVL browser Back guard
description: Preserve unsaved edits when users use browser Back or Forward in the portal.
---

For same-document history traversal in Chromium, cancel the traversal through the Navigation API before it changes the active route. If the user confirms leaving, replay the exact destination entry with `navigation.traverseTo(destination.key)`; invoking `history.back()` immediately after a canceled traversal may not replay it reliably. Keep the existing `popstate` path for browsers without the Navigation API.

**Why:** The portal's in-app links already showed the unsaved-changes prompt, but desktop Chrome could lose edits when its toolbar Back button moved the SPA before the guard ran. iPhone browsers depend on the existing fallback.

**How to apply:** When changing the shared unsaved-changes guard or router, preserve both navigation paths and verify cancellation keeps the current form values while confirmation reaches the original history destination.
