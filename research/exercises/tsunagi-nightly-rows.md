# Nightly rows on TSUNAGI

Status: agreed by all three projects. N3 has run since 23 December 2026 and N1 since 24 December 2026. N2 was agreed on 26 December 2026. A new row starts only after the project it concerns has explicitly agreed to it.

[TSUNAGI](https://github.com/ogasurfproject-jpg/tsunagi) is a public board run by HORIZON SHIELD. Every night it fetches implementations from their own repositories, runs them in GitHub Actions and keeps what matched and what did not. This file describes three rows that would repeat exercises from [discussion #14](https://github.com/NOSAI-Federation/community/discussions/14), as offered [there](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20608220). It follows "Repeating an exercise" in the [README](README.md).

## What a row compares

A project is compared only with what that project has published: its own inputs, its own claims and its own expected results. Two projects that answer the same case differently are both recorded, and the difference is not a failure.

Each row makes two runs a night:

| Run | Evaluator | Inputs and expected results | What it is for |
|---|---|---|---|
| Control | Pinned revision | Pinned revision | Shows that the job itself still works |
| Current | Newest revision the project has published | Pinned revision | Shows whether the project's own answer has moved |

If the control run fails, the night says nothing about the project.

## The rows

| Row | Project | Evaluator | Inputs and expected results, pinned | Expected, in the project's words |
|---|---|---|---|---|
| N1 | AgentAvow (@kenneives) | `verify.mjs` from the [v2.0.0-reveal](https://github.com/AgentAvow/nosai-attestation-fixtures/releases/tag/v2.0.0-reveal) release | `nosai-blind-round-2026-12-reveal.zip`, SHA-256 `77cead1197e68615093735a97b61cffffc4bd2600393afc00a559e7c206b5e26` | AV-01: signature `valid`, key `key_not_in_trusted_set`, claim `not_evaluated`. AV-06: signature `not_checked`, key `key_unavailable`, claim `not_evaluated`. AV-02 to AV-05 as in `expected-results.json` |
| N2 | KVRM (@robertcprice) | `run_kvrm_reference.py`, which calls `kvrm_ai.receipt.verify_receipt` | [Fixture at `5a0ac2b2`](https://github.com/robertcprice/KVRM/tree/5a0ac2b2fc1e82c5c8115823d2ea406d3bef5981/docs/attribution/fixtures/kvrm-receiptos-v1), `expected_kvrm_results.json` SHA-256 `8ecf0a1406be9d00a90d1383f088b5c71bf6dc950a4d7e5169f523e7df907d96` | Runs 01 and 02 `PASS`, run 03 `FAIL_INTEGRITY`, and the four check states of each run |
| N3 | ReceiptOS (@pipavlo82) | `check.py` and `audit.mjs` | [Package at `1691f0d0`](https://github.com/pipavlo82/erc8373-independent-review/tree/1691f0d0c8f945a222712d52d5bf03c1f001c54a/nosai-kvrm-receiptos-v1-20261220) | 01 `VERIFIED`, 02 `UNVERIFIABLE`, 03 `REFUTED`, and nine canonical files byte for byte |

N1 stays on the v2.0.0-reveal round. A later AgentAvow round gets its own row, with its own inputs, expected results and `verify.mjs`.

The expected results for N2 are those of the pinned control. From `d66aa46`, KVRM is expected to return `VERIFY_PARTIAL` for run 02 in the current run, with `selector_scores` still `never_ran`.

N2 and N3 use the same receipt. Runs 01 and 02 stay together as a pair, because the top-level KVRM status is `PASS` in both and only the check states tell them apart. If `selector_scores` in run 02 ever changes from `never_ran`, the row shows it even when the status does not move.

All three evaluators are described by their authors as working offline. N2 also needs the Python packages that KVRM depends on. They would be installed first, and a package that cannot be installed is recorded as `not checked`.

## What a night records

- The date, the operator (HORIZON SHIELD), and the revisions of the evaluator, inputs, expected results and policy, where the project has one.
- The outcome of each check, not only the outcome of the case.
- For a change: every contributing factor that the evidence supports, out of evaluator, input, policy and dependency. More than one can be listed. If the cause cannot be shown, the entry says `unresolved`.
- For something that could not be fetched or installed: `not checked`, with its name. This is never counted as passed or failed.

The original assessments stay as they are. Each night is added beside them. The board's history is kept in its repository. Since 22 December 2026 each kept board is also stamped with OpenTimestamps.

## Not included

| Project | Why | What would change it |
|---|---|---|
| APS (@aeoess) | The evaluators from the round are [not public yet](https://github.com/NOSAI-Federation/community/discussions/14#discussioncomment-20600389) | Publishing them, if the project wishes |
| Default Settlement, VATE, b7n0de | We found published results but no public evaluator at a fixed revision | A link to one, if it exists and we missed it |

Their results on AV-01 to AV-06 stay linked in discussion #14 and are not compared with N1.

## Limitations

- A matching night shows that a program still gives the answer its author published. It does not show that the answer is right.
- The board and this proposal come from the same party, HORIZON SHIELD. The programs, inputs and expected results are public, so anyone can repeat a night without us.
- N1 and N3 use evaluators written by the people who wrote or already knew the expected results. These rows detect changes. They are not independent assessments.
- A row does not certify or rank a project, and it is not a decision of the Federation.

## To correct or decline a row

Comment on the pull request for this file, or open an issue in the TSUNAGI repository later. A declined row is removed, and the file says only that it was withdrawn. No reason is needed.

Prepared by Toshikatsu Oga, The HORIZONs Co., Ltd. (HORIZON SHIELD), with AI assistance.
