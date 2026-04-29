I want to evaluate a baseline on a benchmark defined in a Croissant Tasks file. Please use the ct2code skill (.claude/skills/SKILL_ct2code.md) to generate the implementation code and the corresponding TaskSolution file.

## 1. Task Problem
**File Path**: `CoRe/results/problem.jsonld`
**Paper PDF URL**: `CoRe/CoRe.pdf`

## 2. Baseline Specification

### Option B: Skeleton TaskSolution File
**File Path**: `CoRe/results/solutions/gemini-2-5-pro.jsonld`

This file already contains the execution config (few_shot_examples=5-7, temperature=0, reasoning_model=true) and the subtask structure (data_dependency, control_dependency, information_flow). The `croissant:evaluationResults` fields are already populated from the paper — the goal is to generate runnable code that **reproduces** those numbers.

## 3. Environment & Authentication
**API Keys**: Use `GEMINI_API_KEY` environment variable
**Other requirements**: None — all dependencies installable via pip

## 4. Outputs
**Generated Code Destination**: `CoRe/results/run_gemini_2_5_pro.py`
**Raw Outputs Destination**: `CoRe/results/responses/gemini-2-5-pro/`
**TaskSolution Destination**: `CoRe/results/solutions/gemini-2-5-pro.jsonld` (update in-place with logged results)

## 5. Additional Context
- Dataset is on Hugging Face at `lt-asset/CoRe` — load with `datasets.load_dataset("lt-asset/CoRe", split="train")`
- Each instance already has a pre-built `prompt` field — use it directly, do not construct prompts from scratch
- **Run only the control dependency subtask** (`task_id` prefix `"control_"`) with `category == "trace"` (pairwise classification + trace) — do not run data dependency or information flow
- **Limit to 500 instances** sampled from CoRe Lite (`CoRe/lite.json`)
- Evaluation metrics for this subtask: **F1 Score** (dependency classification) and **Correct Trace Rate** (trace generation) — use the official eval script at `scripts/eval.sh` if available, otherwise implement them inline
- Expected results to validate against (from paper Table 4, CoRe Lite, control dependency): F1=92.49%, CT=92.26%
