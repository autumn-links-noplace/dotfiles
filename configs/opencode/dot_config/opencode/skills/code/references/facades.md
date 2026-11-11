# Simple facades

A facade gives callers a small, intention-revealing interface to a more complicated subsystem. Consider one when it can hide repeated low-level coordination or isolate callers from details that change independently. Prefer the simplest useful interface; do not add wrappers merely to introduce a pattern.

## Design

- Name operations in the caller's domain, not after the implementation's steps. Keep responsibilities cohesive and methods focused.
- Encapsulate details such as sequencing, protocol calls, or element queries; avoid leaking internal objects unless callers genuinely need them.
- Make meaningful inputs, outcomes, errors, and side effects clear. Do not silently suppress failures or hide surprising state changes.
- Avoid catch-all facades, excessive layers, speculative methods, and one-to-one wrappers that add no clarity. Follow existing project conventions.
- Test observable facade behavior and important boundary interactions; keep lower-level tests where they provide distinct confidence.

## Example: UI-test screen objects

A screen object is a test facade around a screen or cohesive part of one. Expose operations such as `startMetronome()` and observable state such as `isPlaying`, while keeping accessibility queries, waits, and interaction mechanics inside the object. Prefer stable semantic selectors and interactions over coordinates.

Keep scenario intent and assertions visible in the test. The facade may provide explicit, reliable navigation or waiting helpers, but should not hide unexpected failures or perform unrelated actions. Create screen objects when they improve clarity or reduce repeated brittle interactions, not automatically for every screen.
