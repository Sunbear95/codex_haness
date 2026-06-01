# VALIDATION/RISK_REGISTER.md

## 0. Purpose

Track risks before they become failures.

Risk: something that may cause failure later. Failure: something that already failed validation.

## 1. Status

```txt
Document status: DRAFT
Open risks: 0
Critical risks: 0
Accepted risks: 0
Validator decision: NOT_RUN
```

## 2. Risk Rules

Every major risk must be recorded and must have mitigation. Critical risks block final PASS unless explicitly mitigated or accepted with fallback.

## 3. Categories

```txt
AMBIGUITY
SCOPE_CREEP
TEST_COVERAGE
FALSE_SUCCESS
BUILD
RUNTIME
DEPLOYMENT
EXTERNAL_API
AI_NONDETERMINISM
AUTH
DATABASE
STATE_MANAGEMENT
UI_COMPLEXITY
PARALLEL_WORK
FILE_CONFLICT
COST
SECURITY
PERFORMANCE
DOCUMENTATION
USER_EXPERIENCE
HUMAN_INTERVENTION
```

## 4. Active Risk Table

| Risk ID | Title | Category | Severity | Probability | Status | Mitigation |
|---|---|---|---|---|---|---|
| R-001 | Requirements unclear | AMBIGUITY | High | Medium | OPEN | Clarify PRD/AC before implementation |
| R-002 | Scope creep | SCOPE_CREEP | High | Medium | OPEN | Enforce BACKLOG.md |
| R-003 | False success claim | FALSE_SUCCESS | Critical | Medium | OPEN | Require validation evidence |
| R-004 | Test coverage too weak | TEST_COVERAGE | High | Medium | OPEN | Map P0 AC to tests |
| R-005 | Build/run command unknown | BUILD/RUNTIME | High | Medium | OPEN | Repository inspection + STATUS.md |

## 5. Risk Template

```md
## R-XXX: [Risk title]

### Status
OPEN / MITIGATING / MITIGATED / ACCEPTED / TRIGGERED / CLOSED / DEFERRED

### Category
...

### Severity
Critical / High / Medium / Low

### Probability
High / Medium / Low / Unknown

### Description
...

### Trigger Condition
...

### Impact
...

### Mitigation Plan
1.
2.
3.

### Fallback Plan
...

### If Triggered, Record Failure
F-XXX in VALIDATION/VALIDATION_REPORT.md
```
