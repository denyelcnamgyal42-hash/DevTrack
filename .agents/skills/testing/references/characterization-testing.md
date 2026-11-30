# Characterization before refactoring

A characterization test records what existing code observably does. It provides
a baseline so a structural change does not accidentally change behavior. Add
these tests before major refactoring, and make them pass against the unchanged
implementation first. Planned features have no existing behavior to characterize.

1. Identify the public boundary affected: a function's result, an API response,
   a persisted state change, or exported content. Inspect current callers and
   requirements to choose representative scenarios.
2. Run those scenarios on the existing implementation using controlled inputs,
   isolated data, and a fixed clock where needed. Include relevant failures and
   edge cases, not only successful paths.
3. Inspect observed results and write explicit expectations. Do not compute the
   expected value by calling the same implementation a second time. If using a
   snapshot, review its contents and normalize only irrelevant volatility such
   as generated identifiers; preserve meaningful ordering and relationships.
4. Confirm the tests pass before refactoring. Keep expectations unchanged while
   improving structure, then rerun affected tests and relevant integration checks.
5. Investigate differences. Preserve intended behavior; handle deliberate behavior
   changes separately with an agreed requirement and a Red-Green-Refactor cycle.

For example, if an existing formatter returns `"Ada, Lin"` for two names, a test
can assert that exact public result before restructuring its loops. Do not assert
the loop count or temporary list contents. This is an illustrative scenario,
not a DevTrack formatter or implemented test.

An observation is not automatically a correct requirement. If current behavior
contradicts the specification, report the discrepancy. Do not silently bless a
bug as a permanent contract or fix it during unrelated refactoring. Agree on the
intended change and add a regression test for the correction. Never regenerate
snapshots or loosen assertions merely to accept a regression.

Record what the baseline covers and what remains unobserved. Passing these tests
supports preservation of covered behavior, not proof that every behavior is unchanged.
