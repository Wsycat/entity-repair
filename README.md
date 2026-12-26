# Preserving Correct Links in Incremental Entity Resolution

[Download the full v7 archive](https://raw.githubusercontent.com/Wsycat/entity-repair/pvldb-v7/Entity-Repair-PVLDB-v7.zip) (8.69 MiB). This branch accompanies the study of repair budgets, replay and verification with one potentially erroneous answer. It includes earlier experiments. Use this archive on its own.

## Verify and reproduce

You can also retrieve the same ZIP over Git.

```sh
git clone --depth 1 --branch pvldb-v7 https://github.com/Wsycat/entity-repair.git
cd entity-repair
unzip Entity-Repair-PVLDB-v7.zip
```

The SHA-256 of the ZIP file is `64e05fc5a95faf0a07f8f62be79cc034a8b14ad51eb6bccef7eb95c03445e367`. Extract it in a writable directory. Use Python 3.9.6, NumPy 2.0.2 and SciPy 1.13.1 to match the recorded run. Leave Python assertions enabled. From the extracted root run

```sh
python3 -B verify_v7.py --summary
python3 -B verify_v7.py --full --jobs 3
```

The first command checks the manifest and selected numerical results using the Python standard library. The second rebuilds the experiments from the packaged numerical inputs. Allow several minutes for the full run. No external model, network, API key or GPU is needed for that run. See the archive README for alternative job counts and optional steps to derive inputs from the original sources.

To run just the four additional checks, use `python3 -B verify_v7.py --post`. These cover baseline matching quality, five budget rates, individual links lost during replay, and threshold sensitivity with stage timings. Timing measurements depend on the host.

## Follow a decision

In Settlements order 4, both searches spend 27 checks and remove 16 net pair errors. Only one preserves all previously correct links. Start with `v7/scope/trace.txt` for the decisions and `v7/scope/paired.csv` for the corresponding costs. For Table 10, the full-pool double-check results are in `v7/sensitivity/direct.csv`. The restricted comparator in `choices.csv` uses a different pool. The three separate synthetic files are documented in `v7/febrl`. The archive README maps all stages to their data and scripts.

## Provenance and terms

The supplier assignments come from the [profile-accretion release](https://github.com/xuemian168/profile-accretion/tree/55c4fcd890cb1c5f5d3d4dd6d90d9007edf7727d). The three original linkage benchmarks come from the [Leipzig University Database Group](https://dbs.uni-leipzig.de/research/projects/benchmark-datasets-for-entity-resolution). The inner archive includes `DATA.md` and `entity/experiment/SOURCES.md` with attribution, versions, transformations and terms for the source and derived data. Preserve those notices, including the applicable [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) terms. Numerical features may still link to public records. Please avoid re-identification. This release grants no additional software license.

The additional Cora and ROR provenance and terms are in `v5/holdout/README.md`. The three synthetic deduplication workloads come from the FEBRL files distributed through the Python Record Linkage Toolkit. See `v7/febrl/INPUTS.md` for the upstream files, checksums, features and terms. This repository does not relicense third-party materials.
