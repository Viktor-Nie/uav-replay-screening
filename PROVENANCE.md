# Reference labels and replay data

## The 19 Chinese requirements

The [item table](provenance/scope-review.csv) compares all three rounds. Paths in the table below refer to the [study archive](software/frozen-study.zip).

| Round | Scope decisions | Records |
| --- | --- | --- |
| Initial annotation | A and B agreed on 11 of 19. C accepted eight. | `data/annotation/historical_{A,B,C}_19.csv` |
| Computational reference | Five remained in scope. | `research/ablation/source_review_19.csv` |
| Human review, 19 October 2026 | A and B agreed on all 19. C accepted five height limits and excluded 14 items. | `data/annotation/review_{A,B,C}_19_human_reviewed.csv` |

Three items moved out of scope. The PX4 pitch and roll rules specify how long a limit must be exceeded before detection. Neither sets a recovery deadline. The third item limits groundspeed, whereas the available signal measures three-dimensional speed.

All 19 `legacy_reviewer_type` entries begin with “AI source review”. The author identifies this as a test label. A separate 6 October record documents AI suggestions for both PX4 items. It is unclear whether the reviewers saw them.

The authors report that A and B worked independently and C adjudicated the final labels. Only the merged workbook was recovered. Its A and B records differ only by role, so the files alone cannot verify independence. All 19 C entries retain draft wording and lack physical context. The five height limits still require validation against the flight data.

## Offline scoring

In `research/ablation/`, `gold_reference_19_human_reviewed.csv` and its scoring copy `reference_19_v33_source_reviewed.csv` are identical (`human_review_20261019`). All 19 scope labels match the computational reference. Scoring used the original texts and saved predictions. The eight proposed rewrites remain separate.

| Saved predictions | Scope, signal and template all correct |
| --- | ---: |
| Four prompt conditions × five runs × 19 texts | 374/380 |
| Ten historical conditions × 19 texts | 129/190 |

Offline scoring reproduced all 570 pass/fail decisions. The two protocols used different instructions on the same 19 texts, so the scores cannot isolate a model change. The four-condition experiment requested GPT-5.5. The CLI did not report the serving snapshot.

The English benchmark covers 215 texts from eight source families. A separate [rejection test](companions/scope_rejection_source.zip) requested `gpt-6.1-sol` for 25 texts in five sessions.

## C01–C04 and the 12 synthetic traces

An AI tool proposed the initial formulas. The first author designed the traces and reports independently rederiving all four formulas and repeating the calculations. The [5 December correction](#trajectory-correction) updated attribution and checksums. Timestamps and speeds stayed the same.

| Rule | Sampled speed (m/s) | Satisfied | Violated | Pending at trace end |
| --- | --- | ---: | ---: | ---: |
| C01 | ≤ 6.4 | 2 | 1 | 0 |
| C02 | ≤ 7.2 | 2 | 1 | 0 |
| C03 | For each value > 9.1, return to ≤ 5.3 within 1.8 s | 1 | 1 | 1 |
| C04 | For each value > 8.6, return to ≤ 4.7 within 2.2 s | 1 | 1 | 1 |

These [12 traces](provenance/synthetic-checks.csv) belong to the 102-case suite. The study archive stores samples and rules in `data/monitor/original_12/` and `data/monitor/e5_102_protocol.json`. Pending means the trace ended before recovery or expiry.

## Archive references

- Use the [Zenodo r20.1 kit](https://doi.org/10.5281/zenodo.25553037) for the manuscript. It includes a verifier and a manifest of this snapshot. The [repository supplement](supplementary/Window_screen.zip) retains the screening code and results of [r20](https://doi.org/10.5281/zenodo.25511105) with updated access instructions and checksums. Both packages list the RflyMAD and EuRoC providers in `DATA_ACCESS.md`. The inputs are the study archive, [follow-up results](supplementary/Follow_up_results.zip) and [training composition data](companions/threshold_composition_source.zip).
- Supplementary §39.3, Table S79 corresponds to S21 in the follow-up archive. The RTAMT CSV contains 84 archived cases, 256 binary cases and one boundary control.
- The [baseline](#baseline-inputs) supplies the [software citation](provenance/baseline.cff), [companion index](companions/README.md) and [source bundle](software/lineage-source.bundle) for the external event audit. Figure 9 in the index is Figure 4 in the manuscript.
- The study archive includes three unchanged [IDF_DS v1.0](https://doi.org/10.5281/zenodo.16992976) files by Cesar Garcia Gascon and contributors ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). See `data/external/idf_ds_lap120_verified_v34/ATTRIBUTION.md`.

## Trajectory correction

On 5 December 2026, revision `b8c89be10f57b0c661571cdd6f11950a0b3bd40d` corrected the design attribution in its parent `c620f2fae7fae7b0b5da91d793fc7126565e5136`. Across the twelve files in `data/monitor/original_12/`, only the `input_origin` field changed. All 132 timestamp and speed pairs are identical. The [study archive](software/frozen-study.zip) contains the corrected files. See the [case results](provenance/synthetic-checks.csv) for the verdicts.

## Baseline inputs

The [study archive](software/frozen-study.zip), [follow-up results](supplementary/Follow_up_results.zip) and [training data](companions/threshold_composition_source.zip) match the files at revisions `d6b869508f28544c0bf109246223a2e1d2b7b367` and `b49f306d454514a42c40de90ea85c99b615b7089`. The 24 companion ZIPs also match. These identifiers record the source history. To check the files offline, run `python window_screen/verify_snapshot.py SNAPSHOT_ROOT` from the extracted Zenodo r20.1 kit, replacing `SNAPSHOT_ROOT` with this repository's root directory. Add `--full` to check all 49 files.
