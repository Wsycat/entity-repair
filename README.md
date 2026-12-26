# Preserving Correct Links in Incremental Entity Resolution

## Current reproduction package · v10

[Download Entity-Repair-PVLDB-v10.zip](./Entity-Repair-PVLDB-v10.zip?raw=true) · 19,866,954 bytes

If the direct download is unavailable, [download the repository snapshot containing v10](https://github.com/Wsycat/entity-repair/archive/70097960d68fc2487e6604df99a8d35da3cfd2b2.zip). Extract the outer archive first, then use `Entity-Repair-PVLDB-v10.zip` inside it. The unversioned ZIP is for earlier results.

You can also retrieve the v10 package through the public GitHub API, without signing in.

    curl -fL -H "Accept: application/vnd.github.raw+json" "https://api.github.com/repos/Wsycat/entity-repair/contents/Entity-Repair-PVLDB-v10.zip?ref=70097960d68fc2487e6604df99a8d35da3cfd2b2" -o Entity-Repair-PVLDB-v10.zip

The archive contains the numerical inputs, replay software, verification scripts, provenance notices and expected outputs. It covers the supplier frontier, fixed-edit proof costs, searches under budget, both counting units and the additional order checks. Its SHA-256 digest is

    6ecd8cbc5bb710a21fcaf370a810f0032989156b10acf8f3f015a935bfd9ce2c

From the directory containing the downloaded file, verify the digest and extract the package into a new directory.

    shasum -a 256 Entity-Repair-PVLDB-v10.zip
    python3 -m zipfile -e Entity-Repair-PVLDB-v10.zip reproduction-v10
    cd reproduction-v10

On Linux, `sha256sum` can replace `shasum -a 256`. The commands below run from the extracted package root.

## Reproduce the results

Extract the ZIP into a new directory. From that directory run one command below, using a new path after `--export`. Omit that option to discard temporary files after verification.

    python3 -B verify.py --export evidence
    python3 -Bu verify.py --new --jobs 3 --export fresh
    python3 -Bu verify.py --full --jobs 3 --export all

* **Summary** needs only the Python standard library. It checks SHA-256 digests, reconstructs historical tables from archived decisions, joins the v10 results to per-history and per-edit evidence, checks billing, and prints the principal comparisons. It reads the stored decisions without running the matcher.
* **New** reruns every v10 experiment, including the additional arrival orders and a second implementation of the charged-search and output scoring checks. It starts with no v10 results in the temporary work directory. Every generated result file must match the stored bytes. Earlier study inputs come from the same verified archive used in summary mode.
* **Full** first runs the scoped earlier chain in `core/verify.py --full`, covering the original matcher and supplier analyses, Focus, controls through v8, v9 sweeps and separate reconstructions. It then runs the same v10 experiments as **New** on that reconstructed export. Earlier scripts keep their historical version numbers. Only the final message “V10 checks passed” marks completion of this driver.

Use Python 3.9.6, NumPy 2.0.2 and SciPy 1.13.1 to match the CPU replay environment. Leave assertions enabled, use a UTF-8 locale and allow at least 1 GB of free temporary space. The runner uses a writable temporary directory and leaves the input package intact. A typical laptop may need several minutes for the extension and longer for the full chain. The default outer concurrency per stage is two. Use `--jobs 1` to serialize the outer jobs. Earlier scripts also use internal workers. All included calculations can run offline. No GPU, model queries, private records or account access are required.

## Follow the main comparison

After export, start inside `evidence/`, `fresh/` or `all/`. All three have the same numerical layout. The program `validate.py` at the package root rechecks the main comparisons from such a directory. The 30 original histories are ten orders each on Affiliations (aff), Settlements (geo) and MusicBrainz (music). Cora and the constructed ROR alias task each add ten orders. The 60 additional histories reuse the first three datasets. No order counts as an independent deployment. Costs are simulated pair answers. A policy can leave budget unused and approve at most one edit in each of these searches.

| Question | Files relative to the exported directory | How to read them |
| --- | --- | --- |
| Can better scores hide lost links? | `focus/focus/mixed.csv`, `focus/focus/gates.csv`, `focus/focus/automatic_pr.csv`, `focus/focus/changed_links.csv` | The reference split and the automatic edit have different candidate sets. For the reference split in Figure 1, see `focus/focus/examples.csv` and the changed links for aff, order 7, group 286. |
| What evidence is required? | `analysis/proofs/proof_costs.csv`, `study/candidate_costs.csv`, `study/policy_ceiling_test.csv`, `study/cells_summary.json` | For a fixed eligible edit, Q and Cells count answers. The per-history ceiling columns give the best net FP gain under the cap. Five tasks and four caps (5, 10, 28, 100) give 200 comparisons. A hindsight ceiling uses labels for selection. |
| How did one mixed proof work? | `analysis/proofs/mixed_cells.csv`, `analysis/proofs/mixed_calls.csv`, `analysis/proofs/witness.csv` | The first two give the paid trace for aff, order 2, group 147. The third gives another proof. `analysis/budget/geo_case.csv` gives a pure-side example. |
| How much did paid search remove? | `analysis/histories.csv`, `analysis/recovery/actions.csv`, `analysis/budget/reconstructed.csv`, `analysis/sweep.csv` | Net FP reduction subtracts new false links. Use the per-history records for comparisons at common caps. The sweep covers caps 1 through 100. Group −1 denotes abstention. |
| Can a simpler verifier match those results? | `study/proposal_allcaps.csv`, `study/proposal_summary.csv`, `study/independent/full_replay.csv` | Filter the weighted candidate pool and method smaller. The same ranked proposals are used. The star checks a smaller nonsingleton side first, breaking ties by arrival. Other orientations and the wider all_edges pool are post hoc controls. |
| Does the unit matter? | `study/confusion_summary.csv`, `study/confusion_paired.csv`, `study/pair_overlap.csv`, `study/independent/music.json` | Filter original, weighted and cap 28. A clearance removes the last link between two distinct reference entities across the entire partition. Subtract newly confused entity pairs for cleared_net. Sum counts per history. MusicBrainz orders 2 and 5 repeat the same Direct deletion set. |
| What changes under stricter permissions? | `study/no_addition.csv`, `study/no_addition_summary.csv`, `analysis/alt.csv` | The no-addition screen removes every proposal introducing any link before search. Alternative pivot edits use different permissions and have a separate comparison. |
| Can total spending explain the difference? | `study/pooled_detail.csv`, `study/pooled.csv`, `study/independent/summary.json` | Use at most 494 checks in total. Caps 0–28 are chosen in hindsight per history for one fixed policy, with 0 denoting abstention. Recorded calls include failed attempts. The final column of pooled.csv follows task order aff, geo, music, each with seeds 0–9. |
| Does the comparison persist under other arrival orders? | `study/neworders/PROTOCOL.md`, `study/neworders/results/histories.csv`, `study/neworders/results/calls.csv`, `study/neworders/results/summary.csv`, `study/neworders/results/paired.csv` | The check uses seeds 2031740810–2031740829 and three policies at three caps. Use task all and cap 28 for the primary analysis. The separate `study/neworders/concentration.txt` is a post hoc diagnostic. |
| How does the supplier allocation enter? | `study/shares.csv`, `analysis/replication/handoff_independent.csv`, `earlier/study/v8/bridge/paired.csv`, `earlier/study/v8/siren/` | Shares compares two rounding conventions. The supplier handoff uses a deterministic suffix matcher on the same records. |
| What were the other baselines? | `earlier/study/v7/losses/`, `earlier/study/v8/caps/`, `earlier/study/v8/half/`, `earlier/study/v8/first/`, `earlier/study/v8/unprotected/` | Some historical priority tables use total error reduction. Check their headers before comparing them with net FP reduction. |
| Where are the protected comparisons? | `earlier/study/v6/ring_review/`, `earlier/study/v7/mst/protected/`, `earlier/study/v7/sensitivity/`, `earlier/study/v8/budget/` | Preserve the assumption on the number of wrong answers and the accounting of repeated questions. Finite examples and tiny exhaustive checks in `study/finite_checks.jsonl` illustrate the mathematics. |

To retrace the comparisons at cap 28, sum the records in `study/independent/full_replay.csv` by method, with deletion_only set to 0. Direct spends 786 checks and reduces FP by 727. One side spends 494 and reduces FP by 1,329. The smaller-side star chooses the same 30 edits for 510 checks. Net clearances are 160, 126 and 126. With 60 additional orders, Direct clears 331 pairs and introduces none. One side clears 206 and introduces 12, leaving a net 194. This comparison measures alternative counting units on the replayed edits. It does not measure human effort or the relative harm of individual links.

## What is recomputed

The export directories `earlier/` and `focus/` come from the scoped v8 and v7 Focus archives in `inputs/`. The v8 checks archive adds the historical extensions. The two restoration paths carry exactly the same v7 records. The original numerical core is nested at `earlier/study/Entity-Repair.zip` under the member prefix `Entity-Repair/`. There, see `entity/checks/frontier.json`, `entity/evidence/results.tsv`, `entity/evidence/streams.tsv`, `entity/experiment/tables/` and `entity/experiment/features/`. The optional source reconstruction described in the embedded notes is separate from the offline computations.

Files in `analysis/` reconstruct the earlier comparisons, including a separate implementation in `analysis/budget/audit.py`. In `study/`, check_proposals.py and cells_audit.py use that implementation. The wider proposal analysis substitutes an in-memory all-edge iterator into the hash-pinned generator and replays accepted changes. The additional verifier in `study/independent/verify.py` shares the neighborhood and offer generator and independently implements the three main policies, charging, replay, rescoring, and pooled comparisons. Its summary includes distinct counts across pooled edits as a separate diagnostic. The reported per-history totals count repeated pairs in each order where they occur.

The smaller-side star and other controls on the original histories were chosen retrospectively. The local order protocol was recorded after that exploration and before the additional permutations. The protocol lists pre-packaging source hashes. The packaged audit.py updates the hash of the scoped input ZIP, and check_proposals.py locates `analysis/` relative to the exported directory. Both retain their original algorithms. `lineage.json` gives the earlier input archive hashes and their in-scope replacements. The v7 and v8 input bundles omit an unrelated FEBRL experiment, its feature files and its result rows from both restoration paths. Historical attribution is retained. All other tasks and the supplier study are included. The original reported values are retained. The sole earlier result-file change is the archive member count in analysis/audit/totals.json, updated from 295 to 279 after repackaging. Old README files, plans and table numbers describe their respective stages.

## Attribution and limits

Read the exported `earlier/README.md`, `earlier/study/README.md`, `earlier/study/v5/holdout/README.md`, and `earlier/study/v8/bridge/README.md`. In the nested core read `DATA.md`, `entity/experiment/SOURCES.md` and `entity/evidence/README.md`. Preserve those source notices alongside any permitted extracts. The release starts with transformed numerical features and historical model assignments. Recovering original cross-block identifiers or rebuilding the inputs from raw records requires the upstream files. Their terms still apply.

Supplier inputs include [FOPPA v1.1.3](https://doi.org/10.5281/zenodo.10879932) by Potin, Labatut, Morand and Largeron under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), derived from [TED CSV](https://data.europa.eu/data/datasets/ted-csv), European Commission, DG Internal Market, Industry, Entrepreneurship and SMEs. The [Han et al. release](https://github.com/xuemian168/profile-accretion/tree/55c4fcd890cb1c5f5d3d4dd6d90d9007edf7727d) supplies the upstream assignments. The numerical representation relabels character trigrams and identifiers. Derived features may remain linkable to public sources. Avoid reidentification. Data terms do not grant a license to the new implementation.

## Earlier release

The [previous archive](./Entity-Repair-PVLDB.zip?raw=true) remains available for older results. Its [original instructions and checksums](https://github.com/Wsycat/entity-repair/tree/27946e73f089d8a979c5abd6900de81d42dfc7b0) apply to that version only.
