# BACKLOG.md

## 0. Purpose

Scope-control buffer. New ideas, non-critical improvements, and deferred features go here before entering implementation.

Default decision for new features after scope agreement:

```txt
DEFER
```

## 1. Decision Values

```txt
ACCEPT
DEFER
REJECT
NEEDS_CLARIFICATION
CONVERT_TO_TEST
CONVERT_TO_BUGFIX
```

## 2. Priority Values

```txt
P0: Critical for core value or release
P1: Important for current milestone
P2: Useful but not required
P3: Nice-to-have
P4: Dangerous scope creep
```

## 3. Backlog Item Template

```md
## BL-XXX: [Title]

### Summary
...

### Priority
P0 / P1 / P2 / P3 / P4

### Risk Labels
SCOPE_CREEP / AMBIGUOUS / UNTESTED / DEPLOYMENT_RISK / DATA_MODEL_CHANGE / UX_POLISH / SECURITY / PERFORMANCE

### Critical for Current Goal?
YES / NO

### Ambiguity Impact
LOW / MEDIUM / HIGH

### Test Impact
LOW / MEDIUM / HIGH

### Implementation Risk
LOW / MEDIUM / HIGH

### Decision
ACCEPT / DEFER / REJECT / NEEDS_CLARIFICATION / CONVERT_TO_TEST / CONVERT_TO_BUGFIX

### Reason
...
```
