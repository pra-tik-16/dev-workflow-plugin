# Testing Patterns & Rules

## Test Pyramid
- **80% Unit:** Fast, isolated logic tests.
- **15% Integration:** API routes, database queries, component interactions.
- **5% E2E:** Critical user journeys in a real browser.

## Rules
- **Name clearly:** `should <expected behavior> when <condition>`.
- **DAMP over DRY:** Favor readable, self-contained tests over clever shared abstractions.
- **Mock at boundaries only:** Mock external APIs/time, not the code under test.
- **Regression rule:** Every bug fix gets a test that fails before the fix and passes after.