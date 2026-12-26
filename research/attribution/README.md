# Attribution when AI agents reuse open source work: proposals and experiments

Status: working record of discussion [#14](https://github.com/NOSAI-Federation/community/discussions/14). This document records participant proposals, published inventories and reported experiment results. It attributes each contribution and links to its source. Recording a proposal or result here does not establish Federation agreement or independent verification. Any agreed position will link to the group's decision.

Corrections are welcome by pull request. If your proposal is described wrongly, change it here and link your comment.

## 1. Proposed record fields

| Proposed by | Fields | Source |
|---|---|---|
| @eddyflores100-lang (AliceLabs) | Source URL and pinned revision, license, output digest, and one of three states: the source was consulted, reuse was declared, or reuse was verified by a reviewer | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407169) |
| @nutstrut (Default Settlement) | A shared fixture index: producer, immutable inputs, claim under evaluation, expected observations, trust assumptions, and independently produced consumer results | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409459) |
| @kenneives (AgentAvow) | What an artifact-to-source attestation carries today: artifact digest, linked repository and commit, the provenance binding, the point in time, and the evidence anchors used | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409184) |
| @zhaoxinghua09-cell (UIBC) | How a claim is carried (emitted, inferable, referenced, from the vocabulary's proposed `crosswalk_evidence_states`) and who observed it: an agent's own source log is a declaration, a dependency file is an artifact the project carries, a similarity hit is a candidate the reviewer computed | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20405807) |
| @ogasurfproject-jpg (HORIZON SHIELD) | The hash of a record anchored to a public chain, so that anyone can check later that the text existed by a certain time. It gives an order in time and does not show that one work used another | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20406788) |
| @ogasurfproject-jpg (HORIZON SHIELD) | A declaration record for each inventory: who declares it, the file hash, size, version and URL, when it was declared, which declaration it supersedes, what it establishes and what it does not | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20418095) |
| @b7n0de (proofbundle) | A signed receipt that reports which checks passed, what was not checked, and what the receipt cannot establish | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408458) |

## 2. Proposed evidence states

- **Absence has states** (@zhaoxinghua09-cell, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20405807)). "No related work found", "the query failed or was not run", "a candidate exists but lineage is not established" and "reuse established" are different results. No aggregate counts `no_record_found` or `query_failed` as a pass, and a record without a validity window yields unknown.
- **Tool output and reviewer conclusion are separate records** (@zhaoxinghua09-cell, same comment). What a tool surfaced is an input. What a person concluded, and on what basis, is the provenance claim.
- **Consulted, declared, verified** (@eddyflores100-lang, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407169)).
- **Four separate questions** (@nutstrut, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407227)): is the evidence authentic, does it correspond to the specific claim, what does it establish, and what remains unestablished.
- **Contradicted is not the same as insufficient** (@nutstrut, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408301)). Evidence that contradicts a claim and evidence that is not enough to evaluate it are kept apart.
- **Assessment outcomes** (@zhaoxinghua09-cell, [model v0.1](https://github.com/zhaoxinghua09-cell/nosai-attribution-evidence/blob/1fa2a3f526ee2bddce66c62a74ba603a548b757c/attribution-evidence-model.md)). Six proposed outcomes are `not_assessed`, `no_candidate`, `candidate_for_review`, `relation_supported`, `refuted` and `disputed`, with the evidence basis, observer, scope and validity recorded for each item.

## 3. Proposed negative controls

@zhaoxinghua09-cell also published [14 negative control cases](https://github.com/zhaoxinghua09-cell/nosai-attribution-evidence/blob/1fa2a3f526ee2bddce66c62a74ba603a548b757c/negative-controls.md). Its author states that no attribution bot has been run against them yet.

| Control | Proposed by |
|---|---|
| An independently written implementation that resembles a source | @zhaoxinghua09-cell, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20405807) |
| A source that was available but never consulted | @zhaoxinghua09-cell, same comment |
| A query that fails instead of returning empty | @zhaoxinghua09-cell, same comment |
| Two implementations of the same public specification by people who never saw each other's code | @ogasurfproject-jpg, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20406788). Also proposed by @eddyflores100-lang, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407169), and @b7n0de, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408458) |
| An authentic attestation for a different artifact of the same package than the one requested | @nutstrut, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409461) |

## 4. Proposed verification cases

| Case | Proposed by | Status |
|---|---|---|
| A correctly signed and timestamped attribution statement that cites the wrong upstream revision, where the claimed function exists only in a later one | @nutstrut, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407227) | Run by AliceLabs with synthetic revisions and timestamps: six cases, three local verifiers, 18 checks, reported [here](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407747). Independent consumer runs below |
| A published artifact that matches its source revision while that revision does not support a separate attribution claim | @nutstrut, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408312), with a public AgentAvow example from @kenneives, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409184) | Proposed |
| A project's declared inventory recorded in a signed receipt or an anchored record, where the signature or the time order does not make the inventory true or complete | @b7n0de, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408458), and @ogasurfproject-jpg, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20406788) | Proposed |
| A correctly timestamped declaration that a later correction supersedes, where neither timestamp makes the underlying claim accurate | @nutstrut, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20424921) | Proposed |

