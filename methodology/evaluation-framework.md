# Evaluation Framework

## Standard workflow

1. **Task design:** Define the capability being tested, task constraints, input data, expected outputs, and failure modes.
2. **Prompt capture:** Preserve the exact submitted prompt. If unavailable, label any reconstruction clearly.
3. **Run capture:** Record model/provider/version, mode, date, and tool access only when actually known.
4. **Response preservation:** Store the complete unedited response as primary evidence where available.
5. **Independent verification:** Recalculate numerical results, check factual claims against reliable evidence, execute or inspect code where appropriate, and test logical consistency.
6. **Scoring:** Apply the published rubric and explain deductions with concrete examples.
7. **Publication:** Store the prompt, raw response, report, and evidence limitations in the relevant case folder.

## Evidence classifications

- **Verified primary evidence:** Original prompt and complete raw response are available.
- **Partial evidence:** Some original artifacts or metadata are missing.
- **Recovered summary:** Findings are reconstructed from earlier notes or conversation summaries, not from the original transcript.
- **Provisional score:** A previously assigned score whose complete underlying evidence is not presently available for independent re-audit.
- **Missing:** No reliable case-specific details have been recovered.

## Model identity

Do not infer the model from writing style. Record the exact displayed model/provider label when captured. Distinguish model family, product label, reasoning mode, and provider if the evidence supports those separate fields.

## Fairness and comparability

Scores are comparable only when tasks and scoring criteria are sufficiently similar. Different tasks may use tailored subcriteria. A total score should always be accompanied by a rationale and evidence status.

## Corrections

If new primary evidence is recovered, update the case record with a dated correction note. Preserve prior conclusions where appropriate and explain any score change rather than silently replacing it.
