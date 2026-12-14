# Machine Learning and Statistics

[All categories](../../README.md)

Compare statistics, choose validation splits and evaluate model predictions.

## Snippets

<!-- catalog:category:start -->
[Agreement and correlation](README.md#agreement-and-correlation) (10) · [Classification metrics](README.md#classification-metrics) (8) · [Clustering and similarity](README.md#clustering-and-similarity) (7) · [Descriptive statistics](README.md#descriptive-statistics) (12) · [Distributions](README.md#distributions) (10) · [Features and scaling](README.md#features-and-scaling) (9) · [Hypothesis tests](README.md#hypothesis-tests) (10) · [Regression](README.md#regression) (3) · [Sampling and splits](README.md#sampling-and-splits) (5) · [Survival analysis](README.md#survival-analysis) (3) · [Time series](README.md#time-series) (7)

### Agreement and correlation

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Compute Exact Fleiss' Kappa from a Rating-Count Matrix](compute-exact-fleiss-kappa-from-a-bounded-rating-count-matrix.md) | algorithm | Measure nominal agreement among interchangeable raters while retaining the exact observed and chance evidence behind the adjustment. | fleiss-kappa, fractions |
| [Compute Exact Nominal Krippendorff's Alpha from Ratings with Missing Values](compute-exact-nominal-krippendorffs-alpha-from-bounded-ratings-with-missing-values.md) | algorithm | Measure nominal inter-rater agreement exactly when units can have different numbers of observed ratings. | krippendorff-alpha, fractions |
| [Compute Exact Pearson Chi-Square and Cramer's V Squared from a Contingency Table](compute-exact-pearson-chi-square-and-cramers-v-squared-from-a-bounded-contingency-table.md) | algorithm | Measure categorical association from bounded integer counts while retaining exact rational evidence. | chi-square, fractions |
| [Compute Exact Raw Cronbach's Alpha from an Integer Item-Score Matrix](compute-exact-raw-cronbachs-alpha-from-a-bounded-integer-item-score-matrix.md) | algorithm | Summarize the internal consistency of complete integer item scores while retaining exact variance evidence behind raw Cronbach's alpha. | cronbach-alpha, fractions |
| [Compute Exact Squared Kendall Tau-b with Direction for Integer Pairs](compute-exact-squared-kendall-tau-b-with-direction-for-bounded-integer-pairs.md) | algorithm | Measure ordinal association from pair concordance while accounting separately for ties on either coordinate. | kendall-tau, fractions |
| [Compute Exact Squared Pearson Correlation with Direction](compute-exact-squared-pearson-correlation-with-direction.md) | algorithm | Measure the squared linear correlation of paired bounded integers exactly while retaining the direction that squaring would otherwise discard. | pearson, fractions |
| [Compute Exact Squared Spearman Rank Correlation with Direction](compute-exact-squared-spearman-rank-correlation-with-direction.md) | algorithm | Measure monotonic association between paired bounded integers exactly while handling ties and retaining the direction hidden by squaring. | spearman, fractions |
| [Compute Exact Trailing Sample Covariance for Integer Pairs](compute-exact-trailing-sample-covariance-for-integer-pairs.md) | algorithm | Compute sample covariance for each complete trailing window of paired integers without recalculating both means at every step. | covariance, fractions |
| [Compute Exact Unweighted Cohen's Kappa from a Confusion Matrix](compute-exact-unweighted-cohens-kappa-from-a-confusion-matrix.md) | algorithm | Measure agreement between two raters while correcting observed agreement by the agreement expected from their category marginals. | cohen-kappa, fractions |
| [Compute Mutual Information from an Integer Contingency Table](compute-mutual-information-from-a-bounded-integer-contingency-table.md) | algorithm | Measure categorical dependence from exact joint counts while retaining the evidence behind the rounded result. | mutual-information |

[Back to topics](README.md#snippets)

### Classification metrics

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build an Exact Binary ROC Curve from Tied Integer Scores](build-an-exact-binary-roc-curve-from-tied-integer-scores.md) | algorithm | Build every observed binary ROC operating point without splitting equal scores or rounding rates to floating point. | roc, fractions |
| [Build an Exact Multiclass Confusion Matrix](build-an-exact-bounded-multiclass-confusion-matrix.md) | algorithm | Count actual and predicted labels into a dense immutable matrix while preserving one explicit label order and exact one-versus-rest evidence. | confusion-matrix |
| [Build an Exact Precision-Recall Curve from Tied Integer Scores](build-an-exact-precision-recall-curve-from-tied-integer-scores.md) | algorithm | Build every real threshold operating point for a bounded binary score sample without splitting ties or introducing floating-point rounding. | precision-recall, fractions |
| [Build Exact Equal-Width Binary Calibration Bins and Expected Calibration Error](build-exact-equal-width-binary-calibration-bins-and-expected-calibration-error.md) | algorithm | Group quantized binary probability forecasts into equal-width bins and compare each bin's exact mean forecast with its observed positive rate. | calibration, fractions |
| [Compute an Exact Binary Brier Score from Integer Probability Ticks](compute-an-exact-binary-brier-score-from-integer-probability-ticks.md) | algorithm | Measure the mean squared error of bounded binary probability forecasts exactly when every probability uses one declared integer scale. | brier-score, fractions |
| [Compute Exact Binary ROC AUC with Tied Integer Scores](compute-exact-binary-roc-auc-with-tied-integer-scores.md) | algorithm | Compute ROC AUC from counts of concordant, discordant and tied positive-negative pairs. | roc-auc, fractions |
| [Compute Exact Multiclass Precision, Recall, and F1 with Zero for Undefined Values](compute-exact-multiclass-precision-recall-and-f1-with-zero-for-undefined-values.md) | algorithm | Derive exact per-class, macro, support-weighted, and micro precision, recall, and F1 scores from one bounded multiclass confusion matrix under an explicit zero-for-undefined policy. | f1-score, fractions |
| [Compute the Signed Square of the Matthews Correlation Coefficient](report-exact-binary-matthews-correlation-evidence-from-four-confusion-counts.md) | algorithm | Calculate the signed square of the Matthews correlation coefficient from four confusion counts and flag an undefined result when a marginal is zero. | matthews-correlation, fractions |

[Back to topics](README.md#snippets)

### Clustering and similarity

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Cluster Integer Points with DBSCAN and Deterministic Border Assignments](cluster-bounded-integer-points-with-canonical-graph-policy-dbscan.md) | algorithm | Separate dense regions, assign ambiguous border points deterministically, and identify noise in a small integer point set without floating-point distance decisions. | dbscan |
| [Compute a Finite Cosine Similarity with Scaled Norms](compute-a-bounded-finite-cosine-similarity-with-scaled-norms.md) | algorithm | Measure the directional similarity of two bounded finite-float vectors without squaring their original components or multiplying their original magnitudes. | cosine-similarity |
| [Compute an Exact Adjusted Rand Index from Two Integer Partitions](compute-an-exact-adjusted-rand-index-from-two-bounded-integer-partitions.md) | algorithm | Compare two partitions of the same items through pair co-membership while correcting the observed agreement for chance. | adjusted-rand-index, fractions |
| [Compute Exact Jaccard Similarity for Unique Text-Feature Sets](compute-exact-jaccard-similarity-for-bounded-unique-text-feature-sets.md) | algorithm | Measure the overlap of two bounded text-feature sets as an exact intersection-to-union fraction. | jaccard, fractions |
| [Compute Exact Signed Squared Cosine from Sparse Integer Vectors](compute-exact-signed-squared-cosine-from-sparse-integer-vectors.md) | algorithm | Report the sign and exact squared magnitude of cosine similarity without expanding sparse feature vectors. | cosine-similarity, fractions |
| [Compute Exact Silhouette Coefficients from an Integer Dissimilarity Matrix](compute-exact-silhouette-coefficients-from-a-bounded-integer-dissimilarity-matrix.md) | algorithm | Evaluate one supplied clustering from exact pairwise dissimilarities without losing its per-sample evidence to floating-point rounding. | silhouette, fractions |
| [Fit Exact One-Dimensional k-Means with Contiguous-Cluster DP](fit-exact-one-dimensional-k-means-with-contiguous-cluster-dp.md) | algorithm | Partition one sorted integer sequence into a declared number of non-empty contiguous clusters with the minimum exact sum of squared deviations from cluster means. | k-means, fractions |

[Back to topics](README.md#snippets)

### Descriptive statistics

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Accumulate and Merge Finite Mean and Variance Statistics Under a Count Limit](accumulate-and-merge-finite-mean-and-variance-statistics-under-a-count-limit.md) | algorithm | Accumulate count, mean, and squared deviations without retaining observations, then merge independently accumulated states without replaying their inputs. | variance |
| [Average Circular Directions and Report an Undefined Result](average-circular-directions-and-report-an-undefined-result.md) | recipe | Average directions without introducing a false midpoint where angles wrap around zero. | circular-mean |
| [Bound the Exact Mean from Finite Integer Histogram Bins](bound-the-exact-mean-from-finite-integer-histogram-bins.md) | algorithm | Find the smallest and largest possible mean of integer observations when only bounded bin counts are known. | histogram, fractions |
| [Calculate a Symmetrically Trimmed Mean](calculate-a-symmetrically-trimmed-mean.md) | recipe | Reduce the influence of extreme observations by removing an explicit count from both sorted ends before taking the mean. | trimmed-mean |
| [Combine Equal-Distance Speeds with an Exact Harmonic Mean](combine-equal-distance-speeds-with-an-exact-harmonic-mean.md) | recipe | Combine different speeds over equal-distance segments by dividing total distance by total time. | harmonic-mean, fractions |
| [Compute an Exact Integer Median and Unscaled Median Absolute Deviation](compute-an-exact-integer-median-and-unscaled-median-absolute-deviation.md) | algorithm | Describe the center and raw median absolute deviation of one bounded integer sample without converting either statistic to binary floating point. | median, fractions |
| [Compute Exact Sample Variance from Integer Frequencies](compute-exact-sample-variance-from-integer-frequencies.md) | recipe | Recover the sample variance of repeated integer observations without expanding their frequency table. | variance, fractions |
| [Compute the Exact Gini Coefficient of Non-Negative Integers](compute-the-exact-gini-coefficient-of-bounded-non-negative-integers.md) | algorithm | Measure inequality within bounded non-negative integer observations as an exact uncorrected population Gini coefficient. | gini, fractions |
| [Estimate an Exact One-Sample Hodges-Lehmann Pseudomedian from Integers](estimate-an-exact-one-sample-hodges-lehmann-pseudomedian-from-bounded-integers.md) | algorithm | Estimate one distribution's location from the median of every self-inclusive pairwise average while preserving half- and quarter-integer results exactly. | hodges-lehmann, fractions |
| [Pool Exact Within-Group Sample Variance from Summaries](pool-exact-within-group-sample-variance-from-summaries.md) | recipe | Combine groups' sample variance summaries into one degrees-of-freedom-weighted within-group variance. | pooled-variance, fractions |
| [Select the Lower Weighted Median of Integer Observations](select-the-lower-weighted-median-of-bounded-integer-observations.md) | algorithm | Select an exact lower median when each bounded integer observation carries a non-negative integer weight. | weighted-median, itertools |
| [Summarize Paired Benchmark Speedups with a Geometric Mean](summarize-paired-benchmark-speedups-with-a-geometric-mean.md) | recipe | Give each benchmark case equal weight when combining relative changes in run time. | geometric-mean |

[Back to topics](README.md#snippets)

### Distributions

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Compute a Numerically Stable Log-Sum-Exp for Finite Floats](compute-a-bounded-numerically-stable-log-sum-exp-for-finite-floats.md) | algorithm | Approximate the logarithm of a positive exponential sum without exponentiating its largest finite input directly. | log-sum-exp |
| [Compute a Wilson Score Interval for a Binomial Proportion](compute-a-wilson-score-interval-for-a-binomial-proportion.md) | algorithm | Estimate a two-sided confidence interval for a binomial proportion with Wilson score bounds instead of a symmetric Wald interval. | wilson-interval |
| [Compute an Exact Normalized One-Dimensional Wasserstein Distance](compute-an-exact-normalized-one-dimensional-wasserstein-distance.md) | algorithm | Measure the exact transport distance between two bounded weighted integer distributions even when their raw total weights differ. | wasserstein, fractions |
| [Compute an Exact Poisson-Binomial PMF from Rational Probabilities](compute-an-exact-poisson-binomial-pmf-from-bounded-rational-probabilities.md) | algorithm | Compute the complete distribution of the number of successes across independent Bernoulli trials whose probabilities are exact rational numbers. | poisson-binomial, fractions |
| [Compute an Exact Two-Sample Kolmogorov-Smirnov Distance and Witness for Integer Samples](compute-an-exact-two-sample-kolmogorov-smirnov-distance-and-witness-for-bounded-integer-samples.md) | algorithm | Measure the largest exact gap between two empirical cumulative distribution functions and identify its earliest observed location. | kolmogorov-smirnov, fractions |
| [Compute Exact Squared Energy Distance Between Two Integer Samples](compute-exact-squared-energy-distance-between-two-bounded-integer-samples.md) | algorithm | Compare two empirical one-dimensional distributions with exact pairwise-distance evidence. | energy-distance, fractions |
| [Compute the Chance of At Least One Independent Success with Stable Logs](compute-the-chance-of-at-least-one-independent-success-with-stable-logs.md) | recipe | Compute the chance of at least one independent success without losing very small probabilities to subtraction. | independent-events |
| [Evaluate a Gaussian Kernel Density on an Explicit Grid](evaluate-a-bounded-gaussian-kernel-density-on-an-explicit-grid.md) | recipe | Evaluate a one-dimensional Gaussian kernel density estimate at bounded caller-supplied grid points with an explicit bandwidth. | kernel-density |
| [Measure Drift Between Two Fixed-Bin Count Distributions with PSI](measure-drift-between-two-fixed-bin-count-distributions-with-psi.md) | algorithm | Calculate Population Stability Index from two bounded count vectors that share one fixed bin definition while making zero-support behavior explicit. | population-stability-index, itertools |
| [Query an Exact Empirical CDF from Sorted Integer Samples](query-an-exact-empirical-cdf-from-sorted-integer-samples.md) | recipe | Measure the fraction of observed integer samples at or below each requested threshold. | empirical-cdf, bisect |

[Back to topics](README.md#snippets)

### Features and scaling

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Compute Exact Group Means Excluding the Current Observation](compute-exact-group-means-excluding-the-current-observation.md) | algorithm | Compare each observation with the average of its peers without letting the observation influence its own reference value. | leave-one-out, fractions |
| [Encode Categories with Out-of-Fold Smoothed Target Means](encode-categories-with-out-of-fold-smoothed-target-means.md) | algorithm | Encode bounded categorical training rows with smoothed target means calculated without any observation from the row's assigned fold. | target-encoding, itertools |
| [Encode Cyclic Positions with Sine and Cosine](encode-cyclic-positions-with-sine-and-cosine.md) | algorithm | Map a position on a known cycle to sine and cosine coordinates so the cycle has no artificial numeric discontinuity. | cyclic-encoding |
| [Fit and Apply a Frozen pandas Median Z-Score Profile](fit-and-apply-a-frozen-pandas-median-z-score-profile.md) | integration | Fit median imputation and population z-score statistics once on a bounded pandas training frame, then apply the frozen profile to later frames without changing the inputs or learned state. | z-score, pandas |
| [Fit and Apply an Exact Categorical Frequency Encoder](fit-and-apply-an-exact-categorical-frequency-encoder.md) | recipe | Fit an immutable exact count-and-total mapping for bounded categories, then encode known frequencies and map unseen categories to zero. | frequency-encoding, itertools |
| [Fit and Apply Fixed Quantile Clipping Bounds](fit-and-apply-fixed-quantile-clipping-bounds.md) | recipe | Fit immutable quantile bounds once from training values, then clip future values to those same bounds without mutating either sequence or refitting. | quantile-clipping, itertools |
| [Fit PCA with NumPy and Report Cumulative Explained Variance](fit-pca-with-numpy-and-report-cumulative-explained-variance.md) | algorithm | Fit principal component analysis to a bounded real matrix and report how much centered variation each singular direction explains. | pca, numpy |
| [Flag Groupwise Numeric Outliers with IQR Fences](flag-groupwise-numeric-outliers-with-iqr-fences.md) | algorithm | Flag observations strictly outside per-group interquartile-range fences while preserving enough context to inspect every decision. | outliers, itertools |
| [Score Feature Importances Against Null Runs](score-feature-importances-against-bounded-null-runs.md) | algorithm | Compare each observed feature importance with an aligned matrix of importances from fixed null runs and report its strict empirical rank. | feature-importance, numpy |

[Back to topics](README.md#snippets)

### Hypothesis tests

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Adjust Exact P-Values with Holm's Step-Down Method](adjust-bounded-exact-p-values-with-holms-step-down-method.md) | algorithm | Convert a bounded family of exact p-values into Holm-adjusted values that can be compared with one family-wise significance level. | holm, fractions |
| [Adjust Exact P-Values with the Benjamini-Hochberg Procedure](adjust-bounded-exact-p-values-with-the-benjamini-hochberg-procedure.md) | algorithm | Convert one bounded family of exact p-values into Benjamini-Hochberg adjusted values and inclusive decisions at an explicit false-discovery-rate level. | benjamini-hochberg, fractions |
| [Compute an Exact Fixed-Count Binary Runs Test with a Probability-Ordered Two-Sided P-Value](compute-an-exact-fixed-count-binary-runs-test-with-a-probability-ordered-two-sided-p-value.md) | algorithm | Test the ordering of a bounded binary sequence against the exact null distribution obtained by uniformly rearranging its observed zeros and ones. | runs-test, fractions |
| [Compute an Exact Friedman Rank-Randomization Test for Integer Blocks](compute-an-exact-friedman-rank-randomization-test-for-bounded-integer-blocks.md) | algorithm | Compare three to five treatments observed in the same small set of complete blocks by exhaustively permuting treatment labels within every block. | friedman, fractions |
| [Compute an Exact Paired Two-Sided Sign Test](compute-an-exact-paired-two-sided-sign-test.md) | algorithm | Test whether paired integer observations show a directional imbalance while preserving the finite-sample two-sided p-value as an exact fraction. | sign-test, fractions |
| [Compute an Exact Tie-Corrected Kruskal-Wallis H Statistic for Integer Groups](compute-an-exact-tie-corrected-kruskal-wallis-h-statistic-for-bounded-integer-groups.md) | algorithm | Summarize how strongly several independent integer groups differ in pooled rank location while retaining exact tie-corrected arithmetic. | kruskal-wallis, fractions |
| [Compute an Exact Two-Sample Permutation Test for a Mean Difference](compute-an-exact-two-sample-permutation-test-for-a-mean-difference.md) | algorithm | Enumerate every fixed-size reassignment of pooled observations to compute an exact two-sided permutation p-value. | permutation-test, fractions |
| [Compute an Exact Two-Sided Mann-Whitney U Permutation Test for Integer Samples](compute-an-exact-two-sided-mann-whitney-u-permutation-test-for-bounded-integer-samples.md) | algorithm | Compute an exact pairwise-order statistic and a fully enumerated two-sided permutation probability for two small integer samples, including ties. | mann-whitney, fractions |
| [Compute an Exact Two-Sided Wilcoxon Signed-Rank Randomization Test for Integer Pairs](compute-an-exact-two-sided-wilcoxon-signed-rank-randomization-test-for-bounded-integer-pairs.md) | algorithm | Test paired integer changes with exact magnitude ranks and one fully specified two-sided sign-randomization probability. | wilcoxon, fractions |
| [Compute Fisher's Exact Test with a Probability-Ordered Two-Sided P-Value](compute-fishers-exact-test-with-a-probability-ordered-two-sided-p-value.md) | algorithm | Compute exact tail and probability-ordered two-sided p-values for a bounded 2-by-2 count table while conditioning on both observed margins. | fisher-exact, fractions |

[Back to topics](README.md#snippets)

### Regression

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Estimate an Exact Theil-Sen Slope from Integer Points](estimate-an-exact-theil-sen-slope-from-bounded-integer-points.md) | algorithm | Estimate one robust line slope as the exact median of every pairwise slope between bounded integer points. | theil-sen, fractions |
| [Fit an Exact Ordinary Least-Squares Line to Integer Points](fit-an-exact-ordinary-least-squares-line-to-bounded-integer-points.md) | algorithm | Fit the unique vertical-residual least-squares line through bounded integer points when the x-coordinates vary, while identifying constant-x input as undefined. | least-squares, fractions |
| [Fit an Exact Unweighted Isotonic Regression with Pool-Adjacent Violators](fit-an-exact-unweighted-isotonic-regression-with-pool-adjacent-violators.md) | algorithm | Fit a bounded integer sequence to the unique nondecreasing least-squares sequence while preserving every fitted level as an exact fraction. | isotonic-regression, fractions |

[Back to topics](README.md#snippets)

### Sampling and splits

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Assemble Out-of-Fold Scores from Explicit Validation Splits](assemble-out-of-fold-scores-from-explicit-validation-splits.md) | algorithm | Assemble independently computed validation scores into one immutable row-order result while proving that every source row is owned by exactly one fold. | out-of-fold |
| [Assign Labelled Rows to Deterministic Stratified Folds](assign-bounded-labelled-rows-to-deterministic-stratified-folds.md) | algorithm | Assign labelled rows to balanced validation folds without depending on input order or Python's randomized process hash. | stratification |
| [Plan Gap-Separated Expanding-Window Validation Splits for Ordered Rows](plan-gap-separated-expanding-window-validation-splits-for-ordered-rows.md) | algorithm | Plan bounded expanding training ranges followed by a caller-sized gap and one fixed-width validation range. | expanding-window |
| [Sample Weighted Negative Items Outside Explicit User Histories](sample-weighted-negative-items-outside-explicit-user-histories.md) | algorithm | Draw reproducible weighted negative items with replacement from a frozen universe while excluding each user's explicit history. | negative-sampling, bisect |
| [Sample Without Replacement from Category Counts](sample-without-replacement-from-category-counts.md) | recipe | Draw individual occurrences from a finite inventory while keeping the population in compact category counts. | sampling-without-replacement |

[Back to topics](README.md#snippets)

### Survival analysis

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Build an Exact Kaplan-Meier Curve for Right-Censored Data](build-an-exact-kaplan-meier-curve-for-bounded-right-censored-data.md) | algorithm | Build a Kaplan-Meier product-limit curve from bounded integer event-or-censoring times while preserving every sample survival level as an exact fraction. | kaplan-meier, fractions |
| [Build an Exact Nelson-Aalen Cumulative Hazard Table for Right-Censored Data](build-an-exact-nelson-aalen-cumulative-hazard-table-for-bounded-right-censored-data.md) | algorithm | Build an auditable Nelson-Aalen cumulative-hazard table from bounded integer event-or-censoring times using exact fractions. | nelson-aalen, fractions |
| [Compute an Exact Two-Group Log-Rank Statistic from Right-Censored Data](compute-an-exact-two-group-log-rank-statistic-from-bounded-right-censored-data.md) | algorithm | Compare two bounded right-censored groups by accumulating the log-rank score and variance with exact rational arithmetic. | log-rank, fractions |

[Back to topics](README.md#snippets)

### Time series

| Snippet | Type | Problem | Tags |
| --- | --- | --- | --- |
| [Compute a Row-Wise Maximum of Rolling Minima](compute-a-row-wise-maximum-of-rolling-minima.md) | algorithm | Summarize each bounded time row by taking the largest minimum found across all of its contiguous fixed-width windows. | rolling-minimum, numpy |
| [Compute an Exact CRPS for an Integer Ensemble Forecast](compute-an-exact-crps-for-a-bounded-integer-ensemble-forecast.md) | algorithm | Score one equally weighted integer ensemble forecast against an observed value with exact arithmetic. | crps, fractions |
| [Compute Exact Full-Window Trailing Medians for Integers](compute-exact-full-window-trailing-medians-for-bounded-integers.md) | algorithm | Maintain one sorted list for a bounded trailing window and return its exact median at every position with complete history. | rolling-median, bisect |
| [Create Past-Only pandas Lag and Rolling-Mean Columns](create-past-only-pandas-lag-and-rolling-mean-columns.md) | integration | Add deterministic lag and complete rolling-mean features that use only earlier rows from the same contiguous group. | lag-features, pandas |
| [Detect a Recent Drop Against a Disjoint pandas Baseline Window](detect-a-recent-drop-against-a-disjoint-pandas-baseline-window.md) | integration | Compare recent finite measurements with an earlier non-overlapping baseline and return a diagnostic drop decision. | baseline, pandas |
| [Find an Exact Single Change Point in an Integer Sequence](find-an-exact-single-change-point-in-a-bounded-integer-sequence.md) | algorithm | Find the earliest best place to split one ordered integer sequence into two constant-mean segments, using exact within-segment squared error. | change-point, fractions |
| [Select a Forecast Vector Only When It Beats a Frozen Baseline](select-a-forecast-vector-only-when-it-beats-a-frozen-baseline.md) | algorithm | Select a precomputed forecast vector only when its finite mean absolute error is strictly lower than that of one frozen baseline. | forecasting |

[Back to topics](README.md#snippets)
<!-- catalog:category:end -->
