# Test review checklist

Use the relevant items for the changed behavior; consult docs/TESTING.md for the
project's coverage plan rather than treating this list as a substitute.

- [ ] Expectations come from an approved contract or a reviewed characterization baseline.
- [ ] Assertions check observable results and meaningful side effects, not private structure.
- [ ] A new behavior or bug fix had an observed, relevant red result before green.
- [ ] Major refactoring began with characterization tests passing on the original code.
- [ ] Normal cases, relevant boundaries, invalid inputs, and failure paths are covered.
- [ ] Expected values are independent of the implementation being tested.
- [ ] Exceptions and API statuses are specific enough to catch the intended defect.
- [ ] Databases are temporary and isolated, with application-equivalent foreign-key enforcement.
- [ ] Startup hooks, sessions, background work, and dependency overrides cannot reach real data.
- [ ] Fixtures close resources and restore overrides, including after failure.
- [ ] Clock, randomness, filesystem, and network inputs are controlled where relevant.
- [ ] Tests run independently without ordering assumptions, arbitrary sleeps, or live services.
- [ ] Assertions, skips, and snapshots were not weakened or changed merely to turn failures green.
- [ ] Relevant checks were executed; exact commands, actual outcomes, skips, and blockers are reported.
- [ ] Remaining coverage gaps and illustrative-only examples are clearly identified.
