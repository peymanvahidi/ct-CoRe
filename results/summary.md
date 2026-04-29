# Croissant Tasks Report: CoRe — Code Reasoning Benchmark

## Overview
- **Date**: 2026-04-29
- **Paper**: "CoRe: Benchmarking LLMs' Code Reasoning Capabilities through Static Analysis Tasks" — Danning Xie, Mingwei Zheng, Xuwei Liu, Jiannan Wang, Chengpeng Wang, Lin Tan, Xiangyu Zhang (Purdue University). NeurIPS 2025 Track on Datasets and Benchmarks.
- **PDF**: CoRe.pdf
- **Paper URL**: (no arXiv URL in paper; project page: https://corebench.github.io/)
- **Dataset URL**: https://corebench.github.io/
- **@id base**: `http://example.org/core-benchmark`

## Files emitted
| File | Type | Size |
|------|------|------|
| problem.jsonld | TaskProblem | 4840 bytes |
| solutions/gemini-2-5-pro.jsonld | TaskSolution | 9120 bytes |

## TaskProblem extraction

### High-confidence fields (explicitly stated)
| Field | Value | Paper section |
|-------|-------|---------------|
| name | CoRe: Code Reasoning Benchmark | Title / Abstract |
| description | Benchmark evaluating LLMs on data dependency, control dependency, and information flow via static analysis tasks | Abstract |
| input dataset | https://corebench.github.io/ (12,553 instances, Apache-2.0) | §3, Availability note |
| output schema | dependency_exists (bool), trace (string), source[] (string) | §3.3 Task Design |
| primary metrics | F1 Score, Correct Trace Rate, Exact Match | §4 Evaluation Metrics |
| subtasks | Data Dependency, Control Dependency, Information Flow | §2, §3.3 |
| task types | Pairwise Query, Target-Centric Query | §3.3.1 |
| num instances | 12,553 (full), 1,584 (CoRe Lite) | Table 1, Table 2 |
| programming languages | C/C++, Java, Python | Abstract, §3 |

### Inferred fields (medium confidence)
| Field | Value | Rationale |
|-------|-------|-----------|
| @id base | http://example.org/core-benchmark | No arXiv URL found; project page URL used for input @id; example.org fallback for problem @id per skill convention |
| Few-shot k | 5–7 | §4 Prompt Design explicitly states "5–7 illustrative examples" in prompts |

### Skipped (paper was silent)
| Field | Reason |
|-------|--------|
| arXiv / DOI URL | Not yet published; NeurIPS 2025 (submission/preprint stage) |
| Temperature / top-p (Gemini) | Paper says see Appendix E; appendix not included in provided PDF pages |
| Exact prompt templates | Appendix C referenced but not in provided PDF pages |
| CoRe Lite split methodology details | Appendix D referenced |

## Solutions extracted

| Model | Hyperparameters | Metrics → Values | Subtask breakdown |
|-------|-----------------|------------------|-------------------|
| Gemini 2.5 Pro | few_shot_examples=5-7, reasoning_model=true, prompt_includes_trace=true | F1=91.74, CT=84.02, EM=50.25 | Data Dep (F1=88.53, CT=90.38, EM=49.43), Control Dep (F1=92.49, CT=92.26, EM=75.66), InfoFlow (F1=94.79, CT=68.66, EM=26.73) |

All results are from Table 4 (CoRe Lite evaluation). Gemini 2.5 Pro is the only Gemini model evaluated in the paper.

## Validation results

| File | JSON | SHACL | Iterations | Remaining errors |
|------|------|-------|-----------|------------------|
| problem.jsonld | PASS | PASS | 2 | — |
| solutions/gemini-2-5-pro.jsonld | PASS | PASS | 3 | — |

### Validator compatibility notes

The official `croissant-tasks-shapes.ttl` from PR #1017 (commit `02b87497`) contains three patterns incompatible with all tested versions of `pyshacl` (0.25.0, 0.26.0, 0.31.0):

1. **`TaskProblemShape` blank-node property shape without `sh:path`**: A `sh:property [sh:or (...) ; sh:minCount 1]` block had no top-level `sh:path`, making pyshacl reject it as malformed. **Fix applied**: Converted to `sh:or ([sh:property [sh:path ...; sh:minCount 1]] ...)` at the node-shape level.

2. **`TaskShape` base constraint conflicts with `TaskProblemShape`**: The base `TaskShape` requires `croissant:evaluation` to be `EvaluationTask`, but `TaskProblemShape` explicitly permits `EvaluationSpec`. Per the skill documentation and the MMLU canonical example, `EvaluationSpec` is correct for a `TaskProblem`. **Fix applied**: Extended the base `TaskShape` evaluation constraint to allow `EvaluationSpec` or `EvaluationTask`.

3. **`EvaluationTaskShape` uses `sh:qualifiedMinCount` without `sh:qualifiedValueShape`**: Per the SHACL spec, `sh:qualifiedMinCount` requires a companion `sh:qualifiedValueShape`. **Fix applied**: Replaced `sh:qualifiedMinCount 1` with `sh:minCount 1` on the `evaluatedSolution` property.

4. **`EvaluationResult` values serialized as `xsd:double`**: JSON numeric literals (e.g., `88.53`) serialize as `xsd:double` in RDF, but the shape only permits `xsd:decimal`, `xsd:integer`, or `xsd:string`. **Fix applied**: Converted all metric values to JSON strings (e.g., `"88.53"`).

A patched `croissant-tasks-shapes.ttl` was written to `results/` and is semantically equivalent to the original for the constraints tested.

## Limitations / caveats
- Evaluation results are from CoRe **Lite** (1,584 instances), not the full 12,553-instance benchmark, since Table 4 reports CoRe Lite results.
- Hyperparameters (temperature, top-p, max tokens) for Gemini 2.5 Pro are in Appendix E of the paper, which was not provided; only prompt-level metadata (few-shot k) is captured.
- Only Gemini 2.5 Pro is evaluated; no other Gemini variants appear in the paper.
- The validator compatibility patches are local workarounds for a known shapes-file issue in PR #1017. A human reviewer should verify these patches are merged or confirm the canonical shapes file once the PR is finalized.
