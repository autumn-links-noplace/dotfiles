## Test Strategy

**Testing Pyramid (Fowler)**
- Most tests: fast, isolated unit tests of components and functions.
- Fewer integration tests: component interactions and dependencies.
- Few end-to-end tests: critical user workflows.

Choose the lowest level that meaningfully verifies each risk; these are guidelines, not numerical quotas. For iOS, also read `ios-testing-pyramid.md`.

**What to Test (Code Complete Ch. 22)**
- Boundaries: minimum, maximum, off-by-one values
- Happy path: normal, middle-of-road values
- Error conditions: invalid inputs, null/undefined, wrong types
- Edge cases: empty collections, zero, negative numbers
- Data flow: defined-used paths, state transitions
- Compatibility: interfaces with other components

**Test Ordering**
- Start with simplest case (often happy path with basic input)
- Progress to boundary cases
- Then error conditions
- Finally complex scenarios
- Build confidence incrementally

**Test Organization**
- Descriptive test names (describe behavior, not implementation)
- Arrange-Act-Assert structure
- One logical assertion per test
- Tests should be independent (no shared state)
