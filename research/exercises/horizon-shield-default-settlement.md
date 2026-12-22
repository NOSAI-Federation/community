# HORIZON SHIELD and Default Settlement: reciprocal verification

## 1. Exercise identity and version

| Field | Details |
|---|---|
| Exercise | `horizon-shield-default-settlement` |
| Record version | 1 |
| Purpose | Each project checked the integrity and timing evidence of a record that the other had published |
| Source | Discussion #14: [proposal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498831), [agreement](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20500751) |

Default Settlement prepared version 1 on 2026-12-21 from the linked comments. Each direction stands on its own. Fields 5–7 cover only Default Settlement’s assessments and include later explanations of who controlled the evidence. The section for HORIZON SHIELD’s assessment is reserved for its authors.

Timeline, in UTC. Each time is the one GitHub shows for the linked comment, unless the row says otherwise.

| Time | Event |
|---|---|
| 2026-12-16 04:28 | Default Settlement [commits](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20441740) to its results in the AgentAvow blind round |
| 2026-12-17 14:46 | HORIZON SHIELD [publishes](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20489013) its inventory and declaration, reports that the Bitcoin anchor is pending, and links its witness record of the blind-round commitments |
| 2026-12-17 14:55 | Default Settlement publishes assessment DS-1 |
| 2026-12-17 18:06 | Default Settlement [reveals](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493701) its blind-round results |
| 2026-12-17 18:31 | HORIZON SHIELD [reports](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20494188) that the declaration is anchored in Bitcoin block 980562 |
| 2026-12-17 19:34 | Default Settlement looks at the public block explorers, as stated in DS-2 |
| 2026-12-17 22:17 | Default Settlement publishes assessment DS-2 |
| 2026-12-17 23:10 | HORIZON SHIELD [publishes](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498731) its check of the Default Settlement reveal |

## 2. Participants and roles

| Participant | Role in this exercise | Assessments |
|---|---|---|
| HORIZON SHIELD (@ogasurfproject-jpg) | Producer of the inventory and declaration; evaluator of the Default Settlement commitment | HS-1, not contributed yet |
| Default Settlement (@nutstrut) | Evaluator of the declaration and its timestamp evidence; producer of the blind-round commitment | DS-1, DS-2 |

The participants checked each other and discussed the exercise in public while it was under way. Organizational independence was not checked.

## 3. Claims or questions

All six questions are from Default Settlement. The labels are the ones in DS-2. The questions spell them out for this record.

| ID | Label in DS-2 | Question |
|---|---|---|
| C1 | Declaration integrity | Does the declaration at its pinned revision have the SHA-256 that HORIZON SHIELD published? |
| C2 | Inventory correspondence | Does the inventory match the SHA-256 and the byte count stated in the declaration? |
| C3 | Timestamp proof reaching a Bitcoin block | Does a timestamp proof for the declaration reach a Bitcoin block? |
| C4 | Commitment included in a proof-of-work header | Is the timestamp commitment included in a block header that carries proof of work? |
| C5 | Observed chain membership | Did public explorers show that block as part of the chain when they were asked? |
| C6 | Authorship, completeness, accuracy or reuse | Who wrote the inventory, is it complete and accurate, and was anything in it reused? |

The declaration names The HORIZONs Co., Ltd. in its `who` field, which Default Settlement did not verify. The declaration says that it does not establish whether the inventory is complete or true, who first made any item, or whether any item was taken from elsewhere.

The claims for the other direction are for HORIZON SHIELD to state.

## 4. Pinned artifacts

