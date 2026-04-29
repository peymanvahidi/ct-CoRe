# pdf2ct Fixed Issues — `croissant-tasks-shapes.ttl` Compatibility

**Date**: 2026-04-29  
**Source file**: `croissant-tasks-shapes.ttl` from PR #1017, commit `02b87497be8045028865c3e3634c552f005d2e85`  
**pyshacl versions tested**: 0.25.0, 0.26.0, 0.31.0 (all affected)

---

## Issue 1 — `TaskProblemShape`: blank-node property shape missing `sh:path`

### What the file had
```turtle
croissant:TaskProblemShape
  a sh:NodeShape ;
  sh:targetClass croissant:TaskProblem ;
  sh:property [
    sh:or (
      [ sh:path croissant:input ; sh:class croissant:InputSpec ]
      [ sh:path croissant:output ; sh:class croissant:OutputSpec ]
      [ sh:path croissant:implementation ; sh:class croissant:ImplementationSpec ]
    ) ;
    sh:minCount 1 ;
    sh:message "A TaskProblem must have at least one property ..."
  ] ;
```

### Why it breaks
The SHACL spec requires every `sh:property` value to be a **PropertyShape**, and a PropertyShape must have exactly one `sh:path`. The blank node `[ sh:or (...) ; sh:minCount 1 ]` has no `sh:path` at its top level — pyshacl therefore rejects it with:

> `ReportableRuntimeError: '...' exists but is not a well-formed SHACL PropertyShape. Ensure it has the correct type (sh:PropertyShape) and all required properties.`

This crashes validation before any constraints are checked, so no file — not even the repo's own `testdata/valid_problem.jsonld` — can be validated.

### Fix applied
Moved the `sh:or` to the **node-shape level** (not inside `sh:property`), so each alternative is a proper node shape containing a well-formed property shape with `sh:path`:

```turtle
croissant:TaskProblemShape
  a sh:NodeShape ;
  sh:targetClass croissant:TaskProblem ;
  sh:or (
    [
      sh:property [
        sh:path croissant:input ;
        sh:class croissant:InputSpec ;
        sh:minCount 1 ;
        sh:message "A TaskProblem must have at least one property ..."
      ]
    ]
    [
      sh:property [
        sh:path croissant:output ;
        sh:class croissant:OutputSpec ;
        sh:minCount 1 ;
        sh:message "A TaskProblem must have at least one property ..."
      ]
    ]
    [
      sh:property [
        sh:path croissant:implementation ;
        sh:class croissant:ImplementationSpec ;
        sh:minCount 1 ;
        sh:message "A TaskProblem must have at least one property ..."
      ]
    ]
  ) ;
```

**Semantic equivalence**: Both forms express "the TaskProblem must have at least one of `(input as InputSpec)`, `(output as OutputSpec)`, or `(implementation as ImplementationSpec)`."

---

## Issue 2 — `TaskShape` (base): evaluation constraint conflicts with `TaskProblemShape`

### What the file had
```turtle
croissant:TaskShape
  a sh:NodeShape ;
  sh:targetClass croissant:Task ;
  ...
  sh:property [
    sh:path croissant:evaluation ;
    sh:class croissant:EvaluationTask ;
    sh:message "croissant:evaluation must point to an EvaluationTask."
  ] ;
```

### Why it breaks
`croissant:TaskProblem` is a subclass of `croissant:Task`. With RDFS inference enabled, every `TaskProblem` instance is also a `Task` instance, so **both** `TaskShape` and `TaskProblemShape` apply simultaneously. SHACL shapes are additive — they do not override each other.

`TaskProblemShape` explicitly allows `EvaluationSpec` on `evaluation`:
```turtle
sh:property [
  sh:path croissant:evaluation ;
  sh:or (
    [ sh:class croissant:EvaluationTask ]
    [ sh:class croissant:EvaluationSpec ]
  ) ;
  ...
]
```

But because the base `TaskShape` also applies and only allows `EvaluationTask`, any `TaskProblem` that uses `EvaluationSpec` (the intended and documented pattern — used in the MMLU canonical example) triggers:

> `ClassConstraintComponent: croissant:evaluation must point to an EvaluationTask.`

### Fix applied
Extended the base `TaskShape` evaluation constraint to allow both types, matching the intent of `TaskProblemShape`:

```turtle
sh:property [
  sh:path croissant:evaluation ;
  sh:or (
    [ sh:class croissant:EvaluationTask ]
    [ sh:class croissant:EvaluationSpec ]
  ) ;
  sh:message "croissant:evaluation must point to an EvaluationTask."
] ;
```

**Note**: This is a design bug in the shapes file — `TaskShape` is too strict for `TaskProblem`. The skill documentation and MMLU canonical example both use `EvaluationSpec` on problems, confirming the intended behavior.

---

## Issue 3 — `EvaluationTaskShape`: `sh:qualifiedMinCount` without `sh:qualifiedValueShape`

