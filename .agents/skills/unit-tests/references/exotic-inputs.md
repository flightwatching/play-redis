# Exotic inputs

Valid but rare inputs that break naive code. Pick the ones that apply to the code under test.

- Time: UTC midnight rollover, flight crossing midnight, DST change, leap year 29 February, naive versus aware datetimes, timestamps out of order, duplicated timestamps.
- Geography: crossing the antimeridian (179° to -179°), poles, heading wrap 359° to 0°, latitude and longitude swapped.
- Numbers: `0`, negative values, `NaN`, infinity, float rounding (`0.1 + 0.2`), integer overflow, unit mix (ft and m, kt and km/h, lb and kg).
- Text: empty string, spaces only, non-ASCII or Unicode, very long strings, trailing newline, different case.
- Collections: empty, one element, duplicates, unsorted input, very large input.
- Aircraft data: unknown tail number or label, missing parameter, blank time label, message duplicated or received twice.
- Java: `null` in a collection, `Integer` compared with `==` above 127, `BigDecimal` equality with a different scale (`1.0` versus `1.00`), `LocalDateTime` where an `Instant` is needed, default `Locale` and time zone of the machine.
- TypeScript / JavaScript: `null` versus `undefined` versus missing key, `NaN`, `0` and `''` being falsy, numbers above `Number.MAX_SAFE_INTEGER`, `Date` months starting at 0, local time zone of the machine running the tests, a promise that rejects, an observable that errors or never completes.
