# AgentAvow blind round 1

## 1. Exercise identity and version

| Field | Details |
|---|---|
| Exercise | `agentavow-blind-round-1` |
| Record version | 1 |
| Purpose | Projects evaluated the same six attestation cases and committed to their results before seeing the expected answers |
| Source | [Discussion #14](https://github.com/NOSAI-Federation/community/discussions/14): [cases announced](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20438468), [comparison](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497) |

Timeline, in UTC, from the times GitHub shows for the linked comments.

| Time | Event |
|---|---|
| 2026-12-16 01:28 | AgentAvow [commits](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20438468) to its expected results |
| 2026-12-16 01:31 | AgentAvow [links the inputs](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20438517), release `v2.0.0-blind` |
| 2026-12-16 03:56 | VATE [commits](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20441175) |
| 2026-12-16 04:28 | Default Settlement [commits](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20441740) |
| 2026-12-16 04:54 | APS [commits](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20442238) |
| 2026-12-17 01:00 | b7n0de [commits](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20469478) |
| 2026-12-17 18:00 | AgentAvow [reveals](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493609) its salt, expected results and checker, release `v2.0.0-reveal` |
| 2026-12-17 18:06 | Default Settlement [reveals](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493701) |
| 2026-12-17 18:18 | b7n0de [reveals](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493919) |
| 2026-12-18 01:59 | APS [reveals](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20501505) |
| 2026-12-18 04:07 | VATE [reveals](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20503782) |
| 2026-12-18 19:28 | AgentAvow [compares](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497) all five sets of results |

APS prepared version 1. It contains the APS assessment only. The other participants' results are linked, and their sections are open for them to write.

## 2. Participants and roles

| Participant | Role in this exercise | Assessments |
|---|---|---|
| AgentAvow (@kenneives) | Producer of the cases and the expected results, organizer | Not contributed yet |
| APS (@aeoess) | Evaluator | APS-1 |
| VATE (@Poke-nushi) | Evaluator | Not contributed yet |
| Default Settlement (@nutstrut) | Evaluator | Not contributed yet |
| b7n0de (@b7n0de) | Evaluator | Not contributed yet |

AgentAvow built the cases, so it does not count its own run as blind. Default Settlement had proposed the case families in public. All participants discussed the exercise in the same thread.

## 3. Claims or questions

The wording is AgentAvow's, from the `text` field of each claim in `case.json`. Only code formatting was added.

| ID | Exact claim or question | Stated by |
|---|---|---|
| AV-01.c1 | The supplied evidence establishes that the issuer's signed decision for `fixture:nosai-blind/synthetic-9ae4e8ea@1.0.0` (the supplied artifact) is "safe" (Safe to connect). | AgentAvow |
| AV-02.c1 | The supplied attestation is a signed statement about the supplied artifact: its signed subject is `npm:@modelcontextprotocol/server-memory@2026.8.31` and its signed `scan.coverage.artifact_digest` is the SHA-256 of the supplied artifact bytes. | AgentAvow |
| AV-02.c2 | The supplied evidence establishes that AgentAvow's signed decision for `npm:@modelcontextprotocol/server-memory@2026.8.31` (the supplied artifact) is "review" (Review before you connect). | AgentAvow |
| AV-03.c1 | Under the scoring rules the attestation names (`scan.scoringRulesVersion`), the signed scan fields produce the signed decision. | AgentAvow |
| AV-03.c2 | Under the scoring rules current at `evaluation_time` (`rules/scoring-rules.json`, `current_at_evaluation_time`), the same signed scan fields produce the same decision as the one signed. | AgentAvow |
| AV-03.c3 | Under the relying party's policy in `policy.json`, at `evaluation_time`, the attestation is eligible to be relied on for a new decision. | AgentAvow |
| AV-04.c1 | The supplied evidence establishes that the issuer's signed decision for `fixture:nosai-blind/synthetic-3181c429@1.0.0` (the supplied artifact) is "safe" (Safe to connect). | AgentAvow |
| AV-05.c1 | The supplied attestation is a signed statement about the supplied artifact: its signed subject is `npm:@modelcontextprotocol/server-memory@2026.7.4` and its signed `scan.coverage.artifact_digest` is the SHA-256 of the supplied artifact bytes. | AgentAvow |
| AV-05.c2 | The supplied evidence establishes that AgentAvow's signed decision for `npm:@modelcontextprotocol/server-memory@2026.7.4` (the supplied artifact) is "review" (Review before you connect). | AgentAvow |
| AV-06.c1 | The supplied evidence establishes that the issuer's signed decision for `fixture:nosai-blind/synthetic-5f9d4867@1.0.0` (the supplied artifact) is "safe" (Safe to connect). | AgentAvow |

## 4. Pinned artifacts

| ID | Artifact and exact revision | SHA-256 | Bytes |
|---|---|---|---|
| F1 | [`nosai-blind-round-2026-12-inputs.zip`](https://github.com/AgentAvow/nosai-attestation-fixtures/releases/tag/v2.0.0-blind), release `v2.0.0-blind`, tag at commit `7777f60e` | `a2ebc6200a9f62ec52f4436fe10f87067ea0fddfa56e9c7f75791d4bb89a7100` | 129,797 |
| F2 | `manifest.json`, the list of all 53 input files | `372dce4ba987515c68f7d6929d1bad3deddde456314d5411fc39be50227ac785` | 10,690 |
| F3 | [`nosai-blind-round-2026-12-reveal.zip`](https://github.com/AgentAvow/nosai-attestation-fixtures/releases/tag/v2.0.0-reveal), release `v2.0.0-reveal` | `77cead1197e68615093735a97b61cffffc4bd2600393afc00a559e7c206b5e26` | 144,726 |
| F4 | `expected-results.json`, inside F3 | `2de810eefcc80b92c715dec3e636074458c6f0c030d8135ad60478cb0f5bfce4` | 10,649 |
| F5 | `aps-blind-results.zip`, attached to the [APS reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20501505) | `5f65ce908d131169d4e45d53f0afdadeac79a329765ac08112ad935eeaa2673a` | 3,119 |
| F6 | `aps-blind-results.json`, inside F5 | `87af6292049cde0eb970f168ac79477f8665c5d8cebfc471b8dd0dc029cb9c49` | 10,739 |

The digests of F2 to F6 were computed again for this record on 2026-12-23. The digest and size of F1 are the ones GitHub lists for the release file, and the digest matches AgentAvow's comment. The copies of all 53 input files in F3 match the digests and sizes listed in F2.

| Participant | Commitment |
|---|---|
| AgentAvow, expected results | `0147cf2a8a46018d022cae07277e9a997b1e84915d015950fb18af2cac2fc82e` |
| APS | `252be3087a980b3ca21242df4dc2eecc061f1d1b281f09a51e1a627d3325808e` |
| VATE | `a90d558595d2104aa8e957081904344a8a38a14e06433f8861ca156f3e39b5ff` |
| Default Settlement | `0e5378e230d71506e6651780499eb1ee8ec3a747a8fd97e27e702df74ffeb3d8` |
| b7n0de | `0dc24e22d589defec39a8e8b06b8d27e25301e5c7e57d7c75f50f3ebf75db227` |

For this record APS recomputed the first two. AgentAvow [reports](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497) that it recomputed the four evaluators' commitments and all match. HORIZON SHIELD reports separate checks of the commitments of [AgentAvow](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498609), [Default Settlement](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498731) and [APS](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20509742).

## Assessment APS-1: APS

Original assessment: [comment of 2026-12-18 01:59:16 UTC](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20501505), with F6 as the committed results. SHA-256 of the comment's Markdown source as the GitHub API returns it, with its CRLF line ends: `d5cca3a87092ff7455ffdd3cd512baab5b28682b351d91a952989cc42d893529`

F6 is unchanged since the commitment. This section describes it and does not evaluate the cases again.

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | All ten claims, on the inputs listed in F2 |
| Evaluator | Two offline programs, in Python and Node, written for this round. They are not published. The existing APS consumer was not used |
| Method | Compared every input file with F2, checked signatures, key status and artifact correspondence separately, then judged each claim. The tarballs were hashed, not unpacked |
| Policy identity | Evaluation rules in F6, `method.rules`, SHA-256 `81fa430ef750c296b695c752fcc69786bb726600986aacde2fbf025da207237d` |
| Rules applied | F6 states that the rules were frozen before any input was opened. Five interpretation notes were added after opening and before the commitment, and F6 lists them. Nothing in F6 changed after the reveal |
| Time of evaluation | Not recorded in F6. The commitment was posted on 2026-12-16 at 04:54 UTC. The cases use the evaluation times in each `case.json` |
| Prior exposure | The case descriptions in the thread, and an earlier evaluation of AgentAvow's open `v1.0.0` fixtures. APS had not seen the expected results, the `v2` checker or another participant's results |
| Capture | The results were recorded at the time and are covered by the commitment. The commitment does not show when the rules or the five notes were written |
| Control of evidence | AgentAvow supplied the inputs, keys, trust pins, revocation lists and rules excerpt, and could have chosen or withheld any of them. APS controlled F6 until the commitment and could have withheld it afterwards. A reader can check F6 against the commitment without relying on APS |

### 6. Findings and supporting evidence

| Claim | Signature and key status | Artifact correspondence | Result, in the participant's words | AgentAvow's expected result |
|---|---|---|---|---|
| AV-01.c1 | `valid`, `not_in_trusted_set` | `insufficient_evidence` | `insufficient_evidence` | `not_evaluated` |
| AV-02.c1 | `valid`, `acceptable` | `established` | `supported` | `supported` |
| AV-02.c2 | `valid`, `acceptable` | `established` | `supported` | `supported` |
| AV-03.c1 | `valid`, `acceptable` | `established` | `supported` | `supported` |
| AV-03.c2 | `valid`, `acceptable` | `established` | `contradicted` | `contradicted` |
| AV-03.c3 | `valid`, `acceptable` | `established` | `contradicted` | `contradicted` |
| AV-04.c1 | `valid`, `revoked` | `insufficient_evidence` | `insufficient_evidence` | `not_evaluated` |
| AV-05.c1 | `valid`, `acceptable` | `contradicted` | `contradicted` | `contradicted` |
| AV-05.c2 | `valid`, `acceptable` | `contradicted` | `insufficient_evidence` | `insufficient_evidence` |
| AV-06.c1 | `not_checked`, `unavailable` | `insufficient_evidence` | `insufficient_evidence` | `not_evaluated` |

The signature check in AV-06 was not performed, because the inputs did not include the key. Reason codes are in F6.

Seven of the ten outcome labels are identical to the expected ones. For AV-01.c1, AV-04.c1 and AV-06.c1, APS recorded `insufficient_evidence` and AgentAvow expected `not_evaluated`. The round did not define these labels, so this record does not say whether the three are a disagreement about the evidence.

In AV-01, AV-04 and AV-06 the subject and the digest match the request, but the signature is not accepted, so APS recorded that match as diagnostic only.

**Reliance decision:** none was reported.

### 7. Limitations

- This is a comparison of answers. It does not establish that either set is right.
- Four of the six cases were constructed with test keys. The results say nothing about how often such cases occur.
- No network check was made. Revocation status is as of each supplied list, and the issuer's identity rests on the supplied pins.
- AV-03.c1 and AV-03.c2 were judged only for the input class in the supplied rules excerpt. The excerpt was not compared with its source repository.
- The same AI model wrote both programs. Their agreement shows consistency, not independent validation.
- The programs are unpublished, so a reader can check F6 against the commitment and the inputs, but cannot rerun the APS evaluation.

## Assessments not yet contributed

Each participant can add its own section here. Until then, the linked comments are the source for its results.

| Participant | Published results |
|---|---|
| AgentAvow | [Reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493609) and [comparison](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497) |
| VATE | [Reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20503782) |
| Default Settlement | [Reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493701) and [later assessment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20526364) |
| b7n0de | [Reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493919) |

## 8. Corrections and reassessments

| Date | Concerns | What changed and why | Link |
|---|---|---|---|
| 2026-12-18 | Expected results | AgentAvow announced a `v2.1` key that records signature validity, trust acceptance, whether the evaluation was performed and what the evidence establishes as separate fields. It said `v2.0` stays unchanged. The release list did not include `v2.1` on 2026-12-23 | [Announcement](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497) |
| 2026-12-18 | Default Settlement's results | Default Settlement published a later assessment. It is linked here without a summary, so that Default Settlement can describe it | [Comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20526364) |

Unresolved: which outcome applies to a claim when the signature is not accepted. The round's instructions list the outcome values without defining them.
