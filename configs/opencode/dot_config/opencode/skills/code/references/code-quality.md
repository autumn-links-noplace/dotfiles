## Code Implementation Guidelines

### Write for Humans First (Fowler)

"Any fool can write code that a computer can understand. Good programmers write code that humans can understand."

Prioritize readability and maintainability over cleverness.

### Naming Conventions

**Reveal Intent**
- Names should explain what, why, and how in that order of priority
- If a name requires a comment, the name needs improvement

**Pronounceable Names**
- Use words you can speak (avoid abbreviations like genymdhms)
- Makes discussion and code review easier

**Searchable Names**
- Single-letter names are hard to find (except loop counters i, j, k in short loops)
- Use descriptive names for anything with significant scope

**Avoid Mental Mapping**
- Don't force readers to translate names to concepts
- Use problem-domain terminology directly

**Consistency Over Cleverness**
- Follow project conventions
- Prefer boring, predictable code

### Function Quality

**Do One Thing (Single Responsibility)**
- Function should have one reason to change
- If you use "and" to describe it, it does too much

**One Level of Abstraction**
- All statements in function should be at same abstraction level
- High-level concepts shouldn't mix with low-level details

**Descriptive Names Eliminate Comments**
- Long, descriptive function names are better than short, cryptic ones
- Good names make comments unnecessary

**Minimal Parameters (≤3 ideal)**
- More than 3 parameters suggests need for parameter object
- Avoid boolean flags (create two functions instead)
- Avoid output parameters (return values instead)

**No Side Effects**
- Function should do only what its name promises
- Avoid temporal coupling (requiring specific call order)
- No hidden effects on global state

**Command-Query Separation**
- Functions either change state (command) or return data (query), not both
- Exception: builder patterns, fluent interfaces

**Prefer Exceptions to Error Codes**
- Exceptions separate happy path from error handling
- Error codes lead to deeply nested conditionals
- Use language-appropriate error handling (exceptions, Result types, error returns)

### Manage Complexity (McConnell)

**Table-Driven Methods**
- Replace complex nested conditionals with data lookups
- Move logic into data structures
- Easier to test and maintain

**Guard Clauses (Early Returns)**
- Handle error/edge cases at start of function
- Early return for special cases
- Keep happy path at lowest indentation level

**Extract Method Refactoring**
- Long functions → extract smaller, well-named functions
- Complex expressions → extract to descriptive boolean functions
- Repeated code → extract to shared function

**Replace Magic Numbers with Constants**
- Named constants reveal intent and purpose
- Easier to change in one place
- Self-documenting code

**Keep Nesting Shallow**
- Maximum 3 levels of indentation
- Use extraction, guard clauses, or early returns
- Reduces cognitive load

**Polymorphism Over Switch/Case**
- Type-based switching → interface/inheritance structure
- Replace Conditional with Polymorphism refactoring
- More extensible and testable

### Comments

**Explain Why, Not What**
- Code should be self-documenting (what it does)
- Comments explain intent, rationale, constraints (why it exists)
- If code needs "what" comment, refactor for clarity first

**Good Code Is Self-Documenting**
- Prefer clear code over explanatory comments
- Extract complex logic into well-named functions

**Document Assumptions**
- Preconditions, postconditions
- Expected invariants
- Business rules or domain constraints

**TODO Comments for Follow-Up**
- Mark areas needing future work
- Include ticket number or context
- Don't let TODOs accumulate indefinitely

### Defensive Programming

**Validate Inputs at Boundaries**
- Check parameters at public API boundaries
- Convert external data to internal types early
- Trust internal data after validation (barricades)

**Assertions for Impossible Conditions**
- Document assumptions that should never be violated
- Fail fast in development if assertion fires
- Consider how to handle in production (log, throw, or remove)

**Handle Errors Explicitly**
- Don't ignore exceptions or error codes
- Catch specific exceptions, not generic ones
- Provide context in error messages

**Fail Fast with Clear Messages**
- Detect errors as close to source as possible
- Error messages should be actionable
- Include relevant context (values, state)

### Error Handling

**Language-Appropriate Approaches**
- Exceptions: Java, Python, TypeScript (try-catch-finally)
- Result/Option types: Rust, functional languages (Ok/Err, Some/None)
- Error return values: Go (multiple returns, explicit error checking)

**Don't Return Null**
- Use Optional/Maybe patterns
- Return empty collections instead of null
- Null-safe operators (?., ??, ?:) where available

**Error Context**
- Include what went wrong
- Include relevant input values
- Include what was expected
- Stack traces for debugging

### Clean Code Principles (Martin)

**DRY (Don't Repeat Yourself)**
- Duplication is root of many maintenance problems
- Extract repeated code into shared functions
- Knowledge should have single source of truth

**Single Responsibility Principle**
- Each class/function has one reason to change
- Separate concerns into distinct modules

**Avoid Temporal Coupling**
- Functions shouldn't require specific call order
- Make dependencies explicit (parameters)
- Use builder pattern if construction is complex

**Descriptive Conditionals**
- Extract complex conditions into well-named boolean functions
- Makes logic readable and testable

### Best Code is No Code

- Every line is a liability: bugs, maintenance, complexity
- Before coding, exhaust alternatives: configuration, existing libraries, data-driven approaches, feature removal
- Start with minimal solution; add complexity only when testing demands it
- Prefer deleting code over adding code
- Trade-offs: Brevity vs Features vs Speed vs Robustness vs Flexibility (choose consciously)

