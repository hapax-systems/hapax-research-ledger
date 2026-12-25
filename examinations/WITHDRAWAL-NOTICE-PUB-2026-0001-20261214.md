# Append-Only Withdrawal Notice: `PUB-2026-0001` (written `2026-12-14T06:41:18Z`, extended `2026-12-25T03:29:00Z`)

- **Repository:** `hapax-systems/hapax-research-ledger`
- **Governed Correction Row:** `pub-2026-0001-notice-and-ledger-readme-line-52-correction-clear-the-last-two-v-27-defects-20261214`
- **Preimage Commit:** `fbef61945b7acb0c14a4635243e80e89b7a28feb` (`2026-11-06T02:27:28Z`)
- **Nonconformance Detection Timestamp:** `2026-11-08T23:15:25Z` (`20261108T231525Z` determination record: launch pull request `#14`, which published this record, was merged with the gate receipt at `hold`; the first formal determination naming `PUB-2026-0001` itself is the `2026-11-11T07:00:00Z` launch-hold determination, `EVIDENCE-LAUNCH-HOLD-20261111T0700Z`)
- **Notice Written:** `2026-12-14T06:41:18Z`
- **Extension Timestamp:** `2026-12-25T03:29:00Z` — the withdrawal sections on the paper and the front page were added at commit `b092c71018e13eb4355aaccdd95eb4d32463a487`
- **Correction Timestamp:** `2026-12-25T03:55:38Z` — the notice's dates and latency were corrected at commit `8114e3353f21624707cce98ef8bbfdc4ef87ceba`; the notice is public from the merge of pull request `#21`
- **Correction Latency:** `46 d 04 h 40 m 13 s` (`1108.67 h`) from the `2026-11-08T23:15:25Z` nonconformance detection (`49 d 01 h 28 m 10 s` / `1177.47 h` from the `2026-11-06T02:27:28Z` commit `fbef61945b7acb0c14a4635243e80e89b7a28feb`), counted to the date-and-latency correction commit `8114e3353f21624707cce98ef8bbfdc4ef87ceba` at `2026-12-25T03:55:38Z`

---

## 1. `PUB-2026-0001` Withdrawn (Launched Over an Unremediated Machine Hold)

The launch commit `fbef61945b7acb0c14a4635243e80e89b7a28feb` published `PUB-2026-0001.md` at `2026-11-06T02:27:28Z`, `3 m 38 s` after the armed `PublicationHardeningGate` receipt [`review-records/gate-receipt-68f1a4ce9.json`](../review-records/gate-receipt-68f1a4ce9.json) (`sha256: acb20b5330e7f7644b174e1c2389767a8c63bcf9f0011392d53609f04086c391`) executed at `2026-11-06T02:23:50Z` and recorded `aggregate_decision: "hold"` for all five Launch Slate 1 documents. The `PUB-2026-0001.md` entry in that receipt recorded `codebase: "hold"` (`45` findings), `lint: "hold"` (`34` findings), `review: "pass"`, `known_entities: "pass"`, and `legal_name: "pass"`, with no `artifact_envelope` child (each of the four `HIEH` entries recorded `artifact_envelope: "pass"`).

No remediation receipt exists for this launch: the `S1` erratum-family pull requests (`#16`–`#19`) were closed unmerged, and no remedy receipt was issued under the launch-hold design (`hapax-systems/hapax-council` PR `6914`, defect `launch-20261106-PUB-2026-0001`, `published_over_hold`). Under the launch-hold determination (`f-trust` design `C4`), a document launched over a machine hold is corrected or withdrawn, and the waiver is recorded as the breach it was. With no remedy receipt in existence, the record is withdrawn:

| Record ID | Path | Preimage Bytes | Preimage `SHA-256` (`fbef61945b7a…`) | Disposition |
|---|---|---:|---|---|
| `PUB-2026-0001` | [`publications/pub-2026-0001/PUB-2026-0001.md`](../publications/pub-2026-0001/PUB-2026-0001.md) | `22,224` | `af83c03dda62b643f2fb6e718bbe08993993a05149d5f3c7611dc98d61139b4c` | **`withdrawn`** (append-only notice added; prior lines unedited) |

---

## 2. Withdrawn Unverified Claims

