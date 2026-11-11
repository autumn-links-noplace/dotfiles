# iOS testing pyramid

When planning, implementing, or reviewing iOS tests, favor **more unit tests, fewer integration tests, and the fewest UI tests**. Choose the lowest level that can meaningfully verify each behavior and risk; don't enforce percentages or add redundant tests just to meet a ratio. Project requirements and critical risks take priority.

## Unit: most coverage

- Test domain rules, transformations, state transitions, timing calculations, boundaries, invalid input, and error handling in fast, deterministic tests.
- Replace slow or nondeterministic dependencies with focused fakes where appropriate. Test observable behavior rather than private implementation details; don't mock away the behavior under test.
- Use parameterized or table-driven cases for meaningful combinations. Keep cases independent and avoid reliance on clocks, network, simulator state, or audio hardware.

## Integration: component boundaries

- Test real interactions where mocks cannot establish confidence: persistence save/reopen and migrations, repository/model behavior, framework adapters, and service boundaries.
- Cover representative success, failure, and lifecycle cases. Isolate stores, files, and other resources per test, and verify cleanup without altering shared data.
- Retain integration tests for contracts even when individual components have unit tests; don't repeat the full unit-test matrix at this level.

## UI: essential workflows

- Use a small number of UI tests for critical user journeys, control availability, accessibility identifiers and labels, navigation, and wiring that cannot be verified reliably below the UI layer.
- Prefer stable accessibility queries and semantic interactions over coordinates; use coordinate interactions only when necessary, with a documented reason. Keep setup deterministic, and avoid duplicating unit-level combinations.
- Automated UI assertions do not replace manual VoiceOver, Dynamic Type, appearance, or device-specific checks when those are needed.

## Running and reporting

- Start with focused tests, then run broader suites as requested or required by project instructions. Respect the user's chosen scope and whether to run tests at all.
- Use the `xcode-simulator-tests` skill for isolated simulator selection, separate build outputs, and parallel-run safety.
- Report which tests ran, failures or infrastructure limitations, and relevant gaps. Simulator tests alone cannot establish real-device audio quality, timing, or interruption behavior; verify those manually when applicable.

## Example: metronome

- Unit: onset and accent positions, rests, meter boundaries, timing and wraparound, playback transitions, and error handling.
- Integration: session settings survive save/reopen or migration, and exercise auto-start passes the correct settings through component boundaries.
- UI: select a rhythm and accent, confirm incompatible controls are disabled, and verify a representative session workflow and accessibility labels.
