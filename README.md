# Preserving Correct Links in Incremental Entity Resolution

[Download the complete v8 archive](https://raw.githubusercontent.com/Wsycat/entity-repair/pvldb-v8/Entity-Repair-PVLDB-v8.zip) (9.33 MiB). The archive includes the earlier experiments, the supplier handoff, comparisons at four review budgets, numerical inputs and recorded results.

The ZIP's SHA-256 digest is `1b7bbd07598cee2accec155fa29396c28779516f01c72e69f9df1eb67b3809e8`.

## Reproduce the results

If the direct download is unavailable, use the public GitHub API from an empty directory. Repeat the command to resume an interrupted download of the same version.

```sh
curl -fL --retry 3 --continue-at - -H 'Accept: application/vnd.github.raw+json' 'https://api.github.com/repos/Wsycat/entity-repair/contents/Entity-Repair-PVLDB-v8.zip?ref=pvldb-v8' -o Entity-Repair-PVLDB-v8.zip
```

Alternatively, retrieve the branch using Git.

```sh
git clone --depth 1 --branch pvldb-v8 https://github.com/Wsycat/entity-repair.git
cd entity-repair
```

After downloading, verify the ZIP digest. If it matches, extract the archive in a new directory.

```sh
echo '1b7bbd07598cee2accec155fa29396c28779516f01c72e69f9df1eb67b3809e8  Entity-Repair-PVLDB-v8.zip' | shasum -a 256 -c -
unzip -q Entity-Repair-PVLDB-v8.zip -d reproduction
cd reproduction
```

Start beside `verify_v8.py` in the extracted directory. Keep Python assertions enabled. The summary checks file hashes and selected results using the Python standard library.

```sh
python3 -B verify_v8.py --summary
```

The recorded numerical environment uses Python 3.9.6, NumPy 2.0.2 and SciPy 1.13.1. The full check runs all stages from the packaged inputs on CPU. Allow several minutes in a writable directory. No network connection, model access, credentials or GPU is required for verification.

```sh
python3 -B verify_v8.py --full
```

Use `python3 -B verify_v8.py --new` to rerun only the v8 analyses. For individual module commands, first run `cd study`. Leave the inner `Entity-Repair.zip` in place.

## Locate the evidence

| Question | File inside the ZIP |
|---|---|
| What happens when a deterministic matcher takes over the supplier streams at the midpoint? | `study/v8/bridge/README.md` and `study/v8/bridge/paired.csv` |
| How large is the handoff improvement relative to the delivered errors? | `study/v8/bridge/denominators.csv` |
| How do the correlation clustering objective and the half-probability question heuristic order the same proposals? | `study/v8/half/README.md` and `study/v8/half/summary.csv` |
| What changes at caps of 5, 10, 28 and 100 checks? | `study/v8/caps/README.md` and `study/v8/caps/summary.csv` |
| How does proposal ranking compare with 200 random orders? | `study/v8/random/summary.csv` |
| Which protected search performs best at 10 and 28 calls? | `study/v8/budget/table.csv` and `study/v8/budget/trace.csv` |
| How often do different Cora orders lead to the same deletions? | `study/v8/traces/results.json` and `study/v8/traces/README.md` |

The ranking comparisons adapt published criteria to the same proposal pool. The half-probability rule estimates match rates from other tasks and uses additional labels. The supplier continuation is a simulation. The historical language models were not queried again. The review comparisons use simulated answers. Separate arrival orders reuse the underlying records.

## Sources and terms

The supplier assignments come from the [Profile Accretion release](https://github.com/xuemian168/profile-accretion/tree/55c4fcd890cb1c5f5d3d4dd6d90d9007edf7727d). The additional encoding uses [FOPPA v1.1.3](https://doi.org/10.5281/zenodo.10879932) by Potin, Labatut, Morand and Largeron under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), derived from [TED CSV](https://data.europa.eu/data/datasets/ted-csv), European Commission, DG Internal Market, Industry, Entrepreneurship and SMEs. The original linkage benchmarks come from the [Leipzig University Database Group](https://dbs.uni-leipzig.de/research/projects/benchmark-datasets-for-entity-resolution).

Preserve the source notices in the ZIP. For Cora and ROR see `study/v5/holdout/README.md`. For the synthetic workloads see `study/v7/febrl/INPUTS.md`. The inner archive contains `DATA.md` and `entity/experiment/SOURCES.md`. Numerical features can remain linkable to public records. Please avoid reidentification. This release grants no additional software license and does not relicense third-party materials.