1. **Release-state verification claim (`PUB-2026-0001.md`, line 6):** The verification-completion clause of the line-`6` parenthetical, `(automated mathematical/hygiene verification and vendor-excluded three-family commercial API review complete; …)`, is **withdrawn**. The committed gate receipt recorded `aggregate_decision: "hold"` (`codebase: hold`, `lint: hold`) for `PUB-2026-0001.md` at `2026-11-06T02:23:50Z`; the verification was not complete at publication. The parenthetical's remaining clauses (`asynchronous external cold-reader check pending; open to public correction`) are status statements, not verification claims, and are not withdrawn by this notice; the independence of the vendor-excluded review is separately withdrawn at item 2.
2. **Independent multi-lineage review claim (`PUB-2026-0001.md`, line 24):** The claim-decomposition row `"Independent Multi-Lineage Review"` is **withdrawn** as an independence claim. The retained review records ([`review-records/pub-2026-0001-review-round1.json`](../review-records/pub-2026-0001-review-round1.json), executed `2026-11-06T02:04:56Z`, verdict `quorum-accept-with-dissent`; [`review-records/pub-2026-0001-review-round2.json`](../review-records/pub-2026-0001-review-round2.json), executed `2026-11-06T02:22:10Z`, verdict `quorum-accept`) record seats whose `served_lineage` repeats `requested_model` (`claude-sonnet-5-5`, `gemini-4-argon`, `mistral-large-4`) without independent endpoint-response attestation — the unverified-independence pattern withdrawn for `HIEH-2026-0001..0004` in [`examinations/NOT-ISSUED-AND-WITHDRAWAL-NOTICE-20261110.md`](NOT-ISSUED-AND-WITHDRAWAL-NOTICE-20261110.md) §2.1.
3. **Wrong expansion of `hrl-han` (`PUB-2026-0001.md`, lines 7 and 105):** The expansion `"Hapax Autonomous Network"` is **withdrawn**. The correction is already established by the merged record [`examinations/NOT-ISSUED-AND-WITHDRAWAL-NOTICE-20261110.md`](NOT-ISSUED-AND-WITHDRAWAL-NOTICE-20261110.md) §3.2: `hrl-han` stands for **Human-Agentic Network** under **Hapax Research Lab** (primary sources: [https://hapaxresearch.com/](https://hapaxresearch.com/) and [https://github.com/hapax-systems/hapax-constitution](https://github.com/hapax-systems/hapax-constitution)).
4. **Advisory-waiver gloss (`review-records/README.md`, line 52):** The statement that `artifact_envelope: pass` held "across all records" and that the remaining `hold` flags "reflect advisory prose style warnings and external non-repository code identifiers" is **withdrawn**. The gate receipt records no `artifact_envelope` child for `PUB-2026-0001.md`, and the `hold` flags were machine holds standing unremediated at the `fbef61945b7acb0c14a4635243e80e89b7a28feb` publication, not advisory waivers. The line is corrected in place in this governed row with a dated correction stamp (§3).

---

## 3. Companion In-Place Correction of `review-records/README.md` (Line 52)

The same governed row corrects [`review-records/README.md`](../review-records/README.md) line `52` in place (preimage `6,056` bytes, `SHA-256 06ac719f578cee3fba94c96dd100f32bbe52e1b3db77436e848fd5db48d5a1c6` at `fbef61945b7acb0c14a4635243e80e89b7a28feb`): the corrected bullet records that the launch published over the unremediated machine holds and records the advisory-waiver gloss as the breach it was, citing this notice and [`examinations/NOT-ISSUED-AND-WITHDRAWAL-NOTICE-20261110.md`](NOT-ISSUED-AND-WITHDRAWAL-NOTICE-20261110.md) §2. This is a correction of a misstatement about the retained gate receipt and asserts no new claim.

---

## 4. Zero New Claims

This notice is strictly a withdrawal and factual-correction record. It edits no prior line in any existing file (the sole in-place edit of this governed row is the authorized line-52 correction of `review-records/README.md` recorded in §3; this row also appends this notice to `PUB-2026-0001.md` and a withdrawal summary section to the front-page `README.md`, prior lines unedited in both, mirroring the merged `2026-11-10` notice for `HIEH-2026-0001..0004`) and asserts no new scientific, empirical, or capability claims.
