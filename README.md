# Cross-age face verification with consensus early exits and target-domain calibration

Aggregate experimental data for study 4 by Huatao Zhou, Qilu Institute of Technology. Research records for one-to-one verification. This release contains no images, individual identifiers, embeddings, pair lists, weights or per-person predictions. Original datasets and models have their own terms and must be obtained from their providers.

## Reading the experiments

The source experiment uses the adult–child and child–child tasks of ECAF, with 6,000 and 2,000 comparisons respectively. Ten matched folds yield 4,000 genuine and 4,000 impostor comparisons in total. A threshold calibrated in one domain need not transfer. The separately calibrated target runs always use all three encoders. They cannot be combined with ECAF timings as one operating point. The choices are exploratory, with prior exposure to ECAF and HDA. No prospective deployment or security certification is claimed.

| File | Contents |
|---|---|
| precision.csv | Storage ablations, bytes and ECAF changes from FP32. w8 is per-output, global8 per-tensor, one uses one view, block_32_160 retains short rows. |
| routing.csv | Earlier task-informed routing controls. The suffix is the calibration budget per thousand. These controls used a different enrollment precision. |
| summary.csv | Earlier runtime baselines. Compare symmetric_full with symmetric_early for the matched latency ablation. |
| latency_ecdf.csv | Independently sorted milliseconds per strategy for Fig. 1. Rank does not pair requests. |
| latency_uncertainty.json | Mean time saving in percent and percentile intervals over 10,000 resamples of 80 blocks of 100 queries. |
| ecaf.csv | Original consensus rule, balanced and strict cost-sensitive variants. |
| margin_sweep.csv | Exploratory blend grid. The balanced candidate uses negative weight 2, mix 0.5 and temperature 0. |
| paired.json | Fold differences in correct decisions, balanced minus original, with a descriptive interval in percentage points. |
| execution.csv | First-fold storage and ten-fold branch counts and replay timing. The model size excludes runtime and gallery memory. |
| round16.csv | All nine HDA score candidates on the selection split, including fitted cutoffs (th), rates, counts and the maximin choice for Fig. 2. |
| generalization.csv | Frozen source transfer and target-specific calibration with raw cosine or cohort scaling. calfw5 denotes five-landmark realignment. |
| threshold_sweep.csv | Target-specific calibration sweep. Suffixes are nominal calibration FAR in percent. |
| intervals.csv | Scaled test FAR and conditional 95% intervals for Fig. 3. |
| resampling.json | Percentile intervals from 3,000 resamples of identities or folds at fixed calibration. |
| latency.csv | Serial batch-one GPU timing in milliseconds. late_pct counts requests beyond 16.67 ms as a percentage. |

All rates are percentages. FA = false accepts, FR = false rejects, TA = true accepts. FAR = 100 × FA / impostor comparisons. TAR = 100 × TA / genuine comparisons. BA = (100 − FAR + TAR) / 2. Values stored as floating point may differ in the last decimal digit. See SHA256SUMS for file integrity.

## Round 16 and subsequent tests

HDA-SynChildFaces is synthetic. For each of adult–young and teen–young comparisons, the 1,239 retained identities were split into 137 reference, 138 calibration, 138 selection and 826 evaluation identities. Calibration and selection each have 138 genuine and 18,906 impostor pairs. For each method and task, accept scores strictly above the empirical upper 99.5th percentile (higher order statistic) of calibration impostors. Maximize the smaller of the two selection TARs, breaking ties by the average. Cohort scaling won with 97 and 124 genuine accepts. Each evaluation task has 826 genuine and 681,450 impostor pairs.

Scaled scoring subtracts the corresponding cohort mean from each feature before taking the inner product. Divide by the geometric mean of the two sample standard deviations of uncentered similarities to the opposite reference cohort, each floored at 0.02. Threshold-only controls use uncentered cosine scores. CALFW and LFW use protocol impostors for recalibration after excluding test and reference identities and names matched to earlier data. This was a follow-up analysis. ORL uses a single 10/10/20 identity split. Fixed-calibration intervals exclude reference-set selection. Do not interpret the two LFW-based protocols as independent cohorts.

The device was an NVIDIA GeForce RTX 3050 Laptop GPU with PyTorch 2.6.0 and CUDA 12.4. Timing starts with an aligned 112 by 112 RGB crop and an enrolled template. It excludes detection, alignment, enrollment and gallery search. No recorded latency is an end-to-end camera measurement.

## Data sources

- [ECAF and MTLFace, Huang et al.](https://doi.org/10.1109/TPAMI.2022.3217882)
- [HDA-SynChildFaces, Falkenberg et al.](https://doi.org/10.3389/frsip.2024.1308505)
- [Cross-Age LFW, Zheng et al.](https://arxiv.org/abs/1708.08197) and [the distribution used here](https://huggingface.co/datasets/marcelohaps/calfw)
- [LFW benchmark pairs](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_lfw_pairs.html)
- [Olivetti faces](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_olivetti_faces.html)

Please cite this release by its repository URL and commit identifier. Reuse of source data or third-party models is outside this release.
