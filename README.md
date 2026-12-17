# Preserving Correct Links in Incremental Entity Resolution

This repository contains the reproducibility package for the experiments on incremental entity resolution. The experiments ask how many false links can be removed while keeping previously correct links, and how limited review time changes the repair a team can verify.

[Download the complete package](./Entity-Repair-PVLDB.zip) (6.6 MiB). On GitHub, select **Download raw file**. The full archive contains the numerical inputs, source code, results and instructions for the three stages below.

| Stage | Start here after extracting the archive |
| --- | --- |
| Recompute the supplier and linkage experiments | Extract the inner archive and follow `Entity-Repair/README.md`. |
| Compare same-size repair alternatives | Keep the inner archive intact. Run `endpoints.py` as described in the outer README. |
| Test which proposed edits to verify, when to stop and how missed matches affect the decision | Follow the Section 7 instructions in the outer README. See `audit/retries.csv` for the budget comparisons. |

## Check the download

The SHA-256 digest of `Entity-Repair-PVLDB.zip` is

```text
7f4666878b65856033e0da581e504580be18a1c38c609c598c6ad381b9c46cc5
```

From the directory containing the downloaded file, run the following commands on macOS or Linux. On Linux, `sha256sum` can replace `shasum -a 256`.

```sh
shasum -a 256 Entity-Repair-PVLDB.zip
python3 -m zipfile -e Entity-Repair-PVLDB.zip reproduction
cd reproduction
python3 -B endpoints.py Entity-Repair.zip > calculated.json
diff -u endpoints.json calculated.json
```

The last command prints no differences on a matching run. This checks the matched-size comparison. For the full reconstruction, follow the environment and execution instructions in the extracted README files.

## Provenance and terms

The supplier assignments come from the [profile-accretion release](https://github.com/xuemian168/profile-accretion/tree/55c4fcd890cb1c5f5d3d4dd6d90d9007edf7727d). The other benchmarks come from the [Leipzig University Database Group](https://dbs.uni-leipzig.de/research/projects/benchmark-datasets-for-entity-resolution). The inner archive includes `DATA.md` and `entity/experiment/SOURCES.md` with attribution, versions, transformations and terms for the source and derived data. Preserve those notices, including the applicable [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) terms. Numerical features may still link to public records. Please avoid re-identification. This release grants no additional software license.
