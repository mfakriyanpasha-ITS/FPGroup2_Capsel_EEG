# Evidence manifest

Evaluating EEG-Based Eye-State Classification for Microsleep Early Warning: A Temporal Leakage Audit

Generated 2026-12-16T15:37:57+00:00 by `EEG_Temporal_Leakage_Audit_Integrated.ipynb` (runtime 406.9 s, seed 42).

Data: `data/eeg-headset.csv` SHA-256 `15996fffe9f5e9200bc36b08aaa28b1451f69e822363b2897744b4c8674ff185`.

On 17 December 2026, we revised captions and regenerated Figures 2 and 22. The date above refers to the full analysis run.

| Key | Value | Description | Section |
|---|---|---|---|
| `data.file_sha256` | 15996fffe9f5e9200bc36b08aaa28b1451f69e822363b2897744b4c8674ff185 | SHA-256 of data/eeg-headset.csv | 3.1 |
| `data.n_rows` | 14980 | Rows in the source file | 3.1 |
| `data.n_open` | 8257 | Rows labelled eyes open (code 1) | 3.1 |
| `data.n_closed` | 6723 | Rows labelled eyes closed (code 2) | 3.1 |
| `data.duration_s` | 117 | Recording length at the nominal 128 Hz | 3.1 |
| `data.digest_matches_reference` | True | Digests equal notebook-3 references | 3.1 |
| `artifact.n_rows` | 4 | Rows with robust |z| > 20 on any channel | 3.3 |
| `artifact.rows` | [898, 10386, 11509, 13179] | Indices of artefact rows | 3.3 |
| `artifact.flagged_at_z50` | 4 | Rows flagged at |z| > 50 | 3.3 |
| `reconcile.lag1_F7_raw` | 0.426 | Lag-1 autocorrelation of F7 on raw data | 3.4 |
| `reconcile.lag1_median_raw` | 0.113 | Median lag-1 autocorrelation, raw | 3.4 |
| `reconcile.lag1_min_clean` | 0.91 | Minimum lag-1 autocorrelation, cleaned | 3.4 |
| `reconcile.lag1_max_clean` | 0.989 | Maximum lag-1 autocorrelation, cleaned | 3.4 |
| `reconcile.lag1_median_clean` | 0.977 | Median lag-1 autocorrelation, cleaned | 3.4 |
| `reconcile.lag1_delete_vs_interpolate_maxdiff` | 0 | Largest lag-1 difference between deleting and interpolating artefact rows | 3.4 |
| `reconcile.r_AF3_AF4_raw` | 0.012 | Pearson AF3-AF4, raw | 3.4 |
| `reconcile.r_AF3_AF4_clean` | 0.943 | Pearson AF3-AF4, cleaned | 3.4 |
| `quality.n_float_channels` | 14 | Channels stored as float64 | 4.1 |
| `quality.n_missing` | 0 | Missing EEG values | 4.1 |
| `quality.n_duplicate_rows` | 0 | Exact duplicate rows (EEG + label) | 4.1 |
| `quality.n_near_constant` | 0 | Constant or near-constant channels | 4.1 |
| `quality.min_distinct` | 285 | Fewest distinct values in a channel | 4.1 |
| `quality.max_top_share` | 0.028 | Largest share of a single repeated value | 4.1 |
| `quality.sd_inflation_max` | 249 | Largest raw/cleaned standard-deviation ratio | 4.1 |
| `eda.pca_pc12_clean` | 0.745 | Variance in PC1+PC2, cleaned | 4.1 |
| `eda.pca_pc12_raw` | 0.531 | Variance in PC1+PC2, raw (NB3: 0.531) | 4.1 |
| `eda.pca_n80_clean` | 3 | Components for 80% variance, cleaned | 4.1 |
| `seg.n_segments` | 24 | Number of eye-state segments | 4.2 |
| `seg.n_transitions` | 23 | Number of label changes | 4.2 |
| `seg.n_closed` | 12 | Closed segments | 4.2 |
| `seg.n_closed_ge1s` | 7 | Closed segments >= 1 s | 4.2 |
| `seg.median_open_s` | 4.65 | Median open segment (s) | 4.2 |
| `seg.median_closed_s` | 2.96 | Median closed segment (s) | 4.2 |
| `seg.shortest_s` | 0.16 | Shortest observed segment (s), truncated by the end of the recording | 4.2 |
| `seg.longest_s` | 18.76 | Longest segment (s) | 4.2 |
| `labels.closures_per_min` | 6.2 | Eye closures per minute | 4.2 |
| `labels.n_closed_lt1s` | 5 | Closed segments observed for less than 1 s, including the incomplete final segment | 4.2 |
| `labels.median_onset_gap_s` | 9 | Median time between closure onsets (s) | 4.2 |
| `labels.closed_share_rows` | 0.449 | Share of rows labelled closed | 4.2 |
| `occ.r_alpha_O1` | -0 | Point-biserial r, 1-s alpha track at O1 vs eye state | 4.3 |
| `occ.r_voltage_O1` | 0.02 | Point-biserial r, filtered O1 voltage vs eye state | 4.3 |
| `occ.r_alpha_O2` | 0.07 | Point-biserial r, 1-s alpha track at O2 vs eye state | 4.3 |
| `occ.r_voltage_O2` | 0.02 | Point-biserial r, filtered O2 voltage vs eye state | 4.3 |
| `occ.n_track_windows` | 387 | 1-s windows lying inside one eye state (step 0.25 s) | 4.3 |
| `tr.n_closing` | 7 | Closing transitions with >= 1 s stable on both sides | 4.3 |
| `tr.n_opening` | 7 | Opening transitions with >= 1 s stable on both sides | 4.3 |
| `tr.alpha_rose_O1` | 5 | Closings with higher alpha after than before, O1 | 4.3 |
| `tr.alpha_p_close_O1` | 0.69 | Wilcoxon p, alpha before vs after closing, O1 | 4.3 |
| `tr.alpha_fell_open_O1` | 4 | Openings with lower alpha after, O1 | 4.3 |
| `tr.alpha_p_open_O1` | 1 | Wilcoxon p, alpha before vs after opening, O1 | 4.3 |
| `tr.alpha_rose_O2` | 6 | Closings with higher alpha after than before, O2 | 4.3 |
| `tr.alpha_p_close_O2` | 0.22 | Wilcoxon p, alpha before vs after closing, O2 | 4.3 |
| `tr.alpha_fell_open_O2` | 4 | Openings with lower alpha after, O2 | 4.3 |
| `tr.alpha_p_open_O2` | 0.81 | Wilcoxon p, alpha before vs after opening, O2 | 4.3 |
| `tr.alpha_before_close_O2` | 0.19 | Mean O2 alpha in the second before closing | 4.3 |
| `tr.alpha_after_close_O2` | 0.28 | Mean O2 alpha in the second after closing | 4.3 |
| `tr.frontal_rms_ratio_min` | 0.4 | Smallest median RMS ratio after closing, AF3/F7/AF4 | 4.3 |
| `tr.frontal_rms_ratio_max` | 0.5 | Largest median RMS ratio after closing, AF3/F7/AF4 | 4.3 |
| `tr.frontal_rms_p_max` | 0.016 | Largest Wilcoxon p of the RMS drop, AF3/F7/AF4 | 4.3 |
| `tr.occ_rms_p_min` | 0.16 | Smallest Wilcoxon p of an RMS change at O1/O2 on closing | 4.3 |
| `eda.max_abs_d_clean` | 0.274 | Largest |Cohen's d| across channels, cleaned | 4.4 |
| `eda.max_abs_d_channel` | AF4 | Channel with the largest |d| | 4.4 |
| `eda.max_single_auc` | 0.607 | Best in-sample single-channel AUC (either direction) | 4.4 |
| `ladder.sig_step1` | 13 | Channels with p < 0.05, raw rows | 4.4 |
| `ladder.sig_step2` | 13 | Channels with p < 0.05, cleaned rows | 4.4 |
| `ladder.sig_step3` | 0 | Channels with p < 0.05, segment means | 4.4 |
| `ladder.sig_step3_fdr` | 0 | Channels with q < 0.05, segment means | 4.4 |
| `ladder.min_p_step3` | 0.089 | Smallest segment-level p | 4.4 |
| `ladder.min_p_step3_channel` | F7 | Channel with the smallest segment-level p | 4.4 |
| `ladder.min_q_step3` | 0.75 | Smallest segment-level q | 4.4 |
| `ladder.max_p_step2` | 0.62 | Largest row-level p, cleaned | 4.4 |
| `ladder.max_p_step2_channel` | O1 | Channel with the largest row-level p, cleaned | 4.4 |
| `window.af4_auc` | 0.3216 | AF4 first-difference SD, unaltered AUC | 4.4A |
| `window.af4_oriented` | 0.6784 | AF4 first-difference SD, oriented AUC | 4.4A |
| `window.full` | 117 | Complete one-second windows | 4.4A |
| `window.open` | 55 | Fixed one-second windows, open | 4.4A |
| `window.posterior_open` | 8.685 | Median absolute alpha across O1/O2, open | 4.4A |
| `window.closed` | 45 | Fixed one-second windows, closed | 4.4A |
| `window.posterior_closed` | 8.384 | Median absolute alpha across O1/O2, closed | 4.4A |
| `window.mixed` | 17 | Fixed one-second windows, mixed | 4.4A |
| `bp.windows_open` | 60 | 1-s windows, open | 4.5 |
| `bp.windows_closed` | 47 | 1-s windows, closed | 4.5 |
| `bp.segments_open` | 12 | Open segments >= 1 s | 4.5 |
| `bp.segments_closed` | 7 | Closed segments >= 1 s | 4.5 |
| `bp.n_tests` | 56 | Band x channel tests | 4.5 |
| `bp.n_p_below_05` | 0 | Tests with uncorrected p < 0.05 | 4.5 |
| `bp.min_p` | 0.068 | Smallest uncorrected p | 4.5 |
| `bp.min_q` | 1 | Smallest FDR-adjusted q | 4.5 |
| `bp.alpha_ratio_O1` | 0.75 | Alpha closed/open ratio at O1 | 4.5 |
| `bp.alpha_p_O1` | 0.17 | Alpha Mann-Whitney p at O1 | 4.5 |
| `bp.alpha_ratio_O2` | 0.91 | Alpha closed/open ratio at O2 | 4.5 |
| `bp.alpha_p_O2` | 0.97 | Alpha Mann-Whitney p at O2 | 4.5 |
| `bp.alt_n_q_below_05` | 0 | Sensitivity pipeline: tests with q < 0.05 | 4.5 |
| `bp.alt_min_p` | 0.059 | Sensitivity pipeline: smallest p | 4.5 |
| `ratio.n_tests` | 42 | Band-ratio x channel tests | 4.5 |
| `ratio.n_p_below_05` | 1 | Band-ratio tests with p < 0.05 | 4.5 |
| `ratio.min_p` | 0.045 | Smallest band-ratio p | 4.5 |
| `ratio.min_q` | 0.92 | Smallest band-ratio q | 4.5 |
| `ratio.theta_alpha_O1` | 1.24 | Theta/alpha closed/open ratio at O1 | 4.5 |
| `ratio.theta_alpha_p_O1` | 0.23 | Theta/alpha Mann-Whitney p at O1 | 4.5 |
| `ratio.theta_alpha_O2` | 0.85 | Theta/alpha closed/open ratio at O2 | 4.5 |
| `ratio.theta_alpha_p_O2` | 0.17 | Theta/alpha Mann-Whitney p at O2 | 4.5 |
| `ms.closed_episodes` | 12 | Closed episodes | 4.5 |
| `ms.closed_ge1s` | 7 | Closed episodes >= 1 s | 4.5 |
| `ms.duration_ok` | 6 | Observed closed-eye segments spanning 1–15 s | 4.5 |
| `ms.occ_theta_min` | 0.67 | Lowest occipital theta ratio | 4.5 |
| `ms.occ_theta_max` | 1.17 | Highest occipital theta ratio | 4.5 |
| `ms.occ_theta_above_all_open` | 0 | Episodes with occipital theta above all open segments | 4.5 |
| `eda.top_corr_pair` | AF3-AF4 | Most correlated channel pair, cleaned | 4.6 |
| `eda.top_corr_value` | 0.943 | Its Pearson r | 4.6 |
| `corr.n_raw_pairs_above_099` | 4 | Raw channel pairs with |r| > 0.99 | 4.6 |
| `corr.n_clean_pairs_above_099` | 0 | Cleaned channel pairs with |r| > 0.99 | 4.6 |
| `corr.median_abs_spearman` | 0.41 | Median |Spearman rho| between cleaned channels | 4.6 |
| `corr.o1_o2_spearman` | 0.46 | Spearman rho O1-O2, cleaned | 4.6 |
| `corr.band_n_windows` | 117 | Non-overlapping 1-s windows for band-feature correlation | 4.6 |
| `corr.band_o1o2_alpha` | 0.51 | Spearman rho, alpha O1 vs O2 | 4.6 |
| `corr.band_o1_af3_alpha` | 0.27 | Spearman rho, alpha O1 vs AF3 | 4.6 |
| `dep.purge_s` | 1.766 | Lag at which the median-channel ACF falls below 0.2 (purge buffer) | 4.7 |
| `dep.embargo_s` | 3.109 | Extra lag until the 90th-percentile ACF falls below 0.2 (embargo) | 4.7 |
| `dep.median_acf_1s` | 0.36 | Median-channel ACF at 1 s | 4.7 |
| `dep.neff_min` | 16 | Smallest effective sample size | 4.7 |
| `dep.neff_median` | 57 | Median effective sample size | 4.7 |
| `dep.neff_max` | 113 | Largest effective sample size | 4.7 |
| `dep.p_same_lag1` | 0.9985 | P(same label) for adjacent rows | 4.7 |
| `dep.p_same_1s` | 0.852 | P(same label) 1 s apart | 4.7 |
| `dep.p_same_chance` | 0.505 | P(same label) for independent rows | 4.7 |
| `roll.drift_range_median_sd` | 2.13 | Median range of the 10-s moving average (in channel SDs) | 4.7 |
| `roll.drift_range_max_sd` | 2.61 | Largest range of the 10-s moving average (in channel SDs) | 4.7 |
| `roll.block_level_max_abs` | 0.74 | Largest |block mean| (in channel SDs) | 4.7 |
| `roll.block_closed_min` | 0.09 | Smallest closed share in a fifth of the recording | 4.7 |
| `roll.block_closed_max` | 0.78 | Largest closed share in a fifth of the recording | 4.7 |
| `proto.logistic.Random 5-fold` | 0.626 | Mean balanced accuracy, Logistic regression, Random 5-fold | 5.1 |
| `proto.logistic.Chronological 80/20` | 0.557 | Mean balanced accuracy, Logistic regression, Chronological 80/20 | 5.1 |
| `proto.logistic.Blocked 5-fold` | 0.454 | Mean balanced accuracy, Logistic regression, Blocked 5-fold | 5.1 |
| `proto.logistic.Purged blocked 5-fold` | 0.442 | Mean balanced accuracy, Logistic regression, Purged blocked 5-fold | 5.1 |
| `proto.logistic.Purged + embargoed 5-fold` | 0.447 | Mean balanced accuracy, Logistic regression, Purged + embargoed 5-fold | 5.1 |
| `proto.logistic.Forward-chaining 5-fold` | 0.482 | Mean balanced accuracy, Logistic regression, Forward-chaining 5-fold | 5.1 |
| `proto.knn.Random 5-fold` | 0.962 | Mean balanced accuracy, k-NN (k=5), Random 5-fold | 5.1 |
| `proto.knn.Chronological 80/20` | 0.43 | Mean balanced accuracy, k-NN (k=5), Chronological 80/20 | 5.1 |
| `proto.knn.Blocked 5-fold` | 0.523 | Mean balanced accuracy, k-NN (k=5), Blocked 5-fold | 5.1 |
| `proto.knn.Purged blocked 5-fold` | 0.465 | Mean balanced accuracy, k-NN (k=5), Purged blocked 5-fold | 5.1 |
| `proto.knn.Purged + embargoed 5-fold` | 0.489 | Mean balanced accuracy, k-NN (k=5), Purged + embargoed 5-fold | 5.1 |
| `proto.knn.Forward-chaining 5-fold` | 0.482 | Mean balanced accuracy, k-NN (k=5), Forward-chaining 5-fold | 5.1 |
| `proto.random.Random 5-fold` | 0.929 | Mean balanced accuracy, Random forest, Random 5-fold | 5.1 |
| `proto.random.Chronological 80/20` | 0.453 | Mean balanced accuracy, Random forest, Chronological 80/20 | 5.1 |
| `proto.random.Blocked 5-fold` | 0.521 | Mean balanced accuracy, Random forest, Blocked 5-fold | 5.1 |
| `proto.random.Purged blocked 5-fold` | 0.481 | Mean balanced accuracy, Random forest, Purged blocked 5-fold | 5.1 |
| `proto.random.Purged + embargoed 5-fold` | 0.488 | Mean balanced accuracy, Random forest, Purged + embargoed 5-fold | 5.1 |
| `proto.random.Forward-chaining 5-fold` | 0.475 | Mean balanced accuracy, Random forest, Forward-chaining 5-fold | 5.1 |
| `proto.honest_min` | 0.43 | Lowest time-aware mean (3 models) | 5.1 |
| `proto.honest_max` | 0.557 | Highest time-aware mean (3 models) | 5.1 |
| `proto.fold_min_honest` | 0.287 | Lowest single time-aware fold | 5.1 |
| `proto.fold_max_honest` | 0.612 | Highest single time-aware fold | 5.1 |
| `nn.random_within_1s` | 0.94 | Random split: share of test rows whose feature-space NN is within 1 s | 5.2 |
| `nn.random_within_0.1s` | 0.789 | Random split: share within 0.1 s | 5.2 |
| `nn.random_median_dt` | 0.0078 | Random split: median |dt| of feature-space NN | 5.2 |
| `nn.random_label_bacc` | 0.97 | Random split: NN label agreement | 5.2 |
| `nn.purged_within_1s` | 0 | Purged: share within 1 s | 5.2 |
| `nn.purged_median_dt` | 35.5 | Purged: median |dt| (s) | 5.2 |
| `nn.purged_label_bacc` | 0.432 | Purged: NN label agreement | 5.2 |
| `mech.time_only_random` | 0.9983 | Time-index-only 1-NN, random 5-fold | 5.2 |
| `mech.time_only_purged` | 0.373 | Time-index-only 1-NN, purged blocked | 5.2 |
| `mech.shift_obs_random` | 0.925 | RF(100) random holdout, true labels | 5.2 |
| `mech.shift_null_random_mean` | 0.92 | RF(100) random holdout, mean over rotated labels | 5.2 |
| `mech.shift_null_random_min` | 0.905 | Minimum over rotated labels, random holdout | 5.2 |
| `mech.shift_p_random` | 0.367 | Permutation p, random holdout | 5.2 |
| `mech.shift_obs_purged` | 0.486 | RF(100) purged blocked, true labels | 5.2 |
| `mech.shift_null_purged_mean` | 0.503 | Purged blocked, mean over rotated labels | 5.2 |
| `mech.shift_null_purged_max` | 0.583 | Purged blocked, max over rotated labels | 5.2 |
| `mech.shift_p_purged` | 0.7 | Permutation p, purged blocked | 5.2 |
| `mech.clock_r2_random` | 0.848 | R2 predicting recording time from EEG, random holdout | 5.2 |
| `mech.clock_mae_random` | 8.2 | MAE (s), random holdout | 5.2 |
| `mech.clock_mae_blocked` | 35.7 | MAE (s), purged blocked | 5.2 |
| `dose.chunk_rf_L1` | 0.926 | RF mean balanced accuracy, chunk length 1 | 5.2 |
| `dose.chunk_rf_L4` | 0.895 | RF mean balanced accuracy, chunk length 4 | 5.2 |
| `dose.chunk_rf_L16` | 0.858 | RF mean balanced accuracy, chunk length 16 | 5.2 |
| `dose.chunk_rf_L64` | 0.779 | RF mean balanced accuracy, chunk length 64 | 5.2 |
| `dose.chunk_rf_L128` | 0.717 | RF mean balanced accuracy, chunk length 128 | 5.2 |
| `dose.chunk_rf_L256` | 0.662 | RF mean balanced accuracy, chunk length 256 | 5.2 |
| `dose.chunk_rf_L512` | 0.627 | RF mean balanced accuracy, chunk length 512 | 5.2 |
| `dose.chunk_rf_L1024` | 0.61 | RF mean balanced accuracy, chunk length 1024 | 5.2 |
| `dose.chunk_rf_L2048` | 0.573 | RF mean balanced accuracy, chunk length 2048 | 5.2 |
| `dose.dist_first_bin` | 0.86 | RF balanced accuracy, test rows <= 0.06 s from training | 5.2 |
| `dose.dist_last_bin` | 0.505 | RF balanced accuracy, test rows > 4 s from training | 5.2 |
| `sens.purge_min` | 0.485 | Lowest blocked mean over purge sizes 0-10 s | 5.2 |
| `sens.purge_max` | 0.522 | Highest blocked mean over purge sizes 0-10 s | 5.2 |
| `sens.n_windows` | 100 | Pure-label 1-s windows | 5.2 |
| `sens.window_random` | 0.47 | Band-power RF, random 5-fold over windows | 5.2 |
| `sens.window_blocked` | 0.486 | Band-power RF, purged blocked | 5.2 |
| `sens.frontal_random` | 0.816 | Frontal-6 RF, random holdout | 5.2 |
| `sens.occipital_random` | 0.591 | Occipital-2 RF, random holdout | 5.2 |
| `coverage.windows` | 82 | Windows included in blocked band-power BA | 5.2 |
| `coverage.blocks` | 4 | Blocks containing both classes | 5.2 |
| `onset.overlap` | 3 | Closures lasting at least 1 s and also in the onset test | 5.2A |
| `state.n` | 80 | AF3 + AF4 n | 5.2A |
| `state.tn` | 25 | AF3 + AF4 tn | 5.2A |
| `state.fp` | 23 | AF3 + AF4 fp | 5.2A |
| `state.fn` | 4 | AF3 + AF4 fn | 5.2A |
| `state.tp` | 28 | AF3 + AF4 tp | 5.2A |
| `state.accuracy` | 0.6625 | AF3 + AF4 accuracy | 5.2A |
| `state.bacc` | 0.6979 | AF3 + AF4 bacc | 5.2A |
| `state.sensitivity` | 0.875 | AF3 + AF4 sensitivity | 5.2A |
| `state.specificity` | 0.5208 | AF3 + AF4 specificity | 5.2A |
| `state.precision` | 0.549 | AF3 + AF4 precision | 5.2A |
| `onset.n` | 40 | Onset AF3 + AF4 n | 5.2A |
| `onset.tn` | 25 | Onset AF3 + AF4 tn | 5.2A |
| `onset.fp` | 8 | Onset AF3 + AF4 fp | 5.2A |
| `onset.fn` | 6 | Onset AF3 + AF4 fn | 5.2A |
| `onset.tp` | 1 | Onset AF3 + AF4 tp | 5.2A |
| `onset.accuracy` | 0.65 | Onset AF3 + AF4 accuracy | 5.2A |
| `onset.bacc` | 0.4502 | Onset AF3 + AF4 bacc | 5.2A |
| `onset.sensitivity` | 0.1429 | Onset AF3 + AF4 sensitivity | 5.2A |
| `onset.specificity` | 0.7576 | Onset AF3 + AF4 specificity | 5.2A |
| `onset.precision` | 0.1111 | Onset AF3 + AF4 precision | 5.2A |
| `onset_baseline.n` | 40 | Always open onset n | 5.2A |
| `onset_baseline.tn` | 33 | Always open onset tn | 5.2A |
| `onset_baseline.fp` | 0 | Always open onset fp | 5.2A |
| `onset_baseline.fn` | 7 | Always open onset fn | 5.2A |
| `onset_baseline.tp` | 0 | Always open onset tp | 5.2A |
| `onset_baseline.accuracy` | 0.825 | Always open onset accuracy | 5.2A |
| `onset_baseline.bacc` | 0.5 | Always open onset bacc | 5.2A |
| `onset_baseline.sensitivity` | 0 | Always open onset sensitivity | 5.2A |
| `onset_baseline.specificity` | 1 | Always open onset specificity | 5.2A |
| `state_alt.n` | 95 | AF3 + AF4 sensitivity n | 5.2A |
| `state_alt.tn` | 30 | AF3 + AF4 sensitivity tn | 5.2A |
| `state_alt.fp` | 25 | AF3 + AF4 sensitivity fp | 5.2A |
| `state_alt.fn` | 6 | AF3 + AF4 sensitivity fn | 5.2A |
| `state_alt.tp` | 34 | AF3 + AF4 sensitivity tp | 5.2A |
| `state_alt.accuracy` | 0.6737 | AF3 + AF4 sensitivity accuracy | 5.2A |
| `state_alt.bacc` | 0.6977 | AF3 + AF4 sensitivity bacc | 5.2A |
| `state_alt.sensitivity` | 0.85 | AF3 + AF4 sensitivity sensitivity | 5.2A |
| `state_alt.specificity` | 0.5455 | AF3 + AF4 sensitivity specificity | 5.2A |
| `state_alt.precision` | 0.5763 | AF3 + AF4 sensitivity precision | 5.2A |
| `syn.phi` | 0.98 | AR(1) coefficient of the synthetic features | 5.3 |
| `syn.lag1_realised` | 0.98 | Realised median lag-1 r of synthetic features | 5.3 |
| `syn.random_min` | 0.979 | Lowest random-holdout score across delta | 5.3 |
| `syn.truth_at_0` | 0.504 | True performance at delta = 0 | 5.3 |
| `syn.random_at_0` | 0.98 | Random-holdout score at delta = 0 | 5.3 |
| `syn.mean_abs_err_random` | 0.251 | Mean |error| of random holdout vs truth | 5.3 |
| `syn.mean_abs_err_blocked` | 0.022 | Mean |error| of purged blocked vs truth | 5.3 |
| `syn.max_abs_err_blocked` | 0.051 | Max |error| of purged blocked vs truth | 5.3 |
| `audit.syn_a.tier1_random_verdict` | HIGH RISK | Tier 1 verdict, random split | 5.4 |
| `audit.syn_a.tier1_chrono_verdict` | LOW RISK | Tier 1 verdict, chronological split | 5.4 |
| `audit.syn_a.tier1_proximity` | 0.999 | Proximity baseline, random split | 5.4 |
| `audit.syn_a.tier1_claimed` | 0.98 | Claimed score, random split | 5.4 |
| `audit.syn_a.tier1_chrono_claimed` | 0.484 | Claimed score, chronological split | 5.4 |
| `audit.syn_a.random` | 0.978 | Tier 2 random-split estimate | 5.4 |
| `audit.syn_a.blocked` | 0.503 | Tier 2 purged blocked estimate | 5.4 |
| `audit.syn_a.gap` | 0.475 | Tier 2 gap | 5.4 |
| `audit.syn_a.p` | 0.4 | Tier 2 permutation p | 5.4 |
| `audit.syn_a.verdict` | LEAKAGE-DOMINATED | Tier 2 verdict | 5.4 |
| `audit.syn_a.truth` | 0.504 | Ground-truth balanced accuracy | 5.4 |
| `audit.syn_b.tier1_random_verdict` | HIGH RISK | Tier 1 verdict, random split | 5.4 |
| `audit.syn_b.tier1_chrono_verdict` | LOW RISK | Tier 1 verdict, chronological split | 5.4 |
| `audit.syn_b.tier1_proximity` | 0.999 | Proximity baseline, random split | 5.4 |
| `audit.syn_b.tier1_claimed` | 0.99 | Claimed score, random split | 5.4 |
| `audit.syn_b.tier1_chrono_claimed` | 0.891 | Claimed score, chronological split | 5.4 |
| `audit.syn_b.random` | 0.988 | Tier 2 random-split estimate | 5.4 |
| `audit.syn_b.blocked` | 0.905 | Tier 2 purged blocked estimate | 5.4 |
| `audit.syn_b.gap` | 0.083 | Tier 2 gap | 5.4 |
| `audit.syn_b.p` | 0.033 | Tier 2 permutation p | 5.4 |
| `audit.syn_b.verdict` | INFLATED, SIGNAL PRESENT | Tier 2 verdict | 5.4 |
| `audit.syn_b.truth` | 0.907 | Ground-truth balanced accuracy | 5.4 |
| `audit.eeg.tier1_random_verdict` | HIGH RISK | Tier 1 verdict, random split | 5.4 |
| `audit.eeg.tier1_chrono_verdict` | LOW RISK | Tier 1 verdict, chronological split | 5.4 |
| `audit.eeg.tier1_proximity` | 0.999 | Proximity baseline, random split | 5.4 |
| `audit.eeg.tier1_claimed` | 0.925 | Claimed score, random split | 5.4 |
| `audit.eeg.tier1_chrono_claimed` | 0.475 | Claimed score, chronological split | 5.4 |
| `audit.eeg.random` | 0.924 | Tier 2 random-split estimate | 5.4 |
| `audit.eeg.blocked` | 0.486 | Tier 2 purged blocked estimate | 5.4 |
| `audit.eeg.gap` | 0.438 | Tier 2 gap | 5.4 |
| `audit.eeg.p` | 0.7 | Tier 2 permutation p | 5.4 |
| `audit.eeg.verdict` | LEAKAGE-DOMINATED | Tier 2 verdict | 5.4 |
| `audit.cli_matches_notebook` | True | CLI result equals the in-notebook Tier 1 result | 5.4 |
| `chain.links_supported` | 1 | Fully observed items in this illustrative checklist | 5.5 |

