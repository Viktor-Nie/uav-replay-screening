# A role-aware knowledge graph for tracing UAV flight-log replay

The graph connects each monitoring rule to its parameters and the flight observations used in replay. This repository contains the study inputs, implementation and results. See the companion index for the data needed to reproduce each experiment.


Download the study software and inputs, 24 companion archives and follow-up scripts and results from this revision. The 12 synthetic test trajectories, including their timestamps and speed values, are in data/monitor/original_12/ inside the study ZIP. The [5 December 2026 correction](https://github.com/Viktor-Nie/uav-replay-reproduction/commit/b8c89be10f57b0c661571cdd6f11950a0b3bd40d) updated their design attribution and file checksums. All timestamps, speed values and experimental outcomes remained unchanged.

The companion index lists all 24 archives by experiment and identifies the ones that require an upstream flight log. The follow-up results also include quantity checks, language baselines, monitor comparisons and replay summaries.


The follow-up archive includes three checks in research/graph_scale/.

- binding_choices.json reports 16 combinations of constraints. In a synthetic second-version control, numerical values can stay unique even when source identities are ambiguous.
- parameter_sweep.csv records changes to one parameter at a time. Of 60 bound edits, 54 pass the graph checks. Rerunning nine configurations on three logs gives 1,458 comparisons. Six edits to an unused threshold supply 162 controls separately.
- screen.json compares selection by signal or template (342 runs), parameter dependencies (279) and a retrospective screen using baseline observations (93). All 55 changed event sequences are in the final review set. These are counts of replays, not elapsed times.


Reviewers A and B independently assessed the 19 Chinese requirements, and C adjudicated the labels. None of the three is an author of the paper. In the historical annotation round, A and B agreed on scope for 11 of the 19 items. In the source review completed on 19 October 2026, they agreed on scope, signal, template, role set and source fidelity for all 19. The merged workbook is the only record recovered from that round. C's physical-context fields are blank.

Five requirements describe height upper bounds. The other 14 fall outside the supported scope. Eight items needed wording changes. All evaluations used the original texts.

The following paths are relative to the extracted study archive.
Reference formulas for C01–C04

The first author derived all four formulas and repeated the calculations. The archived scripts generated the reference and calculation files for the twelve synthetic trajectories.


The controlled prompt experiment requested GPT-5.5 for the same 19 Chinese texts under four prompt conditions, with five isolated contexts per condition (380 item evaluations). The English benchmark covers scope classification for 215 texts. The separate rejection test requested gpt-6.1-sol for 25 English statements. Model outputs are evaluated against the reference labels. The offline commands below rescore saved outputs without making model calls.


Use Python 3.11 or later. From the root of a fresh clone, extract the study software and inputs, install the pinned dependencies, and run the core checks:

```sh
python -m zipfile -e software/frozen-study.zip work/study
python -m pip install -r work/study/requirements.txt
python work/study/reproduce.py --core-only --output results/core
```

Open results/core/receipt.json to check the results for 354 graph variants and 215 English strings. To include the monitor tests, annotation checks and verified IDF replay, run:

```sh
python work/study/reproduce.py --output results/full
```

Choose a new output directory for each run. Both commands use the supplied data and saved model outputs. For the optional raw-log runs, read research/real_replay/SOURCE_INPUTS.md inside the study archive. Browse the graph checks and runtime monitor here. The study archive includes the regression suites and their fixtures.


Table S21's full prefix comparison is in Follow_up_results.zip under research/monitor/rtamt_prefix_audit/. The same download includes eleven analysis scripts and the SHACL rules used in the supplement. Extract both archives from this revision into a new shared directory.

```sh
python -m zipfile -e software/frozen-study.zip work/follow-up
python -m zipfile -e supplementary/Follow_up_results.zip work/follow-up
cd work/follow-up
python -m pip install -r requirements-follow-up.txt
python research/monitor/rtamt_prefix_audit/audit_rtamt_prefixes.py
python research/graph_scale/audit_binding_choices.py
python research/graph_scale/audit_parameter_sweep.py
python research/graph_scale/audit_screen.py
```

See README.txt in that directory for the other commands, the checks that use archived counts, and the optional reruns that require upstream flight records. The last two commands check archived records. Supply --traces to recompute from the three verified RflyMAD grids. New outputs go to rerun/.

The three bundled IDF_DS telemetry files come from Cesar Garcia Gascon and contributors and retain their CC BY 4.0 terms. Full attribution and the source-file manifest are included with the data in the study archive. [IDF_DS dataset](https://doi.org/10.5281/zenodo.16992976) · [License](https://creativecommons.org/licenses/by/4.0/)