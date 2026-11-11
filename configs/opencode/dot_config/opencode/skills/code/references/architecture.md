## Design Philosophy

### Testing Pyramid

- **Unit tests:** Fast, isolated tests of individual functions/classes; usually most numerous.
- **Integration tests:** Test component interactions and dependencies.
- **End-to-end tests:** Test critical user workflows through the entire system; usually fewest.

Focus most effort on unit tests, while covering meaningful integration and end-to-end risks. Do not enforce fixed numerical ratios.

### Vertical Slices

- Deliver features end-to-end (UI → logic → data)
- Each slice should be independently testable and deployable
- Incremental value delivery
- Reduces integration risk

### Clean Architecture

**Dependencies Point Inward**
- Outer layers depend on inner layers, never reverse
- Entities (business rules) → Use Cases (application logic) → Interface Adapters (controllers, presenters) → Frameworks/Drivers (UI, DB, external services)

**Inner Layers Independent**
- Business rules don't know about UI or database
- Use dependency injection to enforce direction
- Test business logic without external dependencies

**Organize by Architectural Concerns**
- Not by file type (utils, helpers)
- By layer: entities, use-cases, adapters, frameworks
- Makes dependencies explicit and manageable

### YAGNI (You Aren't Gonna Need It)

**Build Only What's Needed Now**
- No speculative features or abstractions
- Don't build for imagined future requirements
- Add complexity only when it provides immediate value

**Simplest Thing That Works**
- Start with simple solution
- Refactor to more sophisticated if needed
- Prefer boring, proven approaches

### Performance Last

**Make It Work, Make It Right, Make It Fast**
- First: Correct behavior (tests pass)
- Second: Clean code (refactor)
- Third: Performance (only if needed)

**Optimize After Profiling**
- Don't guess at bottlenecks
- Measure with profiler to find actual slow code
- Many "optimizations" make code slower