## 5. Inventories

| Project | State | Source |
|---|---|---|
| APS | Published, version 1, self-declared | [inventory](https://github.com/agent-passport-system/agent-passport-system/blob/7a2132f886d0425901ae7d60da8e5ae0e3f2326a/docs/attribution/APS-ATTRIBUTION-INVENTORY-v1.md), [post](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408986) |
| UIBC | Published, version 0.1, self-declared, with a section on what its author cannot establish | [inventory](https://github.com/zhaoxinghua09-cell/nosai-attribution-evidence/blob/1fa2a3f526ee2bddce66c62a74ba603a548b757c/uibc-provenance-inventory.md), [post](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20421622) |
| HORIZON SHIELD | Offered | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20406788) |
| proofbundle | Offered | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408458) |
| REMORA | Published v1.2, current self-declared review draft. v1.1 is retained as a historical snapshot. Archive and manifest checks cover the artifacts, and targeted CoSAI reviews cover specific records. No complete inventory certification or NOSAI endorsement is established. The pending deposit and attestation statement in the archived README is historical. | [v1.2](https://doi.org/10.5281/zenodo.25312764), [v1.2 manifest](https://github.com/darklordVirtual/REMORA-research/blob/cbc32495874c86334bb1bb8f9754021a8ee6d4b7/provenance/attribution/manifest-v1.json), [v1.1](https://doi.org/10.5281/zenodo.25253833), [v1.1 inventory](https://github.com/darklordVirtual/REMORA-research/blob/6c9ec7266289988849aec109b87c7b520e7ee654/provenance/REMORA-ATTRIBUTION-INVENTORY-v1.md), [original post](https://github.com/NOSAI-Federation/community/pull/15#issuecomment-7748802738), [update request](https://github.com/NOSAI-Federation/community/pull/15#issuecomment-7869704040) |
| KVRM | Published v1, self-declared review draft, not independently reviewed. Markdown SHA-256 `eb6928a2e2657b419d55aec9adf97d945550eadc027ac943cea736db7ed3e2df`, JSON SHA-256 `568d3ee11b6c532c1def9cbf218d73754a0705f25817fd4ef5bd66b2e341b91b` | [inventory](https://github.com/robertcprice/KVRM/blob/e77d987aba6410faab29f9f8b543329f1f7b2642/docs/attribution/KVRM-ATTRIBUTION-INVENTORY-v1.md), [JSON](https://github.com/robertcprice/KVRM/blob/e77d987aba6410faab29f9f8b543329f1f7b2642/docs/attribution/KVRM-ATTRIBUTION-INVENTORY-v1.json), [post](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20515896) |

## 6. Open questions for the group

- Which field names and evidence states to adopt, and when. Two participants asked to start from concrete examples from each system before agreeing a common format ([comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409050), [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409459)).
- Where shared fixtures and the fixture index live.
- How to keep a signed attestation and its verification key as a fixed fixture after the attestation expires, so that historical verification stays separate from acceptance for a new decision ([comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409461)). @kenneives [suggests](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20410475) keeping the signed statement, the public key pinned by its thumbprint, the package file and the retrieval time.
- Whether terms such as the absence states or consulted, declared and verified become vocabulary proposals, which the [vocabulary repository](https://github.com/NOSAI-Federation/agent-governance-vocabulary) decides by its own process.
- How consumer results are compared: classifications alone, or the reasons behind each outcome as well ([comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409459)).

## 7. Experiment results

For each run, record whether the consumer committed to its results before comparison and whether the expected outcomes were available before evaluation. Preserve agreements, disagreements and cases the consumer could not evaluate.

| Fixture set | Producer | Consumer | Outcome | Committed before comparison | Expected outcomes before evaluation | Links |
|---|---|---|---|---|---|---|
| AliceLabs wrong-revision cases (six) | AliceLabs | Default Settlement | 1 established, 1 contradicted, 4 not established | Yes, SHA-256 commitment posted before either result was published | An advisor had reviewed the package, including its expected outcomes. Default Settlement reported that the evaluation team did not read them | [commitment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20412244), [results and comparison](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20413922) |
| AliceLabs wrong-revision cases (six) | AliceLabs | APS | 1 supported, 1 contradicted, 2 insufficient, 2 not evaluated | Yes, SHA-256 commitment posted before comparison | Available. The package included them ([comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407747)). APS reported recording its results before reading AliceLabs' results | [commitment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409914), [results](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20412860) |
| AliceLabs [fixtures v1.0.0](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20425059) (six) | AliceLabs | APS | 1 supported, 1 contradicted, 2 insufficient, 2 not evaluated | No prior commitment reported | Visible before the run | [results](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20426830) |

The consumers reported agreement on their conclusions in the first round, although several negative controls used different inputs. This does not establish agreement on identical fixtures. Version 1.0.0 provides a fixed set of input files for subsequent consumer runs.