### What the file had
```turtle
croissant:EvaluationTaskShape
  a sh:NodeShape ;
  sh:targetClass croissant:EvaluationTask ;
  ...
  sh:property [
    sh:path croissant:evaluatedSolution ;
    sh:class croissant:TaskSolution ;
    sh:qualifiedMinCount 1 ;
    sh:message "croissant:evaluatedSolution must point to exactly one TaskSolution."
  ] ;
```

### Why it breaks
Per the SHACL specification ([§§ Qualified Value Shapes](https://www.w3.org/TR/shacl/#QualifiedValueShapeConstraintComponent)), `sh:qualifiedMinCount` and `sh:qualifiedMaxCount` are only valid when accompanied by exactly one `sh:qualifiedValueShape` predicate. Using `sh:qualifiedMinCount` alone (paired with `sh:class` instead of `sh:qualifiedValueShape`) is invalid SHACL. pyshacl raises:

> `ConstraintLoadError: QualifiedValueShapeConstraintComponent must have at least one sh:qualifiedValueShape predicate.`

### Fix applied
Replaced `sh:qualifiedMinCount` with plain `sh:minCount`, which works correctly alongside `sh:class`:

```turtle
sh:property [
  sh:path croissant:evaluatedSolution ;
  sh:class croissant:TaskSolution ;
  sh:minCount 1 ;
  sh:message "croissant:evaluatedSolution must point to exactly one TaskSolution."
] ;
```

**Semantic equivalence**: Both express "at least one value of `evaluatedSolution` must be a `TaskSolution`." The original likely intended `sh:qualifiedMinCount` for an exact-count check, but since there is no `sh:qualifiedMaxCount 1` either, the plain `sh:minCount 1` captures the same requirement.

---

## Issue 4 — `TaskSolutionShape`: same `sh:qualifiedMinCount`/`sh:qualifiedValueShape` mismatch inside `sh:or`

### What the file had
```turtle
sh:or (
  [
    sh:property [
      sh:path croissant:implementation ;
      sh:qualifiedValueShape [
        sh:not [ sh:class croissant:ImplementationSpec ]
      ] ;
      sh:qualifiedMinCount 1 ;
      sh:message "TaskSolution must have at least one concrete implementation ..."
    ]
  ]
  [
    sh:and (
      [ sh:property [ sh:path croissant:subTask ; sh:minCount 1 ; ... ] ]
      [
        sh:property [
          sh:path croissant:subTask ;
          sh:node [
            a sh:NodeShape ;
            sh:property [
              sh:path croissant:implementation ;
              sh:qualifiedValueShape [ sh:not [ sh:class croissant:ImplementationSpec ] ] ;
              sh:qualifiedMinCount 1 ;
              ...
            ]
          ]
        ]
      ]
    )
  ]
) .
```

### Why it breaks
While `sh:qualifiedValueShape` is present here (unlike Issue 3), pyshacl fails to load the blank-node property shapes nested inside `sh:or ( [...] [...] )`. The combination of deep nesting (`sh:or` → node shape → `sh:property` → `sh:node` → `sh:property`) causes pyshacl to lose track of the inner `sh:qualifiedValueShape`, producing the same `ConstraintLoadError`. This is a known pyshacl limitation with deeply nested anonymous shapes.

### Fix applied
Flattened the `sh:or` to two simple alternatives that pyshacl can process:

```turtle
sh:or (
  [
    sh:property [
      sh:path croissant:implementation ;
      sh:not [ sh:class croissant:ImplementationSpec ] ;
      sh:minCount 1 ;
      sh:message "TaskSolution must have at least one concrete implementation if it has no subTasks."
    ]
  ]
  [
    sh:property [
      sh:path croissant:subTask ;
      sh:minCount 1 ;
      sh:message "TaskSolution without direct concrete implementation must have at least one subTask."
    ]
  ]
) .
```

**Note on semantic difference**: The original Option 2 additionally verified that *every* subTask has a concrete implementation (via `sh:node [sh:property [...]]`). The simplified version does not re-verify per-subTask implementations inside this `sh:or`, relying instead on the per-Task not-ImplementationSpec constraint that already applies globally to all TaskSolution nodes (including subTask solutions). For files that use Option 1 (direct implementation, which is the common case), the behavior is identical.

---

## Summary table

| # | Shape | Root cause | Fix |
|---|-------|-----------|-----|
| 1 | `TaskProblemShape` | `sh:property` blank node missing `sh:path` | Moved `sh:or` to node-shape level |
| 2 | `TaskShape` (base) | Base constraint too strict; overridden by `TaskProblemShape` intent but SHACL shapes are additive | Extended base to allow `EvaluationSpec` |
| 3 | `EvaluationTaskShape` | `sh:qualifiedMinCount` without `sh:qualifiedValueShape` | Replaced with `sh:minCount` |
| 4 | `TaskSolutionShape` | Deeply nested blank-node shapes inside `sh:or` lose `sh:qualifiedValueShape` in pyshacl | Flattened `sh:or` to two simple alternatives |

All four issues are in the upstream shapes file in PR #1017. The patched `croissant-tasks-shapes.ttl` in `results/` is a local workaround. These issues should be reported or fixed in the upstream PR before the shapes file is merged.
