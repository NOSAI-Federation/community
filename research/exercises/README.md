# Exercises

Status: proposed format from [discussion #14](https://github.com/NOSAI-Federation/community/discussions/14). Suggest changes by pull request.

Use one shared record when projects check each other’s work or evaluate the same inputs. Copy [TEMPLATE.md](TEMPLATE.md) to start. The [HORIZON SHIELD and Default Settlement example](horizon-shield-default-settlement.md) shows how to record a reassessment while leaving room for the other participant’s contribution.

A record says who checked what, against which exact inputs, by what method, with what result, and what that result does not establish. It links each participant's original assessment and does not replace it. If a record and an original assessment differ, the original shows what the participant reported.

Listing an exercise here does not mean that the Federation agrees with a result, or certifies or endorses a project.

## Keeping a record

- **Each participant writes its own assessment.** Do not write or reword another participant's findings. If an assessment has not been contributed yet, say so and link what its author has published.
- **Results keep the words of the participant who reported them.** There is no shared list of outcomes and no combined verdict. When participants disagree, record both results. If terms could be confused, ask each participant to define its own or link to its definition.
- **Published assessments stay as they are.** A correction or reassessment is a new assessment that names the earlier one, plus a row in field 8. A finding that no longer applies today can still be a correct record of its own time. Fixing a broken link or a typing error is not a new assessment.
- **An assessment, a claim and a piece of evidence are different things.** Each can change while the others stay the same, so each has its own ID. An ID that has not changed does not show that the content behind it is unchanged. A digest or a fixed copy can.
- **Gaps are visible.** Write `unknown` when nobody has established the answer, `unavailable` when the material exists but cannot be obtained or published, and `not applicable` when the question does not arise. An empty field says none of these.
- **Link what is not yours to copy.** The license of this repository covers the files in it, not discussion posts or other projects' files. Code stays in the projects' own repositories.
- **Leave out** secrets, personal data, blind-round material that has not been released, and undisclosed vulnerabilities.

The template follows principles 4, 5 and 6 of the [shared principles](https://github.com/NOSAI-Federation/agent-governance-vocabulary/blob/741b4c9deae985131d342d8739778fea6c0ace65/PRINCIPLES.md).

## Repeating an exercise

A record can also serve as the starting point for later runs, including scheduled ones. This is optional, and a record here does not arrange or authorize any run.

- Compare a run with what the same participant published before, either its assessment or its versioned expected results, for the same claim. Different results from two participants are not a regression.
- Record the observed difference first. List every supported contributing factor, including changes to the evaluator, inputs, policy or external dependencies. If the cause is unclear, mark it `unresolved` even when some factors are known. An intended policy change alone does not establish an evaluator fault.
- If an unavailable dependency prevents a check, record `not checked` and name the dependency. Keep the participant’s own result for the claim separate.
- Where the original lists separate checks, compare those too. A result can stay the same while a check behind it changes.
- Add the new observation and leave the original assessment and its expected results as they were.
