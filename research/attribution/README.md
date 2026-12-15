# Attribution when AI agents reuse open source work: proposals and experiments

Status: working record of discussion [#14](https://github.com/NOSAI-Federation/community/discussions/14). Everything below is a proposal by the person named, linked to the comment where they made it. Nothing here is agreed. This is shared Federation research, not the specification of any one project. A proposal moves to "agreed" only through a decision the group takes, and that decision is linked when it happens.

Corrections are welcome by pull request. If your proposal is described wrongly, change it here and link your comment.

## 1. Proposed record fields

| Proposed by | Fields | Source |
|---|---|---|
| @eddyflores100-lang (AliceLabs) | Source URL and pinned revision, license, output digest, and one of three states: the source was consulted, reuse was declared, or reuse was verified by a reviewer | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407169) |
| @nutstrut (Default Settlement) | A shared fixture index: producer, immutable inputs, claim under evaluation, expected observations, trust assumptions, and independently produced consumer results | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409459) |
| @kenneives (AgentAvow) | What an artifact-to-source attestation carries today: artifact digest, linked repository and commit, the provenance binding, the point in time, and the evidence anchors used | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409184) |
| @zhaoxinghua09-cell (UIBC) | How a claim is carried (emitted, inferable, referenced, from the vocabulary's proposed `crosswalk_evidence_states`) and who observed it: an agent's own source log is a declaration, a dependency file is an artifact the project carries, a similarity hit is a candidate the reviewer computed | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20405807) |
| @ogasurfproject-jpg (HORIZON SHIELD) | The hash of a record anchored to a public chain, giving an order in time and nothing about use | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20406788) |
| @b7n0de (proofbundle) | A signed receipt that reports which checks passed, what was not checked, and what the receipt cannot establish | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408458) |

## 2. Proposed evidence states

- **Absence has states** (@zhaoxinghua09-cell, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20405807)). "No related work found", "the query failed or was not run", "a candidate exists but lineage is not established" and "reuse established" are different results. No aggregate counts `no_record_found` or `query_failed` as a pass, and a record without a validity window yields unknown.
- **Tool output and reviewer conclusion are separate records** (@zhaoxinghua09-cell, same comment). What a tool surfaced is an input. What a person concluded, and on what basis, is the provenance claim.
- **Consulted, declared, verified** (@eddyflores100-lang, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407169)).
- **Four separate questions** (@nutstrut, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20407227)): is the evidence authentic, does it correspond to the specific claim, what does it establish, and what remains unestablished.
- **Contradicted is not the same as insufficient** (@nutstrut, [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408301)). Evidence that contradicts a claim and evidence that is not enough to evaluate it are kept apart.

## 3. Proposed negative controls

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

## 5. Inventories

| Project | State | Source |
|---|---|---|
| APS | Published, version 1 | [inventory](https://github.com/agent-passport-system/agent-passport-system/blob/7a2132f886d0425901ae7d60da8e5ae0e3f2326a/docs/attribution/APS-ATTRIBUTION-INVENTORY-v1.md), [post](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408986) |
| UIBC | Offered, including links its author cannot establish | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20405807) |
| HORIZON SHIELD | Offered | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20406788) |
| proofbundle | Offered | [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20408458) |

## 6. Open questions for the group

- Which field names and evidence states to adopt, and when. Two participants asked to start from concrete examples from each system before agreeing a common format ([comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409050), [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409459)).
- Where shared fixtures and the fixture index live.
- How to keep a signed attestation and its verification key as a fixed fixture after the attestation expires, so that historical verification stays separate from acceptance for a new decision ([comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409461)).
- Whether terms such as the absence states or consulted, declared and verified become vocabulary proposals, which the [vocabulary repository](https://github.com/NOSAI-Federation/agent-governance-vocabulary) decides by its own process.
- How consumer results are compared: classifications alone, or the reasons behind each outcome as well ([comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409459)).

## 7. Experiment results

Each consumer records its results before seeing the others', then links them here. Agreement, disagreement and cases a consumer could not evaluate are all kept.

| Fixture set | Producer | Consumer | Result | Recorded before comparison | Link |
|---|---|---|---|---|---|
| AliceLabs wrong-revision cases (six) | AliceLabs | Default Settlement | pending | | |
| AliceLabs wrong-revision cases (six) | AliceLabs | APS | results recorded, awaiting joint comparison | yes, SHA-256 commitment posted before comparison | [commitment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20409914) |
