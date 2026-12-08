# Changelog

## 1.1.0 — December 8, 2026

### Input

- Fixed keyboard and mouse controlling both characters after switching to Barry and Natalia. The fix applies automatically on launch.
- Split Player 2 inventory navigation from Player 1 movement keys in both campaign pairings.
- Bound gameplay and campaign inventory prompts to the owning player so the two views can show the correct device icons.
- Routed the lockbox indicator to Player 2's controller in mixed keyboard and controller co-op.
- Added controller rumble at the lockpick sweet spot and a longer pulse when a lock sets. The game’s vibration setting controls both.

### HUD

- Moved the map, map icons and map mask to the top-right anchor of each wide stacked view.
- Extended the red damage effect and black doorway fade across the affected player's full viewport.

### Verification

- The Workspace build launched and loaded the new hooks. Simulated tests covered inventory ownership, controller rumble and the vibration setting. Live two-player verification of the latest inventory and rumble changes is pending.

## 1.0.0 — December 5, 2026

- Initial public release with borderless wide stacked campaign co-op, keyboard and mouse for Player 1 and an XInput controller for Player 2.
- Included crosshair and equipment HUD alignment, Player 2 A/X interactions, the F9 camera settings panel and the shortened RE NET startup check.
