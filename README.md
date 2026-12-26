# Preserving Correct Links in Incremental Entity Resolution

Download both archives into the same empty directory. The main archive contains the numerical inputs and initial analyses. The supplementary checks use those same inputs. If you already have the main archive with the digest below, keep it.

* [Main archive](https://raw.githubusercontent.com/Wsycat/entity-repair/pvldb-v8/Entity-Repair-PVLDB-v8.zip) • 9.33 MiB
* [Supplementary checks](https://raw.githubusercontent.com/Wsycat/entity-repair/pvldb-v8/Entity-Repair-PVLDB-v8-checks.zip) • 582,986 bytes

## Get both files

Clone the branch over HTTPS.

```sh
git clone --depth 1 --branch pvldb-v8 https://github.com/Wsycat/entity-repair.git
cd entity-repair
```

Alternatively, use the public GitHub API. To resume an interrupted download of the same version, repeat the corresponding command.

```sh
curl -fL --retry 3 --continue-at - -H 'Accept: application/vnd.github.raw+json' 'https://api.github.com/repos/Wsycat/entity-repair/contents/Entity-Repair-PVLDB-v8.zip?ref=pvldb-v8' -o Entity-Repair-PVLDB-v8.zip
curl -fL --retry 3 --continue-at - -H 'Accept: application/vnd.github.raw+json' 'https://api.github.com/repos/Wsycat/entity-repair/contents/Entity-Repair-PVLDB-v8-checks.zip?ref=pvldb-v8' -o Entity-Repair-PVLDB-v8-checks.zip
```

## Verify and reproduce

Check both SHA-256 digests before extraction.

```sh
echo '1b7bbd07598cee2accec155fa29396c28779516f01c72e69f9df1eb67b3809e8  Entity-Repair-PVLDB-v8.zip' | shasum -a 256 -c -
echo 'd9aaa1a8744cf3857ace5684825ba39d782a4e4738c3043971a8d89e28b38367  Entity-Repair-PVLDB-v8-checks.zip' | shasum -a 256 -c -
```

If both checks pass, extract both ZIPs into **one new writable directory**. The two archives have disjoint file lists. Leave the nested `study/Entity-Repair.zip` in place.

```sh
unzip -q Entity-Repair-PVLDB-v8.zip -d reproduction
unzip -q Entity-Repair-PVLDB-v8-checks.zip -d reproduction
cd reproduction
```

Use Python 3.9.6, NumPy 2.0.2 and SciPy 1.13.1 to match the recorded environment. Keep assertions enabled. Run the main reproduction first, then the supplementary checks. Both commands run offline on CPU. Allow several minutes.

```sh
python3 -B verify_v8.py --full
python3 -B verify_extensions.py
```

For a quick check of the main archive only, run `python3 -B verify_v8.py --summary`. For individual analysis scripts, start in `study` as directed by each module.

## Locate the evidence

| Question | File after extraction |
|---|---|
| What happens when a deterministic matcher takes over the supplier streams at the midpoint? | `study/v8/bridge/README.md` and `study/v8/bridge/paired.csv` |
| How large is the handoff improvement relative to delivered errors? | `study/v8/bridge/denominators.csv` |
| How do the correlation clustering objective and half-probability question heuristic order the same proposals? | `study/v8/half/README.md` and `study/v8/half/summary.csv` |
| How do proposal rankings compare across four caps and against 200 random orders? | `study/v8/caps/summary.csv` and `study/v8/random/summary.csv` |
| Which protected search performs best at 10 and 28 calls? | `study/v8/budget/table.csv` and `study/v8/budget/trace.csv` |
| How often do Cora orders lead to the same deletions? | `study/v8/traces/results.json` |
| How sensitive are the supplier results to one incorrect label? | `study/v8/siren/README.md` |
| Can quotas be set from delivered pairs when reference labels are unavailable? | `study/v8/first/quotas.csv` |
| What changes when review continues after the first approval? | `study/v8/continueall/summary.csv` |
| Does lifting the size limit admit more safe edits? | `study/v8/wide/README.md` |
| How do paths perform when all replies are assumed correct? | `study/v8/unprotected/table.csv` |
| What happens with alternate first questions or direct group recovery? | `study/v8/first/summary.csv` and `study/v8/first/recovery.csv` |

The supplier continuation is a simulation. The historical language models were not queried again. The review comparisons use simulated answers. The half-probability rule estimates match rates from other tasks and uses additional labels. Separate arrival orders reuse the underlying records.

## Sources and terms

The supplier assignments come from the [Profile Accretion release](https://github.com/xuemian168/profile-accretion/tree/55c4fcd890cb1c5f5d3d4dd6d90d9007edf7727d). The additional encoding uses [FOPPA v1.1.3](https://doi.org/10.5281/zenodo.10879932) by Potin, Labatut, Morand and Largeron under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), derived from [TED CSV](https://data.europa.eu/data/datasets/ted-csv), European Commission, DG Internal Market, Industry, Entrepreneurship and SMEs. The original linkage benchmarks come from the [Leipzig University Database Group](https://dbs.uni-leipzig.de/research/projects/benchmark-datasets-for-entity-resolution).

Preserve the source notices in the ZIP. For Cora and ROR see `study/v5/holdout/README.md`. For the synthetic workloads see `study/v7/febrl/INPUTS.md`. The inner archive contains `DATA.md` and `entity/experiment/SOURCES.md`. Numerical features can remain linkable to public records. Please avoid reidentification. This release grants no additional software license and does not relicense third-party materials.