| ID | Artifact and exact revision | SHA-256 | Bytes |
|---|---|---|---|
| F1 | [Declaration v1](https://github.com/ogasurfproject-jpg/horizon-shield/blob/53fb03ddb42d455e572017c65b8a6cb05542366e/docs/attribution/HS-ATTRIBUTION-DECLARATION-v1.json) at `53fb03dd`, also served as [ledger entry 529](https://ledger.horizonshield.dev/ledger/529?format=raw) | `a0f79d1cce6c8106810eb687d053538b2be00c060eb3f37c25945807b9fecaeb` | 1,946 |
| F2 | [Inventory v1](https://github.com/ogasurfproject-jpg/horizon-shield/blob/aad8afc8af5de7d308b92cd3e94c0eb384909a35/docs/attribution/HS-ATTRIBUTION-INVENTORY-v1.md) at `aad8afc8` | `6eda79deab0eac042c770b5872fc6b34805ea159cd76efbb79437e71c6fe8ef8` | 44,537 |
| F3 | [OpenTimestamps proof](https://ledger.horizonshield.dev/ledger/529/ots) for F1, as served on 2026-12-21 | `e34607a9f12c3ef78a69a048f99ce67b5d15b97decfd8e794101900264f1f6f0` | 2,912 |

F1 and F2 were downloaded again on 2026-12-21 while this record was prepared, and their digests and sizes are the ones shown. The digest of F3 is the one computed that day. DS-2 did not publish the digest of the proof file it used, and the file behind this link can change when a timestamp proof is upgraded.

The artifacts for the other direction are for HORIZON SHIELD to list.

## Assessment DS-1: Default Settlement, before the anchor

Original assessment: [comment of 2026-12-17 14:55:45 UTC](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20489282). SHA-256 of the comment's Markdown source, without a trailing newline: `ef05a08aac07ee6d9ff7843e8657e51d59a5d75d1c6cf5569902f552b68d34ee`

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | C1 and C2, on F1 and F2. The state of C3 was noted |
| Evaluator | Default Settlement. The original identifies no software version. |
| Method | Computed both SHA-256 digests and the inventory length, then compared them with the published values. |
| Policy identity and rules | None stated in the original. |
| Time of evaluation | Not stated in the original. Published at 14:55 UTC |
| Prior exposure | Open exercise. The expected digests had been published with the files |
| Capture | The comment was written at the time. DS-2 says that no machine-readable assessment was preserved |
| Control of evidence | For C1 and C2, HORIZON SHIELD supplied the files and expected digests. It could choose or withhold both. Readers can check agreement between them, independently of the publisher. This explanation was added for this record. |

### 6. Findings and supporting evidence

| Claim | Check | Performed? | What it showed | Result, in the participant's words | Evidence |
|---|---|---|---|---|---|
| C1 | Digest of the declaration | Yes | The computed digest equals the published one | "match the published digests" | F1, original comment |
| C2 | Digest and length of the inventory | Yes | Digest and byte count equal the declared ones | "match the published digests", "matches the declared 44,537 bytes" | F2, original comment |
| C3 | Timestamp proof | No. The original gives no reason. HORIZON SHIELD had reported this anchor as pending | Nothing about the proof | "I haven't independently verified the Bitcoin timestamp proofs yet" | Original comment |
| C4, C5, C6 | None | No. The original does not address them | Nothing | None | None |

**Reliance decision** — The original reports no decision to rely on C1 or C2 for a particular purpose.

The original also reports that the Default Settlement commitment appears in a witness record published by HORIZON SHIELD. That concerns the other direction and is not one of the claims above.

### 7. Limitations

- The digest and the files came from the same party. The match shows that they belong together, not that the content is right.
- Nothing was established about when the files existed, beyond the time GitHub shows for the comment that published them.

## Assessment DS-2: Default Settlement, with the anchor

Reassessment of DS-1. For this record, DS-1 is identified by the digest given above. DS-2 does not state that digest, and its comparison uses a reconstruction of the earlier state (see Limitations).

- **Relationship:** the same declaration and inventory, assessed again with new evidence.
- **Evidence:** the anchored timestamp proof, Bitcoin block data and explorer observations are new. F1 and F2 are unchanged.
- **Method and policy:** more checks were made, and DS-2 names an explorer-based policy for C5. DS-1 states no policy.

Original assessment: [comment of 2026-12-17 22:17:13 UTC](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20497963). SHA-256 of the comment's Markdown source, without a trailing newline: `0a5cfaf764d27af86ab5072b0279d4f436a56c48914b72c4d83553e382cd6dcf`

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | C1 to C6, on F1, F2, the timestamp proof and public Bitcoin block data |
| Evaluator | Default Settlement used a development implementation. The original links no source or pinned version. |
| Method | Recomputed the digests and compared the pinned declaration with the ledger entry. Followed the proof to both blocks, recomputed their Merkle roots from complete transaction lists, checked each header against its stated target and queried five public explorers. |
| Policy identity | Explorer-based policy for C5. The full rules and revision are unpublished. |
| Rules applied | C5 accepted public explorer observations. Default Settlement finalized the rules after learning of the anchor. |
| Time of evaluation | 2026-12-17, published at 22:17 UTC |
| Time of the evidence | Explorers: 2026-12-17 19:34 UTC |
| Prior exposure | Open exercise. HORIZON SHIELD had already reported block 980562 |
| Capture | The assessment was made with the anchor evidence at hand. The earlier state it is compared with was reconstructed that day from what was available at 14:55 UTC |
| Control of evidence | The table below records the control assessment added for this exercise. |
| Reproduction | HORIZON SHIELD published [four commands](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20489013) that cover C1, C2, C3 and the comparison of a Merkle root. They need no Default Settlement software |

The table distinguishes control over evidence from independent checks. It makes no allegation of misconduct.

| Claim | What HORIZON SHIELD could have changed or withheld | What a reader can check without relying on it |
|---|---|---|
| C1, C2 | The files and the stated digests. It published both and hosts the copies linked here, on GitHub and on its ledger | Anyone who has the files can repeat the comparison. It shows that files and digests agree, not that the content is right |
| C3 | HORIZON SHIELD controls publication and availability of the proof. | A reader can independently check whether the proof reaches the Merkle root of the identified block. Start with the declaration’s digest and compare the proof’s result with block data obtained elsewhere. |
| C4 | The proof, as for C3. HORIZON SHIELD does not control Bitcoin block data. DS-2 does not say where it obtained its copy | Anyone can obtain the block data elsewhere, compute the Merkle roots and check the header targets. This does not show that the block is in the chain, which is C5 |
| C5 | HORIZON SHIELD supplies the proof. Its control over the explorers, if any, is unknown. | The original omits the explorer responses. Their independence from HORIZON SHIELD and one another was not checked. A new query would be a separate observation. |
| C6 | Unknown, not assessed | No check was made that could answer it |

### 6. Findings and supporting evidence

The last two columns are the ones in the table of the original comment.

| Claim | Check | Performed? | What it showed | Before the anchor (reconstructed) | With the anchor |
|---|---|---|---|---|---|
| C1 | Digest, and comparison with the ledger | Yes | The pinned file also equals the bytes of ledger entry 529 | Established | Established |
| C2 | Digest and length | Yes | Digest and 44,537 bytes match | Established | Established |
| C3 | Following the proof | Yes | The proof reaches block 980562, as HORIZON SHIELD had reported, and block 980564 through a second calendar | Not established | Established |
| C4 | Merkle roots and header targets | Yes | Both Merkle roots were recomputed, and the headers were checked against the targets they state | Not established | Established |
| C5 | Asking public explorers | Yes | Five public explorers agreed on the identities of the blocks on 2026-12-17 at 19:34 UTC | Not established | Established under the explorer-based policy |
| C6 | None | No. No check performed could answer it | The evidence concerns bytes and time only | Not established | Not established |

The public evidence for these results is the original comment, F1, F2 and the proof file. The comment does not publish the transaction lists, headers and explorer responses used, or name the explorers. The four commands do not repeat the full check for C4 or the observation for C5.

**Reliance decision** — The original reports no decision to rely on these findings for a particular purpose.

### 7. Limitations

- The timestamp shows that these bytes existed before the block was made. It does not show who wrote them, or that the inventory is original, complete or correct. The time in a block header is not an exact clock time.
- No Bitcoin node was used and consensus was not validated. Under a policy that requires a validating node, C5 remains unresolved.
- C5 records what the explorers showed on 2026-12-17 at 19:34 UTC. The original gives no validity period. Current chain membership would require a fresh assessment. No new query was made for this record.
- The "before" column was reconstructed later on the same day, and the evaluation rules were finalized after the anchor was known. DS-1 as published answered C1 and C2 only.
- The original says that the later assessment refers to the earlier one by digest. It does not publish those digests or the assessments behind them, so a reader cannot check that link.
- The work was AI-assisted.

## Assessment HS-1: HORIZON SHIELD

Not contributed yet. This section is reserved for HORIZON SHIELD, which [offered](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20530005) to add its own verification record. It can fill in fields 5 to 7 here or link a file of its own, and add its claims and artifacts to fields 3 and 4.

Until then, this record makes no statement about the method, findings or limits of that assessment. HORIZON SHIELD has published a [comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498731) about it.

## 8. Corrections and reassessments

| Date | Concerns | What changed and why | Link |
|---|---|---|---|
| 2026-12-17 | DS-1 | DS-2 assessed the same declaration again because HORIZON SHIELD had reported the anchor. DS-1 had not checked C3, C4 or C5. DS-2 checked them and reports them as established, C5 under its explorer-based policy. Its "before" column is a later reconstruction and not a result of DS-1. DS-1 stays as published | [DS-2](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20497963) |

No later version of the declaration was found in its repository directory on 2026-12-21. HORIZON SHIELD has [said](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20489013) that a corrected inventory would come with a new declaration that names this one in its `supersedes` field.
