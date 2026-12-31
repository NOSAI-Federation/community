# AgentAvow blind round 1

## 1. Exercise identity and version

| Field | Details |
|---|---|
| Exercise | `agentavow-blind-round-1` |
| Record version | 4 |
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

APS prepared [version 1](https://github.com/NOSAI-Federation/community/blob/29ebe935012e5169cb9b417a5004156a1f2993ed/research/exercises/agentavow-blind-round-1.md) with its own assessment. Version 2, prepared by Default Settlement on 2026-12-23, adds DS-1 and DS-2. Version 3, prepared by VATE on 2026-12-25, adds VATE-1 and VATE-2. Version 4, prepared by b7n0de on 2026-12-25, adds B7-1 and B7-2. Field 8 lists the changes. The other participants' results are linked, and their sections are open for them to write.

## 2. Participants and roles

| Participant | Role in this exercise | Assessments |
|---|---|---|
| AgentAvow (@kenneives) | Producer of the cases and the expected results, organizer | Not contributed yet |
| APS (@aeoess) | Evaluator | APS-1 |
| VATE (@Poke-nushi) | Evaluator | VATE-1, VATE-2 |
| Default Settlement (@nutstrut) | Evaluator | DS-1, DS-2 |
| b7n0de (@b7n0de) | Evaluator | B7-1, B7-2 |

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
| F7 | `default-settlement-agentavow-blind-reveal-v1.zip`, attached to the [Default Settlement reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493701) | `69c14672ccfeff9d7967091bb847cfb5a8b516c9458848396cf311dcbf2e3be7` | 19,780 |
| F8 | `default-settlement-agentavow-blind-consumer-results-v1.json`, inside F7 | `2f7533c36e2e18b4e99eaf841eec930bcf52b3bb86b982ffe72f0318866458a2` | 61,940 |
| F9 | `commitment-salt.hex`, inside F7 | `c6259da1c9baea6d97cb0c4fd6aa954cf39e978c62532cecca5e1077c20f4784` | 64 |
| F10 | `PRE-INPUT-METHODOLOGY.md`, inside F7 | `5580380c79f1ee0151a87b41863f7d50a65e01abe6c7699c27d031cf7fe0dffa` | 26,065 |
| F11 | `k1-public.jwk.json`, the AV-06 public key, inside F3 | `ec51d5a2bcb9a23d2244d225321f56118e0ec61a9ca753a82b7b371588660a28` | 167 |
| F12 | [`01_VATE-AgentAvow-reveal.zip`](https://github.com/user-attachments/files/36528968/01_VATE-AgentAvow-reveal.zip), attached to the [VATE reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20503782) | `60f9b1333c35f852103a361ae4d7f95dcaab72063abb9c69d9e0f73edfe4f1e9` | 24,092 |
| F13 | `results.json`, inside F12 | `fca4764a79f0fd5ccd782f10128f2b3f25b2f3c4440fa01848c3f04c605d3d77` | 84,589 |
| F14 | `results.jcs`, inside F12 | `9ba918d4d64f45074057d092cfe6b673555cf13ba40d7b40fb582e1666316f0a` | 60,193 |
| F15 | `salt.hex`, inside F12 | `a53fb272e59e1e2298194c1d9cbf5111c064639ecda0923a8cc91e22ee647755` | 64 |
| F16 | `results.json`, the single line in the final code block of the [b7n0de reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493919), UTF-8 without BOM or final newline | `caab607406569bdbec95d0a02050701e48ca2f2127acb0a3d93b8dc9df6471bd` | 13,401 |
| F17 | Salt from the [same reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493919), 64 lowercase hexadecimal characters as ASCII, no line ending | `53894f3e86195c266d51d48463848d60b08ebab56c26065b80cc043af4ba9845` | 64 |

The digests of F2 to F6 were computed again for this record on 2026-12-23. The digest and size of F1 are the ones GitHub lists for the release file, and the digest matches AgentAvow's comment. The copies of all 53 input files in F3 match the digests and sizes listed in F2.

Default Settlement computed the digests of F7 to F11 from the downloaded files on 2026-12-23, for version 2.

VATE computed the digests of F11 to F15 from the downloaded files on 2026-12-24 and checked them again on 2026-12-25.

For version 4, b7n0de checked the sizes and digests of F1 to F15 and computed those of F16 and F17. The checks of both release archives took place after the reveal.

| Participant | Commitment |
|---|---|
| AgentAvow, expected results | `0147cf2a8a46018d022cae07277e9a997b1e84915d015950fb18af2cac2fc82e` |
| APS | `252be3087a980b3ca21242df4dc2eecc061f1d1b281f09a51e1a627d3325808e` |
| VATE | `a90d558595d2104aa8e957081904344a8a38a14e06433f8861ca156f3e39b5ff` |
| Default Settlement | `0e5378e230d71506e6651780499eb1ee8ec3a747a8fd97e27e702df74ffeb3d8` |
| b7n0de | `0dc24e22d589defec39a8e8b06b8d27e25301e5c7e57d7c75f50f3ebf75db227` |

For this record APS recomputed the first two commitments. Default Settlement recomputed its own, and VATE recomputed its own from F15 and F14. AgentAvow [reports](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497) that it recomputed the four evaluators' commitments and all match. HORIZON SHIELD reports separate checks of the commitments of [AgentAvow](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498609), [Default Settlement](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498731) and [APS](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20509742).

For version 4, b7n0de recomputed all five commitments using the published salts and the RFC 8785 form of each result file. All five matched. For b7n0de, F16 is already in that form, so the input to SHA-256 is F17 followed immediately by F16.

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

## Assessment DS-1: Default Settlement, committed before the reveal

Original assessment: [commitment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20441740) of 2026-12-16 04:28:30 UTC and [reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493701) of 2026-12-17 18:06:10 UTC, with F8 as the committed results. SHA-256 of each comment's Markdown source as the GitHub API returns it, with its CRLF line ends and without a trailing newline:

- Commitment: `d14c689e82c03fce98cd3ff3514132b7cff37fdac65758398f26f7b95aa9bb5f`
- Reveal: `8cfcd990a4ac32e9e724da6706e752fc62fce0550b1547d3256cbf9ed6343c15`

F8 is unchanged since the commitment. This section describes it and does not evaluate the cases again. What Default Settlement published after the reveal is in DS-2. Passages marked "added for this record" were written on 2026-12-23. They are later observations and not part of the original findings of DS-1 or DS-2.

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | All ten claims, on the inputs listed in F2 |
| Evaluator | `ds.8b.agentavow-blind/1`, version `0.1-8b`. An offline Python program that used existing Default Settlement components and new decision logic written for this round. Its source is not published. F8 lists the digests of the source files |
| Method | Compared every input file with F2. Checked the signature, the signer's key, the signed subject, the artifact digest, the validity period and the signed decision, and for AV-03 the scoring rules and the policy. The tarballs were hashed, not unpacked |
| Second evaluator | F10 reports that a second program, written in a fresh context, gave the same ten claim outcomes. It followed the same methodology, including amendments A1 and A2. The two programs first differed on the artifact correspondence of one case, and the first was changed to the second one's reading. Neither the second program nor its output is published |
| AI assistance | Both programs and their reviews were AI-assisted within one model family. No person reviewed the findings before the commitment |
| Policy identity | Methodology F10. F8 records its digest. For AV-03.c3, the supplied `policy.json` |
| Rules applied | See "Outcome rule" and "Order of the rules" below |
| Time of evaluation | Not recorded in F8. Default Settlement [said](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20438820) on 2026-12-16 at 01:51 UTC that it had not examined the inputs, and posted the commitment at 04:28 UTC. The cases use the evaluation times in each `case.json` |
| Prior exposure | Not blind to the subject, the case families or the structure of the cases. See "Prior exposure" below |
| Capture | The results were recorded at the time and are covered by the commitment. The commitment does not show when the methodology or its amendments were written |
| Control of evidence | AgentAvow supplied the inputs, keys, trust pins, revocation lists and rules excerpt, and could have chosen or withheld any of them. Default Settlement controlled F8, F9 and F10 until the reveal and could have withheld them. A reader can check them against the commitment without relying on Default Settlement |

**Outcome rule.** Each claim depended on a listed set of checks, and each check was `established`, `failed` or `unknown`. One failed check made the claim `contradicted`. Without a failed check, one unknown check made it `insufficient_evidence`. DS-2 describes an error in the first part of this rule.

**Order of the rules**, as F10 gives it:

- The main text was frozen before any case file was opened. It already named a key outside the pins and a revoked key as grounds for a contradiction.
- Amendment A1 fixed the checks for each claim and the outcome rule, after the six `case.json` files had been read.
- A2 added clarifications after every case file had been opened and before the evaluator was written.
- A3 to A5 record later changes to the evaluator. A3 changed the artifact correspondence of one case. None changed a claim outcome. The note inside F8 names A1 to A4 only.
- An earlier frozen result, with its own salt, was replaced before anything was posted. It is not published, so a reader cannot compare the two.

**Prior exposure**, compiled for this record from F10, the reveal and the linked comments:

- Default Settlement knew the six case families from the public description. AgentAvow [says](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20438468) that Default Settlement proposed them in the thread. Default Settlement's reveal says that it had publicly discussed and proposed several.
- Before AgentAvow announced that the cases were frozen, Default Settlement had [listed](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20438044) three questions about scoring rules and three key states. AgentAvow kept them as separate outcomes. They correspond to AV-03.c1 to c3 and to AV-01, AV-04 and AV-06. The commitment and the reveal did not mention this comment, so it is added for this record.
- It had evaluated AgentAvow's open `v1.0.0` fixtures and an AliceLabs package. AgentAvow [says](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493609) that AV-05 uses a method that was already public in `v1.0.0`.
- Before freezing the methodology it had read the release metadata, the README, part of the manifest, the archive's file list, which sorts the six cases into three groups, and `INSTRUCTIONS.md`, which lists reason codes that AgentAvow expected to use.
- The structure of every case was known when A2 was written. F10 says that the likely outcomes could be anticipated from it.

Default Settlement reports that the evaluating agents did not consult the expected results, the salt, the checker or another participant's results. The commitment was posted before AgentAvow published its answers.

**Commitment check.** Repeated for this record on 2026-12-23, with the script in F7 and with a separately written program that is not published. Default Settlement ran both, with AI assistance, so this is not an independent verification. The RFC 8785 form of F8 is 48,526 bytes. SHA-256 over the 64 characters of F9 followed by those bytes, with no separator, is `0e5378e230d71506e6651780499eb1ee8ec3a747a8fd97e27e702df74ffeb3d8`, the published commitment. F10 has the digest recorded in F8. HORIZON SHIELD's own check, including the timestamp evidence, is assessment HS-1 in the [reciprocal exercise](horizon-shield-default-settlement.md). Default Settlement has not published a check of that timestamp proof.

### 6. Findings and supporting evidence

The last column was added after the reveal.

| Claim | Signature and key status | Artifact correspondence | Checks that failed or were unknown | Result, in the participant's words | AgentAvow's expected result |
|---|---|---|---|---|---|
| AV-01.c1 | `valid`, `not_in_trusted_set` | `established` | Signer's key: failed | `contradicted` | `not_evaluated` |
| AV-02.c1 | `valid`, `acceptable` | `established` | None | `supported` | `supported` |
| AV-02.c2 | `valid`, `acceptable` | `established` | None | `supported` | `supported` |
| AV-03.c1 | `valid`, `acceptable` | `established` | None | `supported` | `supported` |
| AV-03.c2 | `valid`, `acceptable` | `established` | Current rules give the signed decision: failed | `contradicted` | `contradicted` |
| AV-03.c3 | `valid`, `acceptable` | `established` | Policy accepts the scoring-rules version: failed | `contradicted` | `contradicted` |
| AV-04.c1 | `valid`, `revoked` | `established` | Signer's key: failed | `contradicted` | `not_evaluated` |
| AV-05.c1 | `valid`, `acceptable` | `contradicted` | Subject and digest: failed | `contradicted` | `contradicted` |
| AV-05.c2 | `valid`, `acceptable` | `contradicted` | Subject and digest: failed | `contradicted` | `insufficient_evidence` |
| AV-06.c1 | `not_checked`, `not_checked` | `insufficient_evidence` | Signature and signer's key: unknown | `insufficient_evidence` | `not_evaluated` |

The signature check in AV-06 was not performed, because the inputs did not include the key. Reason codes and the separate checks are in F8.

**Differences from the expected results.** Six of the ten outcome labels are identical. Both sets support the same three claims: AV-02.c1, AV-02.c2 and AV-03.c1. The four differences:

- **AV-05.c2:** F8 says `contradicted`. F4 expects `insufficient_evidence` and names `contradicted` as not acceptable.
- **AV-01.c1 and AV-04.c1:** F8 says `contradicted`. F4 expects `not_evaluated`.
- **AV-06.c1:** F8 says `insufficient_evidence`. F4 expects `not_evaluated`.

According to AgentAvow's [comparison](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497), no other set of results says `contradicted` for AV-01.c1, AV-04.c1 or AV-05.c2. On AV-06.c1 the other three evaluators chose the same label as Default Settlement.

**Artifact correspondence: a later observation, added for this record.** The artifact correspondence also differs where the signature was not accepted. F4 expects `not_evaluated` in AV-01, AV-04 and AV-06, and accepts `established` in AV-01 and AV-04 only if it is marked as unauthenticated or diagnostic. The round's `INSTRUCTIONS.md` had asked evaluators to record what they could not authenticate "as diagnostic only". F8 says `established` in both cases without that mark. F10, amendment A3, had applied the instruction only where the signature could not be checked, as in AV-06. The comments behind DS-2 do not mention this difference. F8 is unchanged.

**What was already open before the commitment.** F10, amendment A3, records one unsettled question: whether a signer outside the pinned set, or a revoked key, refutes a claim or only leaves it unestablished. The second evaluator recorded the same ambiguity. The results were committed with the question open. F10 does not raise the same question for a failed artifact correspondence, which decided AV-05.c2.

**Reliance decision:** none was reported.

### 7. Limitations

- The commitment shows that the results were not changed after it was posted. It does not show that they are right. DS-2 describes an error behind three of them: a failed check was treated as showing that the claim was false.
- The time of the commitment is the one GitHub shows. HORIZON SHIELD reports separate timing evidence in HS-1.
- The order of the rules, the effect of each amendment and the second program's results rest on Default Settlement's own account.
- The two programs followed the same methodology and came from the same model family, so their agreement does not test the methodology. Both recorded the open question about signer trust. F10 does not report that either questioned the rule that decided AV-05.c2.
- The evaluator is unpublished, so a reader can check F8 against the commitment and the inputs, but cannot rerun the evaluation or check the source digests in F8. F8 also gives a digest of the methodology as first frozen. That version is not published separately, so the digest cannot be checked.
- The results rest on the supplied pins, keys, revocation lists, rules excerpt and registry records, with no independent anchor. Each revocation list is signed by a key that it covers. The issuer's rule that a revoked key invalidates every signature it made was taken as given.
- npm provenance, transparency logs, the post-quantum signatures in the API responses, the contents of the tarballs and the live registry were not checked.
- This was an experiment. It is not a production attestation and does not show that Default Settlement is ready for production use.

## Assessment DS-2: Default Settlement, after the reveal

Reassessment of DS-1, whose exact record is F8, identified by its SHA-256 as downloaded. The comments behind DS-2 do not state that digest.

**What this assessment found.** The rule in DS-1 turned any failed check into `contradicted`. That was wrong for AV-01.c1, AV-04.c1 and AV-05.c2. An untrusted signer, a revoked key or a statement about another version is a reason not to rely on the evidence for the claim. It does not show that the claim is false.

- **Relationship:** for AV-01.c1, AV-04.c1 and AV-05.c2, a correction of the reasoning on the same evidence. For AV-06.c1, new evidence: the public key F11, which AgentAvow published with its reveal.
- **What stayed the same:** F8, the inputs, the trust pins and the revocation lists.
- **Outcome labels:** the original gives no new labels for the three corrected claims, so this record gives none.

Original assessment: [comment of 2026-12-18 20:20:30 UTC](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20526364), after a [first report](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20495809) of the four differences on 2026-12-17 at 20:05:07 UTC. SHA-256 of each comment's Markdown source, in the form described in DS-1:

- Comment of 2026-12-18: `dff303e4db16a6f084e2711f8bde90cbdf492aa18bb09a701a9569a44ae61bea`
- First report: `70bbc85ac3544188a09da47931c28510876f52f281f13ce2dd642678d97d5e5a`

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | AV-01.c1, AV-04.c1, AV-05.c2 and AV-06.c1, on the inputs listed in F2, with F4, F8 and F11 |
| Evaluator | Default Settlement. The original mentions a corrected, experimental evaluation path in development. It is not published, and the original does not say which findings came from it |
| Method | Compared F8 with F4 and examined the four differences one by one. Checked the AV-06 signature with F11 |
| AI assistance | The original public comments did not specify AI assistance. Default Settlement confirms for this record that the reassessment and preparation of the subsequent comparison were AI-assisted. |
| Policy identity and rules | The supplied pins and revocation lists, as in DS-1. The corrected rule is not published as a text. The original describes the error it addresses: a failed prerequisite became a contradiction of a broader claim |
| Time of evaluation | Not stated in the original |
| Prior exposure | Not blind. The expected results were public. By the comment of 2026-12-18, so were every participant's results and AgentAvow's comparison |
| Capture | Written after the reveal and not covered by a commitment |
| Control of evidence | AgentAvow chose when to publish F11. A reader can check, without relying on either party, that the AV-06 signature verifies with it and that the supplied pins and revocation list do not name it |
| Repeated | On 2026-12-23, for this record, by Default Settlement with a separately written, unpublished program. The AV-06 signature verifies with F11. The key's RFC 7638 thumbprint, `DFKwIg6xnOFKwTTXp_7N30i4FP8HY_cZeyMSQ7SRcf8`, is neither among the pins nor covered by the revocation list |

### 6. Findings and supporting evidence

| Claim | Result in DS-1 | What DS-2 found, in the participant's words | Reason for the reassessment |
|---|---|---|---|
| AV-01.c1 | `contradicted` | "a signer outside the trusted set prevented reliance on the evidence. It did not establish that the underlying claim was false." | Error in the reasoning |
| AV-04.c1 | `contradicted` | "revocation provided grounds to refuse reliance under the applicable policy, without independently refuting the underlying decision." | Error in the reasoning |
| AV-05.c2 | `contradicted` | "correspondence to a different artifact established a failure of correspondence, without establishing what was decided about the requested artifact." | Error in the reasoning |
| AV-06.c1 | `insufficient_evidence` | "signature verification changed from not checked to valid." "The claim remained insufficiently established" | New evidence. See the note below |

DS-2 names no change to the other six results.

**AV-06.c1: a later deduction, added for this record.** The original does not say which outcome rule it applied. F11 is outside the pins, and under the rule in DS-1 that would have made the claim `contradicted`, as in AV-01.c1. The reported outcome therefore fits the corrected reasoning, not the rule in DS-1.

**Separate questions: an explanation, added for this record.** The table separates questions that a single outcome label does not show. It is an explanation and not a new result.

| Question | AV-01.c1 | AV-04.c1 | AV-05.c2 | AV-06.c1, with F11 |
|---|---|---|---|---|
| Does the signature verify? | Yes | Yes | Yes | Yes |
| Is the signer's key trusted under the supplied files? | No, it is not pinned, and the revocation list does not cover it | No, it is pinned but revoked | Yes | No, it is not pinned, and the revocation list does not cover it |
| Is the signed statement about the requested artifact? | Subject and digest match, but the signer is not accepted | Subject and digest match, but the signer is not accepted | No, it is about another version | Subject and digest match, but the signer is not accepted |
| Does the evidence show what the issuer decided about that artifact? | No, and it does not show a different decision | No, and it does not show a different decision | No, and it does not show a different decision | No, and it does not show a different decision |
| Which supplied rule bears on relying on it? | The pins | The revocation list and the issuer's rule on revoked keys | The pins and the revocation list accept the signer. The mismatch concerns the artifact, not a policy | The pins |
| Did Default Settlement report a decision to rely on it? | No | No | No | No |

**AV-03.c3: an explanation, added for this record.** This claim is different. It is itself about eligibility under the supplied policy, so a failed policy requirement does contradict it.

**Reliance decision:** none was reported.

### 7. Limitations

- DS-2 was made with the expected results in view. Where it agrees with them, that is not independent confirmation.
- The corrected evaluation path is unpublished, and no reassessed results file exists in public. A reader can follow the reasoning but cannot check the implementation.
- The AV-06 check shows that the signature was made with the private key belonging to F11. It does not make that key trusted under the supplied pins.
- DS-2 does not address the difference in artifact correspondence for AV-01 and AV-04 noted in DS-1.
- This description of DS-1 and DS-2 was prepared with AI assistance.

**For later exercises.** This list was added for this record on 2026-12-23. The suggestions are not findings. The first was already in the comment of 2026-12-18, and several came out of the discussion with other participants.

- Record signature validity, trust in the signer, whether the claim was evaluated, what the evidence establishes and any reliance decision separately, with the policy identity and the reason each prerequisite failed. @pipavlo82 [proposed](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20501825) the first four as separate fields, and AgentAvow has [announced](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20526754) all of these for `v2.1`.
- Define the outcome labels before the commitments. Say whether each claim is about the underlying fact or about what the evidence shows. Claims that begin "The supplied evidence establishes that" can be read either way.
- Compare the separate checks as well as the outcomes. As VATE [pointed out](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20508128), the AV-06 signature check changed while the outcome stayed the same.
- If one project runs two programs, let the second derive its rules from the round's instructions. A second program that follows the same methodology tests the code, not the methodology.
- Publish a digest of the frozen methodology before opening the inputs, so that others can check the order.

## Assessment VATE-1: VATE, committed before the reveal

VATE [committed](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20441175) on 2026-12-16 at 03:56:19 UTC and [published its results](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20503782) on 2026-12-18 at 04:07:56 UTC. The committed result is F14. F13 contains the same data in readable form.

| Comment | SHA-256 of the Markdown body returned by the GitHub GraphQL API (UTF-8, original line endings) |
|---|---|
| Commitment | `47aaf897bb3497ceade8045bb0ed47fc8f6c4d9a607f1325bd3e67b9ee644f02` |
| Reveal | `eb1f8331d59657a3b63852e645e9274fa4f05c60dfa72abdb68854e3e7f2a78a` |

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | All ten claims in field 3, using the 53 inputs in F1 listed in F2 |
| Evaluator | Revision 2 of an offline program written for this exercise. F13 identifies the Python and Node.js files by digest in `evaluator_code_sha256`. VATE did not use its conformance runner |
| Method | Checked file sizes and hashes against F2. Checked Ed25519 signatures, trust pins and signed revocation lists at each case's `evaluation_time`. Compared the subject and digest in all six cases, including those where the signature was not accepted. For AV-03, applied both scoring rules and the relying party's policy separately |
| Policy identity | F13 identifies the original criteria by `base_criteria_sha256` and the revision 2 amendments by `criteria_sha256`. AV-03.c3 uses `AV-03/policy.json` in F1 |
| Rules applied | Before reading the cases, the first evaluator specified that signature validity and trust in the key would be checked separately. Unauthenticated matches would count only as diagnostics. VATE set the detailed criteria after inspecting the inputs and before the first run |
| Time of evaluation | The local run log records 2026-12-16 03:03:54–03:03:56 UTC for revision 2. Each case specifies the time its evidence refers to |
| Prior exposure | VATE had seen the public discussion, earlier trials including AgentAvow's `v1.0.0` fixtures, and the new inputs. The first evaluator received no case judgments from that preliminary review. VATE committed revision 2 before seeing AgentAvow's expected results or the other participants' results |
| Capture | F14 records the original findings. The comparison with F4 came after the reveal. Local records outside the commitment show when VATE set the rules, when the program ran and what changed between revisions |
| Control of evidence | AgentAvow selected the inputs and trust settings. VATE controlled the result until publication and could have withheld it. Readers can check the published bytes against the commitment |

**Changes before commitment.** After the first run, VATE revised the program to distinguish two outcomes under the supplied policy. A single confirmed failure rules out using the attestation for a new decision. If no failure is established but a requirement remains unverified, the outcome is `insufficient_evidence`.

Revision 2 could check a signature with a supplied public key even if the trust period for that key had yet to begin. The trust rules stayed the same. The program also recorded whether each revocation list's signing key was trusted at the case time and tried one additional key for the AV-01 list.

All ten claim outcomes and reasons stayed the same, as did the findings in the first table in field 6.

To reproduce VATE's commitment in field 4, compute SHA-256 over the 64 ASCII bytes of F15 followed immediately by the bytes of F14. Use the salt as text, with no separator or added newline. Encoding F13 under RFC 8785 gives F14.

### 6. Findings and supporting evidence

**Checks by case.** Each row gives VATE's findings for the attestation in that case. F13 (`cases[]`) contains the individual checks and the reasons for each claim outcome.

| Case | Signature | Key status | Artifact correspondence |
|---|---|---|---|
| AV-01 | `valid` | `not_in_trusted_set` | `insufficient_evidence` |
| AV-02 | `valid` | `acceptable` | `established` |
| AV-03 | `valid` | `acceptable` | `established` |
| AV-04 | `valid` | `revoked` | `insufficient_evidence` |
| AV-05 | `valid` | `acceptable` | `contradicted` |
| AV-06 | `not_checked` | `unavailable` | `insufficient_evidence` |

**Outcomes by claim.** VATE used `supported` when the evidence established the claim, `contradicted` when it ruled the claim out, and `insufficient_evidence` when it did neither.

| Claim | VATE outcome (F13) | AgentAvow expected (F4) |
|---|---|---|
| AV-01.c1 | `insufficient_evidence` | `not_evaluated` |
| AV-02.c1 | `supported` | `supported` |
| AV-02.c2 | `supported` | `supported` |
| AV-03.c1 | `supported` | `supported` |
| AV-03.c2 | `contradicted` | `contradicted` |
| AV-03.c3 | `contradicted` | `contradicted` |
| AV-04.c1 | `insufficient_evidence` | `not_evaluated` |
| AV-05.c1 | `contradicted` | `contradicted` |
| AV-05.c2 | `insufficient_evidence` | `insufficient_evidence` |
| AV-06.c1 | `insufficient_evidence` | `not_evaluated` |

Seven claim labels match F4. In the other three cases, the subject and digest both matched. In each, a different issue prevented VATE from establishing that the issuer had signed the `safe` decision for that artifact.

- **AV-01** — The signature verified, but the key was outside the trusted set.
- **AV-04** — The signature verified, but the key had been revoked.
- **AV-06** — The inputs lacked the public key needed to check the signature.

VATE treated the matches as diagnostic only and recorded `insufficient_evidence` for both artifact correspondence and the claim. F4 uses `not_evaluated` for both.

In AV-03, `scoring-v1` reproduced the signed decision of `review`. The same fields yielded `safe` under `scoring-v2`. The relying party's policy required `scoring-v2` for a new decision, making the original attestation ineligible.

In AV-05, both the subject and digest differed. That contradicted the claim that this attestation covered the supplied artifact (c1). What the issuer decided about that artifact remained unknown (c2).

**Reliance decision:** none was reported.

### 7. Limitations

- VATE used the same AI model to develop and review the evaluator. The internal review checked the results against a second implementation. Both implementations could share the same assumptions and miss the same errors.
- Readers can reproduce the commitment from F14 and F15. The program, criteria files and run logs are unpublished, so readers cannot rerun the program or independently verify when VATE set the rules or what changed between revisions.
- The findings use the supplied trust settings, list snapshots and scoring excerpt. They do not establish live key status, the accuracy of the scan or the safety of the software.

## Assessment VATE-2: VATE, AV-06 after the reveal

[Published on 2026-12-18 at 07:07:41 UTC](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20508128), following [Default Settlement's AV-06 check](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20495809). The SHA-256 digest of the comment body in the same form as VATE-1 is `0462311273ba2af99b73f717f1179cc0b2c5cfc5759b5dfd987f8d2c745c1dcb`.

VATE reassessed AV-06.c1 from VATE-1 using new evidence. The baseline is F14, whose file bytes have SHA-256 digest `9ba918d4d64f45074057d092cfe6b673555cf13ba40d7b40fb582e1666316f0a`.

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | AV-06.c1, the AV-06 files in F1 and the K1 public key (F11) that AgentAvow [released](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493609) on 2026-12-17 at 18:00:43 UTC |
| Evaluator and method | VATE added K1 only to the candidate keys for checking the original `attestation.jws`. The local run notes confirm that the check reused the unchanged revision 2 functions from VATE-1 |
| Policy and time | Same criteria, signed bytes, trust pins, revocation list and case time (2026-12-12 06:00 UTC) as VATE-1. K1 was not added to the trust pins |
| Prior exposure | This was an open reassessment on 2026-12-18. The expected results, all four evaluators' results and Default Settlement's check were already public |
| Capture | The linked comment reports the findings. The evaluator version, exact key status label and artifact correspondence outcome are added here from the local run notes |
| Control of evidence | AgentAvow controlled the release of K1. Readers can verify the original signature with F11 and compare K1's RFC 7638 thumbprint with the pins and signed list in `AV-06/keys/` |

### 6. Findings and supporting evidence

| Check | VATE-1 | VATE-2 |
|---|---|---|
| Signature | `not_checked` (key unavailable) | `valid` |
| Key status | `unavailable` | `not_in_trusted_set` |
| Revocation list coverage for the signing key | Unknown without K1 | K1 outside the list's coverage |
| Subject and artifact digest | Both matched, diagnostic only | Both matched, diagnostic only |
| Artifact correspondence | `insufficient_evidence` | `insufficient_evidence` |
| AV-06.c1 | `insufficient_evidence` | `insufficient_evidence` |

With K1 available, the signature went from `not_checked` to `valid`. The supplied trust pins did not include K1, so the evidence still did not establish that the issuer had signed the `safe` decision for this artifact. AV-06.c1 remained `insufficient_evidence`.

A test that compares only the outcome of AV-06.c1 would miss a verifier that still reported `not_checked` after receiving K1. Checking the signature result separately catches that error.

**Reliance decision:** none was reported.

### 7. Limitations

K1's revocation status remains unknown because the supplied list did not cover it. The evaluator and the local run output are unpublished. This reassessment leaves the committed VATE-1 result unchanged.

## Assessment B7-1: b7n0de, committed results

We posted our [commitment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20469478) on 17 December 2026 at 01:00:28 UTC. AgentAvow [posted its answers](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493609) in the discussion at 18:00:43 UTC. We [opened our commitment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493919) at 18:18:38 UTC. These are GitHub comment times. The findings below come from the committed file F16. B7-2 contains the later comparisons.

| Comment | SHA-256 of the GitHub API `body` in UTF-8, including the final CRLF |
|---|---|
| Commitment | `358af09d3a3f5b829b6db19bcdbbda8266b3290de86de83059976284e12368f5` |
| Reveal | `a51b99590b5c1b3327d114e3b8b65f1e8c8ea6f25aabeb558cd5a654ca47429f` |

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and inputs | All ten claims in field 3. We checked the size and SHA-256 of all 53 files against F2. We could not fetch the release archive F1 during the blind run. |
| Evaluator | An AI agent wrote `adapter/nosai_av_adapter.py` and ran the evaluation. We used the unmodified PyPI release `proofbundle==7.0.0`, a library we maintain, for Ed25519 verification via `proofbundle.signature.verify_ed25519_pinned`. |
| Method | The adapter parsed the compact JWS and keys, computed RFC 7638 thumbprints, applied the pins and revocation lists, checked times, compared subject and artifact digest, and assessed the claims. It also applied the scoring excerpt and policy in AV-03. |
| Policy and timing | Each case used its own `evaluation_time` and the files pinned by F2. AV-03.c3 used `AV-03/policy.json`. F16 gives no wall-clock time for the run. We reported writing our rules and an addendum before opening any case. The addendum substituted the manifest check and added four rules. The rules kept signature validity, key status, artifact correspondence and claim outcomes as separate checks. Our records do not show which details of the adapter were settled before the cases were opened and which after. By our own records, the unpublished report of our run, written before the commitment, already gives two reasons. AV-01 and AV-04 were insufficiently evidenced because a valid signature under an unacceptable key did not refute them. AV-05.c2 was insufficiently evidenced because no signed decision for the requested version was available. The two texts and the adapter revision are unavailable in the linked record. |
| Prior exposure | We knew the case descriptions in the thread. We had not seen AgentAvow's expected results or its v2 checker. |
| Capture and control | AgentAvow chose the inputs and trust material. We controlled the results and salt and could have withheld them. F16 records the checks and outcomes. Anyone can compare its `manifest_sha256` with F2 and compute SHA-256 over the 64 ASCII characters of F17 immediately followed by the 13,401 bytes of RFC 8785 canonical JSON in F16, without a separator or final newline. |

**Disclosure.** As reported in the reveal, after we committed and before we opened, a tool printed about 60 of the 64 salt characters and the start of the results file in a private AI session. The provider had access to those excerpts. They were not public.

### 6. Findings and supporting evidence

We use the exact Ed25519 and key status labels from F16. Where we could not accept a signer, we recorded matching subject and digest only as diagnostics.

| Case | Ed25519 | Key status | Artifact correspondence | Observation in F16 |
|---|---|---|---|---|
| AV-01 | `valid` | `not_acceptable` | `insufficient_evidence` | Key outside the pins and outside the list's coverage |
| AV-02 | `valid` | `acceptable` | `established` | Subject and digest match |
| AV-03 | `valid` | `acceptable` | `established` | The snapshot digest and both file digests match |
| AV-04 | `valid` | `not_acceptable` | `insufficient_evidence` | Key revoked |
| AV-05 | `valid` | `acceptable` | `contradicted` | Subject and digest both differ |
| AV-06 | `not_checked` | `not_checked` | `insufficient_evidence` | No key for the header `kid` in the blind inputs |

| Claim | Outcome in F16 | Reading of the recorded checks |
|---|---|---|
| AV-01.c1 | `insufficient_evidence` | Signer outside the trusted set |
| AV-02.c1 | `supported` | Signed subject and digest match the request and supplied bytes |
| AV-02.c2 | `supported` | Signed decision matches `review` for that version |
| AV-03.c1 | `supported` | `scoring-v1` reproduced the signed `review` |
| AV-03.c2 | `contradicted` | `scoring-v2` produced `safe` on the same scan fields |
| AV-03.c3 | `contradicted` | Policy did not accept the signed scoring version |
| AV-04.c1 | `insufficient_evidence` | Signing key revoked |
| AV-05.c1 | `contradicted` | The attestation covers another artifact |
| AV-05.c2 | `insufficient_evidence` | The same mismatch leaves the decision for the requested artifact open |
| AV-06.c1 | `insufficient_evidence` | Verification key unavailable |

**Reliance decision.** None was reported. AV-03.c3 concerns eligibility under the supplied policy.

### 7. Limitations

We did not verify the ML-DSA-87 signatures or consult the external rule for revocation list freshness. The pins and lists came from the case producer. The commitment lets a reader check the result bytes. It cannot date our rule writing or our readings, establish confidentiality or reproduce the original adapter run.

## Assessment B7-2: b7n0de, comparison after the reveal

**Can the reason codes alone recover the outcome?** AV-05 supplies a counterexample within our own committed results. This analysis was added on 25 December 2026 with the answers in view. It leaves B7-1 and F16 unchanged.

### 5. Method and assessment context

| Field | Details |
|---|---|
| Baseline | B7-1, SHA-256 of the exact `results.json` bytes in the last code block of the reveal, `caab607406569bdbec95d0a02050701e48ca2f2127acb0a3d93b8dc9df6471bd` |
| Comparison | We joined F16 to F4, F6 and F8 by `claim_id`. For each of the ten claims we compared `outcome` and, separately, the set of literal strings in the claim's `reason_codes` (`reasons` in F6). We ignored order, retained prefixes and excluded reasons attached to other checks. |
| Evidence and method | We checked all 53 input files in each of F1 and F3 against F2 and compared the files in AV-02 and AV-05 by relative path and bytes. For AV-06 we kept the JWS, evaluation time, pins and revocation list fixed and added F11 only as a candidate verification key. |
| Evaluator and capture | We wrote new checks in Python using `proofbundle==7.0.0` for Ed25519 and `rfc8785==0.1.4` for canonicalisation. We used the original case times and trust files. This comparison and the write-up were AI-assisted. The programs are unpublished. We used the method in the Comparison row to count matches between F16 and each of F4, F6 and F8. For the bounds of 28 and 29 out of 30, we grouped the rows in F6, F8 and F16 as described in section 6, first ignoring code order and then preserving it. A second, separately written program reproduced the match counts and both bounds. Both came from AI models of the same family as the original adapter, so their agreement shows consistency, not independent validation. We selected the comparisons after disclosure. We did not commit to this analysis in advance. |
| Control | The comparisons use the participants' disclosed files and AgentAvow's releases. The file digests and comparisons are reproducible from them. The original evaluators' internal steps are not observable from the files. |

### 6. Findings and supporting evidence

**One statement, two requests.** Ten of the thirteen files in each of AV-02 and AV-05 are byte-identical across the pair, including the JWS, keys and revocation list. The evaluation time is the same. The statement says `review` for `2026.8.31`. In AV-02 that is the version requested and its digest matches. In AV-05 the request is for `2026.7.4`. The integrity value for that version in the supplied registry record matches the supplied bytes. We treat that record as diagnostic.

F16 gives **the same three codes in the same order** for AV-05.c1 and AV-05.c2. They are `subject_mismatch`, `artifact_digest_mismatch` and `attestation_covers_other_artifact`. The mismatches contradict the claim that this attestation covers these bytes. They leave open what the issuer decided about `2026.7.4`. Here we read c2 as asking what the issuer decided about the requested version. Whether the supplied evidence suffices to establish that decision is a separate question. This is our reading for this comparison. F16 records the outcomes and codes, without a separate statement of that rule.

**Comparison by claim.** Counts below are literal matches to B7-1 out of ten. The last column holds the claim fixed as well as the code set.

| File | Same outcome | Same code set | Same code set, different outcome |
|---|---|---|---|
| F4, expected results | 7 | 3 | None |
| F6, APS-1 | 10 | 6 | None |
| F8, DS-1 | 7 | 6 | AV-04.c1 and AV-05.c2 |

APS and we agree on all ten outcomes. In AV-05.c2, F6 explicitly records `no_signed_decision_supplied_for_subject`. F16 lists the same codes for c1 and c2 and has no code for the missing decision.

Even the claim ID and code set together do not determine the outcome across evaluators. For AV-04.c1, F8 and F16 both list `key_revoked` and `signature_not_accepted`. For AV-05.c2, both list the three codes above. In each case F8 records `contradicted` and F16 records `insufficient_evidence`. AV-01.c1 is the third outcome difference from F8. Its code sets differ too. In AV-01.c1 and AV-04.c1, we read a valid signature under a key we could not accept as leaving the claim open, not as refuting it. In AV-01 and AV-04, F8 records artifact correspondence as `established`. F6 and F16 retain the matches only as diagnostics. These comparisons use the committed F8. [DS-2](https://github.com/NOSAI-Federation/community/blob/ebe92ce8eb3066241ba993bcf93ccf0db6b2c824/research/exercises/agentavow-blind-round-1.md#assessment-ds-2-default-settlement-after-the-reveal) revisits the reasoning without supplying replacement labels for those claims.

**How much can a reader recover?** We grouped the 30 rows in F6, F8 and F16 by claim ID and code set, without the evaluator's name. Of the 18 groups, two contain more than one outcome. AV-04.c1 splits two to one and the shared set for AV-05.c2 splits one to one. Even choosing a most frequent outcome in each group after seeing the answers recovers at most 28 of 30 rows. Keeping the order of the codes raises the ceiling to 29. APS and Default Settlement still differ on AV-04.c1 with the same ordered list. These bounds describe the information in those fields on this sample. VATE's results, added to this record in version 3, are not part of these counts. These bounds say nothing about which answer is correct.

The three differences from F4 are AV-01.c1, AV-04.c1 and AV-06.c1. F4 records `not_evaluated` where we recorded `insufficient_evidence`. Each of these claims begins "The supplied evidence establishes that", and we read a claim of that form as evaluated, and not established, when the evidence does not establish it. Our rules assigned `not_evaluated` to checks neither our tools nor a small adapter could perform, and to claims that depended on sources outside our network boundary. The same difference appears in artifact correspondence. In all three, F4 and F16 report matching subjects and digests as diagnostics. A reader looking only at the two labels would miss that agreement.

**Rechecking the key status.** AV-01, AV-03 and AV-04 share the same header `kid`, pins and revocation list. We tried matching Ed25519 keys from both `jwks.json` and `trusted-keys.json` and identified the verifying key by thumbprint. Three different keys verified the three statements. In AV-04 the key was in the pins and absent from the supplied JWKS. The signed list marked it as revoked.

**New evidence for AV-06.** We repeated the check described in DS-2 and [VATE's follow-up](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20508128). With F11 the signature verifies. The key's thumbprint `DFKwIg6xnOFKwTTXp_7N30i4FP8HY_cZeyMSQ7SRcf8` is outside both the pins and the list's coverage. We assign no new claim label.

**Reliance decision.** None was made in this comparison.

### 7. Limitations

The round allowed local reason codes. Different spellings can describe the same check. Matching strings do not establish that two evaluators used the same rule. The ten claims share six cases, and in AV-02 and AV-05 the requested subject and supplied bytes change together. This pair cannot isolate either change. The counts measure agreement on this record only.

For a repeat exercise, we would record which proposition each failed check contradicts and which other claims depend on it. A reader given the claims, checks and rule should be able to recover both AV-05 outcomes with the outcome column hidden.

## Assessments not yet contributed

Each participant can add its own section here. Until then, the linked comments are the source for its results.

| Participant | Published results |
|---|---|
| AgentAvow | [Reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493609) and [comparison](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497) |

## 8. Corrections and reassessments

| Date | Concerns | What changed and why | Link |
|---|---|---|---|
| 2026-12-18 | Expected results | AgentAvow announced a `v2.1` key that records signature validity, trust acceptance, whether the evaluation was performed and what the evidence establishes as separate fields. It said `v2.0` stays unchanged. The release list did not include `v2.1` on 2026-12-23 | [Announcement](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20525497) |
| 2026-12-18 | Default Settlement's results | Default Settlement published a later assessment. It is linked here without a summary, so that Default Settlement can describe it | [Comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20526364) |
| 2026-12-18 | DS-1 | DS-2 is the later assessment linked in the row above. It reports an error in the reasoning behind AV-01.c1, AV-04.c1 and AV-05.c2, where a failed prerequisite became a contradiction of the claim, and gives no new outcome labels for them. AgentAvow [agreed](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20526754) on the three cases. It also reports the AV-06 signature check with the key published at the reveal. The four differences were [first reported](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20495809) on 2026-12-17. DS-1 stays as published | [DS-2](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20526364) |
| 2026-12-23 | This record, version 2 | Added DS-1, DS-2 and F7 to F11. Updated the version note in field 1 and the participant status in field 2. In field 4, noted that Default Settlement recomputed its own commitment. The links to its published results moved from the table of assessments not yet contributed to DS-1 and DS-2. DS-1 and DS-2 mark the later observations that were added for this record, among them a difference in artifact correspondence for AV-01 and AV-04. APS-1 is unchanged | [Version 1](https://github.com/NOSAI-Federation/community/blob/29ebe935012e5169cb9b417a5004156a1f2993ed/research/exercises/agentavow-blind-round-1.md) |
| 2026-12-18 | VATE-1, AV-06.c1 | With K1 (F11) available, the signature changed from `not_checked` to `valid`. K1 was outside the supplied trust pins, so AV-06.c1 stayed `insufficient_evidence` | [VATE-2](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20508128) |
| 2026-12-25 | This record, version 3 | Added VATE-1, VATE-2 and F12 to F15. Updated the version in field 1, VATE's entry in field 2 and the file and commitment notes in field 4. Moved VATE's reveal link to VATE-1. APS-1, DS-1 and DS-2 are unchanged | [Version 2](https://github.com/NOSAI-Federation/community/blob/ebe92ce8eb3066241ba993bcf93ccf0db6b2c824/research/exercises/agentavow-blind-round-1.md) |
| 2026-12-25 | B7-1 | B7-2 compares the committed results with other published files and separately checks AV-06 with F11. The signature can now be checked. The supplied pins still exclude the key. B7-1 remains unchanged. | [B7-2](#assessment-b7-2-b7n0de-comparison-after-the-reveal) |
| 2026-12-25 | This record, version 4 | Added B7-1, B7-2, F16 and F17. Updated the version, participant status and verification notes. Moved the b7n0de reveal link into the assessment. APS-1, DS-1, DS-2, VATE-1 and VATE-2 are unchanged. | [Version 3](https://github.com/NOSAI-Federation/community/blob/71e65ee229a8727d5c7a27424a82f1a9b6f6ba4e/research/exercises/agentavow-blind-round-1.md) |

Unresolved: which outcome applies to a claim when the signature is not accepted. The round's instructions list the outcome values without defining them.
