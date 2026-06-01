# TEST/TEST_PLAN.md

## 0. Purpose

Define the test and validation strategy.

Tests are the harness.

## 1. Test Philosophy

```txt
1. Test behavior, not implementation details.
2. Test the core flow first.
3. Test invalid input early.
4. Test failure states before polish.
5. Add regression checks for every meaningful fixed bug.
6. Prefer deterministic tests over fragile tests.
7. Do not trust success claims without command evidence.
```

Cut features before cutting essential tests.

## 2. Required Test Types

| Type | Purpose | Required For |
|---|---|---|
| Unit | deterministic logic | validation, transformation, scoring |
| Integration | parts working together | core flow |
| E2E | real user flow | when setup is cheap and stable |
| Smoke | app/tool starts and core path begins | readiness |
| Regression | fixed bug does not return | fixed failures |
| Manual validation | human-observed flow or documentation check | handoff/release |

## 3. Commands

```bash
# Install
TBD

# Test
TBD

# Build
TBD

# Run
TBD

# Smoke
TBD
```

## 4. Generic Required Test Cases

| ID | Test | Priority | Type | Related AC | Status |
|---|---|---|---|---|---|
| TEST-001 | Entry point starts successfully | P0 | Smoke | AC-001/AC-005 | NOT_STARTED |
| TEST-002 | Core successful flow works | P0 | Integration/E2E | AC-002 | NOT_STARTED |
| TEST-003 | Empty input is rejected | P0 | Unit/Integration | AC-003 | NOT_STARTED |
| TEST-004 | Invalid input is handled safely | P0 | Unit/Integration | AC-003 | NOT_STARTED |
| TEST-005 | Output is understandable | P0 | Smoke/Manual | AC-004 | NOT_STARTED |
| TEST-006 | Documented usage works | P0 | Fresh run | AC-005 | NOT_STARTED |
| TEST-007 | Build succeeds if applicable | P0 | Build | AC-005 | NOT_STARTED |
| TEST-008 | No critical skipped tests | P0 | Static inspection | NAC-002 | NOT_STARTED |

## 5. Coverage Tracking

Track behavior coverage before raw line coverage.

```txt
Acceptance Criteria Coverage:
Core Flow Coverage:
Failure Case Coverage:
Regression Coverage:
Build / Run Coverage:
Line Coverage, if available:
```

## 6. Final Minimum Test Requirement

```txt
[ ] Core smoke test passes
[ ] P0 acceptance criteria are validated
[ ] Invalid input behavior is validated
[ ] Build/run command is validated or marked not applicable
[ ] Fresh usage instructions are validated where applicable
[ ] No critical skipped tests exist
[ ] Validator records command evidence
```
