---
name: unit-tests
description: Flightwatching method to write unit tests that find bugs instead of confirming the code, structured as GIVEN / WHEN / THEN and covering nominal, boundary, off-nominal and exotic cases, in Java, Angular and Node.js. Use when asked to write, add, complete or review unit tests in a Flightwatching repository.
---

# Unit tests

A test written to pass proves nothing. Derive the cases from what the code must do (spec, ticket, caller), not from what it does.

## 1. Contract first

Before reading the function body, write down what it must do: inputs, outputs, units, errors, side effects. If unclear, ask or state the assumption in the test name. Then read the implementation for extra branches and limits.

## 2. Test matrix before test code

List the cases in a table first. Every category gets at least one case, or a line saying why it does not apply:

| Category | Covers |
| :--- | :--- |
| Nominal | Typical valid inputs, one per equivalence class |
| Boundary | Each limit: `min-1`, `min`, `min+1`, `max-1`, `max`, `max+1`, empty, one element |
| Off-nominal | Invalid or missing input, failing dependency (timeout, HTTP 500): the expected error or fallback |
| Exotic | Valid but rare inputs that break naive code: see [references/exotic-inputs.md](references/exotic-inputs.md) |

Decision logic with several conditions (alerting, filtering, state machines): add cases until each condition alone changes the outcome (MC/DC, DO-178C). For `a && b`: `TT`, `FT`, `TF`.

## 3. GIVEN / WHEN / THEN

- One behavior per test, named after the scenario and the expected result.
- Three blocks marked `// GIVEN`, `// WHEN`, `// THEN`. WHEN makes one call; THEN only asserts, no `if` or loop.
- Several cases of one behavior: the framework's parametrization, one readable name per case.
- Mock only what crosses a boundary (HTTP, database, broker, clock, filesystem), never the code under test. Fake the clock, never sleep.

Examples and tools for Java, Angular and Node.js: [references/stacks.md](references/stacks.md).

## 4. Independent expected values

- Expected values come from the spec, a hand calculation or real recorded data, written as literals.
- Never compute them with the code under test or a copy of its formula, and never paste its output.
- Assert the exact value, not just non-null, type or length.

## 5. When a test fails

- Never change the expected value, loosen the assertion or skip the test to get green.
- Decide from the contract whether the test or the code is wrong. A code bug is reported with the failing case; fix it only if the task includes it.
- A known, unfixed bug stays as a disabled test with the reason and ticket, never deleted.

## 6. Prove the tests can fail

Break the code on purpose (flip a comparison, `<` to `<=`, return a constant, drop a branch): at least one new test must fail. Revert. If the repository has PIT or Stryker, run it on the changed files instead.

## Before handing back

- Matrix covers the four categories, or says why one does not apply.
- No expected value comes from running the code; no assertion weakened, no test skipped.
- Breaking the code made a new test fail.
- Bugs found are reported separately from the tests added.
