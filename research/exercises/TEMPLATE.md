# Exercise title

> Copy this file to `your-exercise-name.md`, fill in the eight numbered fields and delete the quoted guidance.
>
> Fields 1 to 4 and 8 are shared. Fields 5 to 7 are repeated for each assessment, and each participant writes its own. Items marked "where relevant" are optional. Add or remove table columns as the exercise needs.
>
> Use `unknown`, `unavailable` or `not applicable` instead of leaving a numbered field empty. The [README](README.md) explains the difference.

## 1. Exercise identity and version

| Field | Details |
|---|---|
| Exercise | The file name without `.md` |
| Record version | 1 |
| Purpose | One sentence |
| Source | Link to the discussion or issue where the exercise was agreed |

> Raise the record version when a change alters what the record says. Where relevant, add a short timeline with links.

## 2. Participants and roles

| Participant | Role in this exercise | Assessments |
|---|---|---|
| Project name (@handle) | For example: producer, evaluator, organizer | P-1 |

> Where relevant, state what limits independence: a shared operator, organization, codebase or AI model, or participants who check each other.

## 3. Claims or questions

| ID | Exact claim or question | Stated by |
|---|---|---|
| C1 | | |

> If participants worked from different wordings, give each wording its own row. If a claim is reworded later, add a new row with a new ID, even if its source kept the old identifier. Results for the old wording do not carry over to the new one.

## 4. Pinned artifacts

| ID | Artifact and exact revision | Digest | Bytes |
|---|---|---|---|
| F1 | Link to a fixed revision, not to a branch | SHA-256, or the algorithm used | |

> Name anything a reader cannot obtain, and say why.

## Assessment P-1: participant name

> One section per assessment. A reassessment is a new section, for example P-2, that names the earlier one.

Original assessment: link, and date of publication

> If the original can be edited, for example a comment, add a digest of its text or link a fixed copy. If the original already covers a field below, link to it instead of repeating it.
>
> Where relevant, a reassessment also states:
>
> - The ID of the earlier assessment, and a digest of its exact record with the algorithm and the form that was hashed, for example "SHA-256 of the file as downloaded".
> - How the two are related, for example new evidence, a correction, or another policy applied to the same evidence.
> - What changed in the evidence, policy, method or context, and what stayed the same.

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | C1, F1 |
| Evaluator | Name the person, team or tool that performed the checks. For software, include the version or commit. |
| Method | Describe the steps taken and how to reproduce them from the available material. |
| Policy identity | Give the policy name and revision, digest or fixed reference. |
| Rules applied | State which rules governed the assessment and when they were fixed relative to seeing inputs and results. |
| Time of evaluation | |
| Prior exposure | What the evaluator already knew about the inputs, the expected results or other participants' results |
| Capture | For each conclusion, say whether the evidence was captured at the time, reconstructed later or both. Group conclusions that share the same answer. |
| Control of evidence | For each conclusion, could the checked party fabricate or withhold the evidence? Describe what it controls and what a reader can verify independently. Group shared answers and identify unknowns. |

> Where relevant:
>
> - The participant's own expected results, with their version and publication date.
> - For a blind exercise, the commitment published before the reveal, and whether the expected results were available before the evaluation.
> - The time the evidence refers to, and when new evidence became available to the evaluator, if these differ from the time of evaluation.
> - The period for which the evidence or the result applies, if it has one, when it ends, and what would call for a fresh assessment.
> - For a program run, its identifier and the digests of the input it used and the output it made.
> - What the result terms mean.

### 6. Findings and supporting evidence

| Claim | Check | Performed? | What it showed | Result, in the participant's words | Evidence |
|---|---|---|---|---|---|
| C1 | | Yes, no or in part, with the reason | | | |

> When a claim depends on several checks, use one row per check and one for the claim as a whole. A failed or missing check is not by itself the result for the claim. If a check was not performed, say so instead of recording it as a failure.
>
**Reliance decision** (where relevant)

| Decision maker | Intended use | Reliance policy and revision | Decision and reason |
|---|---|---|---|
| Who would rely on the finding? | What action was under consideration? | Which rules governed that action? | Record the actual decision or state that none was reported. |

> A finding alone does not show that anyone acted on it. Keep this decision separate from the evaluator’s result.

### 7. Limitations

- What the findings do not establish.
- What the reader has to trust.
- What applies only to a certain time. When that time has passed, the finding remains as a record of what was found then.

## 8. Corrections and reassessments

| Date | Concerns | What changed and why | Link |
|---|---|---|---|
| | | | |

> Write "None so far" if there are none. Add rows and keep the earlier ones. Record unresolved disagreements here too.
>
> For repeated runs, use the same participant’s pinned assessment or expected results as the baseline. Record the date, operator, evaluator, input and policy revisions, and each check’s outcome. Mark checks blocked by missing dependencies as `not checked`.
>
> Separate the observed change from its cause. List all supported contributing factors and mark attribution `unresolved` if the evidence is inconclusive.
