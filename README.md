# ALEX-JUNIOR-AI-EVALUATION

An evidence-led portfolio of AI model evaluation and prompt-engineering experiments.

**Repository:** Public  
**Owner:** alexjunior28122006-lab  
**Status:** Historical recovery in progress; primary evidence is incomplete for several early cases.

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

- Original prompts and model responses are preserved verbatim only when the actual primary material is available.
- Recovered summaries are labelled as summaries; they are not represented as verbatim transcripts.
- Unknown model/provider/version/settings are recorded as unknown or unverified, never guessed.
- Historical scores without the original response are not described as freshly audited or independently reproducible.
- Missing cases remain missing. We do not invent topics, prompts, answers, model identities, or scores to make the sequence look complete.

## Portfolio status

| Cases | Recovered status |
|---|---|
| 001 | Arithmetic and business/sustainability reasoning; historical 98/100; Qwen3-0.6B mentioned; summary only; exact prompt and raw response unavailable |
| 002–003 | Historical scores 99/100 and 98/100; “3.7 Plus, Thinking” model label noted for 002 and same-model relation reported for 003; topics and primary evidence unavailable |
| 004–005 | Historical scores 91/100 and 82/100; same-model relation to 002 reported; partial notes mention missing test-code element and missing corrected code respectively; topics and primary evidence unavailable |
| 006–009 | No verifiable case-specific records recovered |
| 010 | Business analytics; task data and evaluation findings recovered; 98/100 provisional; original prompt and full raw response unavailable |
| 011 | Inventory reconciliation; detailed calculations, assessment and 89/100 breakdown recovered; model identity unknown; original response attachment not presently accessible |

See the [case register](experiments/CASE-REGISTER.md), [recovery audit](RECOVERY-AUDIT.md), [methodology](methodology/evaluation-framework.md), and [scoring rubric](methodology/scoring-rubric.md).

## Repository structure

- `methodology/` — evaluation process and scoring rubric
- `experiments/` — individual case records and evidence status
- `results/` — score register and comparison data
- `models/` — model metadata register

## Reproducibility

A case is fully reproducible only when its prompt, raw response, model identity/settings (to the extent available), evaluation criteria, and scoring rationale are preserved. Historical summaries and score notes are useful portfolio history, but are not presented as complete experiments.
