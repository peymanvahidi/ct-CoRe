# CT - CoRe paper

This is the repo where we used the pdf2ct and then ct2pdf skills for [CoRe paper](https://openreview.net/pdf?id=WJIDorHiuZ)

## What we did
1. Used a simple prompt template to invoke the pdf2ct skill (mentioning we only wan tot do benchmarks with gemini models).
 * Dureing this process the agent changed the ttl files again, which the details can be found [here](pdf2ct_fixed_issues.md)
2. Then used [this](ct2code_prompt.md) prompt to invoke the ct2code skill, after a few following manual prompts, to fix the gemini api model naming, and limitng the dataset evaluation calls we come up with the results below.
 * during this process I saw that agent (despite being the phase of ct2code) changed some lines in the [solution](results/solutions/gemini-2-5-pro.jsonld) file, like adding:
 ```
 "schema:codeRepository": "CoRe/results/run_gemini_2_5_pro.py"
 ```

## Results
We ran all 489 CoRe Lite control-dependency trace instances (the full Lite subset for this task).
Model used: `gemini-2.5-pro` (stable endpoint) — the paper used `gemini-2.5-pro-preview-05-06`, so results are not directly comparable.

| Metric | Our Run (474 valid) | Our Run (all 489) | Paper (Table 4) |
|---|---|---|---|
| F1 Score | 82.03% | 80.20% | 92.49% |
| Correct Trace Rate | 96.93% | 96.93% | 92.26% |
| Recall | 69.83% | 67.22% | — |

15/489 instances (3.1%) hit API failures on all retries and were excluded from the primary metrics (they defaulted to `False`, inflating FN). Full stats including failures are preserved in the metrics JSON under `metrics_all`.

The remaining gap vs. the paper is attributed to the model version: stable `gemini-2.5-pro` vs. the `gemini-2.5-pro-preview-05-06` snapshot used in the paper. The higher CT suggests the current model is more conservative but produces more accurate traces when it does predict positive.