# SPEC/DATA_MODEL.md

## 0. Purpose

Define what data exists, where it is stored, required fields, relationships, persistence, validation, and reset behavior.

## 1. Persistence Decision

```txt
Persistent data required: YES / NO / UNKNOWN
Reason:
```

Default: prefer in-memory, file-based, or simple local storage unless persistence is core to the project.

## 2. Storage Strategy

```txt
[ ] No persistent data
[ ] In-memory state
[ ] File system
[ ] JSON file
[ ] Browser localStorage
[ ] Session storage
[ ] SQLite
[ ] PostgreSQL
[ ] Firebase/Supabase
[ ] External API
[ ] Other:
```

## 3. Entity Summary

| Entity ID | Entity Name | Purpose | Required? | Storage | Related AC |
|---|---|---|---|---|---|
| ENT-001 | TBD | TBD | TBD | TBD | TBD |

## 4. Entity Template

```md
## ENT-XXX: [Entity Name]

### Purpose
...

### Type Definition
```ts
type EntityName = {
  id: string;
  createdAt?: string;
  updatedAt?: string;
};
```

### Fields
| Field | Type | Required? | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | string | YES | generated | non-empty unique string | stable identifier |

### Validation Rules
-

### Reset Rules
How this entity is reset for tests/demo/development:
```

## 5. Input / Output Data

| Input ID | Name | Type | Required? | Validation | Related AC |
|---|---|---|---|---|---|
| INPUT-001 | TBD | TBD | TBD | TBD | TBD |

| Output ID | Name | Type | Required? | Source | Related AC |
|---|---|---|---|---|---|
| OUTPUT-001 | TBD | TBD | TBD | TBD | TBD |

## 6. Reset and Cleanup

```txt
Development reset command or method:
Test reset command or method:
Manual reset steps:
```

## 7. No Persistent Data Declaration

```txt
Persistent data required: NO
Reason:
Runtime state:
Input:
Output:
Reset behavior:
Validation:
```
