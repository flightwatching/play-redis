# Tools per stack

| | Java | Angular | Node.js |
| :--- | :--- | :--- | :--- |
| Framework | JUnit 5 + AssertJ | Jasmine/Karma or Jest, `TestBed` | Jest, Vitest or Mocha |
| Table of cases | `@ParameterizedTest` + `@CsvSource` / `@MethodSource`, `name = "{0}"` | `for` over a case array generating `it(...)` (Jasmine), `it.each` (Jest) | `it.each` / `test.each` |
| Boundary mocks | Mockito | `HttpTestingController`, `jasmine.createSpyObj` / `jest.fn` | `jest.fn` / `vi.fn`, `nock` or `msw` for HTTP |
| Clock | inject a `java.time.Clock`, `Clock.fixed(...)` | `fakeAsync` + `tick`, `jasmine.clock()` | `jest.useFakeTimers()` / `vi.useFakeTimers()` + `setSystemTime` |
| Asserting an error | `assertThrows` / `assertThatThrownBy` | `expect(() => ...).toThrow()`, `HttpTestingController.flush(..., { status: 500 })` | `await expect(promise).rejects.toThrow(...)` |
| Known bug left open | `@Disabled("BUG-123: reason")` | `xit` / `pending('BUG-123: reason')` | `it.failing` (Jest), `it.fails` (Vitest), `it.skip` with the reason |
| Mutation testing | PIT (`pitest`) | Stryker | Stryker |

## Java (JUnit 5)

```java
@Test
@DisplayName("heading delta wraps through north")
void headingDeltaWrapsThroughNorth() {
    // GIVEN a heading just before north and a target just after
    int current = 355, target = 5;

    // WHEN computing the turn
    int delta = Headings.delta(current, target);

    // THEN the turn is 10° to the right, not 350° to the left
    assertEquals(10, delta);
}
```

## TypeScript (Jest, Vitest or Jasmine)

```ts
it('heading delta wraps through north', () => {
  // GIVEN a heading just before north and a target just after
  const current = 355, target = 5;

  // WHEN computing the turn
  const delta = headingDelta(current, target);

  // THEN the turn is 10° to the right, not 350° to the left
  expect(delta).toBe(10);
});
```

## Pitfalls

- Angular: test a component through its template (`fixture.debugElement`, rendered text, emitted outputs), not by calling its private methods. Call `fixture.detectChanges()` in WHEN when the scenario is a change of input.
- Async code in Node.js and Angular: always `await` or return the promise, or the test passes before the assertion runs. Check it by making the assertion wrong once.
