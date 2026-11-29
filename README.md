# ALEX-JUNIOR-AI-EVALUATION

An evidence-led portfolio of AI model evaluation and prompt-engineering experiments.

**Repository:** Public  
**Owner:** alexjunior28122006-lab  
**Status:** Initial portfolio publication; historical cases are being recovered and verified.

## Purpose

This portfolio documents controlled evaluations of AI systems. Each experiment records the task, model metadata when available, original model output, independent verification, scoring, limitations, and lessons learned.

## Evaluation workflow

1. Design a task and define the expected answer or marking criteria.
2. Submit the same complete prompt to the selected AI system.
3. Preserve the model's unedited response and available run metadata.
4. Independently verify factual claims, calculations, code, and reasoning.
5. Score the response against the published rubric.
6. Record limitations and publish the evidence-backed report.

## Evidence policy

- Original prompts and model responses are preserved verbatim when available.
- Reconstructed summaries are explicitly labelled as reconstructed.
- Unknown model/provider/version/settings are recorded as unknown, not guessed.
- A score without its original response is provisional or historical, not independently reproducible.
- Missing cases are listed as missing; no synthetic experiments are created to fill gaps.

## Portfolio status

| Cases | Current evidence status |
|---|---|
| 001 | Recovered summary only; provisional |
| 002–005 | Partial historical score/model notes; topics and primary evidence not recovered |
| 006–009 | No verifiable experiment records recovered yet |
| 010 | Recovered evaluation summary; prompt and raw response unavailable; provisional |
| 011 | Evaluation and scoring details recovered; original response attachment not currently present in the accessible project evidence; transcript pending |

See [the case register](experiments/CASE-REGISTER.md), [methodology](methodology/evaluation-framework.md), and [scoring rubric](methodology/scoring-rubric.md).

## Repository structure

- `methodology/` — evaluation process and scoring rubric
- `experiments/` — individual case records and evidence status
- `results/` — score register and comparison data
- `models/` — model metadata register

## Reproducibility

A case is considered fully reproducible only when its prompt, raw response, model identity/settings (to the extent available), evaluation criteria, and scoring rationale are preserved. Historical summaries are useful portfolio history but are not presented as complete experiments.