## Figures

- `figures/fig01_artefacts_hide_dependence.png`: Four corrupted samples hide how dependent the EEG samples are
- `figures/fig15_eye_state_labels.png`: One 117-second recording contains 24 segments and 12 eye closures
- `figures/fig02_recording_timeline.png`: One 117-second recording, 24 eye-state segments, slow drifts and frontal spikes
- `figures/fig16_o1o2_vs_eye_state.png`: O1 and O2 do not follow the eye-state label
- `figures/fig17_o1o2_vs_eye_state_slide.png`: O1 and O2 do not follow the eye-state label
- `figures/fig18_eye_state_transitions.png`: Frontal changes are more pronounced around eye transitions
- `figures/fig03_single_sample_separation.png`: Single samples barely separate eyes open from eyes closed
- `figures/fig19_distributions_and_tests.png`: Row-level tests call 13 of 14 channels significant; segment-level tests call 0
- `figures/fig13_band_power.png`: Neither occipital alpha nor theta rises with eye closure in this recording
- `figures/fig20_occipital_spectrum_ratios.png`: Open and closed spectra overlap at O1 and O2; theta/alpha shows no significant shift
- `figures/fig04_channel_correlation.png`: After cleaning, the strongest channel coupling is AF3-AF4 (r = 0.94)
- `figures/fig21_correlation_structure.png`: The channels share much of their signal; raw-file 'perfect' correlations are artefacts
- `figures/fig05_temporal_dependence.png`: Neighbouring samples are near-copies: features and labels persist for seconds
- `figures/fig22_rolling_statistics.png`: Every channel drifts slowly, so each part of the recording has its own level
- `figures/fig06_protocol_comparison.png`: Only the random split looks accurate; time-aware protocols score at or near chance
- `figures/fig07_nearest_training_sample.png`: In a random split, a test sample's best match is usually its own neighbour in time
- `figures/fig08_mechanisms.png`: Temporal proximity can support high scores on shuffled rows
- `figures/fig09_dose_response.png`: The further a test row is from training data, the closer the score is to chance
- `figures/fig10_sensitivity.png`: The collapse to chance is robust to buffer size, channel choice and feature type
- `figures/fig11_synthetic_ground_truth.png`: With known ground truth, the random split reports ~0.99 whatever the real signal
- `figures/fig12_auditor_validation.png`: Retraining distinguishes the two simulated cases
- `figures/fig14_microsleep_evidence_chain.png`: What would a microsleep warning study need?
- `figures/slides/slide10.png`: Slide 10. Eye-state timeline and observed duration of each closure
- `figures/slides/slide11.png`: Slide 11. Correlations before and after interpolation
- `figures/slides/slide12.png`: Slide 12. Relative alpha power at O1 and O2
- `figures/slides/slide13.png`: Slide 13. Signal amplitude around seven eye closures
- `figures/slides/slide14.png`: Slide 14. Descriptive AUC of short-term signal changes
- `figures/slides/slide15.png`: Slide 15. Correlation between measurements at increasing time lags
- `figures/slides/slide16.png`: Slide 16. Mean balanced accuracy with shuffled samples
- `figures/slides/slide17.png`: Slide 17. Mean balanced accuracy under three evaluation protocols
- `figures/slides/slide18.png`: Slide 18. A control using row position alone
- `figures/slides/slide19.png`: Slide 19. Current eye state in 80 held-out seconds
- `figures/slides/slide20.png`: Slide 20. Warnings and missed onsets in 40 eligible windows
- `figures/slides/slide23.png`: Slide 23. Tier 2 results for simulated data and EEG

