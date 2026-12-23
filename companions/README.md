# Companion archives

For the speed-recovery example in Figure 9, start with the first archive below. For a check you can run using only the supplied fixtures and pandas, start with **Core validation and event checks**. Each ZIP contains its own instructions. The filenames match the paper and supplement.

## Trace a replay event to the log

| Archive | What it checks |
| --- | --- |
| [Figure 9 reconstruction](Figure9_audit_companion.zip) | Rebuilds the 201 plotted points and their event evidence from the official RflyMAD Real-Motor archive. Obtain the archive from the provider first. |
| [Replay source coordinates](replay_source_audit.zip) | Maps RflyMAD replay points back to native rows and measures the age of the selected messages. Rebuilding scalar values requires the original logs. |
| [Event source audit](event_source_audit.zip) | Checks joins and counts from the supplied event coordinates in SQLite. Checking them against the original ledger requires that ledger separately. |
| [Coverage of native observations](source_capture_audit.zip) | Records which source rows the replay selected and which recorded crossings it captured. The scalar checks require reconstructed inputs. |
| [Magnitude of recorded crossings](record_magnitude_audit.zip) | Checks aggregate maxima and spans against five fingerprinted CSVs rebuilt by the source-capture workflow. |
| [Native-time sensitivity](native_time_sensitivity.zip) | Compares the recorded 81 replay attempts and their obligation signatures. The independent evaluator needs diagnostic traces rebuilt from the raw logs. |
| [External replay event provenance](KBS_external_lineage.zip) | Traces events to observations for PX4 Flight Review, IDF_DS and INSANE using the inputs listed for each route. |

The external replay event provenance audit uses the exact source checkout recorded in its receipt. The [source bundle](../software/lineage-source.bundle) is included in this revision. If downloading the bundle individually, save it at `software/lineage-source.bundle`. Run the command below from the repository root.

```sh
git clone --config core.autocrlf=false --branch study software/lineage-source.bundle work/lineage
```

Pass `work/lineage` as the checkout when running the audit instructions inside the ZIP. The original PX4, IDF_DS and INSANE inputs are listed in that checkout's `research/real_replay/SOURCE_INPUTS.md`.

## Check a graph, binding or monitor

| Archive | What it checks |
| --- | --- |
| [Core validation and event checks](KBS_core_checks.zip) | Runs paired and compound controls, graph/CSV consistency checks and finite event tests on the included fixtures. |
| [Figure 4 redraw](Figure4_redraw_companion.zip) | Recreates an earlier graph illustration from saved inputs. The archive documents the fonts and software used for that redraw. |
| [Paired configuration checks](paired_configuration_checks.zip) | Pairs 76 valid configurations with 76 targeted invalid configurations and tests which checks distinguish each pair. |
| [Numeric text guard](numeric_guard_repair.zip) | Compares the original and revised lexical checks on 24 constructed controls using a frozen binding fixture. |
| [Binding preconditions](binding_preconditions.zip) | Exercises the candidate checker's handling of missing or invalid binding inputs with 30 binding controls. |
| [Observation-contract preconditions](contract_preconditions.zip) | Tests which observation settings the monitor accepts, with 58 invalid and eight valid controls. |
| [Scope rejections](scope_rejection_source.zip) | Checks how often saved responses declined the Dronology statements, including comparison with always declining. |
| [Numerical and workload records](KBS_numerical_workload_records.zip) | Compares time-origin handling at numerical boundaries and reports the recorded workload runs. |
| [HIL threshold composition](threshold_composition_source.zip) | Reports which training windows contributed to the reference thresholds. Rebuilding endpoint values requires the matching RflyMAD-HIL v2 state files. |

## Replay a published case

Obtain the original log or dataset named in the archive before running its script.

| Archive | Case |
| --- | --- |
| [OpenUAS](KBS_openuas_replay.zip) | Replays the published example using its original ULog and native microsecond timestamps. |
| [Physical recovery](KBS_public_recovery.zip) | Applies the N09 recovery rule to the Delft flight dataset and compares outcomes over the full records and analysis windows. |
| [CoDrone](KBS_codrone_audit.zip) | Reconstructs sampled altitude observations and documents the interpretation of the altitude units. |
| [ArduCopter battery](KBS_arducopter_battery_audit.zip) | Checks how long low voltage persisted in the operator's DataFlash log. |
| [PX4 geofence](KBS_px4_fence_replay.zip) | Replays the home-radius fence case from PX4 Flight Review. |
| [PX4 altitude ceiling](KBS_px4_vertical_replay.zip) | Replays the fixed-wing altitude-ceiling case from PX4 Flight Review. |
| [PX4 roll detector](KBS_px4_roll_audit.zip) | Compares logged observations with the separately recorded detector flag. |
| [PX4 VTOL transition](KBS_px4_vtol_audit.zip) | Checks the airspeed gate and phase clock against logged transition observations. |

The [follow-up results](../supplementary/Follow_up_results.zip) are a separate download containing the manuscript's later analyses.
