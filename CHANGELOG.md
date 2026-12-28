# Better Car Mirrors 0.2

- Added mirror roll adjustment to straighten tilted views: X/Y on a controller or Q/E on the keyboard.
- Added automatic saving and loading of mirror settings per vehicle model, including roll and enabled state.
- Fixed mirror-position reversion during physical-part and animation updates; the final correction was user-confirmed in game.
- Avoided full vehicle-animation refreshes during normal driving pose-buffer changes.
- Reapplied configured angles after edit-triggered animation refreshes and rig rediscovery.
- Removed Reset selected mirror and its shortcut; Reset this vehicle affects the current model only.
- Kept Enable adjustment at the bottom, ON by default for new profiles, while preserving existing profiles.
- Retained standalone operation, controller menu navigation and the black/blue pixel interface.

Tested setup: game build 1.0.2.1 through Vodka Continued 1.1.1. Reflection quality,
distortion and FOV are unchanged; compatibility with every vehicle is not confirmed.
