---
name: cap-testing
description: Write, change, or review CAP tests. Covers cds.test, Chai assertions, test runner conventions, and behavioral contracts.
---

# CAP tests

- Prefer Chai-style assertions over Jest-style matchers.
- In CAP tests, obtain `expect` from `cds.test()`. Use `import cds from '@sap/cds'` in ESM projects; isolated issue-report capsules use CommonJS as specified below.
- Do not import test functions from `vitest`. CAP's test helper supplies globals; use `--globals` in the npm test script when runner globals are otherwise needed.
- Pass the project root to `cds.test()`; in ESM projects prefer `import.meta.dirname` over URL conversion helpers.

## Minimal assumptions in tests

Test truly expected behavior, not internal implementation details.

- Derive assertions from explicit requirements and observable contracts; do not invent contracts from the current implementation.
- Avoid the anti-pattern of tests that prescribe internal flags, concrete promise types, incidental return shapes, exact helper/query counts, execution positions, or microtask timing unless explicitly required behavior justifies them.
- Preserve coverage of required outcomes, ordering, error propagation, transaction identity, and completed prerequisites while allowing equivalent implementations to change freely.
- When correcting brittle tests, replace implementation-specific assertions with behavioral checks rather than weakening legitimate guarantees.
