# HORIZON SHIELD and Default Settlement: reciprocal verification

## 1. Exercise identity and version

| Field | Details |
|---|---|
| Exercise | `horizon-shield-default-settlement` |
| Record version | 2 |
| Purpose | Each project checked the integrity and timing evidence of a record that the other had published |
| Source | Discussion #14: [proposal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498831), [agreement](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20500751) |

Default Settlement prepared [version 1](https://github.com/NOSAI-Federation/community/blob/192467d6b02354363e80d13e5727a0320f089bda/research/exercises/horizon-shield-default-settlement.md) on 2026-12-21 from the linked comments, with the section for HORIZON SHIELD’s assessment left open. It was published on 2026-12-22 UTC. Version 2, prepared the same day, adds that assessment. Field 8 lists the changes.

Each direction stands on its own. Default Settlement wrote DS-1 and DS-2, whose fields 5–7 include later explanations of who controlled the evidence. HORIZON SHIELD wrote HS-1, claims C7 to C11 and the entries for F4 to F10. They are reproduced as [submitted](https://github.com/NOSAI-Federation/community/pull/16#issuecomment-7959264622), and “us” and “ours” in them mean HORIZON SHIELD. Only the “Label in DS-2” column was added to its claims.

**HORIZON SHIELD contribution** — Toshikatsu Oga, The HORIZONs Co., Ltd. (HORIZON SHIELD), @ogasurfproject-jpg. [Authorization and Apache 2.0 confirmation](https://github.com/NOSAI-Federation/community/pull/16#issuecomment-7972588176) cover HS-1, C7–C11, F4–F10 and the statement about public block explorers beside C5.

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
| 2026-12-22 16:42 | HORIZON SHIELD [submits](https://github.com/NOSAI-Federation/community/pull/16#issuecomment-7959264622) HS-1 for this record |

## 2. Participants and roles

| Participant | Role in this exercise | Assessments |
|---|---|---|
| HORIZON SHIELD (@ogasurfproject-jpg) | Producer of the inventory and declaration; evaluator of the Default Settlement commitment | HS-1 |
| Default Settlement (@nutstrut) | Evaluator of the declaration and its timestamp evidence; producer of the blind-round commitment | DS-1, DS-2 |

The participants checked each other and discussed the exercise in public while it was under way. Organizational independence was not checked.

## 3. Claims or questions

C1 to C6 are from Default Settlement. Their labels are the ones in DS-2, and the questions spell them out for this record. C7 to C11 are from HORIZON SHIELD, in its own wording.

| ID | Label in DS-2 | Exact claim or question | Stated by |
|---|---|---|---|
| C1 | Declaration integrity | Does the declaration at its pinned revision have the SHA-256 that HORIZON SHIELD published? | Default Settlement |
| C2 | Inventory correspondence | Does the inventory match the SHA-256 and the byte count stated in the declaration? | Default Settlement |
| C3 | Timestamp proof reaching a Bitcoin block | Does a timestamp proof for the declaration reach a Bitcoin block? | Default Settlement |
| C4 | Commitment included in a proof-of-work header | Is the timestamp commitment included in a block header that carries proof of work? | Default Settlement |
| C5 | Observed chain membership | Did public explorers show that block as part of the chain when they were asked? | Default Settlement |
| C6 | Authorship, completeness, accuracy or reuse | Who wrote the inventory, is it complete and accurate, and was anything in it reused? | Default Settlement |
| C7 | not applicable | Commitment: does SHA-256 over the revealed salt, followed by the RFC 8785 form of the revealed results file, equal the commitment in F4? | HORIZON SHIELD |
| C8 | not applicable | Methodology: does the revealed methodology file have the SHA-256 recorded inside the results file? | HORIZON SHIELD |
| C9 | not applicable | Inputs: does the results file name the inputs manifest that AgentAvow published? | HORIZON SHIELD |
| C10 | not applicable | Timing: did the commitment exist before the reveal, on a clock other than GitHub's? | HORIZON SHIELD |
| C11 | not applicable | Are the results right, and who produced them? | HORIZON SHIELD |

The declaration names The HORIZONs Co., Ltd. in its `who` field, which Default Settlement did not verify. The declaration says that it does not establish whether the inventory is complete or true, who first made any item, or whether any item was taken from elsewhere.

## 4. Pinned artifacts

| ID | Artifact and exact revision | SHA-256 | Bytes |
|---|---|---|---|
| F1 | [Declaration v1](https://github.com/ogasurfproject-jpg/horizon-shield/blob/53fb03ddb42d455e572017c65b8a6cb05542366e/docs/attribution/HS-ATTRIBUTION-DECLARATION-v1.json) at `53fb03dd`, also served as [ledger entry 529](https://ledger.horizonshield.dev/ledger/529?format=raw) | `a0f79d1cce6c8106810eb687d053538b2be00c060eb3f37c25945807b9fecaeb` | 1,946 |
| F2 | [Inventory v1](https://github.com/ogasurfproject-jpg/horizon-shield/blob/aad8afc8af5de7d308b92cd3e94c0eb384909a35/docs/attribution/HS-ATTRIBUTION-INVENTORY-v1.md) at `aad8afc8` | `6eda79deab0eac042c770b5872fc6b34805ea159cd76efbb79437e71c6fe8ef8` | 44,537 |
| F3 | [OpenTimestamps proof](https://github.com/ogasurfproject-jpg/horizon-shield/blob/38753bb724be56fe5c53f077c8cbdbd69a8c64f0/workers/hs-ledger/nenrin/survive-v0/kept/ledger/529.ots) for F1, fixed copy at `38753bb7`, also [served by the ledger](https://ledger.horizonshield.dev/ledger/529/ots) on 2026-12-21 and 2026-12-22 | `e34607a9f12c3ef78a69a048f99ce67b5d15b97decfd8e794101900264f1f6f0` | 2,912 |
| F4 | [Commitment comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20441740), its Markdown source as the GitHub API returns it | `d14c689e82c03fce98cd3ff3514132b7cff37fdac65758398f26f7b95aa9bb5f` | 2,092 |
| F5 | `default-settlement-agentavow-blind-reveal-v1.zip`, attached to the [reveal](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20493701) | `69c14672ccfeff9d7967091bb847cfb5a8b516c9458848396cf311dcbf2e3be7` | 19,780 |
| F6 | `default-settlement-agentavow-blind-consumer-results-v1.json`, inside F5 | `2f7533c36e2e18b4e99eaf841eec930bcf52b3bb86b982ffe72f0318866458a2` | 61,940 |
| F7 | `commitment-salt.hex`, inside F5 | `c6259da1c9baea6d97cb0c4fd6aa954cf39e978c62532cecca5e1077c20f4784` | 64 |
| F8 | `PRE-INPUT-METHODOLOGY.md`, inside F5 | `5580380c79f1ee0151a87b41863f7d50a65e01abe6c7699c27d031cf7fe0dffa` | 26,065 |
| F9 | [Witness record of the blind-round commitments](https://github.com/ogasurfproject-jpg/horizon-shield/blob/cb6a1ca85f4659561ae77b1931f3c2d8e5fa21a9/docs/witness/nosai14-blind-commitments-v1.json) at `cb6a1ca8` | `cbd5c439739c32fc521dd907af9abe3ba5f25449a2df3e1b0f719be719fc236e` | 3,731 |
| F10 | [OpenTimestamps proof for F9](https://github.com/ogasurfproject-jpg/horizon-shield/blob/cb6a1ca85f4659561ae77b1931f3c2d8e5fa21a9/docs/witness/nosai14-blind-commitments-v1.json.ots) at `cb6a1ca8` | `9873863ab6eedb8b52a8ff9b5eaa9e810c6127dc356e4cd9cbb0bb17ae6d9e2d` | 3,847 |

F1 and F2 were downloaded again on 2026-12-21 while version 1 was prepared, and their digests and sizes are the ones shown. The digest of F3 is the one computed that day from the file the ledger served.

The ledger link for F3 can return a different file when the proof is upgraded, so version 2 also links a fixed copy. HORIZON SHIELD keeps that copy in its own repository, in a commit dated 2026-12-18 03:19 UTC. On 2026-12-22 the copy and the file served by the ledger both had the digest and size shown. DS-2 did not publish the digest of the proof file it used, so this record cannot show that it was this one. The proof is linked and not copied here, because it is unclear which terms cover it. HORIZON SHIELD’s repository has an MIT license at its root. Its README refers to that license for server code and names CC BY 4.0 for the JCCDB data, and neither mentions the proof files. If neither link works, a copy from elsewhere can be checked against the digest.

HORIZON SHIELD supplied the digests and sizes of F4 to F10.

The Markdown source of the discussion #14 comments cited in this record is the `body` field in the public GitHub API, at `GET https://api.github.com/repos/NOSAI-Federation/community/discussions/14/comments?per_page=100&page=N`. The comment digests in this record are over its UTF-8 bytes.

## Assessment DS-1: Default Settlement, before the anchor

Original assessment: [comment of 2026-12-17 14:55:45 UTC](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20489282). SHA-256 of the comment's Markdown source as the GitHub API returns it, with its CRLF line ends and without a trailing newline: `ef05a08aac07ee6d9ff7843e8657e51d59a5d75d1c6cf5569902f552b68d34ee`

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

The original also reports that the Default Settlement commitment appears in a witness record published by HORIZON SHIELD. That concerns the other direction and is not one of the claims assessed in DS-1.

### 7. Limitations

- The digest and the files came from the same party. The match shows that they belong together, not that the content is right.
- Nothing was established about when the files existed, beyond the time GitHub shows for the comment that published them.

## Assessment DS-2: Default Settlement, with the anchor

Reassessment of DS-1. For this record, DS-1 is identified by the digest given above. DS-2 does not state that digest, and its comparison uses a reconstruction of the earlier state (see Limitations).

- **Relationship:** the same declaration and inventory, assessed again with new evidence.
- **Evidence:** the anchored timestamp proof, Bitcoin block data and explorer observations are new. F1 and F2 are unchanged.
- **Method and policy:** more checks were made, and DS-2 names an explorer-based policy for C5. DS-1 states no policy.

Original assessment: [comment of 2026-12-17 22:17:13 UTC](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20497963). SHA-256 of the comment's Markdown source as the GitHub API returns it, with its CRLF line ends and without a trailing newline: `0a5cfaf764d27af86ab5072b0279d4f436a56c48914b72c4d83553e382cd6dcf`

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

Added on 2026-12-22, concerning C5: HORIZON SHIELD [states](https://github.com/NOSAI-Federation/community/pull/16#issuecomment-7959264622) that it “does not operate any public block explorer”. Default Settlement has not checked this statement. The C5 entries in this assessment are unchanged.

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
- C5 records what the explorers showed on 2026-12-17 at 19:34 UTC. The original gives no validity period. Current chain membership would require a fresh assessment. Default Settlement made no new query for this record.
- The "before" column was reconstructed later on the same day, and the evaluation rules were finalized after the anchor was known. DS-1 as published answered C1 and C2 only.
- The original says that the later assessment refers to the earlier one by digest. It does not publish those digests or the assessments behind them, so a reader cannot check that link.
- The work was AI-assisted.

## Assessment HS-1: HORIZON SHIELD

Original assessment: [comment of 2026-12-17 23:10:34 UTC](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20498731). SHA-256 of the comment's Markdown source as the GitHub API returns it, with its CRLF line ends: `ccffae588b8ed7de306507a968b6f33541b81afe979aa08b0ccb05758b58bd7e`

### 5. Method and assessment context

| Field | Details |
|---|---|
| Claims and artifacts | C7 to C10, on F4 to F10. C11 was not assessed |
| Evaluator | HORIZON SHIELD, with its own short script. The original publishes no source. `reconstruct_commitment.py` from F5 was not run |
| Method | C7: parsed F6, wrote its RFC 8785 form, put the 64 characters of F7 in front with no separator and hashed the result. C8: hashed F8 and compared it with `methodology.final_methodology_sha256` in F6. C9: read `manifest.sha256` in F6. C10: followed F10 from the digest of F9 to a Bitcoin block and compared the Merkle root |
| Policy identity and rules | None stated in the original |
| Time of evaluation | 2026-12-17, published at 23:10 UTC |
| Time of the evidence | F9 was read from the GitHub API on 2026-12-16 at 11:50:31 UTC. Block 980407 has the header time 2026-12-16 12:19:25 UTC. The reveal is the comment of 2026-12-17 18:06:10 UTC |
| Prior exposure | Open exercise. The expected commitment, the construction and the expected length of 48,526 bytes had been published with the reveal |
| Capture | C7, C8 and C9: done when the reveal was available. C10: F9 and F10 were made on 2026-12-16, before the reveal |
| Repeated | On 2026-12-22, for this record. Same values. The Merkle roots were compared on two public explorers, blockstream.info and mempool.space |

| Claim | What Default Settlement could have changed or withheld | What a reader can check without relying on it or on us |
|---|---|---|
| C7 | The files in F5. It could have withheld them, but a different results file would not match F4 | Anyone with F5 and F4 can repeat it |
| C8 | F8 and the digest inside F6. Since F6 is covered by the commitment, neither could be replaced after F4 | Anyone with F5 can repeat it |
| C9 | The digest inside F6 | Compare with [AgentAvow's comment](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20438468) |
| C10 | Nothing. Here the evidence is ours: HORIZON SHIELD wrote F9 and requested F10, and could have withheld both | The proof leads from F9 to the Merkle root of a Bitcoin block, which anyone can obtain elsewhere. That F9 quotes F4 correctly can be checked against F4 |

### 6. Findings and supporting evidence

| Claim | Check | Performed? | What it showed | Result, in the participant's words | Evidence |
|---|---|---|---|---|---|
| C7 | Commitment | Yes | The RFC 8785 form is 48,526 bytes, and the hash is `0e5378e230d71506e6651780499eb1ee8ec3a747a8fd97e27e702df74ffeb3d8`, the commitment in F4 | "Your reveal checks out against the same witness record" | F4, F6, F7 |
| C8 | Methodology digest | Yes | F8 has the digest recorded inside F6 | "hashes to the final_methodology_sha256 recorded inside the results" | F6, F8 |
| C9 | Inputs manifest | Yes | F6 names `372dce4ba987515c68f7d6929d1bad3deddde456314d5411fc39be50227ac785`, the digest in AgentAvow's comment | "the results name the inputs manifest" | F6 |
| C10 | Timestamp proof | Yes | F10 reaches block 980407, 29 hours and 46 minutes before the reveal. It also reaches blocks 980415 and 980437, which the original does not mention | "The record anchors that commitment at Bitcoin block 980407" | F9, F10 |
| C11 | None | No. No check performed could answer it | Nothing | "It says nothing about whether they are right" | None |

**Reliance decision:** none was reported.

### 7. Limitations

- The match shows that the results were not changed after the commitment. It does not show that they are right, who produced them, or how.
- The witness record and the check of it come from the same party, HORIZON SHIELD. What does not depend on us is the Bitcoin block.
- The block shows that F9 existed by then. The time in a block header is not an exact clock time. No Bitcoin node was used, and the blocks were read from public explorers.
- F9 records what the GitHub API returned on 2026-12-16. It does not show that a commitment existed before the time of its comment.
- The work was AI-assisted.

## 8. Corrections and reassessments

| Date | Concerns | What changed and why | Link |
|---|---|---|---|
| 2026-12-17 | DS-1 | DS-2 assessed the same declaration again because HORIZON SHIELD had reported the anchor. DS-1 had not checked C3, C4 or C5. DS-2 checked them and reports them as established, C5 under its explorer-based policy. Its "before" column is a later reconstruction and not a result of DS-1. DS-1 stays as published | [DS-2](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20497963) |
| 2026-12-22 | This record, version 2 | Added HS-1 with C7 to C11 and F4 to F10, as HORIZON SHIELD submitted them. Added its statement about block explorers. Stated the line ends behind the digests of DS-1 and DS-2, and linked a fixed copy of F3, as the [maintainer’s review](https://github.com/NOSAI-Federation/community/pull/16#issuecomment-7960081117) suggested. Reworded one sentence each in DS-1 and DS-2 that was no longer clear with both directions in the record. No digest, finding or result of DS-1 or DS-2 changed | [Submission](https://github.com/NOSAI-Federation/community/pull/16#issuecomment-7959264622), [version 1](https://github.com/NOSAI-Federation/community/blob/192467d6b02354363e80d13e5727a0320f089bda/research/exercises/horizon-shield-default-settlement.md) |

HORIZON SHIELD [reports](https://github.com/NOSAI-Federation/community/pull/16#issuecomment-7959264622) that it checked the shared details that concern it in version 1 and found nothing to correct.

No later version of the declaration was found in its repository directory on 2026-12-21. HORIZON SHIELD has [said](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20489013) that a corrected inventory would come with a new declaration that names this one in its `supersedes` field.
