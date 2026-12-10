# AI Audit — Notebook Modeling Work

## Scope

This audit covers the earlier conversation about the credit-card default notebook's baseline, model comparison, optimization, and evaluation. The findings below are based on the user's actual follow-up corrections, paraphrased for clarity.

## User-caught issues

1. **Optimization changes were not actually present in the notebook.** After the assistant claimed to add the `max_depth` optimization, the user said, “Bro you didnt do anything.” The assistant acknowledged the notebook changes had been undone and then added the search directly to Model Optimization and verified it. **Lesson:** confirm the requested code is saved in the target notebook before claiming completion.

2. **The displayed optimization results did not match the user's test-only reporting request.** The assistant initially showed CV metrics alongside test metrics and explained that CV scores were not training accuracy. The user clarified they wanted to see test accuracy, not training accuracy, and asked for an overall check. The assistant then changed the displayed optimization tables to test metrics only. **Lesson:** distinguish internal model selection from the scores the user wants displayed, and confirm the table columns meet that request.

3. **The Evaluation code risked doing unnecessary model work.** The user explicitly said the metrics were already saved in dictionaries and asked not to run the pipelines again. The assistant updated the Evaluation cell to read `baseline_metrics` and `optimization_results` instead of retraining. **Lesson:** reuse existing results when requested; avoid duplicate training and inconsistent outputs.

4. **The first Evaluation table used unwanted color highlighting.** The assistant added green highlighting even though it was not needed for the requested comparison. The user said the color made the results hard to see and asked for it to be removed. The assistant removed the highlighting from the first table. **Lesson:** keep presentation styling restrained and preserve readability.

## Overall

The main repeated failures were claiming a notebook change before confirming it persisted, showing metrics in a form the user did not want, and adding unnecessary presentation styling. Later responses corrected these issues, but the corrections should have been driven by the original requirements.