## Tables

- `outputs/tables/reconciliation_raw_vs_cleaned.csv` (section 3.4)
- `outputs/tables/data_quality_by_channel.csv` (section 4.1)
- `outputs/tables/descriptive_statistics_cleaned.csv` (section 4.1)
- `outputs/tables/eye_state_segments.csv` (section 4.2)
- `outputs/tables/transition_effects.csv` (section 4.3)
- `outputs/tables/class_separation_single_channel.csv` (section 4.4)
- `outputs/tables/open_closed_tests_three_steps.csv` (section 4.4)
- `outputs/tables/window_feature_auc.csv` (section 4.4A)
- `outputs/tables/bandpower_tests_primary.csv` (section 4.5)
- `outputs/tables/bandpower_tests_sensitivity.csv` (section 4.5)
- `outputs/tables/bandpower_method_comparison.csv` (section 4.5)
- `outputs/tables/band_ratio_tests.csv` (section 4.5)
- `outputs/tables/microsleep_candidate_check.csv` (section 4.5)
- `outputs/tables/band_feature_correlation.csv` (section 4.6)
- `outputs/tables/temporal_dependence_by_channel.csv` (section 4.7)
- `outputs/tables/block_level_by_channel.csv` (section 4.7)
- `outputs/tables/protocol_fold_design.csv` (section 5.1)
- `outputs/tables/protocol_results_by_fold.csv` (section 5.1)
- `outputs/tables/protocol_balanced_accuracy_mean.csv` (section 5.1)
- `outputs/tables/protocol_roc_auc_mean.csv` (section 5.1)
- `outputs/tables/nearest_training_sample.csv` (section 5.2)
- `outputs/tables/mechanism_time_index_only.csv` (section 5.2)
- `outputs/tables/mechanism_circular_shift_null.csv` (section 5.2)
- `outputs/tables/mechanism_eeg_as_clock.csv` (section 5.2)
- `outputs/tables/dose_response_chunk_length.csv` (section 5.2)
- `outputs/tables/dose_response_distance.csv` (section 5.2)
- `outputs/tables/sensitivity_purge_size.csv` (section 5.2)
- `outputs/tables/sensitivity_feature_sets.csv` (section 5.2)
- `outputs/tables/band_window_coverage.csv` (section 5.2)
- `outputs/tables/window_classifier_scores.csv` (section 5.2A)
- `outputs/tables/window_predictions.csv` (section 5.2A)
- `outputs/tables/window_test_blocks.csv` (section 5.2A)
- `outputs/tables/eye_closure_onsets.csv` (section 5.2A)
- `outputs/tables/synthetic_ground_truth_sweep.csv` (section 5.3)
- `outputs/tables/auditor_tier1.csv` (section 5.4)
- `outputs/tables/auditor_tier2.csv` (section 5.4)
- `outputs/tables/narrative_claims_check.csv` (section 7)
